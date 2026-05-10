# AI Integration

SayNow Backend는 사용자 음성 파일과 세션 맥락을 AI 서버에 전달하고, AI 서버의 턴 평가와 최종 피드백을 백엔드 도메인에 저장한다.

## AI 연동의 책임 경계

| 영역 | 책임 |
| --- | --- |
| Client | 음성 파일과 턴 메트릭 제출, 다음 질문 표시, 피드백 표시 |
| Backend | 인증, 세션 owner 검증, 시나리오와 slot 정보 제공, AI 응답 검증, DB 저장 |
| AI Server | STT, slot 추출, 다음 질문 생성, 최종 피드백 생성 |

백엔드는 AI 서버가 반환한 `ttsAudio`를 저장하거나 클라이언트 URL로 변환하지 않는다. 현재 MVP는 클라이언트 TTS 방향을 전제로 한다.

## 설정

AI client 설정은 `saynow.ai` 아래에 있다.

| 설정 | 기본값 | 설명 |
| --- | --- | --- |
| `saynow.ai.base-url` | `http://43.202.146.182:8080` | AI 서버 base URL |
| `saynow.ai.client-mode` | local profile은 `local`, prod profile은 `remote` | 사용할 AI client 구현 |
| `saynow.ai.turn-evaluation-path` | `/api/v1/turn-evaluations` | 턴 평가 API path |
| `saynow.ai.session-feedback-path` | `/api/v1/session-feedbacks` | 최종 피드백 API path |

환경 변수로는 다음 이름을 사용한다.

```bash
SAYNOW_AI_BASE_URL=http://43.202.146.182:8080
SAYNOW_AI_CLIENT_MODE=remote
SAYNOW_AI_TURN_EVALUATION_PATH=/api/v1/turn-evaluations
SAYNOW_AI_SESSION_FEEDBACK_PATH=/api/v1/session-feedbacks
```

## 턴 평가 흐름

1. 클라이언트가 `POST /api/v1/sessions/{sessionId}/turns`에 음성 파일과 request JSON을 보낸다.
2. 백엔드는 세션 owner와 세션 상태를 검증한다.
3. 백엔드는 현재 질문, 시나리오 정보, required slot, 기존 filled slot, 턴 메트릭을 AI 서버 payload로 만든다.
4. `RemoteAiPracticeClient`는 AI 서버 `POST /api/v1/turn-evaluations`를 `multipart/form-data`로 호출한다.
5. 백엔드는 transcript, STT confidence, filled slot, 다음 질문, 결과 메시지를 검증한다.
6. 시나리오에 정의된 slot만 `practice_sessions.filled_slots`에 저장한다.
7. 모든 required slot이 채워지면 `SUCCESS`, 최대 follow-up 초과나 AI 실패 판단이면 `FAILURE`, 아니면 `IN_PROGRESS`로 진행한다.

## 최종 피드백 흐름

세션이 `SUCCESS` 또는 `FAILURE`가 되면 백엔드는 AI 서버 `POST /api/v1/session-feedbacks`를 호출한다.

백엔드가 보내는 핵심 정보는 다음과 같다.

- `sessionId`
- `scenario`
- `scenarioResult`
- `filledSlots`
- `turns`

AI 서버 응답은 종합 점수, 요약, 턴별 피드백으로 매핑된다. 백엔드는 응답 구조가 유효하지 않으면 `AI_RESPONSE_INVALID`로 처리한다.

## Local AI Client

`LocalAiPracticeClient`는 외부 AI 서버 없이 테스트와 로컬 개발을 가능하게 한다. 일반 기능 개발에서는 local mode를 사용해 네트워크나 AI 서버 상태 때문에 테스트가 흔들리지 않도록 한다.

## Remote AI Client

`RemoteAiPracticeClient`는 Java `HttpClient`로 multipart 요청을 구성한다. FastAPI multipart 호환성을 위해 HTTP/1.1을 명시한다.

원격 AI 서버 응답이 다음 조건을 만족하지 않으면 백엔드는 실패로 본다.

- transcript가 비어 있지 않음.
- STT confidence가 있으면 0 이상 1 이하.
- scenario status가 존재함.
- filled slot 목록이 존재함.
- 진행 중이면 다음 질문이 존재함.
- 최종 피드백의 턴별 피드백 수가 저장된 턴 수와 일치함.

## 운영 주의사항

운영 profile은 기본적으로 `SAYNOW_AI_CLIENT_MODE`가 없으면 remote mode를 사용한다. AI 서버 장애나 계약 변경은 세션 진행과 피드백 생성에 직접 영향을 준다.

AI 품질 문제가 있을 때는 백엔드 코드를 먼저 고치기보다 다음을 확인한다.

1. 백엔드가 보낸 payload의 scenario와 required slot 정보가 충분한지 확인한다.
2. AI 서버가 slot을 어떤 key와 value로 반환했는지 확인한다.
3. transcript가 정상인지 확인한다.
4. AI 서버의 STT와 slot extraction log를 확인한다.
