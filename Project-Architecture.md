# Project Architecture

SayNow Backend는 기능 기준 package 구조를 사용한다. Controller, Service, Domain, Infrastructure, DTO 책임을 나눠 둔다.

## 전체 구조

```text
com.saynow
├── appversion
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
| `appversion` | 앱 빌드 번호 기준 강제 업데이트와 소프트 업데이트 판단 |
| `auth` | 소셜 로그인, OIDC ID Token 검증, access token과 refresh token 관리 |
| `scenario` | 카테고리별 시나리오 목록, 고정 질문, 사용자별 완료 여부 |
| `session` | 세션 시작, 사용자 발화 제출, 다음 질문 진행, 종료 멘트 저장, 중도 종료 |
| `feedback` | 완료 세션의 최종 피드백 생성과 저장 |
| `nps` | 완료 세션에 대한 1~5점 평가 수집 |
| `common` | 공통 응답, 예외, OpenAPI, CORS, Sentry, JPA base entity, 시간대 설정 |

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

Controller는 HTTP 요청과 응답 모양을 맡는다. 핵심 판단은 Service에 있다. Entity는 JPA mapping과 상태 변경 메서드를 가진다.

## 서비스 트랜잭션 기준

Service는 DB 조회와 원격 AI 호출을 한 트랜잭션 안에 묶지 않는다. 세션 발화 제출과 최종 피드백 생성은 읽기, 원격 호출, 쓰기 순서로 나뉜다. 이렇게 두면 AI 서버가 늦게 응답해도 DB 커넥션 점유 시간이 짧다.

시나리오 목록처럼 자주 읽는 화면 데이터는 필요한 만큼만 조회한다. 목록 API는 `scenario_questions` 전체가 아니라 `sequence=1` 질문만 읽어 `firstQuestionPreview`를 만든다.

## 인증 구조

보호 API는 Spring Security 기반으로 동작한다.

1. 클라이언트가 `Authorization: Bearer <accessToken>`을 보낸다.
2. `AuthTokenFilter`가 token을 검증한다.
3. 인증에 성공하면 `AuthUserPrincipal`이 `SecurityContext`에 저장된다.
4. Controller는 `@AuthenticationPrincipal AuthUserPrincipal`에서 `userId`를 꺼낸다.
5. Service는 세션 owner와 현재 user가 같은지 확인한다.

공개 API.

- `POST /api/v1/auth/social-login`.
- `POST /api/v1/auth/token/refresh`.
- `POST /api/v1/auth/logout`.
- `GET /api/v1/app-versions/check`.
- Swagger와 actuator endpoint.

시나리오 목록, 세션, 피드백, NPS, 회원 탈퇴 API는 인증이 필요하다.

## 시나리오 구조

현재 prod 운영 시나리오는 미국인 대상 한국어 회화다. 각 시나리오는 `scenario_questions`에 저장된 고정 질문 4개를 가진다.

현재 prod에서 진행 가능한 시나리오.

| ID | 제목 | 카테고리 | 질문 수 |
| --- | --- | --- | --- |
| 1 | `Video Call Fan Signing Event` | `Korean Social` | 4 |
| 2 | `One-on-One Chat with a Fellow Fan` | `Korean Social` | 4 |
| 3 | `First Date with a Korean Person` | `Korean Social` | 4 |

사용자가 앞 시나리오를 완료하면 다음 시나리오 잠금이 풀린다.

운영 DB는 기존 런타임 매핑과의 호환 때문에 `question_en`에 한국어 질문을, `question_ko`에 영어 번역을 저장한다. FE 응답에서는 각각 `aiQuestion`, `translatedQuestion`으로 내려간다.

## 세션 상태

세션 상태는 세 가지다.

| 상태 | 의미 |
| --- | --- |
| `IN_PROGRESS` | 세션이 진행 중임 |
| `COMPLETED` | 최종 피드백 저장까지 끝남 |
| `ABANDONED` | 사용자가 진행 중 세션을 중도 종료함 |

4개 질문에 모두 답하면 AI `closing-message`가 생성한 종료 멘트가 `nextTurn`으로 내려간다. 실제 완료 확정은 최종 피드백 저장 뒤에 이뤄진다.

## AI Client 추상화

`SessionService`와 `FeedbackService`는 AI client 인터페이스에 의존한다.

| 구현체 | 사용 조건 | 목적 |
| --- | --- | --- |
| `LocalAiConversationClient` | `saynow.ai.client-mode=local` | 로컬 개발과 테스트를 외부 AI 서버 없이 수행 |
| `RemoteAiConversationClient` | `saynow.ai.client-mode=remote` | 실제 AI 서버의 next-question, closing-message, turn-feedback, session-feedback API 호출 |

운영과 dev profile은 원격 AI client를 사용한다. 일반 테스트에서는 local mode나 test double로 네트워크 의존성을 제거한다.

BE는 AI 요청 DTO의 `scenario.serviceAudience`로 대상 서비스를 구분한다. prod profile은 `AMERICAN_LEARNER`를 사용한다.

## 현재 사용하지 않는 구조

다음 구조는 현재 핵심 흐름에 없다.

- 슬롯 성공 판정.
- 하트 차감.
- `SUCCESS`와 `FAILURE` 세션 상태.
- guide API.
- session result API.
- feedback SSE API.
- `scenario_slots`, `session_slot_statuses`.

과거 문서를 볼 때 위 항목이 보이면 2차 MVP 기준으로 보고 현재 코드와 다시 대조해야 한다.
