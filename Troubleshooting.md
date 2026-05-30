# Troubleshooting

이 페이지는 SayNow Backend에서 자주 발생할 수 있는 문제와 확인 순서를 정리한다.

## 로컬 실행이 DB 연결에서 실패함

증상은 `localhost:5432` 연결 실패 또는 Flyway 초기화 실패다.

확인 순서는 다음과 같다.

1. PostgreSQL이 실행 중인지 확인한다.
2. database, username, password가 `application-local.yml`과 일치하는지 확인한다.
3. `SPRING_PROFILES_ACTIVE=local`로 실행 중인지 확인한다.
4. local profile의 `spring.jpa.hibernate.ddl-auto=validate` 때문에 migration이 먼저 성공해야 한다.

## Flyway migration이 실패함

확인 순서는 다음과 같다.

1. 새 migration 파일명이 `V숫자__설명.sql` 형식인지 확인한다.
2. PostgreSQL 문법으로 작성됐는지 확인한다.
3. H2 PostgreSQL 모드 테스트에서도 실행 가능한지 확인한다.
4. 기존 migration을 수정하지 않았는지 확인한다.
5. JPA entity와 DB column 이름이 일치하는지 확인한다.
6. 관련 통합 테스트를 실행한다.

```bash
./gradlew test
```

데이터 보정 migration이면 배포 후 `flyway_schema_history` latest version과 실제 대상 row를 함께 조회한다.

## 보호 API가 401을 반환함

원인은 대부분 access token 누락, 만료, 잘못된 Bearer header다.

확인할 내용은 다음과 같다.

- `Authorization: Bearer <accessToken>` header가 있는지 확인한다.
- access token이 만료되지 않았는지 확인한다.
- refresh API로 token을 재발급할 수 있는지 확인한다.
- 운영에서는 `SAYNOW_AUTH_TOKEN_SECRET`이 배포 환경에 들어갔는지 확인한다.

## 세션 API가 403을 반환함

`FORBIDDEN`은 현재 로그인한 사용자가 해당 세션의 owner가 아닐 때 주로 발생한다.

확인할 내용은 다음과 같다.

- 세션을 만든 계정과 조회하는 계정이 같은지 확인한다.
- 테스트에서 여러 사용자를 만들었다면 access token을 혼동하지 않았는지 확인한다.
- 시나리오 시작 시 `SCENARIO_LOCKED`라면 이전 Airport 시나리오를 먼저 클리어해야 한다.

## 사용자 발화 제출이 400으로 실패함

현재 사용자 발화 제출 API는 JSON body를 사용한다.

```json
{
  "userUtterance": "I missed my connecting flight."
}
```

확인할 내용은 다음과 같다.

- `Content-Type: application/json`인지 확인한다.
- `userUtterance`가 비어 있지 않은지 확인한다.
- 이미 완료된 세션에 제출한 것은 아닌지 확인한다.
- 세션 owner의 access token으로 호출했는지 확인한다.

예전 multipart `audio`와 `request` part 기반 설명은 현재 2차 MVP 세션 API 기준이 아니다.

## 슬롯이 예상과 다르게 채워짐

먼저 AI 응답의 `turnClassification`을 확인한다.

| classification | 확인 |
| --- | --- |
| `ANSWER` | 슬롯 반영 대상이다. `filledSlots`와 evidence 근거를 확인한다 |
| `ASSISTANCE_REQUEST` | 슬롯 반영 대상이 아니다. 하트도 차감되지 않아야 한다 |
| `INVALID_RESPONSE` | 슬롯 반영 대상이 아니다. 하트만 차감되어야 한다 |

DB에서는 `session_slot_statuses`를 확인한다. `ANSWER`가 아닌 턴에서 슬롯이 채워졌다면 BE 정책 위반이다.

## 수하물 슬롯이 과잉 또는 과소 판정됨

환승편 시나리오의 `baggage_delay_reason`은 최신 사용자 발화에 수하물 지연 또는 수하물 문제의 의미 근거가 있어야 한다.

기준 케이스는 다음과 같다.

| 발화 | 기대 |
| --- | --- |
| `I missed my connecting flight.` | `baggage_delay_reason=false` |
| `My items.` | `baggage_delay_reason=false` |
| `My items came out too late.` | `baggage_delay_reason=true` |
| `My baggage took too long.` | `baggage_delay_reason=true` |

