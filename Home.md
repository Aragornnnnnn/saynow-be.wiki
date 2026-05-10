# SayNow Backend Wiki

SayNow Backend는 영어 회화 연습 서비스 SayNow의 Spring Boot 기반 API 서버다. 사용자는 소셜 로그인으로 인증한 뒤 시나리오를 선택하고, 음성으로 답변하며, AI 서버의 턴 평가와 최종 피드백을 받는다.

이 Wiki는 새 개발자, 리뷰어, 운영자가 백엔드의 목적과 현재 구현 상태를 빠르게 이해하도록 만든 문서다.

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 서비스 역할 | 시나리오 조회, 사용자 인증, 회화 세션 진행, 턴 저장, AI 평가 연동, 피드백 조회 |
| 주요 기술 | Java 21, Spring Boot 4.0.6, Gradle Kotlin DSL, Spring MVC, Spring Security, JPA, PostgreSQL, Flyway |
| 로컬 DB | PostgreSQL |
| 테스트 DB | H2 PostgreSQL 모드 |
| 운영 DB | PostgreSQL. 현재 운영 연결은 Supabase Session Pooler를 환경 변수로 주입 |
| API 문서 | `/swagger-ui.html`, `/v3/api-docs` |
| 기본 검증 | `./gradlew test` |
| 배포 방식 | GitHub Actions 수동 workflow로 EC2에 jar 업로드 후 systemd 재시작 |

## 핵심 사용자 흐름

1. 클라이언트가 Google 또는 Kakao ID Token으로 `POST /api/v1/auth/social-login`을 호출한다.
2. 백엔드는 provider ID Token을 검증하고 SayNow access token과 refresh token을 발급한다.
3. 클라이언트가 `GET /api/v1/categories`, `GET /api/v1/scenarios`로 연습할 시나리오를 고른다.
4. 인증된 사용자가 `POST /api/v1/sessions`로 연습 세션을 시작한다.
5. 사용자가 음성 답변을 제출하면 `POST /api/v1/sessions/{sessionId}/turns`가 AI 서버에 턴 평가를 요청한다.
6. 백엔드는 transcript, 채워진 slot, 다음 질문 또는 종료 상태를 저장한다.
7. 세션이 성공 또는 실패로 끝나면 최종 피드백을 생성하고 `GET /api/v1/sessions/{sessionId}/feedback`으로 조회한다.

## Wiki 목차

- [Getting Started](Getting-Started)
- [Project Architecture](Project-Architecture)
- [API Reference](API-Reference)
- [Database and Migrations](Database-and-Migrations)
- [AI Integration](AI-Integration)
- [Deployment and Operations](Deployment-and-Operations)
- [Release Notes](Release-Notes)
- [Troubleshooting](Troubleshooting)
- [Contributing](Contributing)

## 문서 기준

이 Wiki는 `main` 브랜치의 현재 구현을 기준으로 작성됐다. 구현과 문서가 충돌하면 controller, service, DTO, migration, workflow의 실제 코드가 우선이다.
