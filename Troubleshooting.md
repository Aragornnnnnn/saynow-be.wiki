# Troubleshooting

이 페이지는 SayNow Backend에서 자주 생기는 문제와 확인 순서를 정리한다. 현재 기준은 2026-06-04 3차 MVP 성능 안정화 배포 상태다.

## 로컬 실행이 DB 연결에서 실패함

확인할 내용.

1. PostgreSQL이 실행 중인지 확인한다.
2. database, username, password가 local profile과 맞는지 확인한다.
3. `SPRING_PROFILES_ACTIVE=local`로 실행 중인지 확인한다.
4. Flyway migration이 먼저 성공했는지 확인한다.

```bash
SPRING_PROFILES_ACTIVE=local ./gradlew bootRun
```

## Flyway migration이 실패함

확인 순서.

1. 파일명이 `V숫자__설명.sql` 형식인지 확인한다.
2. PostgreSQL 문법으로 작성됐는지 확인한다.
3. H2 PostgreSQL 모드 테스트에서도 실행 가능한지 확인한다.
4. 기존 migration을 수정하지 않았는지 확인한다.
5. JPA entity와 DB column 이름이 맞는지 확인한다.

검증 명령.

```bash
./gradlew test
```

데이터 보정 migration이면 배포 후 `flyway_schema_history`와 대상 테이블을 같이 확인한다.

## 보호 API가 401을 반환함

주요 원인은 access token 누락, 만료, 잘못된 Bearer header다.

확인할 내용.

- `Authorization: Bearer <accessToken>` header가 있는지 확인한다.
- access token이 만료되지 않았는지 확인한다.
- refresh API로 token을 재발급할 수 있는지 확인한다.
- 운영과 dev에서 `SAYNOW_AUTH_TOKEN_SECRET`이 올바른지 확인한다.

## 세션 API가 403을 반환함

`FORBIDDEN`은 현재 로그인한 사용자가 해당 세션의 owner가 아닐 때 주로 발생한다.

확인할 내용.

- 세션을 만든 계정과 조회하는 계정이 같은지 확인한다.
- 테스트에서 여러 임시 사용자를 만들었다면 access token을 혼동하지 않았는지 확인한다.
- 시나리오 시작 시 `SCENARIO_LOCKED`라면 이전 Free Talk 시나리오를 먼저 완료해야 한다.

## 사용자 발화 제출이 400으로 실패함

현재 사용자 발화 제출 API는 JSON body를 사용한다.

```json
{
  "userUtterance": "I like pizza because it is spicy."
}
```

확인할 내용.

- `Content-Type: application/json`인지 확인한다.
- `userUtterance`가 비어 있지 않은지 확인한다.
- 이미 완료되거나 중도 종료된 세션에 제출한 것은 아닌지 확인한다.
- 세션 owner의 access token으로 호출했는지 확인한다.

## 최종 피드백이 409를 반환함

두 가지 경우가 많다.

| code | 의미 | 확인 |
| --- | --- | --- |
| `SESSION_NOT_COMPLETED` | 4개 질문을 아직 모두 끝내지 않음 | `session_turns`의 answered turn 수 확인 |
| `FEEDBACK_NOT_READY` | AI 서버의 턴별 피드백 캐시가 아직 준비되지 않음 | 잠시 뒤 같은 API 재시도, AI 서버 로그 확인 |

`FEEDBACK_NOT_READY`는 실패라기보다 대기 상태에 가깝다. 백엔드는 AI 서버의 409를 같은 의미의 409로 전달한다.

## 최종 피드백이 503을 반환함

대표 오류는 `FEEDBACK_GENERATION_FAILED` 또는 `AI_RESPONSE_INVALID`다.

확인 순서.

1. `SAYNOW_AI_CLIENT_MODE`가 `remote`인지 확인한다.
2. `SAYNOW_AI_BASE_URL`이 현재 dev AI 서버를 가리키는지 확인한다.
3. AI 서버 health endpoint가 살아 있는지 확인한다.
4. AI 서버의 `/api/v1/conversation/turn-feedback`, `/api/v1/conversation/session-feedback` 계약이 BE payload와 맞는지 확인한다.
5. AI 응답의 `turnId`가 요청한 `expectedTurnIds`와 같은지 확인한다.
6. `feedbackDetail`이 비어 있지 않은지 확인한다.

로컬 개발 중이면 먼저 local mode로 재현 여부를 분리한다.

```bash
SAYNOW_AI_CLIENT_MODE=local ./gradlew bootRun
```

## AI 호출 중 DB 커넥션 점유가 의심됨

2026-06-04 기준 세션 발화 제출과 최종 피드백 생성의 원격 AI 호출은 트랜잭션 밖에서 실행된다.
같은 문제가 다시 의심되면 먼저 현재 배포 commit이 `8b59665` 이후인지 확인한다.

확인할 내용.

1. `SessionService`에서 문맥 조회, AI 호출, 저장 트랜잭션이 분리돼 있는지 확인한다.
2. `FeedbackService`에서 AI `session-feedback` 호출이 저장 트랜잭션 밖에 있는지 확인한다.
3. `./gradlew test`로 트랜잭션 분리 회귀 테스트가 통과하는지 확인한다.
4. DB 커넥션 풀 지표와 AI latency를 같이 본다.

## Swagger가 잘못된 서버 URL을 보여줌

현재 active dev Swagger server URL은 `https://saynow.p-e.kr`이다.

확인할 내용.

- `GET https://saynow.p-e.kr/v3/api-docs`의 `servers[0].url`을 확인한다.
- dev profile에서 이전 도메인 `https://dev-saynow.p-e.kr`가 주입돼도 `https://saynow.p-e.kr`로 보정돼야 한다.
- 배포 뒤 값이 다시 틀어지면 `SAYNOW_OPENAPI_SERVER_URL`, `application-dev.yml`, `OpenApiConfig`를 같이 확인한다.

## Wiki나 문서가 코드와 다름

3차 MVP 전환 과정에서 예전 슬롯, 하트, guide, feedback SSE 설명이 남아 있을 수 있다.

확인 순서.

1. 실행 중인 `/v3/api-docs`를 먼저 본다.
2. controller와 DTO를 확인한다.
3. Flyway migration 최신 version을 확인한다.
4. Wiki 문서를 갱신한다.

현재 코드가 문서보다 우선이다.
