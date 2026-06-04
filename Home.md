# SayNow Backend Wiki

SayNow Backend는 영어 회화 연습 서비스 SayNow의 Spring Boot API 서버다. 사용자는 소셜 로그인으로 인증한 뒤 시나리오를 고르고, AI 질문에 영어로 답한다. 세션이 끝나면 턴별 피드백과 세션 총평을 받는다.

## 한 줄 결론

현재 Wiki 기준은 2026-06-04 `feat/3-mvp` 성능 안정화 배포 상태다. 3차 MVP는 슬롯과 하트가 아니라, 시나리오별 고정 질문 4개와 AI 캐시 기반 피드백 품질에 맞춰져 있다.

## 현재 기준

| 항목 | 내용 |
| --- | --- |
| 기준 branch | `feat/3-mvp` |
| 최신 배포 commit | `8b59665 docs: 3차 MVP 성능 안정화 기록 추가` |
| dev 배포 run | `26894418037` |
| active dev URL | `https://saynow.p-e.kr` |
| API 문서 | `https://saynow.p-e.kr/swagger-ui.html`, `https://saynow.p-e.kr/v3/api-docs` |
| 기본 검증 | `./gradlew test` |
| 기술 스택 | Java 21, Spring Boot 4.0.6, Gradle Kotlin DSL, Spring MVC, JPA, PostgreSQL, Flyway |

## 핵심 사용자 흐름

1. 사용자가 Google 또는 Kakao ID Token으로 로그인한다.
2. `GET /api/v1/scenarios`로 Free Talk 시나리오 목록을 조회한다.
3. `POST /api/v1/scenarios/{scenarioId}/sessions`로 세션을 시작한다.
4. 세션은 고정 질문 4개를 순서대로 진행한다.
5. 사용자가 발화를 제출하면 백엔드는 AI에 다음 질문 조합과 턴별 피드백 생성을 요청한다.
6. 턴별 피드백은 AI 서버 캐시에 준비된다. 백엔드는 발화 제출 응답에서 준비 상태만 반환한다.
7. 4개 질문이 끝나면 `POST /api/v1/sessions/{sessionId}/feedback`으로 최종 피드백을 생성한다.
8. 백엔드는 AI 서버에서 캐시된 턴별 피드백과 세션 총평을 받아 DB에 저장한다.
9. 사용자는 완료 세션을 `POST /api/v1/sessions/{sessionId}/nps`로 평가할 수 있다.

## 3차 MVP에서 바뀐 점

| 영역 | 현재 기준 |
| --- | --- |
| 시나리오 | Free Talk 3개. 음식, 여행, 일상 루틴 |
| 질문 수 | 시나리오마다 고정 질문 4개 |
| 세션 완료 | 4개 질문에 모두 답한 뒤 최종 피드백을 생성하면 `COMPLETED` |
| 피드백 | `nativeScore`, `nativeLevelLabel`, `summary`, `turnFeedbacks` |
| 턴별 피드백 | `GOOD` 또는 `NEEDS_IMPROVEMENT` |
| DB | `scenario_questions`, `session_feedbacks`, `turn_feedbacks`, `user_scenario_progress`, `session_nps_responses` |
| 제거된 흐름 | 슬롯 성공 판정, 하트 차감, guide, result, feedback SSE |

## 최근 배포 메모

| 날짜 | 내용 |
| --- | --- |
| 2026-06-03 | 피드백 API 응답을 `originalQuestion`, `feedbackDetail`, `betterExpression` 구조로 변경했다 |
| 2026-06-03 | `V11__simplify_turn_feedback_contract.sql`로 턴별 피드백 저장 컬럼을 정리했다 |
| 2026-06-03 | AI `session-feedback` 409 응답을 `FEEDBACK_NOT_READY` 409로 전달한다 |
| 2026-06-03 | `FEEDBACK_GENERATION_FAILED`는 명세대로 503을 반환한다 |
| 2026-06-03 | active dev Swagger server URL을 `https://saynow.p-e.kr`로 보정했다 |
| 2026-06-04 | AI 원격 호출을 DB 트랜잭션 밖으로 분리해 세션 발화와 최종 피드백 경로를 안정화했다 |
| 2026-06-04 | 시나리오 목록 조회는 첫 질문만 읽고, 최종 피드백 재조회는 저장된 결과를 바로 반환하도록 줄였다 |
| 2026-06-04 | `develop` 재배포 run `26894418037`이 성공했고 health와 OpenAPI server URL을 확인했다 |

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

구현과 문서가 충돌하면 controller, service, DTO, migration, workflow의 실제 코드가 우선이다. API schema의 세부 필드는 실행 중인 `/v3/api-docs`로 다시 확인한다.
