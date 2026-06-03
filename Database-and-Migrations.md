# Database and Migrations

SayNow Backend는 PostgreSQL 기준으로 schema를 설계하고 Flyway로 migration을 관리한다. 테스트는 H2 PostgreSQL 모드로 돌린다. 운영 schema 생성을 Hibernate 자동 생성에 맡기지 않는다.

## 기본 원칙

- 운영 DB 기준은 PostgreSQL이다.
- 새 schema 변경은 `src/main/resources/db/migration` 아래 Flyway migration으로 추가한다.
- 이미 배포됐을 수 있는 migration은 수정하지 않는다.
- secret, DB password, Supabase 연결 정보는 migration과 문서에 기록하지 않는다.
- 배포 후에는 `flyway_schema_history`와 실제 대상 테이블을 같이 확인한다.

## Migration 목록

| 파일 | 역할 |
| --- | --- |
| `V1__init.sql` | 2차 MVP 초기 schema와 기본 seed 생성 |
| `V2__add_scenario_situation.sql` | 기존 시나리오 상황 설명 추가 |
| `V3__seed_airport_scenarios.sql` | Airport 시나리오 seed 추가 |
| `V4__add_scenario_ai_role.sql` | 시나리오별 AI 역할 추가 |
| `V5__add_scenario_slot_description.sql` | 슬롯 설명 추가 |
| `V6__create_session_nps_responses.sql` | 세션 NPS 평가 테이블 생성 |
| `V7__add_scenario_slot_evidence_policy.sql` | 슬롯 evidencePolicy 추가 |
| `V8__update_transfer_slot_evidence_policy_hints.sql` | 환승편 슬롯 힌트 보정 |
| `V10__third_mvp_free_talk_schema.sql` | 3차 MVP Free Talk schema로 전환 |
| `V11__simplify_turn_feedback_contract.sql` | 새 피드백 API 계약에 맞춰 턴별 피드백 컬럼 정리 |

`V9`는 현재 repository에 없다. 따라서 최신 migration은 `V11`이다.

## 3차 MVP schema 요약

### Auth

| 테이블 | 설명 |
| --- | --- |
| `users` | SayNow 사용자. provider, sub, email, nickname, 탈퇴 시각 저장 |
| `refresh_tokens` | refresh token hash, 만료 시각, 폐기 시각 저장 |

### Scenario

| 테이블 | 설명 |
| --- | --- |
| `categories` | Free Talk, Airport, Hotel, Restaurant 카테고리 |
| `scenarios` | 시나리오 제목, briefing, conversationGoal, 총 질문 수, 잠금 상태 |
| `scenario_questions` | 시나리오별 고정 질문 4개 |
| `user_scenario_progress` | 사용자별 시나리오 완료 여부 |

3차 MVP에서는 `scenario_slots`와 `session_slot_statuses`를 사용하지 않는다. `V10`에서 두 테이블은 제거됐다.

### Session

| 테이블 | 설명 |
| --- | --- |
| `sessions` | 사용자별 세션. `IN_PROGRESS`, `COMPLETED`, `ABANDONED` 상태 저장 |
| `session_turns` | 턴별 AI 질문, 번역문, 사용자 발화, 고정 질문 참조 |

세션은 4개 질문에 모두 답하면 피드백 생성 가능 상태가 된다. 최종 피드백 저장 뒤 `sessions.status=COMPLETED`가 된다.

### Feedback

| 테이블 | 설명 |
| --- | --- |
| `session_feedbacks` | 세션 단위 네이티브성 점수, 라벨, 총평 |
| `turn_feedbacks` | 턴별 피드백 타입, 한국어 비유, 상세 설명, 더 나은 표현 |

`V11` 이후 `turn_feedbacks`는 다음 핵심 컬럼을 쓴다.

| 컬럼 | 설명 |
| --- | --- |
| `feedback_type` | `GOOD` 또는 `NEEDS_IMPROVEMENT` |
| `korean_analogy` | 사용자 발화가 한국어로 어떻게 들리는지 설명 |
| `feedback_detail` | 잘한 이유 또는 고쳐야 할 이유 |
| `better_expression` | 개선 표현. 필요할 때만 값이 있다 |

이전 컬럼인 `correction_point`, `correction_reason`, `plus_one_expression`, `praise_summary`, `praise_reason`은 `V11`에서 제거됐다.

### NPS

| 테이블 | 설명 |
| --- | --- |
| `session_nps_responses` | 완료 세션에 대한 사용자별 1~5점 평가와 사유 |

`session_nps_responses`에는 `(user_id, session_id)` unique 제약이 있다. 같은 사용자는 같은 세션을 한 번만 평가할 수 있다.

## 배포 후 확인 SQL

최신 Flyway version 확인.

```sql
SELECT version, description, success, installed_on
FROM flyway_schema_history
ORDER BY installed_rank DESC
LIMIT 5;
```

현재 시나리오와 고정 질문 확인.

```sql
SELECT
    c.name AS category_name,
    s.id AS scenario_id,
    s.title,
    s.total_question_count,
    s.locked,
    q.sequence,
    q.question_en,
    q.question_ko
FROM categories c
JOIN scenarios s ON s.category_id = c.id
LEFT JOIN scenario_questions q ON q.scenario_id = s.id
ORDER BY c.display_order, s.display_order, q.sequence;
```

피드백 컬럼이 새 계약으로 정리됐는지 확인.

```sql
SELECT column_name
FROM information_schema.columns
WHERE table_name = 'turn_feedbacks'
ORDER BY ordinal_position;
```
