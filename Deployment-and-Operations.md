# Deployment and Operations

SayNow Backend는 GitHub Actions 수동 workflow로 EC2에 배포한다. workflow는 JAR를 빌드한 뒤 EC2에 업로드하고 systemd service를 재시작한다.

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

1. 선택한 branch를 checkout한다.
2. Java 21을 설정한다.
3. `./gradlew clean build`로 JAR를 빌드한다.
4. GitHub Actions OIDC로 AWS role을 assume한다.
5. 현재 GitHub runner IP를 EC2 security group의 SSH ingress에 임시 허용한다.
6. `EC2_SSH_KEY`를 검증하고 known hosts를 준비한다.
7. 빌드된 JAR를 EC2 임시 경로로 업로드한다.
8. EC2에서 SSM Parameter Store 값을 읽어 `/opt/saynow/.env`를 만든다.
9. `/opt/saynow/app.jar`를 교체한다.
10. `saynow-backend` systemd service를 생성 또는 갱신하고 재시작한다.
11. `http://127.0.0.1:8080/actuator/health`를 확인한다.
12. runner SSH ingress를 회수한다.

## 현재 dev 도메인

| 항목 | 값 |
| --- | --- |
| active dev URL | `https://saynow.p-e.kr` |
| Swagger server URL | `https://saynow.p-e.kr` |
| health check | `https://saynow.p-e.kr/actuator/health` |
| OpenAPI JSON | `https://saynow.p-e.kr/v3/api-docs` |

dev profile은 이전 개발 도메인 `https://dev-saynow.p-e.kr`가 주입돼도 Swagger server URL을 `https://saynow.p-e.kr`로 보정한다.

## 최근 dev 배포

2026-06-04에 `feat/3-mvp` 성능 안정화 커밋 묶음을 `develop`에 반영하고 dev에 다시 배포했다.

| 항목 | 값 |
| --- | --- |
| 최종 commit | `8b59665 docs: 3차 MVP 성능 안정화 기록 추가` |
| 주요 성능 commit | `9bc3864`, `3fd5bf4`, `ca7ab2e` |
| workflow run | `26894418037` |
| 결과 | `success` |
| health | `200`, `UP` |
| OpenAPI server URL | `https://saynow.p-e.kr` |

배포 후 확인한 피드백 API 계약.

| 확인 항목 | 결과 |
| --- | --- |
| `originalQuestion` | OpenAPI 예시에 있음 |
| `feedbackDetail` | OpenAPI 예시에 있음 |
| `betterExpression` | OpenAPI 예시에 있음 |
| `FEEDBACK_NOT_READY` | 409 예시 있음 |
| `FEEDBACK_GENERATION_FAILED` | 503 예시 있음 |

이전 2026-06-03 배포 run은 `26830930163`이다.
당시에는 피드백 API 새 명세와 Swagger server URL 보정을 확인했다.

Actions 로그에는 Node.js 20 deprecation warning이 남아 있다.
현재 배포는 성공하지만, `actions/checkout`, `actions/setup-java`, AWS credentials action은 별도 작업으로 버전을 확인한다.

## 배포 전 확인

배포 전에는 최소한 다음을 확인한다.

```bash
./gradlew test
git diff --check
git status --short
```

DB migration이 있으면 배포 뒤 `flyway_schema_history` latest version도 확인한다.

## Secret과 설정

런타임 secret은 GitHub Wiki나 README에 실제 값을 쓰지 않는다. 구조만 문서화한다.

dev에서 주로 보는 SSM path.

```text
/saynow/develop/DB_URL
/saynow/develop/DB_USERNAME
/saynow/develop/DB_PASSWORD
/saynow/develop/SAYNOW_AUTH_TOKEN_SECRET
/saynow/develop/SAYNOW_AI_BASE_URL
/saynow/develop/SAYNOW_AI_CLIENT_MODE
/saynow/develop/SAYNOW_CORS_ALLOWED_ORIGINS
```

prod는 같은 이름을 `/saynow/prod` 아래에서 쓴다.
