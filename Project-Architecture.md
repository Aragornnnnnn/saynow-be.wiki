# Project Architecture

SayNow Backend는 기능 기준 package 구조를 사용한다. 각 영역은 controller, service, domain, infrastructure, DTO의 책임을 분리한다.

## 전체 구조

```text
com.saynow
├── auth
├── common
├── feedback
├── practice
└── scenario
```

## 패키지 책임

| 패키지 | 책임 |
| --- | --- |
| `auth` | 소셜 로그인, OIDC ID Token 검증, SayNow access token과 refresh token 관리, Spring Security 인증 필터 |
| `scenario` | 시나리오 카테고리, 시나리오 목록, scenario slot 조회와 seed 데이터 기반 탐색 API |
| `practice` | 연습 세션 생성, 마이크 준비 시간 기록, 턴 제출, AI 턴 평가 연동, 세션 종료 |
| `feedback` | 세션 종료 후 종합 피드백과 턴별 피드백 저장 및 조회 |
| `common` | 공통 응답 envelope, 예외, OpenAPI 설정, JPA base entity |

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
3. 인증에 성공하면 `AuthMemberPrincipal`이 `SecurityContext`에 저장된다.
4. Controller는 `@AuthenticationPrincipal AuthMemberPrincipal`에서 `memberId`를 꺼내 service에 전달한다.
5. Service는 세션 owner와 현재 member가 같은지 확인한다.

공개 API는 다음과 같다.

- `POST /api/v1/auth/**`
- `GET /api/v1/categories`
- `GET /api/v1/scenarios`
- Swagger와 actuator endpoint

세션과 피드백 API는 인증이 필요하다.

## 공통 응답

모든 API는 `ApiResponse<T>` envelope를 사용한다.

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

실패 응답은 다음 형식이다.

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "AUTH_REQUIRED",
    "message": "인증이 필요합니다."
  }
}
```

## 세션 상태

연습 세션은 다음 상태를 가진다.

| 상태 | 의미 |
| --- | --- |
| `IN_PROGRESS` | 사용자가 아직 시나리오 목표를 달성하지 못했고 다음 턴을 진행할 수 있음 |
| `SUCCESS` | required slot이 모두 채워져 시나리오가 성공 종료됨 |
| `FAILURE` | 최대 follow-up 횟수 초과 또는 AI 판단으로 실패 종료됨 |
| `ABANDONED` | 사용자가 중도 종료함 |

성공 또는 실패로 종료되면 백엔드는 최종 피드백을 생성한다.

## AI Client 추상화

`PracticeSessionService`는 `AiPracticeClient` 인터페이스에 의존한다.

| 구현체 | 사용 조건 | 목적 |
| --- | --- | --- |
| `LocalAiPracticeClient` | `saynow.ai.client-mode=local` | 로컬 개발과 테스트를 외부 AI 서버 없이 수행 |
| `RemoteAiPracticeClient` | `saynow.ai.client-mode=remote` | 실제 AI 서버의 턴 평가와 최종 피드백 API 호출 |

운영 profile은 기본적으로 원격 AI client를 사용한다.
