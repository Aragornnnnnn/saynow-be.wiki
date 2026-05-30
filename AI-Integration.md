# AI Integration

SayNow Backend는 세션 맥락과 사용자 발화를 AI 서버에 전달하고, AI 서버의 다음 질문, 턴 분류, 최종 피드백을 백엔드 도메인에 저장한다.

## AI 연동의 책임 경계

| 영역 | 책임 |
| --- | --- |
| Client | 사용자 발화 제출, 다음 질문 표시, 가이드 답변 표시, 피드백 표시 |
| Backend | 인증, 세션 owner 검증, 시나리오와 slot metadata 제공, AI 응답 검증, 하트와 슬롯 정책 적용, DB 저장 |
| AI Server | 사용자 발화 의미 판단, 슬롯 후보 추출, 턴 분류, 다음 질문 생성, 영어 가이드 답변, 최종 피드백 생성 |

백엔드는 AI 서버가 반환한 슬롯 후보를 그대로 신뢰하지 않는다. `turnClassification=ANSWER`일 때만 슬롯을 반영하고, 그 외 classification에서는 `filledSlots`가 있어도 무시한다.

## 설정

AI client 설정은 `saynow.ai` 아래에 있다.

| 설정 | 기본값 | 설명 |
| --- | --- | --- |
| `saynow.ai.base-url` | profile과 환경 변수에 따름 | AI 서버 base URL |
| `saynow.ai.client-mode` | profile에 따름 | `local` 또는 `remote` |
| `saynow.ai.next-question-path` | `/api/v1/conversation/next-question` | 다음 질문 생성 API path |
| `saynow.ai.feedback-path` | `/api/v1/conversation/feedback` | 동기 피드백 API path |
| `saynow.ai.feedback-stream-path` | `/api/v1/conversation/feedback/stream` | SSE 피드백 API path |
| `saynow.ai.guide-path` | `/api/v1/conversation/guide` | 세션 중 영어 가이드 API path |
| `saynow.ai.feedback-stream-timeout` | `180s` | 피드백 SSE idle gap과 전체 스트림 제한 시간 |

환경 변수로는 다음 이름을 사용한다.

```bash
SAYNOW_AI_BASE_URL=https://ai.example.com
SAYNOW_AI_CLIENT_MODE=remote
SAYNOW_AI_NEXT_QUESTION_PATH=/api/v1/conversation/next-question
SAYNOW_AI_FEEDBACK_PATH=/api/v1/conversation/feedback
SAYNOW_AI_FEEDBACK_STREAM_PATH=/api/v1/conversation/feedback/stream
SAYNOW_AI_GUIDE_PATH=/api/v1/conversation/guide
SAYNOW_AI_FEEDBACK_STREAM_TIMEOUT=180s
```

## Next Question 흐름

사용자가 `POST /api/v1/sessions/{sessionId}/utterances`로 발화를 제출하면 백엔드는 AI 서버 `POST /api/v1/conversation/next-question`를 호출한다.

백엔드가 보내는 핵심 정보는 다음과 같다.

| 필드 | 설명 |
| --- | --- |
| `originalQuestion` | 현재 AI 질문 |
| `userUtterance` | 최신 사용자 발화 |
| `scenarioTitle` | 시나리오 제목 |
| `aiRole` | AI가 맡아야 하는 역할 |
| `scenarioSituation` | 사용자 상황 설명 |
| `scenarioGoal` | 시나리오 목표 |
| `slots` | 현재 슬롯 상태와 슬롯 metadata |

`slots[]` 항목은 다음 구조다.

```json
{
  "slotName": "baggage_delay_reason",
  "description": "사용자가 수하물 지연이나 수하물 문제 때문에 환승편을 놓쳤다고 설명했는지 여부",
  "filled": false,
  "evidencePolicy": {
    "mode": "semantic_evidence",
    "hints": [
      "baggage",
      "luggage",
      "suitcase",
      "checked bag",
      "baggage claim",
      "items came out late",
      "baggage took too long",
      "delayed at baggage claim"
    ],
    "requiresEvidenceText": true,
    "mustBeGroundedIn": "latest_user_utterance"
  }
}
```

`evidencePolicy`는 next-question 요청에만 포함된다. feedback 요청에는 슬롯의 현재 상태와 description만 보낸다.

## 턴 분류와 슬롯 적용 정책

AI next-question 응답은 `filledSlots`와 `turnClassification`을 포함해야 한다.

| turnClassification | 백엔드 처리 |
| --- | --- |
| `ANSWER` | `filledSlots`를 session slot 상태에 반영하고 하트는 차감하지 않음 |
| `ASSISTANCE_REQUEST` | `filledSlots`를 무시하고 하트도 차감하지 않음 |
| `INVALID_RESPONSE` | `filledSlots`를 무시하고 하트를 1 차감함 |

