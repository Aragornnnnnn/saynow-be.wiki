# API Reference

이 문서는 2026-06-28 main/prod 기준으로 주요 API를 정리한다. 정확한 schema는 실행 중인 서버의 `/v3/api-docs`가 최종 기준이다.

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

## App Version API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/app-versions/check` | 불필요 | 플랫폼과 빌드 번호 기준으로 업데이트 필요 여부 조회 |

대표 query.

```text
GET /api/v1/app-versions/check?platform=IOS&currentBuildNumber=12
```

응답의 핵심 값은 `updateType`이다. 값은 `NONE`, `SOFT`, `FORCE` 중 하나다.

## Scenario API

| Method | Path | Auth | 설명 |
| --- | --- | --- | --- |
| `GET` | `/api/v1/scenarios` | 필요 | 카테고리별 시나리오 목록과 사용자별 진행 상태 조회 |

현재 prod의 진행 가능 카테고리는 `Korean Social`이다.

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

미국인 대상 prod의 첫 질문 예시.

```json
{
  "scenarioId": 1,
  "scenarioTitle": "Video Call Fan Signing Event",
  "briefing": "Have a short video-call fan signing conversation with your favorite idol. Talk about how you have been, your Korean skills, your favorite song, and your final message.",
  "conversationGoal": "Respond naturally in Korean while showing warmth, interest, and humility during a short fan signing conversation.",
  "firstQuestionPreview": {
    "questionId": 1,
    "aiQuestion": "안녕~ 엄청 오랜만이네! 보니까 너무 좋다. 잘 지냈어?",
    "translatedQuestion": "Hey~ It's been so long! It's so good to see you. How've you been?"
  }
}
```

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
      "aiQuestion": "안녕~ 엄청 오랜만이네! 보니까 너무 좋다. 잘 지냈어?",
      "translatedQuestion": "Hey~ It's been so long! It's so good to see you. How've you been?"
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
  "userUtterance": "오랜만이에요! 저는 잘 지냈어요. 요즘 한국어 공부도 계속하고 있었어요."
}
```

진행 중 응답에는 제출한 턴의 피드백 준비 상태, 속마음, 다음 턴이 들어간다.

```json
{
  "success": true,
  "data": {
    "submittedTurn": {
      "turnId": 101,
      "sequence": 1,
      "turnFeedbackStatus": "PREPARING",
      "innerThought": "They sound warm and sincere.",
      "innerThoughtType": "GOOD"
    },
    "nextTurn": {
      "turnId": 102,
      "sequence": 2,
      "aiQuestion": "좋아, 계속 이어가 볼게. 한국어가 더 는 것 같은데? 어떻게 이렇게 잘해?",
      "translatedQuestion": "Great, let's keep going. Your Korean's gotten even better, hasn't it? How are you this good at it?"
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

네 번째 발화 뒤에는 AI `closing-message` 응답이 `nextTurn`으로 내려간다. 이 `nextTurn`은 다음 질문이 아니라 종료 멘트다.

```json
{
  "success": true,
  "data": {
    "submittedTurn": {
      "turnId": 104,
      "sequence": 4,
      "turnFeedbackStatus": "PREPARING",
      "innerThought": "They closed the conversation warmly.",
      "innerThoughtType": "GOOD"
    },
    "nextTurn": {
      "turnId": 105,
      "sequence": 5,
      "aiQuestion": "오늘 만나서 저도 정말 행복했어요. 응원해 주셔서 감사합니다!",
      "translatedQuestion": "I was really happy to meet you today too. Thank you for cheering me on!"
    },
    "progress": {
      "currentSequence": 5,
      "totalQuestionCount": 4,
      "completed": true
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
    "highlightMessage": "You handled a first-date refusal politely.",
    "turnFeedbacks": [
      {
        "turnId": 1000,
        "sequence": 1,
        "originalQuestion": "오늘 대화 너무 재밌었어요. 집까지 데려다드릴까요?",
        "translatedQuestion": "I had such a great time today. Can I give you a ride home?",
        "userUtterance": "아니요, 싫어요. 혼자 갈게요.",
        "feedbackType": "NEEDS_IMPROVEMENT",
        "koreanAnalogy": "A direct refusal can sound cold in a first-date context.",
        "positiveFeedback": "You clearly communicated your boundary.",
        "feedbackDetail": null,
        "correctionExpression": "감사하지만 괜찮아요. 혼자 갈게요.",
        "correctionReason": "Adding thanks first makes the refusal sound polite and considerate.",
        "benchmarkMessage": null
      }
    ]
  },
  "error": null
}
```

필드 기준.

| 필드 | 설명 |
| --- | --- |
| `nativeScore` | 세션 전체 점수 |
| `highlightMessage` | 결과 화면 후킹 메시지 |
| `koreanAnalogy` | 발화가 상대에게 어떻게 들리는지 설명 |
| `positiveFeedback` | 개선 케이스에서 먼저 인정할 장점 |
| `feedbackDetail` | GOOD 케이스의 상세 설명 |
| `correctionExpression` | 개선 케이스의 추천 표현 |
| `correctionReason` | 개선 표현을 추천하는 이유 |
| `benchmarkMessage` | 한국인 대상 모드의 GOOD benchmark 문구. 미국인 대상 prod에서는 `null` 기대 |

주요 오류.

| code | HTTP | 의미 |
| --- | --- | --- |
| `SESSION_NOT_FOUND` | 404 | 세션이 없음 |
| `FORBIDDEN` | 403 | 다른 사용자의 세션 |
| `SESSION_NOT_COMPLETED` | 409 | 4개 질문을 아직 끝내지 않음 |
| `FEEDBACK_NOT_READY` | 409 | AI 서버의 턴별 피드백 캐시가 아직 준비되지 않음 |
| `FEEDBACK_GENERATION_FAILED` | 503 | 최종 피드백 생성 실패 |
| `AI_RESPONSE_INVALID` | 503 | AI 응답 필드가 BE 계약과 맞지 않음 |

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
