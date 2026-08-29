# Slack 일일 알림 준비 조건과 전날 야간 수집 불일치

## 요약

채용공고 수집·검증·D1 게시가 정상 완료되어도 다음 영업일 첫 Slack 실행이 `job-import-not-ready`로 대기할 수 있었다. 수집 결과는 전날 저녁에 게시되지만 준비 조건은 실행 당일 KST 00:00 이후의 import만 인정했기 때문이다.

준비 조건의 시간 기준을 **같은 KST 날짜**에서 **직전 일일 Slack 발송 완료 이후**로 바꿨다. 이제 금요일 저녁 수집 결과도 월요일 아침 첫 실행에서 정상적으로 신선한 데이터로 인정된다.

## 증상과 영향

- V5 수집 workflow, schema 검증, 운영 D1 게시가 모두 성공한다.
- `import_batches`에는 `jobs-v5` COMMITTED 기록이 존재한다.
- 그러나 다음 날 또는 주말 다음 영업일의 첫 Slack readiness gate는 당일 자정 이후 import가 없다는 이유로 `not-ready`를 반환한다.
- 실제 데이터 장애가 아닌데도 이른 실행이 불필요하게 대기하고, 뒤의 재시도 또는 fallback 실행까지 알림이 늦어질 수 있다.
- claim 이전에 중단되므로 중복 Slack 메시지나 잘못된 delivery row는 만들어지지 않았다.

## 원인

기존 판정은 실행 시점의 KST 날짜 경계를 만들고 그 날짜 안에 커밋된 import만 조회했다.

```sql
WHERE kind IN ('jobs', 'jobs-v5')
  AND status = 'COMMITTED'
  AND committed_at >= :today_kst_start
  AND committed_at < :tomorrow_kst_start
```

하지만 운영 순서는 서로 다른 날짜에 걸친다.

1. 채용 수집기가 전날 저녁에 신규 공고를 운영 D1에 게시한다.
2. Slack 일일 알림은 다음 영업일 아침에 그 결과를 읽는다.
3. 주말이 끼면 게시 날짜와 발송 날짜의 간격은 더 커진다.

따라서 달력 날짜가 같아야 한다는 조건은 데이터 신선도의 의미와 일치하지 않았다. 필요한 조건은 “이번 알림에서 아직 전달하지 않은 수집 결과가 있는가”이다.

## 개선한 판정 모델

`deployment/sites/d1-daily-challenges.ts`의 readiness gate를 다음 시간창으로 통일했다.

```text
windowStartedAt = 가장 최근 SENT 상태의 DAILY 알림 completed_at
generatedAt     = 현재 claim 생성 시각

fresh import 조건:
  kind IN ('jobs', 'jobs-v5')
  status = 'COMMITTED'
  committed_at > windowStartedAt
  committed_at <= generatedAt
```

최근 성공한 일일 발송 기록이 없으면 기존 digest 생성과 동일하게 직전 24시간을 fallback window로 사용한다.

핵심 조회는 다음과 같다.

```sql
SELECT id, committed_at AS committedAt
FROM import_batches
WHERE kind IN ('jobs', 'jobs-v5')
  AND status = 'COMMITTED'
  AND committed_at IS NOT NULL
  AND julianday(committed_at) > julianday(?)
  AND julianday(committed_at) <= julianday(?)
ORDER BY julianday(committed_at) DESC
LIMIT 1
```

하한을 초과(`>`)로 둬 직전 발송 시각에 이미 포함된 import를 다시 신선한 데이터로 판단하지 않는다. 상한(`<= generatedAt`)은 미래 시각이나 잘못 기록된 import가 준비 조건을 통과하지 못하게 한다.

## 회귀 테스트

운영 순서를 재현하는 테스트를 추가했다.

