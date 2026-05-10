# Release Notes

이 페이지는 SayNow Backend의 주요 변경 사항을 제3자가 이해할 수 있도록 기능 단위로 정리한다.

현재 repository에는 공식 Git tag나 GitHub Release가 아직 없다. 그래서 아래 기록은 `main` 브랜치에 병합된 기능 흐름 기준의 초기 릴리즈 노트다. 앞으로 실제 배포 tag를 만들면 이 페이지의 버전 기준을 tag 기준으로 맞춘다.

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
| 운영 배포 | GitHub Actions `Deploy Prod EC2` 수동 실행 |

## v0.6.0 - Sentry 운영 관측성

### 추가

- 운영 오류 확인을 위해 Sentry Spring Boot 4 starter와 Logback appender 연동이 추가됐다.
- 4xx 사용자 오류와 5xx 서버 예외를 Sentry 이벤트로 명시 캡처하는 흐름이 추가됐다.
- `ERROR` 이상 로그는 Sentry 이벤트로, `INFO` 이상 로그는 breadcrumb와 Sentry Logs 대상으로 수집하는 운영 설정이 추가됐다.

### 변경

- 운영 배포 workflow가 SSM Parameter Store `/saynow/prod`에서 Sentry parameter를 선택적으로 읽어 `/opt/saynow/.env`에 반영한다.
- 로컬 profile은 Sentry 비활성화를 기본값으로 유지한다.

### 운영 영향

- 실제 Sentry 전송을 위해 `/saynow/prod/SENTRY_DSN`이 필요하다.
- 로그 수집을 켜려면 `/saynow/prod/SENTRY_LOGS_ENABLED=true`를 설정한다.
- request body와 기본 PII는 전송하지 않는다.
- 4xx 사용자 오류, validation 오류, 인증 실패 401/403도 Sentry 이벤트 대상에 포함한다.

### 검증

- `./gradlew test`.
- `git diff --check`.

## v0.5.0 - 현재 main 기준

### 추가

- 소셜 로그인 기반 인증 API가 추가됐다.
- Google과 Kakao OIDC ID Token 검증 흐름이 추가됐다.
- SayNow access token과 refresh token 발급, 재발급, 로그아웃 API가 추가됐다.
- 보호 API가 Spring Security `OncePerRequestFilter` 기반 인증 구조로 전환됐다.
- 연습 세션과 피드백 API가 로그인 필수로 전환됐다.
- 연습 세션이 회원 owner를 가지도록 `practice_sessions.member_id`가 추가됐다.

### 변경

- 세션과 피드백 조회는 현재 로그인한 회원의 세션만 접근 가능하다.
- 운영 환경 변수에 OIDC audience와 token secret이 필수로 포함된다.

### 운영 영향

- 운영 SSM Parameter Store에 `SAYNOW_AUTH_TOKEN_SECRET`, `SAYNOW_AUTH_OIDC_GOOGLE_AUDIENCES`, `SAYNOW_AUTH_OIDC_KAKAO_AUDIENCES`가 필요하다.
- 인증이 필요한 API 호출에는 `Authorization: Bearer <accessToken>` header가 필요하다.

## v0.4.0 - AI 서버 연동

### 추가

- `AiPracticeClient` 인터페이스가 도입됐다.
- 로컬 개발용 `LocalAiPracticeClient`와 운영용 `RemoteAiPracticeClient`가 분리됐다.
- 원격 AI 서버의 `POST /api/v1/turn-evaluations` 호출이 추가됐다.
- 원격 AI 서버의 `POST /api/v1/session-feedbacks` 호출이 추가됐다.
- 운영 profile에서 기본 AI client mode가 `remote`가 됐다.

### 변경

- 턴 제출 시 백엔드는 시나리오, required slot, 기존 filled slot, 현재 질문, 턴 메트릭을 AI 서버 payload로 전달한다.
- 세션 성공 또는 실패 시 최종 피드백을 AI 서버에서 받아 저장한다.

### 운영 영향

- 운영 환경에서 AI 서버 장애나 계약 변경은 턴 진행과 최종 피드백 생성에 직접 영향을 준다.
- 원격 AI 연동을 끄려면 `SAYNOW_AI_CLIENT_MODE=local`을 명시해야 한다.

## v0.3.0 - MVP v2 API 계약 정리

### 추가

- 전체 시나리오 목록 조회 API가 추가됐다.
- 시나리오 목록 응답에 `situationDescription`이 포함됐다.

### 변경

- 시나리오 상세 조회 API는 제거됐다.
- 목록 API가 클라이언트 탐색 화면에 필요한 정보를 더 많이 제공하도록 조정됐다.
- 시나리오 난이도 응답 표현이 정리됐다.

## v0.2.0 - MVP API와 배포 기반

### 추가

- Flyway 기반 MVP schema와 seed 데이터가 추가됐다.
- 카테고리와 시나리오 조회 API가 추가됐다.
- 연습 세션 시작, 마이크 준비 기록, 턴 제출, 세션 상태 조회, 중도 종료 API가 추가됐다.
- 세션 피드백 조회 API가 추가됐다.
- 공통 응답 envelope와 전역 예외 처리가 추가됐다.
- Swagger UI와 OpenAPI 문서가 추가됐다.
- EC2 운영 배포용 GitHub Actions workflow가 추가됐다.

### 변경

- feature package 구조가 `scenario`, `practice`, `feedback`, `common`으로 정리됐다.
- 턴 제출은 음성 업로드를 포함한 multipart 계약을 사용한다.

### 운영 영향

- 운영 배포는 GitHub Actions 수동 workflow로 실행한다.
- EC2에는 systemd service `saynow-backend`가 생성된다.
- 운영 설정은 SSM Parameter Store `/saynow/prod`에서 읽는다.

## v0.1.0 - 초기 백엔드 기반

### 추가

- Java 21, Spring Boot 4.0.6, Gradle Kotlin DSL 기반 프로젝트가 생성됐다.
- 로컬 profile과 운영 profile의 DB 설정이 분리됐다.
- 로컬 개발은 PostgreSQL을 사용하고, 테스트는 H2 PostgreSQL 모드를 사용하도록 기반이 잡혔다.
- README가 한국어 기준으로 정리됐다.

### 운영 영향

- 운영 DB 연결 정보는 환경 변수로만 주입한다.
- DB credential과 운영 secret은 repository에 커밋하지 않는다.
