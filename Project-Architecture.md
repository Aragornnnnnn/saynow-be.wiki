# Project Architecture

SayNow Backend는 기능 기준 package 구조를 사용한다. 각 영역은 controller, service, domain, infrastructure, DTO의 책임을 분리한다.

## 전체 구조

```text
com.saynow
├── auth
├── common
├── feedback
├── nps
├── scenario
└── session
```

## 패키지 책임

| 패키지 | 책임 |
| --- | --- |
| `auth` | 소셜 로그인, OIDC ID Token 검증, SayNow access token과 refresh token 관리, Spring Security 인증 필터 |
| `scenario` | 카테고리별 시나리오 목록, 사용자별 클리어 여부, 잠금 상태, scenario slot seed 데이터 |
| `session` | 세션 시작, 사용자 발화 제출, 영어 학습 가이드, 세션 결과 조회, 중도 종료, AI next-question 연동 |
| `feedback` | 완료 세션의 동기 피드백 생성, SSE 피드백 중계, 피드백 저장 |
| `nps` | 완료 세션의 1~5점 NPS 평가 수집 |
| `common` | 공통 응답 envelope, 예외, OpenAPI 설정, CORS, Sentry 관측성, JPA base entity |

## 요청 처리 흐름

```text
Client
  -> Controller
  -> Service
  -> Repository 또는 AI Client
  -> Domain Entity
  -> DTO Response
  -> ApiResponse<T>
```

Controller는 HTTP 요청과 응답 모양을 담당한다. 핵심 비즈니스 판단은 Service가 담당한다. Entity는 JPA mapping과 상태 변경 메서드를 가진다.

## 인증 구조

보호 API는 Spring Security 기반으로 동작한다.

1. 클라이언트가 `Authorization: Bearer <accessToken>`을 보낸다.
2. `AuthTokenFilter`가 token을 검증한다.
3. 인증에 성공하면 `AuthUserPrincipal`이 `SecurityContext`에 저장된다.
4. Controller는 `@AuthenticationPrincipal AuthUserPrincipal`에서 `userId`를 꺼내 service에 전달한다.
5. Service는 세션 owner와 현재 user가 같은지 확인한다.

공개 API는 다음과 같다.

- `POST /api/v1/auth/social-login`
- `POST /api/v1/auth/token/refresh`
- `POST /api/v1/auth/logout`
- Swagger와 actuator endpoint

시나리오 목록, 세션, 피드백, NPS, 회원 탈퇴 API는 인증이 필요하다.

## 시나리오 잠금 구조

현재 홈 화면은 카테고리별 시나리오 목록을 반환하지만, 실제 진행 가능한 카테고리는 `Airport`다. 나머지 카테고리는 `COMING_SOON`으로 잠긴다.

Airport 카테고리 안에서는 display order 기준으로 순차 잠금이 적용된다.

| 상태 | 의미 |
| --- | --- |
| `cleared=true` | 사용자가 해당 시나리오를 성공 완료함 |
| `locked=true` | 이전 시나리오를 아직 클리어하지 않아 시작할 수 없음 |
| `lockReason=PREVIOUS_SCENARIO_NOT_CLEARED` | 이전 시나리오 미완료로 잠김 |
| `categoryLockReason=COMING_SOON` | 아직 열리지 않은 카테고리 |

## 세션 상태

세션은 다음 상태를 가진다.

| 상태 | 의미 |
| --- | --- |
| `IN_PROGRESS` | 사용자가 아직 시나리오 목표를 달성하지 못했고 다음 턴을 진행할 수 있음 |
| `SUCCESS` | required slot이 모두 채워져 시나리오가 성공 종료됨 |
| `FAILURE` | `INVALID_RESPONSE` 누적으로 하트가 0이 되어 실패 종료됨 |
| `ABANDONED` | 사용자가 진행 중 세션을 중도 종료함 |

`SUCCESS` 또는 `FAILURE` 상태에서만 세션 결과 조회와 최종 피드백 생성이 가능하다.

## 턴 분류 정책

AI next-question 응답의 `turnClassification`이 세션 상태 변경의 기준이다.

| turnClassification | 하트 | 슬롯 반영 | 설명 |
| --- | --- | --- | --- |
| `ANSWER` | 차감하지 않음 | 반영함 | 사용자가 시나리오 목표에 대한 유효 답변을 한 경우 |
| `ASSISTANCE_REQUEST` | 차감하지 않음 | 무시함 | 사용자가 도움말, 설명, 재질문을 요청한 경우 |
| `INVALID_RESPONSE` | 차감함 | 무시함 | 동문서답, 불충분한 답변, 목표와 무관한 답변 |

이 정책 때문에 AI가 `INVALID_RESPONSE`나 `ASSISTANCE_REQUEST`에서 `filledSlots`를 내려도 백엔드는 슬롯을 채우지 않는다.

## AI Client 추상화

`SessionService`와 `FeedbackService`는 AI client 인터페이스에 의존한다.

| 구현체 | 사용 조건 | 목적 |
| --- | --- | --- |
| `LocalAiConversationClient` | `saynow.ai.client-mode=local` | 로컬 개발과 테스트를 외부 AI 서버 없이 수행 |
| `RemoteAiConversationClient` | `saynow.ai.client-mode=remote` | 실제 AI 서버의 next-question, guide, feedback, feedback stream API 호출 |

운영과 dev profile은 원격 AI client 사용을 전제로 한다. 일반 테스트에서는 local mode와 test double을 사용해 네트워크 의존성을 제거한다.
