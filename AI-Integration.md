# AI Integration

SayNow Backend는 세션 맥락과 사용자 발화를 AI 서버에 전달한다. AI 서버는 다음 질문, 종료 멘트, 턴별 피드백 상태, 최종 피드백을 만든다. 백엔드는 응답을 검증하고 필요한 값만 DB에 저장한다.

## 한 줄 결론

FE-BE API는 한국인 대상 영어 회화와 미국인 대상 한국어 회화가 같은 구조를 사용한다. BE-AI 요청에서만 `serviceAudience`를 전달해 AI 서버가 대상 서비스를 구분한다.

## 서비스 대상

| 값 | 의미 | 현재 사용 |
| --- | --- | --- |
| `KOREAN_LEARNER` | 한국인 대상 영어 회화 | 공통 기본값, dev 기본 동작 |
| `AMERICAN_LEARNER` | 미국인 대상 한국어 회화 | main/prod 서비스 |

필드를 생략하면 AI 서버는 기존 호환을 위해 `KOREAN_LEARNER`로 처리한다. BE는 명시적으로 설정된 값을 AI 요청 DTO에 매핑한다.

prod profile은 `saynow.ai.service-audience=AMERICAN_LEARNER`다. 공통 기본값은 `${SAYNOW_AI_SERVICE_AUDIENCE:KOREAN_LEARNER}`다.

## 책임 경계

| 영역 | 책임 |
| --- | --- |
| Client | 질문 표시, 사용자 발화 제출, 최종 피드백 표시 |
| Backend | 인증, 세션 owner 검증, 고정 질문 진행, AI 요청 생성, AI 응답 검증, DB 저장 |
| AI Server | 맞장구와 다음 질문 생성, 종료 멘트 생성, 턴별 피드백 캐시 준비, 세션 최종 피드백 생성 |

## 트랜잭션 경계

원격 AI 호출은 DB 트랜잭션 밖에서 실행한다. 백엔드는 먼저 짧은 읽기 트랜잭션으로 세션, 턴, 다음 고정 질문을 확인하고 AI 요청 문맥을 만든다. 그 다음 AI 서버를 호출한다. AI 응답이 돌아오면 짧은 쓰기 트랜잭션으로 사용자 발화, 다음 턴, 종료 멘트, 최종 피드백을 저장한다.

이미 생성된 최종 피드백은 AI 서버를 다시 호출하지 않고 저장된 `session_feedbacks`, `turn_feedbacks`를 반환한다.

## 설정

AI client 설정은 `saynow.ai` 아래에 있다.

| 설정 | 기본값 | 설명 |
| --- | --- | --- |
| `saynow.ai.base-url` | profile과 환경 변수에 따름 | AI 서버 base URL |
| `saynow.ai.client-mode` | profile에 따름 | `local` 또는 `remote` |
| `saynow.ai.next-question-path` | `/api/v1/conversation/next-question` | 맞장구와 다음 질문 생성 |
| `saynow.ai.closing-message-path` | `/api/v1/conversation/closing-message` | 세션 마지막 종료 멘트 생성 |
| `saynow.ai.turn-feedback-path` | `/api/v1/conversation/turn-feedback` | 턴별 피드백 캐시 준비 |
| `saynow.ai.session-feedback-path` | `/api/v1/conversation/session-feedback` | 세션 최종 피드백 생성 |
| `saynow.ai.request-timeout` | `180s` | 원격 AI 요청 timeout |
| `saynow.ai.service-audience` | `KOREAN_LEARNER` | AI 서버 요청 대상 서비스 |

## next-question

사용자가 발화를 제출하면 백엔드는 다음 고정 질문이 있는 경우 AI 서버에 `next-question`을 요청한다.

요청의 핵심 필드.

| 필드 | 설명 |
| --- | --- |
| `sessionId` | 세션 ID |
| `submittedTurnId` | 방금 제출된 턴 ID |
| `submittedSequence` | 방금 제출된 턴 순서 |
| `scenario` | 시나리오 ID, 제목, briefing, conversationGoal, counterpartRole, serviceAudience |
| `currentTurn` | 현재 AI 질문, 번역문, 사용자 발화 |
| `nextQuestion` | 다음 고정 질문의 ID, sequence, `questionEn`, `questionKo` |

미국인 대상 prod에서 `scenario.serviceAudience`는 `AMERICAN_LEARNER`다.

응답 예시.

```json
{
  "aiQuestion": "좋아, 계속 이어가 볼게. 헐 우리 취향 비슷하다! 어쩌다 입덕했어?",
  "translatedQuestion": "Great, let's keep going. OMG we have similar taste! How'd you get into them?",
  "innerThought": "They sound excited and easy to talk to.",
  "innerThoughtType": "GOOD"
}
```

백엔드는 `aiQuestion`, `translatedQuestion`, `innerThought`, `innerThoughtType` 누락을 `AI_RESPONSE_INVALID`로 처리한다. `innerThought`와 `innerThoughtType`은 방금 제출된 `session_turns` row에 저장한다.

## closing-message

