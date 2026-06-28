# Deployment and Operations

SayNow Backend는 GitHub Actions 수동 workflow로 EC2에 배포한다. workflow는 JAR를 빌드한 뒤 EC2에 업로드하고 systemd service를 재시작한다.

## 배포 workflow

| 환경 | workflow | SSM base path | GitHub Environment |
| --- | --- | --- | --- |
| develop | `.github/workflows/deploy-dev-ec2.yml` | `/saynow/develop` | `develop` |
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

## 현재 URL과 SSM 매핑

2026-06-28에 health와 `/v3/api-docs`를 확인한 기준이다.

| 구분 | SSM path | 공개 URL | AI base URL | OpenAPI server URL |
| --- | --- | --- | --- | --- |
| prod | `/saynow/prod` | `https://dev-saynow.p-e.kr` | `http://15.164.34.102:8080` | `https://dev-saynow.p-e.kr` |
| develop | `/saynow/develop` | `https://saynow.p-e.kr` | `http://43.202.146.182:8080` | `https://saynow.p-e.kr` |

두 공개 URL 모두 `/actuator/health`가 `UP`을 반환했다.

## prod 서비스 대상

main/prod 서비스는 미국인 대상 한국어 회화다.

| 설정 | 값 |
| --- | --- |
| profile | `prod` |
| `saynow.ai.client-mode` | `remote` |
| `saynow.ai.service-audience` | `AMERICAN_LEARNER` |
| 시간대 | `Asia/Seoul` |

공통 기본값은 `${SAYNOW_AI_SERVICE_AUDIENCE:KOREAN_LEARNER}`다. prod profile은 코드 설정으로 `AMERICAN_LEARNER`를 명시한다.

## 배포 전 확인

배포 전에는 최소한 다음을 확인한다.

```bash
./gradlew test
git diff --check
git status --short
```

DB migration이 있으면 배포 뒤 `flyway_schema_history` latest version도 확인한다.

## 배포 후 확인

health 확인.

```bash
curl -sS https://dev-saynow.p-e.kr/actuator/health
```

OpenAPI server URL 확인.

```bash
curl -sS https://dev-saynow.p-e.kr/v3/api-docs | jq -r '.servers[0].url'
```

AI 요청 대상 설정은 실제 payload 또는 `RemoteAiConversationClientTest`로 확인한다.

```bash
./gradlew test --tests com.saynow.session.infrastructure.ai.RemoteAiConversationClientTest
```

## Secret과 설정

런타임 secret은 GitHub Wiki나 README에 실제 값을 쓰지 않는다. 구조만 문서화한다.

주요 SSM key.

```text
DB_URL
DB_USERNAME
DB_PASSWORD
SAYNOW_AUTH_TOKEN_SECRET
SAYNOW_AUTH_OIDC_GOOGLE_AUDIENCES
SAYNOW_AUTH_OIDC_KAKAO_AUDIENCES
SAYNOW_AI_BASE_URL
SAYNOW_AI_CLIENT_MODE
SAYNOW_CORS_ALLOWED_ORIGINS
SAYNOW_OPENAPI_SERVER_URL
SAYNOW_TIME_ZONE
```

prod는 `/saynow/prod` 아래에서, develop은 `/saynow/develop` 아래에서 같은 이름을 쓴다.

## 운영 시나리오 데이터 확인

현재 prod의 미국인 대상 시나리오 데이터는 migration seed가 아니라 prod DB one-off SQL로 적용됐다. 교체 또는 검증이 필요하면 운영 DB에서 `categories`, `scenarios`, `scenario_questions`를 직접 조회한다.

확인 기준.

- 활성 카테고리는 `Korean Social`.
- 활성 시나리오는 `Video Call Fan Signing Event`, `One-on-One Chat with a Fellow Fan`, `First Date with a Korean Person`.
- 각 시나리오는 질문 4개.
- `question_en`은 한국어 질문.
- `question_ko`는 영어 번역.

## 알려진 운영 점검 포인트

2026-06-27 live smoke에서 BE는 `serviceAudience=AMERICAN_LEARNER`를 전달했다. 초기 DB 질문은 언어 방향이 정상이었다. AI 서버가 생성한 다음 질문과 GOOD `feedbackDetail`에는 언어 혼합이 있었으므로, AI 서버 수정 뒤 같은 스모크를 다시 실행해 확인한다.