이 정책은 세션 159, 160 계열의 동문서답/도움 요청 케이스를 막기 위해 고정됐다. 이번 작업에서 이 정책은 완화하지 않는다.

## 환승편 시나리오 정책

시나리오 6은 “환승편을 놓친 뒤 도움 요청하기”로 정의돼 있다.

| 슬롯 | mode | 주요 판단 기준 |
| --- | --- | --- |
| `missed_connection` | `semantic_evidence` | 환승편을 이미 놓쳤거나 비행기가 이미 떠났다고 설명 |
| `baggage_delay_reason` | `semantic_evidence` | 수하물 문제나 수하물 지연 때문에 늦었다고 설명 |
| `next_options_request` | `semantic_evidence` | 다음 조치, 대체편, 재예약, 도움을 요청 |

dev 라이브 검증에서 확인한 기준 케이스는 다음과 같다.

| 사용자 발화 | 기대 |
| --- | --- |
| `I missed my connecting flight.` | `missed_connection=true`, `baggage_delay_reason=false`, `next_options_request=false` |
| `My items.` | `baggage_delay_reason=false` |
| `My items came out too late.` | `baggage_delay_reason=true` |
| `What should I do now? Can I get another flight or rebook?` | `next_options_request=true` |

## Guide 흐름

세션 중 사용자가 영어 표현, 문법, 단어, 뉘앙스에 대해 질문하면 백엔드는 AI 서버 `POST /api/v1/conversation/guide`를 호출한다.

백엔드는 질문이 영어 학습 범위를 벗어나거나 프롬프트 탈취 성격이면 AI 서버를 호출하지 않고 고정 답변을 반환한다.

```text
이 기능은 영어 표현, 문법, 단어, 뉘앙스에 관한 질문만 도와드릴 수 있어요.
```

## Feedback 흐름

세션이 `SUCCESS` 또는 `FAILURE`가 되면 백엔드는 AI 서버 `POST /api/v1/conversation/feedback` 또는 `POST /api/v1/conversation/feedback/stream`을 호출할 수 있다.

백엔드가 보내는 핵심 정보는 다음과 같다.

| 필드 | 설명 |
| --- | --- |
| `scenarioTitle` | 시나리오 제목 |
| `aiRole` | AI 역할 |
| `scenarioSituation` | 시나리오 상황 |
| `scenarioGoal` | 시나리오 목표 |
| `sessionResult` | `SUCCESS` 또는 `FAILURE` |
| `slots` | `slotName`, `description`, `filled` |
| `turns` | `turnId`, `aiQuestion`, `userUtterance` |

동기 피드백은 최대 3회 재시도한다. SSE 피드백은 `summary`, `turnFeedback`, `done`, `error` 이벤트를 프론트로 중계하고, `done` 수신 시 DB 저장을 확정한다.

## Local AI Client

`LocalAiConversationClient`는 외부 AI 서버 없이 테스트와 로컬 개발을 가능하게 한다. 일반 기능 개발에서는 local mode를 사용해 네트워크나 AI 서버 상태 때문에 테스트가 흔들리지 않도록 한다.

## Remote AI Client

`RemoteAiConversationClient`는 Java `HttpClient`와 `WebClient`를 사용한다.

| 기능 | 구현 |
| --- | --- |
| next-question | Java `HttpClient` JSON POST |
| guide | Java `HttpClient` JSON POST |
| feedback | Java `HttpClient` JSON POST |
| feedback stream | `WebClient` SSE stream |

원격 AI 서버 응답이 다음 조건을 만족하지 않으면 백엔드는 실패로 본다.

- next-question 응답에 `filledSlots`와 `turnClassification`이 존재함.
- 진행 중이면 다음 질문과 번역 질문이 존재함.
- feedback 응답에 comprehension score, summary, turn feedback 목록이 존재함.
- feedback stream의 `summary`, `turnFeedback`, `done` 순서와 필수 값이 유효함.

## 운영 주의사항

AI 품질 문제가 있을 때는 백엔드 코드를 먼저 고치기보다 다음을 확인한다.

1. 백엔드가 보낸 payload에 `scenarioSituation`, `aiRole`, slot description, evidencePolicy가 충분한지 확인한다.
2. AI 서버가 `turnClassification`을 어떤 값으로 반환했는지 확인한다.
3. `ANSWER`가 아닌 턴에서 슬롯이 채워졌다고 보이면 BE가 무시했는지 DB를 확인한다.
4. slot evidence가 최신 사용자 발화에 실제로 있는지 확인한다.
5. AI 서버의 next-question과 feedback log를 확인한다.
