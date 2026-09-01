# companySize enum drift와 출처 식별자 중복 재발 방지

## 요약

2026-09-01 예약 수집의 PARTITION 1은 수집 산출물에 `companySize: MIDSIZE_ENTERPRISE`가 포함되어 GitHub 수신 검증에서 중단됐다. 운영 허용값은 `LARGE`, `PUBLIC`, `MID`, `SMALL`, `STARTUP`, `FOREIGN`, `UNCLASSIFIED`이며, 기존 어댑터는 과거에 관측한 `MID_SIZED_ENTERPRISE`만 exact match로 치환하고 있었다.

입력 정규화를 구조적으로 보완한 뒤 동일 immutable blob을 재처리하자 enum 검증은 통과했다. 이어 운영 D1에서 두 가지 과거 출처 식별자 문제가 순서대로 드러났다.

1. 같은 Career 공고번호가 상세 URL과 인쇄 URL로 나뉘어 있었지만 canonical key는 같았다.
2. 같은 사람인 `rec_idx`가 `m.saramin.co.kr`과 `www.saramin.co.kr`에 각각 존재해 canonical host가 달랐다.

세 문제를 모두 경계에서 보완한 뒤 [최종 handoff 실행](https://github.com/edder773/careerground/actions/runs/33511428363)이 성공했고, 세 파티션 포인터 Issue도 처리 완료로 닫혔다.

## 1. enum drift의 원인

수집 프롬프트에는 canonical enum 목록이 있었지만, 전달 직전 기계적 전수검사가 없었다. 수집기가 의미가 같은 새 영어 표현을 만들면 GitHub 어댑터의 문자열 별칭 목록이 그 철자를 미리 알고 있어야만 했다.

변경 전 로직은 다음처럼 정확히 같은 문자열만 변환했다.

```js
const normalized = String(value ?? '').trim();
return aliases.get(normalized) ?? normalized;
```

따라서 `MID_SIZED_ENTERPRISE`를 추가한 이전 복구는 `MIDSIZE_ENTERPRISE`, `mid-size enterprise`, `MIDSIZEDENTERPRISE` 같은 다음 표현을 막지 못했다.

## 2. bounded canonicalization

[discovery-delta.mjs](https://github.com/edder773/careerground/blob/main/scripts/jobs-v5/discovery-delta.mjs)는 회사 규모에 한해 다음 순서로 정규화한다.

1. Unicode NFKC, trim, uppercase를 적용한다.
2. 공백·밑줄·하이픈 등 구분자를 `_`로 통일한다.
3. 구분자를 제거한 compact token이 명시적으로 허용한 동의어인지 확인한다.
4. 최종 canonical allowlist를 통과하지 못하면 `DISCOVERY_POLICY_INVALID`로 차단한다.

```js
const enumToken = normalized
  .toUpperCase()
  .replace(/[^A-Z0-9]+/gu, '_')
  .replace(/^_+|_+$/gu, '');
const compactToken = enumToken.replaceAll('_', '');
```

`MIDSIZE`, `MIDSIZED`, `MIDSIZEENTERPRISE`, `MIDSIZEDENTERPRISE`, `MEDIUMSIZEENTERPRISE`처럼 의미가 명확한 token만 `MID`로 바꾼다. `ENTERPRISE_PLUS`처럼 의미를 확정할 수 없는 새 값은 추측해서 저장하지 않는다.

## 3. 수집기 전달 전 방어선

[예약 수집 프롬프트](https://github.com/edder773/careerground/blob/main/docs/operations/careerground-v5-stable-collector-prompts.md)에 GitHub blob 생성 전 enum 전수검사를 추가했다.

- 조사 과정에서 중견기업 또는 동의 표현을 확인해도 최종 JSON에는 `MID`만 기록한다.
- 허용 목록 밖의 enum이 하나라도 있으면 blob과 Issue를 만들지 않는다.
- enum 검사가 실패한 상태에서 `PASS` 또는 `PASS_WITH_PARTIAL_COVERAGE`를 선언하지 않는다.

workflow 정책 테스트는 이 검사가 GitHub 자동 전달 절보다 앞에 존재하는지와 실제 실패 표현이 프롬프트에 포함되는지를 확인한다.

## 4. 동일 공고의 URL 변형 처리

enum 수정 후 재처리에서 같은 출처 공고번호가 상세 URL과 인쇄 URL로 나뉜 사례가 발견됐다. URL 기반 `id`는 달랐지만 `hostname + sourcePostingId` 기반 canonical key는 동일했다.

canonical key가 기존 DB에 있으면 같은 출처의 같은 공고로 간주해 새 행을 만들지 않고 `skippedExisting`으로 처리한다. canonical key가 다른데 fingerprint만 같은 경우는 자동 병합하지 않고 `PUBLISH_IDENTITY_CONFLICT` 422로 차단한다.

이 변경으로 데이터 계약 충돌이 일반 `DATABASE_ERROR` 500에 가려지지 않으며, 재시도로 해결할 수 없는 입력 문제를 즉시 구분할 수 있다.

## 5. 모바일·데스크톱 출처 호스트 통합

[canonical-json.mjs](https://github.com/edder773/careerground/blob/main/scripts/jobs-v5/canonical-json.mjs)는 알려진 모바일 호스트를 공식 데스크톱 호스트로 통일한다.

| 모바일 호스트       | canonical 호스트       |
| ------------------- | ---------------------- |
| `m.work24.go.kr`    | `www.work24.go.kr`     |
| `m.saramin.co.kr`   | `www.saramin.co.kr`    |

새 수집 결과는 처음부터 같은 canonical key를 만든다. 과거 DB에 모바일 호스트가 남아 있는 경우를 위해 운영 게시 경계도 다음 세 조건이 모두 참일 때만 기존 공고로 건너뛴다.

- 두 호스트가 명시된 같은 출처군이다.
- `sourcePostingId`가 같다.
- fingerprint가 같다.

세 조건 중 하나라도 다르면 typed 422 차단을 유지한다. 단순히 회사명이나 제목이 비슷하다는 이유로 서로 다른 공고를 합치지 않는다.

## 6. 검증과 운영 결과

관련 변경은 [PR #115](https://github.com/edder773/careerground/pull/115), [PR #116](https://github.com/edder773/careerground/pull/116), [PR #117](https://github.com/edder773/careerground/pull/117)에 나누어 반영했고 각 PR에서 validate, collect, Playwright, CodeQL, dependency/secret scan이 통과했다.

최종 운영 결과는 다음과 같다.

| 항목              | 결과                                |
| ----------------- | ----------------------------------- |
| 운영 배포         | CareerGround Sites v102 성공        |
| runId             | `CG-2026-09-01-A1-discovery`        |
| workflow 상태     | `PUBLISHED`                         |
| 신규 삽입         | 12건                                |
| 기존 중복 건너뜀 | 16건                                |
| 삭제              | 0건                                 |
| saved_jobs        | 변화 없음                           |
| import batch      | `COMMITTED`                         |
| 파티션 Issue      | [#112](https://github.com/edder773/careerground/issues/112), [#113](https://github.com/edder773/careerground/issues/113), [#114](https://github.com/edder773/careerground/issues/114) 모두 종료 |

## 7. 재발 시 확인 순서

1. GitHub handoff가 `Resolve`, `Validate`, `Publish` 중 어디서 실패했는지 먼저 구분한다.
2. enum 실패면 최종 JSON의 값과 canonical allowlist를 비교한다.
3. 게시 실패면 Worker 로그의 route, HTTP status, typed code, reason을 확인한다.
4. 동일 출처 고유번호가 URL 경로·query·모바일 호스트만 달리해 재등장했는지 확인한다.
5. 새로운 호스트 별칭은 자동 추론하지 말고 공식적으로 같은 서비스임을 확인한 뒤 수집 어댑터와 운영 경계, 회귀 테스트를 같은 변경에서 갱신한다.
6. 실패한 immutable blob으로 재처리해 검증, D1 publication, import batch, Issue 자동 종료까지 확인한다.

저장소의 상세 문서는 [2026-09-01 Jobs v5 트러블슈팅](https://github.com/edder773/careerground/blob/main/docs/troubleshooting/2026-09-01-jobs-v5-company-size-publish-recovery.md)에서 확인할 수 있다.
