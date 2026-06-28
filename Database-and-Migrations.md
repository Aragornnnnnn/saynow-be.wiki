# Database and Migrations

SayNow Backend는 PostgreSQL 기준으로 schema를 설계하고 Flyway로 migration을 관리한다. 테스트는 H2 PostgreSQL 모드로 돌린다. 운영 schema 생성을 Hibernate 자동 생성에 맡기지 않는다.

## 기본 원칙

- 운영 DB 기준은 PostgreSQL이다.
- 새 schema 변경은 `src/main/resources/db/migration` 아래 Flyway migration으로 추가한다.
- 이미 배포됐을 수 있는 migration은 수정하지 않는다.
- secret, DB password, Supabase 연결 정보는 migration과 문서에 기록하지 않는다.
- 배포 후에는 `flyway_schema_history`와 실제 대상 테이블을 같이 확인한다.
- prod 전용 실험 또는 운영 seed 교체는 migration이 아니라 one-off SQL로 처리할 수 있다. 이 경우 Wiki에 migration seed와 운영 DB 데이터 차이를 남긴다.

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
| `V9__add_session_turn_target_slot.sql` | 세션 턴 target slot 참조 추가 |
| `V10__third_mvp_free_talk_schema.sql` | 3차 MVP 고정 질문 schema로 전환 |
| `V11__simplify_turn_feedback_contract.sql` | 턴별 피드백 컬럼 정리 |
| `V12__update_session_feedback_score_breakdown_contract.sql` | 세션 점수 세부 항목과 `highlight_message` 계약 반영 |
| `V13__update_free_talk_scenario_questions.sql` | Free Talk 질문 seed 보정 |
| `V14__create_app_versions.sql` | 앱 버전 정책 테이블 생성 |
| `V15__drop_app_version_store_url.sql` | 앱 버전 응답에서 store URL 제거 |
| `V16__add_ai_inner_thought_contract.sql` | `innerThought`, `counterpartRole`, 개선 표현/이유 분리 컬럼 추가 |
| `V17__replace_free_talk_with_roommate_scenarios.sql` | 룸메이트 중심 seed로 교체 |
| `V18__ensure_roommate_class_travel_categories.sql` | 룸메이트, 수업, 여행 카테고리 보정 |

현재 repository의 최신 migration은 `V18`이다.

## prod 운영 seed

2026-06-27 기준 prod DB는 migration seed와 다르다. 미국인 대상 한국어 회화 서비스 검증을 위해 prod DB에만 one-off SQL로 `Korean Social` 카테고리와 3개 시나리오를 적용했다.

| ID | 제목 | 질문 수 |
| --- | --- | --- |
| 1 | `Video Call Fan Signing Event` | 4 |
| 2 | `One-on-One Chat with a Fellow Fan` | 4 |
| 3 | `First Date with a Korean Person` | 4 |

질문 저장 방향.

| 컬럼 | 의미 |
| --- | --- |
| `question_en` | 현재 prod에서는 한국어 질문. BE 응답의 `aiQuestion`, 최종 피드백의 `originalQuestion`으로 사용 |
| `question_ko` | 현재 prod에서는 영어 번역. BE 응답의 `translatedQuestion`으로 사용 |

이 방향은 컬럼명보다 현재 런타임 매핑을 우선한 것이다. 컬럼명을 바꾸려면 별도 migration과 DTO 영향 검토가 필요하다.

## schema 요약

### Auth

| 테이블 | 설명 |
| --- | --- |
| `users` | SayNow 사용자. provider, sub, email, nickname, 탈퇴 시각 저장 |
| `refresh_tokens` | refresh token hash, 만료 시각, 폐기 시각 저장 |

### Scenario

| 테이블 | 설명 |
| --- | --- |
| `categories` | 카테고리 이름, 정렬 순서, 잠금 상태 |
| `scenarios` | 시나리오 제목, briefing, conversationGoal, 상대 역할, 총 질문 수, 잠금 상태 |
| `scenario_questions` | 시나리오별 고정 질문 4개 |
| `user_scenario_progress` | 사용자별 시나리오 완료 여부 |

