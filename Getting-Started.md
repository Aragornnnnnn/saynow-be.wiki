# Getting Started

이 문서는 SayNow Backend를 처음 실행하는 개발자가 필요한 환경과 실행 순서를 정리한다.

## 필요 환경

| 도구 | 기준 |
| --- | --- |
| JDK | Java 21 |
| Build | Gradle Wrapper 사용 |
| Database | PostgreSQL |
| Test Database | H2 PostgreSQL 모드 |

Gradle은 repository에 포함된 wrapper를 사용한다.

```bash
./gradlew --version
```

## 로컬 DB 준비

`application-local.yml`의 기본값은 로컬 PostgreSQL 연결을 사용한다.

```text
jdbc:postgresql://localhost:5432/postgres
username: postgres
password: postgres
```

로컬 PostgreSQL의 database, username, password가 다르면 `application-local.yml`을 직접 바꾸기보다 환경 변수나 로컬 실행 환경에서 값을 맞추는 방식을 우선 검토한다.

## 환경 변수

로컬 개발용 환경 변수 예시는 `.env.example`에 있다. 실제 운영 secret, DB password, OAuth key 원문은 GitHub Wiki와 repository에 기록하지 않는다.

기본적으로 알아야 할 변수.

| 변수 | 설명 |
| --- | --- |
| `SPRING_PROFILES_ACTIVE` | 실행 profile. 로컬 기본값은 `local` |
| `DB_URL` | 운영 profile에서 사용하는 PostgreSQL JDBC URL |
| `DB_USERNAME` | 운영 profile DB username |
| `DB_PASSWORD` | 운영 profile DB password |
| `SAYNOW_AUTH_TOKEN_SECRET` | SayNow access token 서명용 secret |
| `SAYNOW_AUTH_OIDC_GOOGLE_AUDIENCES` | Google ID Token audience 허용 목록 |
| `SAYNOW_AUTH_OIDC_KAKAO_AUDIENCES` | Kakao ID Token audience 허용 목록 |
| `SAYNOW_AI_CLIENT_MODE` | `local` 또는 `remote` |
| `SAYNOW_AI_BASE_URL` | 원격 AI 서버 base URL |
| `SAYNOW_AI_SERVICE_AUDIENCE` | AI 요청 대상 서비스. 기본값은 `KOREAN_LEARNER` |
| `SAYNOW_TIME_ZONE` | 앱과 DB 세션 시간대. 기본값은 `Asia/Seoul` |
| `SAYNOW_CORS_ALLOWED_ORIGINS` | CORS 허용 origin 목록 |
| `SAYNOW_OPENAPI_SERVER_URL` | Swagger server URL |

## 애플리케이션 실행

로컬 profile로 실행한다.

```bash
SPRING_PROFILES_ACTIVE=local ./gradlew bootRun
```

기본 profile도 `local`이므로 단순 실행도 가능하다.

```bash
./gradlew bootRun
```

실행 후 health endpoint를 확인한다.

```bash
curl http://localhost:8080/actuator/health
```

Swagger UI는 다음 경로에서 확인한다.

```text
http://localhost:8080/swagger-ui.html
```

## 테스트 실행

기본 검증 명령은 전체 테스트다.

```bash
./gradlew test
```

특정 영역만 빠르게 확인할 때는 테스트 클래스를 지정한다.

```bash
./gradlew test --tests com.saynow.scenario.ScenarioFlowIntegrationTest
./gradlew test --tests com.saynow.scenario.ScenarioSchemaIntegrationTest
./gradlew test --tests com.saynow.session.infrastructure.ai.RemoteAiConversationClientTest
./gradlew test --tests com.saynow.OpenApiIntegrationTest
./gradlew test --tests com.saynow.DevOpenApiIntegrationTest
./gradlew test --tests com.saynow.auth.SocialAuthApiIntegrationTest
./gradlew test --tests com.saynow.appversion.AppVersionApiIntegrationTest
```

## 로컬 AI 모드와 원격 AI 모드

기본 로컬 모드는 외부 AI 서버에 의존하지 않는다.

```bash
SAYNOW_AI_CLIENT_MODE=local ./gradlew bootRun
```

원격 AI 서버까지 연결하려면 다음처럼 실행한다.

```bash
SAYNOW_AI_CLIENT_MODE=remote ./gradlew bootRun
```

미국인 대상 한국어 회화 모드를 로컬에서 강제로 확인하려면 다음 환경 변수를 같이 준다.

```bash
SAYNOW_AI_CLIENT_MODE=remote SAYNOW_AI_SERVICE_AUDIENCE=AMERICAN_LEARNER ./gradlew bootRun
```

원격 모드는 AI 서버와 네트워크 상태에 영향을 받으므로 일반 개발과 테스트에서는 `local`을 기본으로 둔다.

## 로컬에서 주요 흐름 확인

1. `POST /api/v1/auth/social-login`으로 로그인한다.
2. `GET /api/v1/scenarios`로 시나리오 목록과 잠금 상태를 확인한다.
3. `POST /api/v1/scenarios/{scenarioId}/sessions`로 세션을 시작한다.
4. `POST /api/v1/sessions/{sessionId}/utterances`로 사용자 발화를 4번 제출한다.
5. 네 번째 발화 응답에서 `nextTurn`으로 종료 멘트가 내려오는지 확인한다.
6. `POST /api/v1/sessions/{sessionId}/feedback`으로 최종 피드백을 생성한다.
7. 필요하면 `POST /api/v1/sessions/{sessionId}/nps`로 세션 평가를 남긴다.
