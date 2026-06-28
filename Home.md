# SayNow Backend Wiki

SayNow Backend는 SayNow 회화 연습 서비스의 Spring Boot API 서버다. 현재 main/prod 서비스는 미국인 대상 한국어 회화 모드로 운영하며, 기존 한국인 대상 영어 회화 모드와 같은 FE-BE API 구조를 공유한다.

## 한 줄 결론

현재 기준은 2026-06-28 `main`의 `0fdf616 feat: AI 요청 서비스 대상 구분값 추가` 이후 상태다. FE-BE API는 유지하고, BE가 AI 서버로 보내는 요청에 `serviceAudience`를 추가해 `KOREAN_LEARNER`와 `AMERICAN_LEARNER`를 구분한다.

## 현재 기준

| 항목 | 내용 |
| --- | --- |
| 기준 branch | `main` |
| 기준 commit | `0fdf616 feat: AI 요청 서비스 대상 구분값 추가` |
| prod 서비스 대상 | `AMERICAN_LEARNER` |
| prod URL | `https://dev-saynow.p-e.kr` |
| develop URL | `https://saynow.p-e.kr` |
| API 문서 | `https://dev-saynow.p-e.kr/swagger-ui.html`, `https://dev-saynow.p-e.kr/v3/api-docs` |
| 기본 검증 | `./gradlew test` |
| 기술 스택 | Java 21, Spring Boot 4.0.6, Gradle Kotlin DSL, Spring MVC, JPA, PostgreSQL, Flyway |

## 핵심 사용자 흐름

1. 사용자가 Google 또는 Kakao ID Token으로 로그인한다.
2. `GET /api/v1/scenarios`로 `Korean Social` 시나리오 목록을 조회한다.
3. `POST /api/v1/scenarios/{scenarioId}/sessions`로 세션을 시작한다.
4. 세션은 고정 질문 4개를 순서대로 진행한다.
5. 사용자가 한국어 발화를 제출하면 백엔드는 AI에 다음 질문 조합, 종료 멘트, 턴별 피드백 생성을 요청한다.
6. 턴별 피드백은 AI 서버 캐시에 준비된다. 백엔드는 발화 제출 응답에서 준비 상태만 반환한다.
7. 4개 질문이 끝나면 `POST /api/v1/sessions/{sessionId}/feedback`으로 최종 피드백을 생성한다.
8. 백엔드는 AI 서버에서 캐시된 턴별 피드백과 세션 총평을 받아 DB에 저장한다.
9. 사용자는 완료 세션을 `POST /api/v1/sessions/{sessionId}/nps`로 평가할 수 있다.

## 현재 운영 시나리오

현재 prod DB에는 운영 one-off 데이터로 다음 3개 시나리오가 들어 있다. 시나리오 제목은 앱 노출 기준에 맞춰 영어로 저장한다.

| ID | 제목 | 질문 수 | 모드 |
| --- | --- | --- | --- |
| 1 | `Video Call Fan Signing Event` | 4 | 미국인 대상 한국어 회화 |
| 2 | `One-on-One Chat with a Fellow Fan` | 4 | 미국인 대상 한국어 회화 |
| 3 | `First Date with a Korean Person` | 4 | 미국인 대상 한국어 회화 |

운영 DB의 질문 저장 방향은 현재 런타임 매핑을 따른다.

| DB 컬럼 | 런타임 응답 필드 | 미국인 대상 prod 값 |
| --- | --- | --- |
| `scenario_questions.question_en` | `aiQuestion`, `originalQuestion` | 한국어 |
| `scenario_questions.question_ko` | `translatedQuestion` | 영어 |

## 현재 핵심 계약

| 영역 | 현재 기준 |
| --- | --- |
| 서비스 대상 구분 | AI 요청에 `serviceAudience` 전달 |
| 기본 대상 | 공통 기본값 `KOREAN_LEARNER`, prod profile `AMERICAN_LEARNER` |
| AI 요청 | `next-question`, `closing-message`, `turn-feedback`, `session-feedback` |
| 질문 수 | 시나리오마다 고정 질문 4개 |
| 세션 완료 | 4개 사용자 발화 뒤 `closing-message`가 만든 종료 멘트를 `nextTurn`으로 반환하고, 최종 피드백 저장 뒤 `COMPLETED` |
| 최종 피드백 | `nativeScore`, `highlightMessage`, `turnFeedbacks` |
| 턴별 피드백 | `GOOD` 또는 `NEEDS_IMPROVEMENT`, 개선 케이스는 `correctionExpression`과 `correctionReason` 분리 |
| DB | `scenario_questions`, `session_turns`, `session_feedbacks`, `turn_feedbacks`, `user_scenario_progress`, `session_nps_responses`, `app_versions` |
| 제거된 흐름 | 슬롯 성공 판정, 하트 차감, guide API, result API, feedback SSE |

## 최근 배포 메모

| 날짜 | 내용 |
| --- | --- |
| 2026-06-28 | Wiki를 main/prod의 미국인 대상 한국어 회화 계약 기준으로 갱신했다 |
| 2026-06-27 | prod DB의 `Korean Social` 시나리오 3개와 질문 12개가 제공 원문과 일치함을 확인했다 |
| 2026-06-27 | `dev-saynow.p-e.kr` 품질 스모크에서 초기 DB 질문 매핑은 정상이고, AI 생성 다음 질문과 GOOD `feedbackDetail`의 언어 혼합 이슈를 확인했다 |
| 2026-06-26 | AI 요청에 `serviceAudience`를 추가했고 prod profile을 `AMERICAN_LEARNER`로 설정했다 |
| 2026-06-26 | DB 시간 생성 기준을 `Asia/Seoul`로 맞췄다 |
| 2026-06-23 | `closing-message` 종료 멘트 흐름과 `innerThought` 저장 계약을 반영했다 |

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
