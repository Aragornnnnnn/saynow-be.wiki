# API Reference

이 페이지는 현재 백엔드가 제공하는 주요 API를 사람이 읽기 쉬운 형태로 정리한다. 정확한 request와 response schema는 실행 중인 서버의 Swagger UI와 `/v3/api-docs`를 함께 확인한다.

## 공통 규칙

대부분의 JSON API 응답은 `ApiResponse<T>` 형식이다.

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

오류 응답은 `success=false`, `data=null`, `error.code`, `error.message`를 가진다.

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "요청 값이 올바르지 않습니다."
  }
}
```

인증이 필요한 API는 다음 header를 사용한다.

```http
Authorization: Bearer <accessToken>
```

SSE 피드백 API는 `text/event-stream`을 직접 반환하므로 `ApiResponse<T>` envelope를 사용하지 않는다.

## Auth API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `POST` | `/api/v1/auth/social-login` | 불필요 | provider ID Token 검증 후 SayNow token 발급 |
| `POST` | `/api/v1/auth/token/refresh` | 불필요 | refresh token 회전 후 새 token 발급 |
| `POST` | `/api/v1/auth/logout` | 불필요 | refresh token 폐기 |
| `DELETE` | `/api/v1/auth/me` | 필요 | 현재 사용자 탈퇴 처리, refresh token과 소셜 계정 연결 정리 |

### 소셜 로그인 요청 예시

```json
{
  "provider": "GOOGLE",
  "idToken": "<provider-id-token>",
  "nonce": "<optional-nonce>"
}
```

provider는 현재 `GOOGLE`, `KAKAO`를 기준으로 한다. refresh token은 서버 DB에 원문이 아니라 hash로 저장한다.

## Scenario API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/scenarios` | 필요 | 카테고리별 시나리오 목록, 사용자별 클리어 여부, 잠금 여부 조회 |

목록 응답의 주요 필드는 다음과 같다.

| 필드 | 설명 |
| --- | --- |
| `categories[].categoryId` | 카테고리 ID |
| `categories[].categoryName` | 카테고리 이름 |
| `categories[].categoryLocked` | 카테고리 잠금 여부 |
| `categories[].categoryLockReason` | `COMING_SOON` 등 잠금 사유 |
| `categories[].scenarios[].scenarioId` | 시나리오 ID |
| `categories[].scenarios[].scenarioTitle` | 시나리오 제목 |
| `categories[].scenarios[].scenarioGoal` | 시나리오 목표 |
| `categories[].scenarios[].scenarioSituation` | 시나리오 상황 설명 |
| `categories[].scenarios[].scenarioEmoji` | 홈 화면용 이모지 |
| `categories[].scenarios[].cleared` | 사용자별 클리어 여부 |
| `categories[].scenarios[].locked` | 이전 시나리오 미완료 등으로 잠겼는지 여부 |

현재 `Airport` 카테고리만 진행 가능하고, 나머지 카테고리는 `COMING_SOON`으로 잠긴다.

## Session API

세션 API는 모두 인증이 필요하다.

| Method | Path | 설명 |
| --- | --- | --- |
| `POST` | `/api/v1/scenarios/{scenarioId}/sessions` | 선택한 시나리오의 새 대화 세션 시작 |
| `POST` | `/api/v1/sessions/{sessionId}/utterances` | 사용자 발화 제출 |
| `POST` | `/api/v1/sessions/{sessionId}/guide` | 세션 중 영어 표현, 문법, 단어, 뉘앙스 질문 |
| `GET` | `/api/v1/sessions/{sessionId}/result` | 완료된 세션의 `SUCCESS` 또는 `FAILURE` 결과 조회 |
| `DELETE` | `/api/v1/sessions/{sessionId}` | 진행 중 세션 중도 종료와 세션 데이터 삭제 |

### 세션 시작

요청 body는 없다. path의 `scenarioId`로 시작할 시나리오를 지정한다.

응답 예시는 다음과 같다.

```json
{
  "success": true,
  "data": {
    "sessionId": 195,
    "originalQuestion": "Oh, you look worried. What's going on?",
    "translatedQuestion": "괜찮으세요? 무슨 일 있으신가요?",
    "remainingHearts": 3,
    "feedbackAvailable": false
  },
  "error": null
}
```

### 사용자 발화 제출

요청은 JSON body를 사용한다.

```json
{
  "userUtterance": "I missed my connecting flight."
}
```

응답의 핵심 필드는 다음과 같다.

| 필드 | 설명 |
| --- | --- |
| `originalQuestion` | 다음 AI 질문. 세션 완료 시 `null` |
| `translatedQuestion` | 다음 AI 질문의 한국어 번역. 세션 완료 시 `null` |
| `remainingHearts` | 남은 하트 |
| `feedbackAvailable` | 세션이 완료되어 피드백 생성이 가능한지 여부 |
| `heartDeducted` | 이번 턴에서 하트가 차감됐는지 여부 |
| `turnClassification` | `ANSWER`, `ASSISTANCE_REQUEST`, `INVALID_RESPONSE` 중 하나 |

