# V5 수집 결과 계약 불일치와 운영 발행 복구

## 요약

2026-08-28 채용공고 자동 수집은 세 파티션 전달까지 완료됐지만, GitHub Actions 실행 `33171139929`가 병합 전 검증 단계에서 중단됐다.

```text
DISCOVERY_SCHEMA_INVALID sourceCoverage[0].sourceName is required.
```

원인은 데이터 누락이나 GitHub 연결 장애가 아니라, 수집기가 만든 schema 5.1 JSON의 일부 필드명과 열거형 값이 검증기의 canonical 계약과 달랐기 때문이다. 입력 경계 정규화, 충돌 검증, 프롬프트 계약 보강, 중복 실행 제거를 적용한 뒤 실제 세 파티션을 다시 처리해 운영 D1 게시까지 완료했다.

## 영향 범위

- PARTITION 1, 2, 3의 immutable Git blob 자체는 GitHub에 정상 전달됐다.
- PARTITION 2의 `sourceCoverage`가 `{source, status, note}` 형태여서 검증이 중단됐다.
- PARTITION 3에는 한국어 또는 legacy enum 값이 포함됐다.
- 검증이 게시보다 먼저 실패했으므로 최초 실패 실행은 운영 D1을 변경하지 않았다.
- Issue 생성과 라벨 추가가 모두 workflow를 시작해 같은 입력으로 중복 실행도 발생했다.

## 원인

### 1. coverage 원소 필드명이 고정되지 않음

수집 프롬프트는 `sourceCoverage` 배열과 상태 의미를 설명했지만 원소의 정확한 키를 충분히 강제하지 않았다.

```text
관찰된 출력: { source, status, note }
canonical 계약: { sourceName, status, notes }
```

두 형태는 의미상 같지만 기존 검증기는 `sourceName`만 허용했다. 결과적으로 실제 조사 결과가 유효해도 구조 검증에서 중단됐다.

### 2. 열거형 표현이 수집기마다 달랐음

실제 PARTITION 3에는 다음과 같은 값이 섞여 있었다.

- `careerScope`: `신입`, `신입 공개경쟁`, `채용연계형 인턴`
- `companySize`: `대기업`, `외국계기업`, `중소기업`, `공공기관`, `금융권`, `기타/미확인`
- `employmentType`: `신입`, `신입사원`, `신입행원`, `정규직`, `채용연계형 인턴`

검증기는 canonical 영문 enum을 기대했기 때문에 coverage 문제를 고친 뒤에도 이 값들이 다음 실패 원인이 될 수 있었다.

### 3. 동일 Issue에 대한 중복 실행

기존 workflow는 `opened`, `edited`, `labeled`, `reopened`를 모두 수신했다. 이슈 생성 직후 handoff 라벨을 붙이는 정상 절차만으로도 같은 데이터에 대한 실행이 두 번 시작될 수 있었다.

### 4. 대형 final JSON 업로드는 현재 원인이 아님

과거 수동 검증 경로의 대형 final JSON 전달 실패와 이번 문제는 별개다. 현재 schema 2.0 경로는 세 개의 작은 discovery delta를 GitHub Actions가 직접 가져와 검증하고, 보호된 `/api/v1/internal/jobs-v5/publish` endpoint를 호출한다.

## 코드 변경

### 입력 경계 정규화

`scripts/jobs-v5/discovery-delta.mjs`에서 다음 제한적 alias만 canonical 값으로 변환한다.

- `source` → `sourceName`
- `note`, `detail` → `notes`
- 관찰된 한국어·legacy `careerScope`, `companySize`, `employmentType` → canonical enum

두 키가 동시에 존재하고 값이 다르면 임의 선택하지 않고 계속 실패한다. 정규화 횟수는 descriptor의 `coverageAliasesNormalized`, `itemAliasesNormalized`에 남긴다.

또한 `employmentType`까지 정규화한 뒤 fingerprint를 계산하도록 순서를 고쳤다. 이 순서는 실제 운영 D1 publish boundary 검증으로 확인했다.

### workflow 중복 제거

`.github/workflows/careerground-v5-handoff.yml`의 Issue 이벤트를 `opened`, `reopened`로 제한했다. 본문 편집이나 라벨 추가만으로 동일 실행이 다시 생기지 않는다.

### 프롬프트 계약 보강

