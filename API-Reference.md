# API Reference

이 페이지는 현재 백엔드가 제공하는 주요 API를 사람이 읽기 쉬운 형태로 정리한다. 정확한 request와 response schema는 실행 중인 서버의 Swagger UI와 `/v3/api-docs`를 함께 확인한다.

## 공통 규칙

모든 API 응답은 `ApiResponse<T>` 형식이다.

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

## Auth API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `POST` | `/api/v1/auth/social-login` | 불필요 | provider ID Token 검증 후 SayNow token 발급 |
| `POST` | `/api/v1/auth/token/refresh` | 불필요 | refresh token 회전 후 새 token 발급 |
| `POST` | `/api/v1/auth/logout` | 불필요 | refresh token 폐기 |

### 소셜 로그인 요청 예시

```json
{
  "provider": "GOOGLE",
  "idToken": "<provider-id-token>",
  "nonce": "<optional-nonce>"
}
```

provider는 현재 `GOOGLE`, `KAKAO`를 기준으로 한다.

### 인증 응답 개념

응답에는 SayNow access token, refresh token, 회원 정보가 포함된다. refresh token은 서버 DB에는 원문이 아니라 hash로 저장한다.

## Scenario API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/categories` | 불필요 | 시나리오 카테고리 목록 조회 |
| `GET` | `/api/v1/scenarios` | 불필요 | 전체 시나리오 목록 조회 |
| `GET` | `/api/v1/scenarios?categoryId={categoryId}` | 불필요 | 특정 카테고리의 시나리오 목록 조회 |

현재 시나리오 상세 조회 API는 제공하지 않는다. 목록 응답에 시나리오 설명인 `situationDescription`이 포함된다.

## Practice Session API

세션 API는 모두 인증이 필요하다.

| Method | Path | 설명 |
| --- | --- | --- |
| `POST` | `/api/v1/sessions` | 시나리오를 선택해 새 연습 세션 시작 |
| `GET` | `/api/v1/sessions/{sessionId}` | 현재 세션 상태와 턴 이력 조회 |
| `PUT` | `/api/v1/sessions/{sessionId}/micReady` | 마이크 준비까지 걸린 시간 기록 |
| `POST` | `/api/v1/sessions/{sessionId}/turns` | 음성 파일과 턴 메트릭 제출 |
| `POST` | `/api/v1/sessions/{sessionId}/exit` | 진행 중인 세션 중도 종료 |

### 세션 시작 요청 예시

```json
{
  "scenarioId": "cafe_iced_americano"
}
```

### 턴 제출 요청 형식

턴 제출은 `multipart/form-data`를 사용한다.

| Part | Type | 설명 |
| --- | --- | --- |
| `audio` | file | 사용자 발화 음성 파일 |
| `request` | string JSON | 턴 입력 방식과 측정값 |

`request` part 예시는 다음과 같다.

```json
{
  "inputType": "AUDIO",
  "speechStartedAfterMs": 1000,
  "recordingDurationMs": 3600
}
```

현재 MVP는 `inputType=AUDIO`만 지원한다. 음성 파일은 비어 있으면 안 되고, 최대 크기는 10MB다.

### 세션 종료 조건

세션은 다음 조건에서 terminal 상태가 된다.

- required slot이 모두 채워지면 `SUCCESS`.
- 최대 follow-up 횟수를 넘기거나 AI가 실패로 판단하면 `FAILURE`.
- 사용자가 중도 종료하면 `ABANDONED`.

`SUCCESS` 또는 `FAILURE`가 되면 최종 피드백 생성이 함께 실행된다.

## Feedback API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/sessions/{sessionId}/feedback` | 필요 | 완료된 세션의 종합 피드백과 턴별 피드백 조회 |

진행 중인 세션은 피드백 조회 대상이 아니다. 접근한 사용자가 세션 owner가 아니면 `SESSION_ACCESS_DENIED`가 반환된다.

## 주요 오류 코드

| Code | HTTP Status | 의미 |
| --- | --- | --- |
| `AUTH_REQUIRED` | 401 | 보호 API에 인증이 없음 |
| `ACCESS_TOKEN_EXPIRED` | 401 | access token 만료 |
| `REFRESH_TOKEN_INVALID` | 401 | refresh token이 유효하지 않음 |
| `SESSION_ACCESS_DENIED` | 403 | 다른 사용자의 세션 접근 |
| `SCENARIO_NOT_FOUND` | 404 | 존재하지 않는 시나리오 |
| `SESSION_NOT_FOUND` | 404 | 존재하지 않는 세션 |
| `SESSION_ALREADY_ENDED` | 409 | 이미 종료된 세션에 추가 진행 시도 |
| `AUDIO_REQUIRED` | 400 | 음성 파일이 비어 있음 |
| `AUDIO_TOO_LARGE` | 413 | 음성 파일 크기 제한 초과 |
| `UNSUPPORTED_INPUT_TYPE` | 400 | MVP에서 지원하지 않는 입력 방식 |
| `AI_STT_FAILED` | 503 | AI 서버가 transcript를 반환하지 않음 |
| `AI_RESPONSE_INVALID` | 503 | AI 서버 응답 구조가 유효하지 않음 |
