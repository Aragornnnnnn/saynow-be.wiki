# Release Notes

이 페이지는 SayNow Backend의 주요 변경 사항을 제3자가 이해할 수 있도록 기능 단위로 정리한다.

현재 repository에는 공식 Git tag나 GitHub Release가 아직 없다. 그래서 아래 기록은 주요 기능 흐름과 배포된 commit 기준의 초기 릴리즈 노트다. 앞으로 실제 배포 tag를 만들면 이 페이지의 버전 기준을 tag 기준으로 맞춘다.

## 릴리즈 기록 작성 규칙

새 버전이 생기면 다음 형식으로 추가한다.

```markdown
## vX.Y.Z - YYYY-MM-DD

### 추가

- 새로 제공하는 기능.

### 변경

- 기존 API, DB, 설정, 운영 흐름에서 달라진 점.

### 수정

- 버그 수정.

### 운영 영향

- 배포 전후 확인할 설정, migration, secret, 호환성 이슈.

### 검증

- 실제로 실행한 테스트와 수동 검증.
```

## 현재 상태 요약

| 구분 | 상태 |
| --- | --- |
| 공식 tag | 없음 |
| 애플리케이션 version | `0.0.1-SNAPSHOT` |
| 기본 검증 | `./gradlew test` |
| dev 배포 | GitHub Actions `Deploy Dev EC2` 수동 실행 |
| prod 배포 | GitHub Actions `Deploy Prod EC2` 수동 실행 |

## v0.8.0 - 2026-05-30 세션 슬롯 판정 안정화와 evidencePolicy

### 추가

- `scenario_slots.evidence_policy` 컬럼이 추가됐다.
- AI next-question 요청의 `slots[]`에 `evidencePolicy`가 포함된다.
- `AiNextQuestionSlotStatus`, `AiSlotEvidencePolicy`가 추가돼 next-question 슬롯 DTO와 feedback 슬롯 DTO가 분리됐다.
- 세션 NPS 평가 API `POST /api/v1/sessions/{sessionId}/nps`가 추가됐다.
- `session_nps_responses` 테이블이 추가됐다.

### 변경

- 시나리오 6이 “환승편을 놓친 뒤 도움 요청하기”로 갱신됐다.
- 시나리오 6 슬롯이 `missed_connection`, `baggage_delay_reason`, `next_options_request`로 재정의됐다.
- `baggage_delay_reason`은 수하물 지연 맥락이 있는 표현을 evidencePolicy hint에 포함한다.
- `next_options_request`는 다음 조치, 대체 항공편, 재예약 요청 표현을 hint에 포함한다.
- feedback 요청에는 `evidencePolicy`를 포함하지 않고 기존 `slotName`, `description`, `filled` 구조를 유지한다.

### 수정

- `turnClassification=ANSWER`일 때만 `filledSlots`를 적용하도록 슬롯 적용 정책을 고정했다.
- `ASSISTANCE_REQUEST`와 `INVALID_RESPONSE`에서 AI가 `filledSlots`를 내려도 백엔드는 슬롯을 채우지 않는다.
- `INVALID_RESPONSE`에서만 하트를 차감한다.
- `I missed my connecting flight.`만으로 `baggage_delay_reason`이 과잉 충족되지 않도록 AI 판단용 metadata를 보강했다.
- `My items.`처럼 근거가 부족한 발화는 `baggage_delay_reason=false`로 유지되도록 검증했다.

### 운영 영향

- Flyway latest version은 `8`이다.
- dev 배포 commit은 `5d254fb feat: 환승 시나리오 근거 힌트 보정`이다.
- dev 배포 workflow run `26681633434`가 성공했다.
- DB migration이 데이터 보정을 포함하므로 배포 후 `flyway_schema_history`와 `scenario_slots.evidence_policy`를 함께 확인해야 한다.

### 검증

- `./gradlew test --tests com.saynow.scenario.ScenarioSchemaIntegrationTest`.
- `./gradlew test --tests com.saynow.scenario.ScenarioFlowIntegrationTest.transferNextQuestionRequestIncludesEvidencePolicies`.
- `./gradlew test`.
- `git diff --check`.
- `gh run watch 26681633434 --exit-status`.
- `curl -fsS https://dev-saynow.p-e.kr/actuator/health`.
- dev DB에서 Flyway version `8`, V8 evidencePolicy 반영 확인.
- dev 임시 사용자 live smoke에서 `I missed my connecting flight.`, `My items.`, `My items came out too late.`, `What should I do now? Can I get another flight or rebook?` 케이스 확인.

## v0.7.0 - 2026-05 세션 가이드, 피드백 SSE, 결과 조회

### 추가

- 세션 중 영어 학습 가이드 API `POST /api/v1/sessions/{sessionId}/guide`가 추가됐다.
- 세션 결과 조회 API `GET /api/v1/sessions/{sessionId}/result`가 추가됐다.
- 피드백 SSE relay API `POST /api/v1/sessions/{sessionId}/feedback/stream`이 추가됐다.
- AI feedback 요청에 `sessionResult`, `slots`, `scenarioSituation`, `aiRole`이 포함된다.

### 변경

- 완료 세션의 피드백 생성은 동기 API와 SSE API 모두 `FeedbackService` 공통 경로를 사용한다.
- SSE 피드백은 `summary`, `turnFeedback`, `done`, `error` 이벤트를 중계한다.
- `done` 수신 시 피드백 저장을 확정한다.

### 운영 영향

