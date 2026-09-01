# CareerGround 트러블슈팅 Wiki

CareerGround 운영 중 발생한 성능, 데이터 조회, UI 및 배포 문제를 재현 가능한 근거와 함께 정리합니다.

## 성능 및 데이터 조회

- [[채용공고 D1 왕복과 초기 워터폴 제거|2026-08-15-jobs-d1-roundtrip-and-loading-waterfall]]
- [[전체 조회 fast batch와 채용 catalog 전환|2026-08-15-read-path-fast-catalog]]
- [[D1 조회 병목 제거와 학습 페이지 잔여 지연 분석|2026-08-16-d1-read-performance-and-learning-latency]]
- [[학습 페이지 D1 왕복 통합과 선행 로딩 적용|2026-08-16-learning-read-latency-remediation]]

## 자동 수집 및 운영

- [[companySize enum drift와 출처 식별자 중복 재발 방지|2026-09-01-company-size-enum-drift-and-source-identity]]
- [[V5 수집 결과 계약 불일치와 운영 발행 복구|2026-08-28-v5-collector-contract-and-publication-recovery]]
- [[Slack 일일 알림 준비 조건과 전날 야간 수집 불일치|2026-08-29-slack-digest-readiness-window]]

## UI 개선

- [[작업대·학습·설정 UI 위계와 컨트롤 정리|2026-08-15-ui-hierarchy-and-control-polish]]
- [[액션 버튼 일관성·추천 제목 잘림·복습 일정 제거|2026-08-15-action-consistency-and-review-removal]]

## 기록 원칙

- 동일한 데이터와 런타임 조건에서 변경 전후를 비교합니다.
- 운영 수치와 통제된 합성 벤치마크를 구분합니다.
- 원인, 코드 변경, 검증 결과, 남은 한계를 함께 기록합니다.
- 상세 evidence manifest는 [CareerGround 저장소](https://github.com/edder773/careerground/tree/main/docs/evidence)에서 확인할 수 있습니다.
