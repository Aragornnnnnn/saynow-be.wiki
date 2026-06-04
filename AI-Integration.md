# AI Integration

SayNow Backend는 세션 맥락과 사용자 발화를 AI 서버에 전달한다. AI 서버는 다음 질문, 턴별 피드백 상태, 최종 피드백을 만든다. 백엔드는 응답을 검증하고 DB에 저장한다.

## 한 줄 결론

3차 MVP의 AI 연동은 슬롯 채우기가 아니라 피드백 품질에 맞춰져 있다. 발화마다 턴별 피드백을 AI 서버 캐시에 준비시키고, 세션이 끝나면 캐시된 피드백과 총평을 한 번에 받아 저장한다.

## 책임 경계

| 영역 | 책임 |
| --- | --- |
| Client | 질문 표시, 사용자 발화 제출, 최종 피드백 표시 |
| Backend | 인증, 세션 owner 검증, 고정 질문 진행, AI 요청 생성, AI 응답 검증, DB 저장 |
| AI Server | 맞장구와 다음 질문 생성, 턴별 피드백 캐시 준비, 세션 최종 피드백 생성 |

## 트랜잭션 경계

원격 AI 호출은 DB 트랜잭션 밖에서 실행한다.
백엔드는 먼저 짧은 읽기 트랜잭션으로 세션, 턴, 다음 고정 질문을 확인하고 AI 요청 문맥을 만든다.
그 다음 `next-question`, `turn-feedback`, `session-feedback`을 호출한다.
AI 응답이 돌아오면 짧은 쓰기 트랜잭션으로 사용자 발화, 다음 턴, 최종 피드백을 저장한다.

이 기준은 AI 서버 응답이 느려져도 DB 커넥션을 오래 잡지 않기 위한 것이다.
피드백 품질을 낮추는 캐시를 먼저 붙이기보다, 트랜잭션 경계를 줄이는 쪽을 우선했다.

이미 생성된 최종 피드백은 AI 서버를 다시 호출하지 않고 저장된 `session_feedbacks`, `turn_feedbacks`를 반환한다.

## 설정

AI client 설정은 `saynow.ai` 아래에 있다.

| 설정 | 기본값 | 설명 |
| --- | --- | --- |
| `saynow.ai.base-url` | profile과 환경 변수에 따름 | AI 서버 base URL |
| `saynow.ai.client-mode` | profile에 따름 | `local` 또는 `remote` |
| `saynow.ai.next-question-path` | `/api/v1/conversation/next-question` | 맞장구와 다음 질문 생성 |
| `saynow.ai.turn-feedback-path` | `/api/v1/conversation/turn-feedback` | 턴별 피드백 캐시 준비 |
| `saynow.ai.session-feedback-path` | `/api/v1/conversation/session-feedback` | 세션 최종 피드백 생성 |

## next-question

사용자가 발화를 제출하면 백엔드는 다음 고정 질문이 있는 경우 AI 서버에 `next-question`을 요청한다.

요청의 핵심 필드.

| 필드 | 설명 |
| --- | --- |
| `sessionId` | 세션 ID |
| `submittedTurnId` | 방금 제출된 턴 ID |
| `submittedSequence` | 방금 제출된 턴 순서 |
| `scenario` | 시나리오 ID, 제목, briefing, conversationGoal |
| `currentTurn` | 현재 AI 질문, 번역문, 사용자 발화 |
| `nextQuestion` | 다음 고정 질문의 ID, sequence, 영어 질문, 한국어 질문 |

AI 서버는 자연스러운 맞장구와 다음 질문을 합쳐서 반환한다.

```json
{
  "aiQuestion": "That sounds tasty. Do you cook often?",
  "translatedQuestion": "맛있겠네요. 요리는 자주 하나요?"
}
```

## turn-feedback

사용자가 발화를 제출할 때마다 백엔드는 AI 서버에 턴별 피드백 생성을 요청한다. 이 API의 결과는 즉시 DB에 저장하지 않는다. AI 서버가 캐시에 준비 상태를 만들고, 백엔드는 상태만 프론트에 돌려준다.

응답 예시.

```json
{
  "sessionId": 100,
  "turnId": 1000,
  "feedbackStatus": "PREPARING"
}
```

`sessionId`, `turnId`, `feedbackStatus`가 없거나 요청과 맞지 않으면 백엔드는 `AI_RESPONSE_INVALID`로 처리한다.

## session-feedback

4개 질문이 모두 끝난 뒤 프론트가 `POST /api/v1/sessions/{sessionId}/feedback`을 호출하면 백엔드는 AI 서버에 `session-feedback`을 요청한다.

요청의 핵심 필드.

| 필드 | 설명 |
| --- | --- |
| `sessionId` | 세션 ID |
| `scenario` | 시나리오 요약 |
| `expectedTurnIds` | 최종 피드백에 반드시 포함돼야 하는 턴 ID 목록 |

AI 서버 응답의 턴별 피드백은 새 계약을 따른다.

```json
{
  "sessionId": 100,
  "nativeScore": 78,
  "nativeLevelLabel": "유학생 느낌",
  "summary": "의도는 잘 전달됐지만 몇몇 표현이 직설적으로 들릴 수 있어요.",
  "turnFeedbacks": [
    {
      "turnId": 1000,
      "feedbackType": "NEEDS_IMPROVEMENT",
      "koreanAnalogy": "한국어로는 '그걸 알아서 뭐 하려고?'처럼 들릴 수 있어요.",
      "feedbackDetail": "질문 의도를 묻는 표현이지만 방어적으로 들릴 수 있어요.",
      "betterExpression": "I wonder why you are curious about it."
    }
  ]
}
```

백엔드는 다음을 검증한다.

- `sessionId`가 요청 세션과 같은지 확인한다.
- `nativeScore`가 0에서 100 사이인지 확인한다.
- `nativeLevelLabel`, `summary`가 비어 있지 않은지 확인한다.
- `turnFeedbacks`가 세션의 모든 턴을 정확히 포함하는지 확인한다.
- 각 턴 피드백에 `feedbackType`, `koreanAnalogy`, `feedbackDetail`이 있는지 확인한다.

## 오류 매핑

| AI 응답 | BE 오류 |
| --- | --- |
| `session-feedback` 409 | `FEEDBACK_NOT_READY` 409 |
| `session-feedback` 그 외 non-2xx | `FEEDBACK_GENERATION_FAILED` 503 |
| 응답 필드 누락 또는 turnId 불일치 | `AI_RESPONSE_INVALID` 503 |

## 로컬 AI 모드

로컬 개발과 테스트에서는 `SAYNOW_AI_CLIENT_MODE=local`을 쓴다. 이 모드는 외부 AI 서버를 호출하지 않고 결정적인 응답을 만든다.

```bash
SAYNOW_AI_CLIENT_MODE=local ./gradlew bootRun
```

원격 AI 서버까지 확인할 때만 `remote` 모드를 사용한다.

```bash
SAYNOW_AI_CLIENT_MODE=remote ./gradlew bootRun
```