- AI 서버는 `/api/v1/conversation/guide`, `/api/v1/conversation/feedback/stream` 계약을 제공해야 한다.
- SSE stream timeout 기본값은 180초다.

### 검증

- 관련 통합 테스트와 `./gradlew test`.
- dev 임시 사용자 기반 API smoke.

## v0.6.0 - Sentry 운영 관측성

### 추가

- 운영 오류 확인을 위해 Sentry Spring Boot 4 starter와 Logback appender 연동이 추가됐다.
- 4xx 사용자 오류와 5xx 서버 예외를 Sentry 이벤트로 명시 캡처하는 흐름이 추가됐다.
- `ERROR` 이상 로그는 Sentry 이벤트로, `INFO` 이상 로그는 breadcrumb와 Sentry Logs 대상으로 수집하는 운영 설정이 추가됐다.

### 변경

- 운영 배포 workflow가 SSM Parameter Store에서 Sentry parameter를 선택적으로 읽어 `/opt/saynow/.env`에 반영한다.
- 로컬 profile은 Sentry 비활성화를 기본값으로 유지한다.

### 운영 영향

- 실제 Sentry 전송을 위해 Sentry DSN이 필요하다.
- 로그 수집을 켜려면 `SENTRY_LOGS_ENABLED=true`를 설정한다.
- request body와 기본 PII는 전송하지 않는다.
- 4xx 사용자 오류, validation 오류, 인증 실패 401/403도 Sentry 이벤트 대상에 포함한다.

### 검증

- `./gradlew test`.
- `git diff --check`.

## v0.5.0 - 소셜 인증과 보호 API

### 추가

- 소셜 로그인 기반 인증 API가 추가됐다.
- Google과 Kakao OIDC ID Token 검증 흐름이 추가됐다.
- SayNow access token과 refresh token 발급, 재발급, 로그아웃 API가 추가됐다.
- 보호 API가 Spring Security `OncePerRequestFilter` 기반 인증 구조로 전환됐다.
- 사용자 탈퇴 API가 추가됐다.

### 변경

- 세션과 피드백 조회는 현재 로그인한 사용자의 세션만 접근 가능하다.
- 운영 환경 변수에 OIDC audience와 token secret이 필수로 포함된다.

### 운영 영향

- 운영 SSM Parameter Store에 `SAYNOW_AUTH_TOKEN_SECRET`, `SAYNOW_AUTH_OIDC_GOOGLE_AUDIENCES`, `SAYNOW_AUTH_OIDC_KAKAO_AUDIENCES`가 필요하다.
- 인증이 필요한 API 호출에는 `Authorization: Bearer <accessToken>` header가 필요하다.

## v0.4.0 - AI 서버 연동

### 추가

- AI client 인터페이스가 도입됐다.
- 로컬 개발용 AI client와 운영용 원격 AI client가 분리됐다.
- 원격 AI 서버의 next-question과 feedback 호출이 추가됐다.

### 변경

- 사용자 발화 제출 시 백엔드는 시나리오, AI 역할, 상황 설명, 목표, slot 상태를 AI 서버 payload로 전달한다.
- 세션 성공 또는 실패 시 최종 피드백을 AI 서버에서 받아 저장한다.

### 운영 영향

- 운영 환경에서 AI 서버 장애나 계약 변경은 세션 진행과 최종 피드백 생성에 직접 영향을 준다.
- 원격 AI 연동을 끄려면 `SAYNOW_AI_CLIENT_MODE=local`을 명시해야 한다.

## v0.3.0 - MVP v2 API 계약 정리

### 추가

- 카테고리별 시나리오 목록 조회 API가 추가됐다.
- 시나리오 목록 응답에 `scenarioSituation`, 클리어 여부, 잠금 여부가 포함됐다.

### 변경

- 시나리오 상세 조회 API는 제공하지 않는다.
- 목록 API가 클라이언트 홈 화면에 필요한 정보를 더 많이 제공하도록 조정됐다.

## v0.2.0 - MVP API와 배포 기반

### 추가

- Flyway 기반 MVP schema와 seed 데이터가 추가됐다.
- 세션 시작, 사용자 발화 제출, 세션 상태 전환 API가 추가됐다.
- 세션 피드백 생성 API가 추가됐다.
- 공통 응답 envelope와 전역 예외 처리가 추가됐다.
- Swagger UI와 OpenAPI 문서가 추가됐다.
- EC2 배포용 GitHub Actions workflow가 추가됐다.

### 변경

- feature package 구조가 `scenario`, `session`, `feedback`, `auth`, `common`으로 정리됐다.
- 사용자 발화 제출은 JSON body의 `userUtterance`를 사용한다.

### 운영 영향

- 운영 배포는 GitHub Actions 수동 workflow로 실행한다.
- EC2에는 systemd service `saynow-backend`가 생성된다.
- 운영 설정은 SSM Parameter Store에서 읽는다.

## v0.1.0 - 초기 백엔드 기반

### 추가

- Java 21, Spring Boot 4.0.6, Gradle Kotlin DSL 기반 프로젝트가 생성됐다.
- 로컬 profile과 운영 profile의 DB 설정이 분리됐다.
- 로컬 개발은 PostgreSQL을 사용하고, 테스트는 H2 PostgreSQL 모드를 사용하도록 기반이 잡혔다.
- README가 한국어 기준으로 정리됐다.

### 운영 영향

- 운영 DB 연결 정보는 환경 변수로만 주입한다.
- DB credential과 운영 secret은 repository에 커밋하지 않는다.