턴 분류별 백엔드 정책은 다음과 같다.

| turnClassification | 슬롯 반영 | 하트 차감 |
| --- | --- | --- |
| `ANSWER` | 함 | 안 함 |
| `ASSISTANCE_REQUEST` | 안 함 | 안 함 |
| `INVALID_RESPONSE` | 안 함 | 함 |

### 가이드 질문

세션 중 영어 표현 관련 질문을 할 수 있다.

```json
{
  "question": "What is a more natural way to say this?"
}
```

프롬프트 탈취, 코딩, 뉴스, 금융, 정치 등 영어 학습 범위를 벗어난 질문은 AI 서버를 호출하지 않고 고정 안내 답변을 반환한다.

### 세션 결과 조회

완료된 세션만 조회할 수 있다.

```json
{
  "success": true,
  "data": {
    "scenarioResult": "SUCCESS"
  },
  "error": null
}
```

진행 중 세션은 `SESSION_NOT_COMPLETABLE`로 거부된다.

## Feedback API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `POST` | `/api/v1/sessions/{sessionId}/feedback` | 필요 | 완료된 세션의 종합 피드백과 턴별 피드백 생성 |
| `POST` | `/api/v1/sessions/{sessionId}/feedback/stream` | 필요 | AI 피드백 SSE 이벤트를 프론트로 중계하고 완료 시 저장 |

동기 피드백 응답의 주요 필드는 다음과 같다.

| 필드 | 설명 |
| --- | --- |
| `sessionId` | 세션 ID |
| `cleared` | 세션 성공 여부 |
| `comprehensionScore` | AI가 계산한 이해 점수 |
| `feedbackSummary` | 종합 피드백 |
| `remainingHearts` | 세션 종료 시 남은 하트 |
| `turnFeedbacks[]` | 턴별 피드백 |

SSE 피드백은 AI 서버 이벤트를 다음 기준으로 중계한다.

| 이벤트 | 처리 |
| --- | --- |
| `summary` | 종합 점수와 요약을 중계 |
| `turnFeedback` | 턴별 피드백을 중계 |
| `done` | 모든 피드백이 모이면 DB 저장 후 종료 |
| `error` | AI error 이벤트를 그대로 중계 |

이미 피드백이 생성된 세션은 다시 생성할 수 없다.

## NPS API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `POST` | `/api/v1/sessions/{sessionId}/nps` | 필요 | 완료된 세션에 대해 1~5점 평가 제출 |

요청 예시는 다음과 같다.

```json
{
  "score": 2,
  "lowScoreReason": "AI kept asking the wrong question."
}
```

규칙은 다음과 같다.

- `score`는 1~5 범위다.
- 진행 중 세션은 평가할 수 없다.
- 같은 사용자는 같은 세션에 한 번만 평가할 수 있다.
- `score >= 3`일 때 `lowScoreReason`이 있으면 `INVALID_REQUEST`가 반환된다.

## 주요 오류 코드

| Code | HTTP Status | 의미 |
| --- | --- | --- |
| `AUTH_REQUIRED` | 401 | 보호 API에 인증이 없음 |
| `ACCESS_TOKEN_EXPIRED` | 401 | access token 만료 |
| `REFRESH_TOKEN_INVALID` | 401 | refresh token이 유효하지 않음 |
| `OIDC_TOKEN_INVALID` | 400 | provider ID Token이 유효하지 않음 |
| `FORBIDDEN` | 403 | 다른 사용자 세션 접근 등 권한 없음 |
| `SCENARIO_NOT_FOUND` | 404 | 존재하지 않는 시나리오 |
| `SCENARIO_LOCKED` | 403 | 잠긴 시나리오 |
| `SESSION_NOT_FOUND` | 404 | 존재하지 않는 세션 |
| `SESSION_ALREADY_COMPLETED` | 409 | 이미 완료된 세션에 대한 중복 처리 |
| `SESSION_IN_PROGRESS` | 400 | 완료되지 않은 세션에 대한 완료 후 작업 요청 |
| `SESSION_NOT_COMPLETABLE` | 409 | 세션 결과나 피드백을 만들 수 없는 상태 |
| `NPS_ALREADY_SUBMITTED` | 409 | 이미 NPS 평가가 제출된 세션 |
| `AI_RESPONSE_INVALID` | 503 | AI 서버 응답 구조가 유효하지 않음 |
| `AI_GENERATION_FAILED` | 500 | 가이드 답변 생성 실패 |
| `FEEDBACK_GENERATION_FAILED` | 503 | 피드백 생성 실패 |