문제가 생기면 AI 서버 prompt와 BE가 보낸 `slots[].evidencePolicy`를 함께 확인한다.

## AI 서버 연동이 503으로 실패함

대표 오류는 `AI_RESPONSE_INVALID` 또는 `FEEDBACK_GENERATION_FAILED`다.

확인 순서는 다음과 같다.

1. `SAYNOW_AI_CLIENT_MODE`가 `remote`인지 확인한다.
2. `SAYNOW_AI_BASE_URL`이 올바른지 확인한다.
3. AI 서버 health endpoint가 살아 있는지 확인한다.
4. AI 서버의 `/api/v1/conversation/next-question`, `/feedback`, `/feedback/stream`, `/guide` 계약이 백엔드 payload와 맞는지 확인한다.
5. AI 서버 log에서 classification, slot evidence, feedback event 구조를 확인한다.

로컬 개발 중이면 먼저 `SAYNOW_AI_CLIENT_MODE=local`로 재현 여부를 분리한다.

## 피드백 SSE가 끝나지 않거나 저장되지 않음

확인할 내용은 다음과 같다.

- AI 서버가 `summary` 이벤트를 먼저 보내는지 확인한다.
- `turnFeedback` 이벤트의 `turnId`가 요청한 턴 ID에 포함되는지 확인한다.
- `done` 이벤트가 도착하는지 확인한다.
- `done`이 없으면 백엔드는 저장을 확정하지 않는다.
- stream timeout은 기본 180초다.

백엔드가 AI stream 예외를 만나면 `AI_GENERATION_FAILED` code를 담은 `error` 이벤트를 내려준다.

## NPS 제출이 실패함

확인할 내용은 다음과 같다.

- 세션이 아직 `IN_PROGRESS`인지 확인한다.
- 같은 사용자가 같은 세션에 이미 평가를 제출했는지 확인한다.
- `score`가 1~5 범위인지 확인한다.
- `score >= 3`인데 `lowScoreReason`을 같이 보낸 것은 아닌지 확인한다.

## Sentry에 이벤트나 로그가 보이지 않음

확인 순서는 다음과 같다.

1. SSM Parameter Store에 Sentry DSN이 있는지 확인한다.
2. `SENTRY_ENABLED`가 `false`로 설정되어 있지 않은지 확인한다.
3. 로그 수집까지 확인하려면 `SENTRY_LOGS_ENABLED=true`인지 확인한다.
4. 배포 workflow가 성공해 EC2의 `/opt/saynow/.env`가 갱신됐는지 확인한다.
5. EC2에서 `sudo systemctl restart saynow-backend` 이후 health check가 성공하는지 확인한다.
6. `journalctl -u saynow-backend`에서 Sentry 초기화나 DSN 관련 경고가 있는지 확인한다.

4xx 사용자 오류도 Sentry 이벤트로 전송한다. 운영 오류 확인은 Sentry 이벤트의 exception type, message, HTTP status, breadcrumb, 관련 로그를 함께 기준으로 한다.

## GitHub Actions 배포가 OIDC에서 실패함

`sts:AssumeRoleWithWebIdentity` 권한 오류가 나면 IAM trust policy의 `sub` 조건을 확인한다.

GitHub Environment를 쓰는 workflow의 subject는 다음 형태다.

```text
repo:<owner>/<repo>:environment:<environment-name>
```

`aud`는 `sts.amazonaws.com`이어야 한다.

## 배포가 SSH 단계에서 실패함

확인할 내용은 다음과 같다.

- `EC2_SSH_KEY`가 private key 전체 형식인지 확인한다.
- workflow의 `ssh-keygen -y -f ~/.ssh/saynow_dev` 또는 `saynow_prod` 단계에서 실패하는지 확인한다.
- runner IP가 EC2 security group ingress에 임시 허용됐는지 확인한다.
- workflow 종료 후 ingress 회수 단계가 실행됐는지 확인한다.

## 배포 후 health check가 실패함

EC2 내부에서 다음을 확인한다.

```bash
sudo systemctl status saynow-backend
sudo journalctl -u saynow-backend -n 120 --no-pager
curl http://127.0.0.1:8080/actuator/health
```

자주 보는 원인은 다음과 같다.

- SSM Parameter Store 필수 값 누락.
- DB 연결 실패.
- Flyway migration 실패.
- AI 서버 또는 OIDC 설정 문제.
- Sentry 설정 오류로 인한 초기화 경고.
