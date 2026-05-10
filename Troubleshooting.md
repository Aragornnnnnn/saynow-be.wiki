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
3. 기존 migration을 수정하지 않았는지 확인한다.
4. JPA entity와 DB column 이름이 일치하는지 확인한다.
5. 관련 통합 테스트를 실행한다.

```bash
./gradlew test
```

## 보호 API가 401을 반환함

원인은 대부분 access token 누락, 만료, 잘못된 Bearer header다.

확인할 내용은 다음과 같다.

- `Authorization: Bearer <accessToken>` header가 있는지 확인한다.
- access token이 만료되지 않았는지 확인한다.
- refresh API로 token을 재발급할 수 있는지 확인한다.
- 운영에서는 `SAYNOW_AUTH_TOKEN_SECRET`이 배포 환경에 들어갔는지 확인한다.

## 세션 API가 403을 반환함

`SESSION_ACCESS_DENIED`는 현재 로그인한 회원이 해당 세션의 owner가 아닐 때 발생한다.

확인할 내용은 다음과 같다.

- 세션을 만든 계정과 조회하는 계정이 같은지 확인한다.
- 테스트에서 여러 사용자를 만들었다면 access token을 혼동하지 않았는지 확인한다.

## 턴 제출이 400 또는 415로 실패함

현재 턴 제출 API는 `multipart/form-data`로 `audio`와 `request` part를 요구한다.

확인할 내용은 다음과 같다.

- `audio` part가 존재하고 비어 있지 않은지 확인한다.
- `request` part가 문자열 JSON인지 확인한다.
- `request.inputType`이 `AUDIO`인지 확인한다.
- `speechStartedAfterMs`, `recordingDurationMs`가 음수가 아닌지 확인한다.
- 파일 크기가 10MB를 넘지 않는지 확인한다.

`request` part는 `Content-Type: application/json`이 없어도 처리되도록 문자열 파싱을 사용한다.

## AI 서버 연동이 503으로 실패함

대표 오류는 `AI_STT_FAILED` 또는 `AI_RESPONSE_INVALID`다.

확인 순서는 다음과 같다.

1. `SAYNOW_AI_CLIENT_MODE`가 `remote`인지 확인한다.
2. `SAYNOW_AI_BASE_URL`이 올바른지 확인한다.
3. AI 서버 health endpoint가 살아 있는지 확인한다.
4. AI 서버의 `/api/v1/turn-evaluations` 또는 `/api/v1/session-feedbacks` 계약이 백엔드 payload와 맞는지 확인한다.
5. AI 서버 log에서 STT 또는 slot extraction 실패를 확인한다.

로컬 개발 중이면 먼저 `SAYNOW_AI_CLIENT_MODE=local`로 재현 여부를 분리한다.

## Sentry에 이벤트나 로그가 보이지 않음

확인 순서는 다음과 같다.

1. SSM Parameter Store에 `/saynow/prod/SENTRY_DSN`이 있는지 확인한다.
2. `/saynow/prod/SENTRY_ENABLED`가 `false`로 설정되어 있지 않은지 확인한다.
3. 로그 수집까지 확인하려면 `/saynow/prod/SENTRY_LOGS_ENABLED`가 `true`인지 확인한다.
4. 배포 workflow가 성공해 EC2의 `/opt/saynow/.env`가 갱신됐는지 확인한다.
5. EC2에서 `sudo systemctl restart saynow-backend` 이후 health check가 성공하는지 확인한다.
6. `journalctl -u saynow-backend`에서 Sentry 초기화나 DSN 관련 경고가 있는지 확인한다.

4xx 사용자 오류도 Sentry 이벤트로 전송한다. 운영 오류 확인은 Sentry 이벤트의 exception type, message, HTTP status, breadcrumb, 관련 로그를 함께 기준으로 한다.

## GitHub Actions 배포가 OIDC에서 실패함

`sts:AssumeRoleWithWebIdentity` 권한 오류가 나면 IAM trust policy의 `sub` 조건을 확인한다.

GitHub Environment `prod`를 쓰는 workflow의 subject는 다음 형태다.

```text
repo:<owner>/<repo>:environment:prod
```

`aud`는 `sts.amazonaws.com`이어야 한다.

## 배포가 SSH 단계에서 실패함

확인할 내용은 다음과 같다.

- `EC2_SSH_KEY`가 private key 전체 형식인지 확인한다.
- workflow의 `ssh-keygen -y -f ~/.ssh/saynow_prod` 단계에서 실패하는지 확인한다.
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