`docs/operations/careerground-v5-stable-collector-prompts.md`에 coverage 원소의 정확한 필드와 허용 enum을 명시했다. 수집기가 처음부터 canonical 형태를 만들도록 하고, 경계 정규화는 과거·부분 이탈 입력을 안전하게 흡수하는 호환 장치로 유지한다.

## 데이터 품질 보정

수동 검토에서 `NAVER Z - AI 기반 제페토 월드 콘텐츠 제작 체험형 인턴 모집`은 AI 도구를 사용하지만 핵심 업무가 제페토 월드 콘텐츠 제작·운영이어서 CareerGround 소프트웨어 개발 채용 범위 밖으로 판정했다.

PARTITION 1 A3에서 해당 1건을 `NON_TARGET_CONTENT_MANAGEMENT_AND_GAME_CONTENT`로 제외했다. 최종 검증 bundle은 다음과 같다.

| 파티션 | 선택 시도 | 게시 후보 |
|---|---:|---:|
| PARTITION 1 | A3 | 3 |
| PARTITION 2 | A2 | 7 |
| PARTITION 3 | A2 | 12 |
| 합계 |  | 22 |

## 검증 및 운영 결과

### 코드와 실제 입력 검증

- discovery/handoff 집중 테스트: 18/18 통과
- workflow policy 관련 테스트 통과
- ESLint 통과
- 실제 A2 세 blob을 사용한 수정 전 경계 재현 및 정규화 검증 통과
- 실제 운영 D1 request validator 경계 검증 통과
- PR #86 필수 CI: CodeQL, secret/dependency scan, collect, validate, Playwright 모두 통과

### 운영 재실행

- 보정본 첫 제출은 blob 시도를 구분하려고 파일명에 `-a3`를 붙였지만, handoff 파서가 `careerground-partition-1-2026-08-28.json`이라는 canonical 파일명을 요구해 `HANDOFF_FILE_NAME_INVALID`로 게시 전에 중단됐다.
- Issue 포인터의 파일명만 canonical 값으로 고친 뒤 `reopened` 이벤트로 재실행했다. blob SHA와 내용은 바꾸지 않았으며 실패 실행은 데이터 검증·D1 게시 단계에 진입하지 않았다.
- 병합 커밋: `a10c65f8759d27fa67350d939850c9a27b32066a`
- 성공 workflow: `33179516491`
- 결과: `PUBLISHED`
- runId: `CG-2026-08-28-A3-discovery`
- 검증 후보: 22건
- 신규 삽입: 19건
- 기존 공고로 건너뜀: 3건
- 삭제: 0건
- 사용자 저장 공고 변경: 없음
- PARTITION 1/2/3 handoff Issue는 게시 후 처리 완료 상태로 닫힘

운영 SLO smoke는 26/26 항목을 통과했다. source/deployed schema는 모두 `0037_careerground_jobs_v5_workflow`였고, 확인 시점의 D1 canary는 채용공고 180건, 코딩 문제 427건, 학습 콘텐츠 102건이었다. readiness warm p95는 212.6ms였다.

## 재발 방지 원칙

1. 생성형 수집기의 출력은 의미가 같아도 표현이 달라질 수 있으므로 외부 입력 경계에서 제한적으로 정규화한다.
2. 별칭이 충돌하면 묵시적으로 덮어쓰지 않고 실패시킨다.
3. fingerprint와 checksum은 모든 정규화가 끝난 canonical 값으로 계산한다.
4. 자동화 트리거는 한 논리 이벤트당 한 번만 실행되도록 설계한다.
5. 테스트 fixture뿐 아니라 실제 실패 blob과 운영 endpoint 경계로 회귀 검증한다.
6. 게시 완료는 workflow 성공만으로 판단하지 않고 publish receipt, 처리 완료 마킹, 운영 SLO를 함께 확인한다.

## 관련 링크

- [수정 PR #86](https://github.com/edder773/careerground/pull/86)
- [성공한 운영 workflow](https://github.com/edder773/careerground/actions/runs/33179516491)
- [보정된 PARTITION 1 A3 Issue](https://github.com/edder773/careerground/issues/87)
- [저장소 내 트러블슈팅 원문](https://github.com/edder773/careerground/blob/main/docs/troubleshooting/2026-08-28-v5-coverage-contract-drift.md)
