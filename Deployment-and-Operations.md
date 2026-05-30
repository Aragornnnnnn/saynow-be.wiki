# Deployment and Operations

SayNow Backend는 GitHub Actions 수동 workflow로 EC2에 배포한다. workflow는 jar를 빌드한 뒤 EC2에 업로드하고 systemd service를 재시작한다.

## 배포 workflow

| 환경 | workflow | SSM base path | GitHub Environment |
| --- | --- | --- | --- |
| dev | `.github/workflows/deploy-dev-ec2.yml` | `/saynow/develop` | `develop` |
| prod | `.github/workflows/deploy-prod-ec2.yml` | `/saynow/prod` | `prod` |

두 workflow 모두 수동 실행이다.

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
8. EC2에서 SSM Parameter Store 값을 읽어 `/opt/saynow/.env`를 만든다.
9. `/opt/saynow/app.jar`를 교체한다.
10. `saynow-backend` systemd service를 생성 또는 갱신하고 재시작한다.
11. `http://127.0.0.1:8080/actuator/health`를 최대 30회 확인한다.
12. 성공과 실패와 관계없이 runner SSH ingress를 회수한다.

## 최근 dev 배포 검증

2026-05-30에 `develop` 브랜치 `5d254fb`를 dev에 배포했다.

| 항목 | 값 |
| --- | --- |
| GitHub Actions run | `26681633434` |
| commit | `5d254fb feat: 환승 시나리오 근거 힌트 보정` |
| workflow 결과 | success |
| 외부 health | `https://dev-saynow.p-e.kr/actuator/health`가 `UP` |
| Flyway latest version | `8` |
| Flyway latest success | `true` |

dev DB에서 `baggage_delay_reason`, `next_options_request`의 V8 evidencePolicy 값이 반영된 것도 확인했다.

## GitHub Environment 설정

GitHub Environment에는 다음 값이 필요하다.

| 종류 | 이름 | 설명 |
| --- | --- | --- |
| Secret | `EC2_SSH_KEY` | EC2 접속용 private key |
| Variable | `EC2_HOST` | EC2 host |
| Variable | `EC2_USER` | SSH user |
| Variable | `AWS_ROLE_ARN` | GitHub Actions OIDC로 assume할 AWS role |
| Variable | `EC2_SECURITY_GROUP_ID` | runner SSH ingress를 임시 허용할 security group |

Environment 이름을 사용하는 경우 IAM OIDC trust policy의 `sub`는 다음 형태가 된다.

```text
repo:<owner>/<repo>:environment:<environment-name>
```

## SSM Parameter Store

런타임 환경 변수는 EC2 IAM Role 권한으로 SSM Parameter Store에서 읽는다.

필수 parameter.

| Parameter | 설명 |
| --- | --- |
| `{basePath}/DB_URL` | PostgreSQL JDBC URL |
| `{basePath}/DB_USERNAME` | DB username |
| `{basePath}/DB_PASSWORD` | DB password |
| `{basePath}/SAYNOW_AUTH_TOKEN_SECRET` | SayNow token 서명 secret |
| `{basePath}/SAYNOW_AUTH_OIDC_GOOGLE_AUDIENCES` | Google audience 허용 목록 |
| `{basePath}/SAYNOW_AUTH_OIDC_KAKAO_AUDIENCES` | Kakao audience 허용 목록 |

선택 parameter.

| Parameter | 적용 workflow | 설명 |
| --- | --- | --- |
| `{basePath}/SAYNOW_AI_BASE_URL` | dev | AI 서버 base URL |
| `{basePath}/SAYNOW_AI_CLIENT_MODE` | dev | `local` 또는 `remote` |
| `{basePath}/SAYNOW_AUTH_OIDC_NONCE_REQUIRED` | dev, prod | OIDC nonce 검증 여부 |
| `{basePath}/SAYNOW_CORS_ALLOWED_ORIGINS` | dev, prod | CORS 허용 origin 목록 |
| `{basePath}/SAYNOW_OPENAPI_SERVER_URL` | dev, prod | Swagger server URL |
| `{basePath}/SENTRY_ENABLED` | dev, prod | Sentry SDK 활성화 여부 |
| `{basePath}/SENTRY_DSN` | dev, prod | Sentry project DSN. SecureString으로 저장한다 |
| `{basePath}/SENTRY_ENVIRONMENT` | dev, prod | Sentry environment 이름 |
| `{basePath}/SENTRY_LOGS_ENABLED` | dev, prod | Sentry structured logs 활성화 여부 |
| `{basePath}/SENTRY_RELEASE` | dev, prod | Sentry release 이름 |

현재 prod workflow는 AI override parameter를 `.env`에 주입하지 않는다. prod에서 AI base URL이나 client mode를 SSM으로 바꾸려면 workflow의 optional parameter 목록을 먼저 갱신해야 한다.

workflow는 EC2에서 `SPRING_PROFILES_ACTIVE`를 환경별로 추가한다.

## Sentry 운영 관측성

Sentry는 운영 서버 오류와 연관 로그를 보기 위해 사용한다. 운영 profile에서 `SENTRY_DSN`이 주입되면 Sentry로 이벤트를 전송한다.

수집 기준.

| 항목 | 기준 |
| --- | --- |
| 애플리케이션 예외 이벤트 | `GlobalExceptionHandler`에서 처리되는 4xx/5xx 예외 |
| 인증 실패 이벤트 | `AuthFailureResponseWriter`에서 직접 응답하는 401/403 |
| Logback event | `ERROR` 이상 |
| Breadcrumb | `INFO` 이상 |
| Sentry Logs | `SENTRY_LOGS_ENABLED=true`일 때 `INFO` 이상 |
| Request body | 전송하지 않음 |
| 기본 PII | 전송하지 않음 |

운영에서 Sentry를 켜려면 최소한 Sentry DSN을 설정해야 한다. 실제 DSN 값은 Wiki, README, PR 본문, 로그에 직접 쓰지 않는다.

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
curl -fsS https://dev-saynow.p-e.kr/actuator/health
curl -fsS https://saynow.p-e.kr/actuator/health
```

Swagger UI는 환경별 도메인의 다음 경로에서 확인한다.

```text
/swagger-ui.html
```

DB migration이 포함된 배포라면 `flyway_schema_history` latest version과 `success=true`도 함께 확인한다.

## 운영 원칙

- secret 값은 GitHub Wiki, README, PR 본문, 로그에 직접 쓰지 않는다.
- Sentry DSN은 public key 성격이지만 외부 이벤트 주입을 막기 위해 Parameter Store에서 관리한다.
- SSM path 권한은 base path와 child path를 모두 고려한다.
- SSH ingress는 runner IP만 임시 허용하고 workflow 종료 시 회수한다.
- 운영 장애 분석은 workflow 결과만 보지 말고 EC2의 `journalctl -u saynow-backend`와 actuator health를 함께 확인한다.
- DB migration이 데이터 보정인 경우 health check와 함께 실제 seed 데이터 반영 여부를 조회한다.
