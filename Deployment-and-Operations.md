# Deployment and Operations

SayNow Backend는 GitHub Actions 수동 workflow로 운영 EC2에 배포한다. workflow는 jar를 빌드한 뒤 EC2에 업로드하고 systemd service를 재시작한다.

## 배포 workflow

workflow 파일은 `.github/workflows/deploy-prod-ec2.yml`이다.

트리거는 수동 실행이다.

```yaml
on:
  workflow_dispatch:
```

## 배포 흐름

1. 선택한 브랜치를 checkout한다.
2. Java 21을 설정한다.
3. `./gradlew clean build`로 jar를 빌드한다.
4. GitHub Actions OIDC로 AWS role을 assume한다.
5. 현재 GitHub runner IP를 EC2 security group의 SSH ingress에 임시 허용한다.
6. `EC2_SSH_KEY`를 검증하고 known hosts를 준비한다.
7. 빌드된 jar를 EC2의 임시 경로로 업로드한다.
8. EC2에서 SSM Parameter Store `/saynow/prod` 값을 읽어 `/opt/saynow/.env`를 만든다.
9. `/opt/saynow/app.jar`를 교체한다.
10. `saynow-backend` systemd service를 생성 또는 갱신하고 재시작한다.
11. `http://127.0.0.1:8080/actuator/health`를 최대 30회 확인한다.
12. 성공과 실패와 관계없이 runner SSH ingress를 회수한다.

## GitHub Environment 설정

GitHub `prod` Environment에는 다음 값이 필요하다.

| 종류 | 이름 | 설명 |
| --- | --- | --- |
| Secret | `EC2_SSH_KEY` | EC2 접속용 private key |
| Variable | `EC2_HOST` | 운영 EC2 host |
| Variable | `EC2_USER` | SSH user |
| Variable | `AWS_ROLE_ARN` | GitHub Actions OIDC로 assume할 AWS role |
| Variable | `EC2_SECURITY_GROUP_ID` | runner SSH ingress를 임시 허용할 security group |

## SSM Parameter Store

운영 런타임 환경 변수는 EC2 IAM Role 권한으로 SSM Parameter Store에서 읽는다. base path는 `/saynow/prod`다.

필수 parameter는 다음과 같다.

| Parameter | 설명 |
| --- | --- |
| `/saynow/prod/DB_URL` | 운영 PostgreSQL JDBC URL |
| `/saynow/prod/DB_USERNAME` | 운영 DB username |
| `/saynow/prod/DB_PASSWORD` | 운영 DB password |
| `/saynow/prod/SAYNOW_AUTH_TOKEN_SECRET` | SayNow token 서명 secret |
| `/saynow/prod/SAYNOW_AUTH_OIDC_GOOGLE_AUDIENCES` | Google audience 허용 목록 |
| `/saynow/prod/SAYNOW_AUTH_OIDC_KAKAO_AUDIENCES` | Kakao audience 허용 목록 |

선택 Sentry parameter는 다음과 같다.

| Parameter | 설명 |
| --- | --- |
| `/saynow/prod/SENTRY_ENABLED` | Sentry SDK 활성화 여부 |
| `/saynow/prod/SENTRY_DSN` | Sentry project DSN. SecureString으로 저장한다 |
| `/saynow/prod/SENTRY_ENVIRONMENT` | Sentry environment 이름. 운영 기본값은 `prod` |
| `/saynow/prod/SENTRY_LOGS_ENABLED` | Sentry structured logs 활성화 여부 |
| `/saynow/prod/SENTRY_RELEASE` | Sentry release 이름 |

workflow는 EC2에서 `SPRING_PROFILES_ACTIVE=prod`를 추가한다.

## Sentry 운영 관측성

Sentry는 운영 서버 오류와 연관 로그를 확인하기 위해 사용한다. 운영 profile에서 `SENTRY_DSN`이 주입되면 Sentry로 이벤트를 전송한다.

수집 기준은 다음과 같다.

| 항목 | 기준 |
| --- | --- |
| 애플리케이션 예외 이벤트 | `GlobalExceptionHandler`에서 처리되는 4xx/5xx 예외 |
| 인증 실패 이벤트 | `AuthFailureResponseWriter`에서 직접 응답하는 401/403 |
| Logback event | `ERROR` 이상 |
| Breadcrumb | `INFO` 이상 |
| Sentry Logs | `SENTRY_LOGS_ENABLED=true`일 때 `INFO` 이상 |
| Request body | 전송하지 않음 |
| 기본 PII | 전송하지 않음 |

운영에서 Sentry를 켜려면 최소한 `/saynow/prod/SENTRY_DSN`을 설정해야 한다. 실제 DSN 값은 Wiki, README, PR 본문, 로그에 직접 쓰지 않는다.

## systemd service

배포 workflow는 다음 service를 관리한다.

| 항목 | 값 |
| --- | --- |
| Service name | `saynow-backend` |
| App directory | `/opt/saynow` |
| Jar path | `/opt/saynow/app.jar` |
| Environment file | `/opt/saynow/.env` |
| App port | `8080` |

## 운영 확인

배포 후 기본 확인은 health endpoint다.

```bash
curl http://<EC2_HOST>:8080/actuator/health
```

Swagger UI는 현재 topology 기준으로 다음 경로에서 확인한다.

```text
http://<EC2_HOST>:8080/swagger-ui.html
```

## 운영 원칙

- secret 값은 GitHub Wiki, README, PR 본문, 로그에 직접 쓰지 않는다.
- Sentry DSN은 public key 성격이지만 외부 이벤트 주입을 막기 위해 Parameter Store에서 관리한다.
- SSM path 권한은 `/saynow/prod` base path와 `/saynow/prod/*` child path를 모두 고려한다.
- OIDC trust policy의 `sub`는 GitHub Environment를 쓰면 `repo:<owner>/<repo>:environment:prod` 형태가 된다.
- SSH ingress는 runner IP만 임시 허용하고 workflow 종료 시 회수한다.
- 운영 장애 분석은 workflow 결과만 보지 말고 EC2의 `journalctl -u saynow-backend`와 actuator health를 함께 확인한다.