1. 오래된 jobs import만 있을 때 `not-ready`인지 확인한다.
2. 직전 일일 발송을 KST 자정 전으로 기록한다.
3. 같은 날 저녁, 즉 다음 실행일과는 다른 KST 날짜의 `jobs-v5` COMMITTED import를 기록한다.
4. 다음 아침 claim이 `claimed`가 되는지 확인한다.
5. readiness 실패 시 `slack_digest_deliveries`에 claim row가 생성되지 않는 기존 원자성도 유지한다.

검증 결과:

- Slack 및 D1 API 집중 테스트: 57/57 통과
- 변경 파일 ESLint 통과
- Sites 전체 typecheck 통과
- 운영 Sites build 통과
- PR #88의 CodeQL, 의존성·시크릿 검사, validate, collect, Playwright 전부 통과

## 운영 적용 및 검증

- GitHub 병합 커밋: `d735a518ead48e691875c98c9187d40bad1a52ac`
- Sites 운영 버전: 93
- 운영 URL: `https://careerground-workspace.edder773.chatgpt.site`
- 배포 후 source/deployed schema: 모두 `0037_careerground_jobs_v5_workflow`
- 운영 SLO smoke: 26/26 통과
- 최신 배포 후 readiness cold start: 1895.6ms, warm p95: 737.6ms
- 배포 직후 Worker 런타임 오류: 0건

운영 D1의 직전 일일 알림은 `2026-08-28T03:14:15.557Z`에 완료됐고, 최신 V5 채용 import는 그 이후인 `2026-08-28T14:19:08.366Z`에 COMMITTED 됐다. 따라서 새 조건에서는 다음 영업일 첫 실행의 readiness를 충족한다.

## 운영 무발송 dry-run

자동화 테스트뿐 아니라 운영 secret·운영 D1·배포 API를 직접 검증하면서도 Slack을 보내지 않도록 PR #89에서 `dry_run` 모드를 추가했다.

- `force=true`, `dry_run=true`로 수동 workflow 실행
- 직전 성공 발송 이후 `jobs`/`jobs-v5` COMMITTED import readiness 확인
- 운영 D1에서 실제 digest payload 조회
- Slack 메시지 포맷과 블록 제한 검증
- `slack_digest_deliveries` claim 생성 생략
- Slack webhook 호출 생략

운영 workflow 실행 `33225782499`는 6초 만에 성공했다. 실제 결과는 메시지 1개, 코딩 문제 4개, 채용공고 18개, Slack 블록 12개였다. 실행 전후 발송 원장은 3행으로 동일했고 기존 세 delivery의 상태·시도 횟수·claim/완료 시각도 모두 바뀌지 않았다. Worker 5xx와 실행 예외는 0건이었다.

이로써 Slack 외부 수신 자체를 제외한 인증, readiness, 운영 D1 조회, payload 생성, 메시지 포맷까지 실제 운영 경로로 검증할 수 있다. 실제 webhook 전송과 Slack 채널 수신은 기존 영업일 스케줄과 delivery idempotency가 담당한다.

## 재발 방지 원칙

1. 비동기 파이프라인의 신선도는 달력 날짜보다 **마지막 소비 이후의 새 생산물**로 판단한다.
2. 생산과 소비가 자정·주말·공휴일을 넘는 정상 운영을 회귀 테스트에 포함한다.
3. readiness 실패는 claim 생성 전에 종료해 재시도와 멱등성을 보존한다.
4. 운영 검증에서 claim·webhook 같은 상태 변경은 피하고, DB 타임라인과 자동화 테스트로 조건을 증명한다.
5. 배포 성공과 별도로 공개 엔드포인트 SLO와 Worker 오류 로그를 확인한다.

## 관련 링크

- [수정 PR #88](https://github.com/edder773/careerground/pull/88)
- [운영 dry-run PR #89](https://github.com/edder773/careerground/pull/89)
- [성공한 운영 dry-run workflow](https://github.com/edder773/careerground/actions/runs/33225782499)
- [운영 저장소의 Slack 실행 문서](https://github.com/edder773/careerground/blob/main/docs/operations/slack-daily-digest.md)
- [운영 모니터링 문서](https://github.com/edder773/careerground/blob/main/docs/operations/monitoring.md)
