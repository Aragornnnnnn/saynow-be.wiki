# SayNow Backend Wiki

SayNow Backend는 영어 회화 연습 서비스 SayNow의 Spring Boot 기반 API 서버다. 사용자는 소셜 로그인으로 인증한 뒤 시나리오를 선택하고, AI 질문에 영어로 답하며, 세션 결과와 최종 피드백을 받는다.

이 Wiki는 새 개발자, 리뷰어, 운영자가 백엔드의 현재 구현 상태를 빠르게 이해하도록 만든 문서다. 현재 문서 기준은 2026-05-30 `develop` 배포 상태다.

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 서비스 역할 | 사용자 인증, 시나리오 탐색, 세션 진행, 슬롯 상태 저장, AI next-question/feedback 연동, NPS 수집 |
| 주요 기술 | Java 21, Spring Boot 4.0.6, Gradle Kotlin DSL, Spring MVC, Spring Security, JPA, PostgreSQL, Flyway |
| 로컬 DB | PostgreSQL |
| 테스트 DB | H2 PostgreSQL 모드 |
| 운영 DB | PostgreSQL. 연결 정보는 환경 변수와 SSM Parameter Store로 주입 |
| API 문서 | `/swagger-ui.html`, `/v3/api-docs` |
| 기본 검증 | `./gradlew test` |
| 배포 방식 | GitHub Actions 수동 workflow로 EC2에 jar 업로드 후 systemd 재시작 |

## 핵심 사용자 흐름

1. 클라이언트가 Google 또는 Kakao ID Token으로 `POST /api/v1/auth/social-login`을 호출한다.
2. 백엔드는 provider ID Token을 검증하고 SayNow access token과 refresh token을 발급한다.
3. 인증된 사용자가 `GET /api/v1/scenarios`로 카테고리별 시나리오와 잠금 상태를 조회한다.
4. 사용자가 `POST /api/v1/scenarios/{scenarioId}/sessions`로 세션을 시작한다.
5. 사용자가 `POST /api/v1/sessions/{sessionId}/utterances`로 영어 발화를 제출한다.
6. 백엔드는 시나리오, AI 역할, 상황 설명, 슬롯 설명과 evidencePolicy를 AI 서버에 보내 다음 질문과 턴 분류를 받는다.
7. 백엔드는 `turnClassification=ANSWER`일 때만 슬롯을 반영하고, `INVALID_RESPONSE`일 때만 하트를 차감한다.
8. 모든 슬롯이 채워지면 세션은 `SUCCESS`, 하트가 0이 되면 `FAILURE`가 된다.
9. 완료된 세션은 `POST /api/v1/sessions/{sessionId}/feedback` 또는 `/feedback/stream`으로 최종 피드백을 생성한다.
10. 사용자는 완료 세션에 대해 `POST /api/v1/sessions/{sessionId}/nps`로 1~5점 평가를 제출할 수 있다.

## 최근 핵심 변경

| 날짜 | 변경 |
| --- | --- |
| 2026-05-30 | `turnClassification` 기반 슬롯 적용 정책을 고정했다. `ANSWER`만 슬롯 반영, `INVALID_RESPONSE`만 하트 차감, `ASSISTANCE_REQUEST`는 슬롯과 하트 모두 유지한다 |
| 2026-05-30 | `scenario_slots.evidence_policy`를 추가하고 AI next-question 요청의 `slots[].evidencePolicy`로 전달한다 |
| 2026-05-30 | 환승편 시나리오를 “환승편을 놓친 뒤 도움 요청하기”로 갱신하고 슬롯을 `missed_connection`, `baggage_delay_reason`, `next_options_request`로 재정의했다 |
| 2026-05-30 | V8 migration으로 `baggage_delay_reason`, `next_options_request` 힌트를 보정했고 dev DB 반영까지 확인했다 |
| 2026-05-30 | 세션 NPS 평가 수집 API와 `session_nps_responses` 테이블이 추가됐다 |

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

구현과 문서가 충돌하면 controller, service, DTO, migration, workflow의 실제 코드가 우선이다. API schema의 세부 필드는 실행 중인 서버의 Swagger UI와 `/v3/api-docs`를 함께 확인한다.