네 번째 사용자 발화를 제출하면 다음 고정 질문이 없다. 이때 백엔드는 AI 서버에 `closing-message`를 요청하고, 응답을 FE-BE 응답의 `nextTurn`에 담아 내려준다.

요청의 핵심 필드.

| 필드 | 설명 |
| --- | --- |
| `sessionId` | 세션 ID |
| `submittedTurnId` | 마지막 제출 턴 ID |
| `submittedSequence` | 마지막 제출 턴 순서 |
| `scenario` | 시나리오 ID, 제목, briefing, conversationGoal, counterpartRole, serviceAudience |
| `currentTurn` | 마지막 AI 질문, 번역문, 사용자 발화 |
| `closingReason` | 현재는 `MAX_TURNS_REACHED` |
| `goalCompletionStatus` | 현재는 `COMPLETED` |

응답 예시.

```json
{
  "aiMessage": "오늘 얘기해서 정말 즐거웠어요. 조심히 들어가세요.",
  "translatedMessage": "I really enjoyed talking today. Get home safely.",
  "innerThought": "They answered politely and left a warm impression.",
  "innerThoughtType": "GOOD"
}
```

종료 멘트는 `session_turns.sequence=totalQuestionCount + 1`로 저장된다. 최종 피드백 대상에는 사용자 발화가 있는 4개 턴만 포함한다.

## turn-feedback

사용자가 발화를 제출할 때마다 백엔드는 AI 서버에 턴별 피드백 생성을 요청한다. 이 API의 결과는 즉시 DB에 저장하지 않는다. AI 서버가 캐시에 준비 상태를 만들고, 백엔드는 상태만 프론트에 돌려준다.

`turn-feedback`도 `scenario.serviceAudience`를 포함한다.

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

4개 사용자 발화가 끝난 뒤 프론트가 `POST /api/v1/sessions/{sessionId}/feedback`을 호출하면 백엔드는 AI 서버에 `session-feedback`을 요청한다.

요청의 핵심 필드.

| 필드 | 설명 |
| --- | --- |
| `sessionId` | 세션 ID |
| `scenario` | 시나리오 ID, 제목, briefing, conversationGoal, counterpartRole, serviceAudience |
| `expectedTurnIds` | 최종 피드백에 반드시 포함돼야 하는 사용자 발화 턴 ID 목록 |

응답 예시.

```json
{
  "sessionId": 100,
  "nativeScore": 78,
  "highlightMessage": "You handled a first-date refusal politely.",
  "turnFeedbacks": [
    {
      "turnId": 1000,
      "feedbackType": "NEEDS_IMPROVEMENT",
      "koreanAnalogy": "A direct refusal can sound cold in a first-date context.",
      "positiveFeedback": "You clearly communicated your boundary.",
      "feedbackDetail": null,
      "correctionExpression": "감사하지만 괜찮아요. 혼자 갈게요.",
      "correctionReason": "Adding thanks first makes the refusal sound polite and considerate.",
      "benchmarkMessage": null
    }
  ]
}
```

백엔드는 다음을 검증한다.

- `sessionId`가 요청 세션과 같은지 확인한다.
- `nativeScore`가 0에서 100 사이인지 확인한다.
- `highlightMessage`가 비어 있지 않은지 확인한다.
- `turnFeedbacks`가 세션의 사용자 발화 턴을 정확히 포함하는지 확인한다.
- `GOOD`은 `feedbackDetail`을 사용하고 `correctionExpression`, `correctionReason`은 비워야 한다.
- `NEEDS_IMPROVEMENT`는 `positiveFeedback`, `correctionExpression`, `correctionReason`을 사용하고 `feedbackDetail`, `benchmarkMessage`는 비워야 한다.

미국인 대상 prod 계약에서는 `aiQuestion`, `aiMessage`, `correctionExpression`은 한국어다. `translatedQuestion`, `translatedMessage`, `feedbackDetail`, `correctionReason`은 영어다. `benchmarkMessage`는 GOOD 턴이어도 `null`이어야 한다.

## guide

현재 main 코드에는 guide AI 요청 경로가 없다. `GuideQuestionRequest`와 `GuideQuestionResponse` DTO는 남아 있지만 controller와 AI client에서 사용하는 endpoint는 없다. guide가 다시 활성화되면 요청 최상위 `serviceAudience`를 넣어야 한다.

## 알려진 품질 점검 포인트

2026-06-27 `dev-saynow.p-e.kr`에서 `/saynow/prod` 값을 사용해 live smoke를 수행했다. 초기 DB 질문은 `aiQuestion=한국어`, `translatedQuestion=영어`로 정상이었다. 다만 AI 서버가 생성한 다음 질문에서 `aiQuestion`에 영어가 섞이고 `translatedQuestion`에 한국어가 섞이는 케이스가 있었다. GOOD 턴의 `feedbackDetail`도 한국어로 내려온 케이스가 있었다.

이 이슈는 BE가 `serviceAudience=AMERICAN_LEARNER`를 전달한 뒤 AI 서버 응답 품질을 확인해야 하는 항목이다.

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
