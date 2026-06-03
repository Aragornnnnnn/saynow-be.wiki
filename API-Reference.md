# API Reference

이 문서는 2026-06-03 3차 MVP 배포 기준으로 주요 API를 정리한다. 정확한 schema는 실행 중인 서버의 `/v3/api-docs`가 최종 기준이다.

## 공통 규칙

대부분의 JSON API는 `ApiResponse<T>` envelope를 사용한다.

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

오류 응답은 다음 형태다.

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "SESSION_NOT_COMPLETED",
    "message": "아직 모든 질문에 답하지 않은 세션입니다."
  }
}
```

인증이 필요한 API는 Bearer token을 보낸다.

```http
Authorization: Bearer <accessToken>
```

## Auth API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `POST` | `/api/v1/auth/social-login` | 불필요 | provider ID Token 검증 후 SayNow token 발급 |
| `POST` | `/api/v1/auth/token/refresh` | 불필요 | refresh token 회전 후 새 token 발급 |
| `POST` | `/api/v1/auth/logout` | 불필요 | refresh token 폐기 |
| `DELETE` | `/api/v1/auth/me` | 필요 | 현재 사용자 탈퇴 처리 |

## Scenario API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/scenarios` | 필요 | 카테고리별 시나리오 목록과 사용자별 진행 상태 조회 |

3차 MVP의 진행 가능 카테고리는 `Free Talk`다. `Airport`, `Hotel`, `Restaurant`는 `COMING_SOON`으로 잠긴다.

시나리오 응답에서 주로 보는 필드.

| 필드 | 설명 |
| --- | --- |
| `scenarioId` | 시나리오 ID |
| `displayOrder` | 카테고리 안 정렬 순서 |
| `scenarioTitle` | 시나리오 제목 |
| `briefing` | 사용자가 이해할 상황 설명 |
| `conversationGoal` | 회화 목표 |
| `completed` | 현재 사용자의 완료 여부 |
| `locked` | 시작 가능 여부 |
| `lockReason` | 잠금 사유 |
| `firstQuestionPreview` | 첫 질문 미리보기. 잠긴 시나리오는 `null` |

## Session API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `POST` | `/api/v1/scenarios/{scenarioId}/sessions` | 필요 | 새 세션 시작 |
| `POST` | `/api/v1/sessions/{sessionId}/utterances` | 필요 | 사용자 발화 제출 |
| `PATCH` | `/api/v1/sessions/{sessionId}/abandon` | 필요 | 진행 중 세션 중도 종료 |

### 세션 시작

요청 body는 없다. 시작하면 첫 번째 고정 질문이 `currentTurn`으로 내려온다.

```json
{
  "success": true,
  "data": {
    "sessionId": 12,
    "scenarioId": 1,
    "totalQuestionCount": 4,
    "currentTurn": {
      "turnId": 101,
      "sequence": 1,
      "aiQuestion": "What is your favorite food? Why do you like it?",
      "translatedQuestion": "가장 좋아하는 음식이 뭐예요? 왜 좋아하나요?"
    },
    "progress": {
      "currentSequence": 1,
      "totalQuestionCount": 4,
      "completed": false
    }
  },
  "error": null
}
```

### 사용자 발화 제출

요청 body는 `userUtterance` 하나다.

```json
{
  "userUtterance": "I like pizza because it is spicy."
}
```

응답에는 제출한 턴의 피드백 준비 상태와 다음 턴이 들어간다. 네 번째 발화 뒤에는 `nextTurn`이 `null`이다.

```json
{
  "success": true,
  "data": {
    "submittedTurn": {
      "turnId": 101,
      "sequence": 1,
      "turnFeedbackStatus": "PREPARING"
    },
    "nextTurn": {
      "turnId": 102,
      "sequence": 2,
      "aiQuestion": "That sounds tasty. Do you cook often?",
      "translatedQuestion": "맛있겠네요. 요리는 자주 하나요?"
    },
    "progress": {
      "currentSequence": 2,
      "totalQuestionCount": 4,
      "completed": false
    }
  },
  "error": null
}
```

## Feedback API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `POST` | `/api/v1/sessions/{sessionId}/feedback` | 필요 | 완료된 세션의 최종 피드백 생성 또는 조회 |

요청 body는 없다. 이미 생성된 피드백이 있으면 저장된 결과를 반환한다.

성공 응답은 다음 구조다.

```json
{
  "success": true,
  "data": {
    "sessionId": 100,
    "nativeScore": 78,
    "nativeLevelLabel": "유학생 느낌",
    "summary": "의도는 잘 전달됐지만 몇몇 표현이 직설적으로 들릴 수 있어요.",
    "turnFeedbacks": [
      {
        "turnId": 1000,
        "sequence": 1,
        "originalQuestion": "What food do you like? Why do you like it?",
        "translatedQuestion": "좋아하는 음식이 있어? 왜 좋아해?",
        "userUtterance": "why do you wanna know that?",
        "feedbackType": "NEEDS_IMPROVEMENT",
        "koreanAnalogy": "한국어로 비유하자면 '그걸 알아서 뭐 하려고?'처럼 들릴 수 있어요.",
        "feedbackDetail": "질문 의도를 묻는 표현이지만, 친한 사이가 아니면 방어적이거나 따지는 말투처럼 들릴 수 있어요.",
        "betterExpression": "I wonder why you are curious about it."
      }
    ]
  },
  "error": null
}
```

주요 오류.

| code | HTTP | 의미 |
| --- | --- | --- |
| `SESSION_NOT_FOUND` | 404 | 세션이 없음 |
| `FORBIDDEN` | 403 | 다른 사용자의 세션 |
| `SESSION_NOT_COMPLETED` | 409 | 4개 질문을 아직 끝내지 않음 |
| `FEEDBACK_NOT_READY` | 409 | AI 서버의 턴별 피드백 캐시가 아직 준비되지 않음 |
| `FEEDBACK_GENERATION_FAILED` | 503 | 최종 피드백 생성 실패 |

## NPS API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `POST` | `/api/v1/sessions/{sessionId}/nps` | 필요 | 완료 세션에 대한 1~5점 평가 저장 |

요청 예시.

```json
{
  "score": 5,
  "reason": "피드백이 바로 이해돼서 좋았어요."
}
```
