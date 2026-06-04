# Release Notes

이 페이지는 SayNow Backend의 주요 변경 사항을 기능 단위로 정리한다. 공식 Git tag가 아직 없으므로, 현재 기록은 주요 배포 commit과 dev workflow run 기준이다.

## 현재 상태 요약

| 구분 | 상태 |
| --- | --- |
| 공식 tag | 없음 |
| 애플리케이션 version | `0.0.1-SNAPSHOT` |
| 기본 검증 | `./gradlew test` |
| dev 배포 | GitHub Actions `Deploy Dev EC2` 수동 실행 |
| prod 배포 | GitHub Actions `Deploy Prod EC2` 수동 실행 |

## v0.9.1 - 2026-06-04 3차 MVP 성능 안정화와 develop 재배포

### 변경

- 세션 발화 제출에서 AI `next-question`, `turn-feedback` 호출을 DB 트랜잭션 밖으로 분리했다.
- 최종 피드백 생성에서 AI `session-feedback` 호출을 트랜잭션 밖에서 기다리도록 바꿨다.
- 이미 생성된 최종 피드백은 AI 서버를 다시 부르지 않고 저장된 결과를 반환한다.
- 시나리오 목록 조회는 각 시나리오의 첫 질문만 읽는다.
- 발화 저장은 `turnId`, `sessionId`, `userId`, 세션 상태, 미답변 여부를 update query에서 함께 확인한다.

### 정리

- 새 흐름에서 쓰지 않는 turn 조회 method와 `SessionTurn.submitUserUtterance`를 제거했다.
- Redis나 별도 애플리케이션 캐시는 추가하지 않았다. 이번 단계에서는 원격 AI 호출 중 트랜잭션을 잡는 문제가 더 직접적인 병목이었다.

### 운영 영향

- 최신 dev 배포 commit은 `8b59665 docs: 3차 MVP 성능 안정화 기록 추가`이다.
- 성능 안정화 주요 commit은 `9bc3864`, `3fd5bf4`, `ca7ab2e`다.
- dev 배포 workflow run `26894418037`이 성공했다.
- 배포 후 `https://saynow.p-e.kr/actuator/health`는 `UP`이었다.
- 배포 후 `/v3/api-docs`의 `servers[0].url`은 `https://saynow.p-e.kr`였다.
- Actions 로그에는 Node.js 20 deprecation warning이 남아 있다.

### 검증

- `./gradlew test`.
- `git diff --check`.
- AI client 호출이 트랜잭션 밖에서 실행되는지 통합 테스트로 확인했다.
- 최종 피드백 두 번째 요청이 AI를 다시 호출하지 않는지 확인했다.
- 시나리오 목록 query budget 회귀 테스트를 추가했다.
- GitHub Actions `Deploy Dev EC2` run `26894418037`.
- live health와 OpenAPI server URL 확인.

## v0.9.0 - 2026-06-03 3차 MVP Free Talk와 피드백 API 정리

### 추가

- `scenario_questions` 기반 고정 질문 4개 흐름을 추가했다.
- Free Talk 시나리오 3개를 3차 MVP 기준으로 seed했다.
- AI `turn-feedback` 캐시 준비 흐름을 추가했다.
- AI `session-feedback` 기반 최종 피드백 저장 흐름을 추가했다.
- `V11__simplify_turn_feedback_contract.sql`로 새 턴별 피드백 저장 컬럼을 추가했다.

### 변경

- 최종 피드백 API 응답이 새 계약을 따른다.
- 턴별 피드백 응답은 `originalQuestion`, `translatedQuestion`, `userUtterance`, `feedbackType`, `koreanAnalogy`, `feedbackDetail`, `betterExpression`을 반환한다.
- `feedbackDetail`은 `GOOD`과 `NEEDS_IMPROVEMENT` 모두에서 필수 설명 필드다.
- `betterExpression`은 개선 표현이 있을 때만 값이 있다.
- `FEEDBACK_GENERATION_FAILED`는 명세대로 503을 반환한다.
- dev Swagger server URL은 active dev 도메인 `https://saynow.p-e.kr`로 보정한다.

### 제거

- 3차 MVP 핵심 흐름에서 슬롯 성공 판정과 하트 차감을 제거했다.
- `scenario_slots`, `session_slot_statuses`를 제거했다.
- guide, session result, feedback SSE 경로를 제거했다.
- 예전 턴별 피드백 컬럼인 `correction_point`, `correction_reason`, `plus_one_expression`, `praise_summary`, `praise_reason`을 제거했다.

### 운영 영향

- 최신 dev 배포 commit은 `acec294 fix: dev Swagger 도메인 보정`이다.
- 피드백 API 변경 commit은 `8ea5dcd feat: 피드백 API 새 명세 반영`이다.
- dev 배포 workflow run `26830930163`이 성공했다.
- 배포 후 `https://saynow.p-e.kr/actuator/health`는 `UP`이었다.
- 배포 후 `/v3/api-docs`의 `servers[0].url`은 `https://saynow.p-e.kr`였다.

### 검증

- `./gradlew test --tests com.saynow.scenario.ScenarioSchemaIntegrationTest --tests com.saynow.scenario.ScenarioFlowIntegrationTest --tests com.saynow.session.infrastructure.ai.RemoteAiConversationClientTest --tests com.saynow.nps.SessionNpsApiIntegrationTest --tests com.saynow.OpenApiIntegrationTest`.
- `./gradlew test --tests com.saynow.DevOpenApiIntegrationTest --tests com.saynow.OpenApiIntegrationTest`.
- `./gradlew test`.
- `git diff --check`.
- GitHub Actions `Deploy Dev EC2` run `26830930163`.
- live health와 OpenAPI 계약 확인.

## v0.8.0 - 2026-05-30 세션 슬롯 판정 안정화와 evidencePolicy

이 버전은 2차 MVP 흐름의 마지막 안정화 기록이다. 현재 3차 MVP에서는 슬롯과 하트 기반 완료 판정을 사용하지 않는다.

### 추가

- `scenario_slots.evidence_policy` 컬럼을 추가했다.
- 세션 NPS 평가 API와 `session_nps_responses` 테이블을 추가했다.

### 변경

- 환승편 시나리오를 “환승편을 놓친 뒤 도움 요청하기”로 갱신했다.
- `turnClassification=ANSWER`일 때만 슬롯을 반영하도록 고정했다.

### 운영 영향

- Flyway version `8`까지의 기록은 2차 MVP 기준이다.
- 3차 MVP 배포 상태를 볼 때는 `V10`, `V11` 반영 여부를 함께 확인한다.

## v0.7.0 - 2026-05 세션 가이드, 피드백 SSE, 결과 조회

이 버전도 2차 MVP 기준 기록이다. 현재 3차 MVP 핵심 흐름에는 guide, result, feedback SSE가 없다.

### 추가

- 세션 중 영어 학습 가이드 API가 있었다.
- 세션 결과 조회 API가 있었다.
- 피드백 SSE relay API가 있었다.

### 현재 상태

3차 MVP에서는 위 경로를 사용하지 않는다. 새 문서를 작성할 때는 현재 controller와 `/v3/api-docs`를 먼저 확인한다.