현재 핵심 흐름에서는 `scenario_slots`와 `session_slot_statuses`를 사용하지 않는다.

### Session

| 테이블 | 설명 |
| --- | --- |
| `sessions` | 사용자별 세션. `IN_PROGRESS`, `COMPLETED`, `ABANDONED` 상태 저장 |
| `session_turns` | 턴별 AI 질문, 번역문, 사용자 발화, 고정 질문 참조, 속마음 저장 |

네 번째 사용자 발화 뒤 AI 종료 멘트는 `session_turns.sequence=5`로 저장된다. 최종 피드백 대상은 사용자 발화가 있는 4개 턴이다.

### Feedback

| 테이블 | 설명 |
| --- | --- |
| `session_feedbacks` | 세션 단위 점수, 세부 점수, 후킹 메시지 |
| `turn_feedbacks` | 턴별 피드백 타입, 비유, 긍정 피드백, 상세 설명, 개선 표현, 개선 이유, benchmark 메시지 |

현재 `turn_feedbacks`의 핵심 컬럼.

| 컬럼 | 설명 |
| --- | --- |
| `feedback_type` | `GOOD` 또는 `NEEDS_IMPROVEMENT` |
| `korean_analogy` | 사용자 발화가 어떻게 들리는지 설명 |
| `positive_feedback` | 개선 케이스에서 먼저 짚어주는 장점 |
| `feedback_detail` | GOOD 케이스의 상세 설명 |
| `correction_expression` | 개선 케이스의 추천 표현 |
| `correction_reason` | 개선 표현을 추천하는 이유 |
| `benchmark_message` | 한국인 대상 모드의 GOOD benchmark 문구. 미국인 대상 prod에서는 `null` 기대 |

이전 컬럼인 `native_level_label`, `summary`, `better_expression`, `correction_point`, `plus_one_expression`, `praise_summary`, `praise_reason` 계열은 현재 계약에서 쓰지 않는다.

### App Version

| 테이블 | 설명 |
| --- | --- |
| `app_versions` | 플랫폼별 최신 빌드와 최소 지원 빌드 기준 업데이트 정책 |

### NPS

| 테이블 | 설명 |
| --- | --- |
| `session_nps_responses` | 완료 세션에 대한 사용자별 1~5점 평가와 사유 |

`session_nps_responses`에는 `(user_id, session_id)` unique 제약이 있다. 같은 사용자는 같은 세션을 한 번만 평가할 수 있다.

## 시간대 기준

DB 시간 필드는 `TIMESTAMP(6)`와 Java `LocalDateTime`을 유지한다. 애플리케이션 기본 시간대, JPA auditing provider, PostgreSQL connection session timezone은 `Asia/Seoul` 기준으로 맞춘다.

주요 설정.

| 설정 | 기본값 |
| --- | --- |
| `saynow.time.zone` | `Asia/Seoul` |
| `SAYNOW_TIME_ZONE` | `Asia/Seoul` |
| Hikari `connection-init-sql` | `SET TIME ZONE 'Asia/Seoul'` |
| Hibernate `hibernate.jdbc.time_zone` | `Asia/Seoul` |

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
    c.id AS category_id,
    c.name AS category_name,
    c.display_order AS category_order,
    c.locked AS category_locked,
    s.id AS scenario_id,
    s.title,
    s.display_order AS scenario_order,
    s.total_question_count,
    s.locked AS scenario_locked,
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
SELECT column_name, is_nullable, data_type
FROM information_schema.columns
WHERE table_name IN ('session_feedbacks', 'turn_feedbacks')
ORDER BY table_name, ordinal_position;
```

DB 세션 시간대 확인.

```sql
SHOW TIME ZONE;
```
