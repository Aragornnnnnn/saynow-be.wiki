# Contributing

이 페이지는 SayNow Backend에 변경을 넣을 때 지켜야 할 기준을 정리한다.

## 기본 원칙

- 작업 전 관련 파일을 먼저 읽고 기존 구조와 패턴을 따른다.
- 요청 범위를 벗어난 refactoring, formatting, dependency 추가는 하지 않는다.
- 사용자가 만든 변경사항은 되돌리지 않는다.
- API JSON 필드는 camelCase를 사용한다.
- DB column은 snake_case를 사용한다.
- schema 변경은 Flyway migration으로 관리한다.
- 운영 secret은 코드, 문서, 로그, PR 본문에 포함하지 않는다.

## 브랜치와 커밋

브랜치명이 `{type}/{number}` 형태라면 커밋 메시지는 다음 형식을 사용한다.

```text
{number} {commitType}: {한글 메시지}
```

예시는 다음과 같다.

```text
3 feat: 소셜 로그인 토큰 API 추가
6 feat: 시나리오 목록 설명 반환 추가
```

## PR 작성

PR 작성 전 `.github/PULL_REQUEST_TEMPLATE.md`를 확인한다. PR에는 다음 내용을 포함한다.

- 무엇을 변경했는지.
- 왜 변경했는지.
- 변경 유형.
- 주요 변경 사항.
- 실제 검증 명령과 결과.
- API, DB, 설정, 배포 영향.
- 사용자 또는 운영 영향.
- 리뷰 포인트.

리뷰 코멘트 우선순위는 `[p1]`부터 `[p5]`를 사용한다.

| 우선순위 | 의미 |
| --- | --- |
| `[p1]` | 머지 전 반드시 수정해야 하는 blocker |
| `[p2]` | 이번 PR에서 수정하는 것이 원칙인 문제 |
| `[p3]` | 수정하면 좋지만 후속 이슈로 분리 가능한 제안 |
| `[p4]` | 사소한 nit |
| `[p5]` | 질문 또는 참고 정보 |

## 테스트 기준

구현 변경 후 기본 검증은 다음 명령이다.

```bash
./gradlew test
```

변경 범위가 좁으면 관련 테스트를 먼저 실행하고, 마지막에 전체 테스트를 실행한다.

예시는 다음과 같다.

```bash
./gradlew test --tests com.saynow.auth.SocialAuthApiIntegrationTest
./gradlew test --tests com.saynow.scenario.ScenarioFlowIntegrationTest
./gradlew test --tests com.saynow.session.infrastructure.ai.RemoteAiConversationClientTest
./gradlew test
```

문서만 바꾼 경우에도 코드 변경 여부와 구현 영향 여부를 확인한다.

## API 변경 시 확인할 것

- Controller path와 method가 의도한 계약과 일치하는지 확인한다.
- DTO 필드명이 camelCase인지 확인한다.
- `ApiResponse<T>` envelope가 유지되는지 확인한다.
- Swagger UI와 OpenAPI 테스트가 맞는지 확인한다.
- 인증 필요 여부가 `AuthSecurityConfig`에 반영됐는지 확인한다.
- 통합 테스트를 추가하거나 수정한다.

## DB 변경 시 확인할 것

- 새 Flyway migration을 추가한다.
- 기존 migration 수정은 피한다.
- PostgreSQL 기준 타입을 사용한다.
- JPA entity와 column mapping을 맞춘다.
- 운영 데이터 영향과 rollback 고려사항을 PR에 적는다.

## 배포 변경 시 확인할 것

- GitHub Actions workflow 문법을 확인한다.
- 새 환경 변수나 secret이 필요하면 README, Wiki, PR에 구조만 문서화한다.
- 실제 secret 값은 문서화하지 않는다.
- SSM Parameter Store, IAM 권한, EC2 systemd 영향 범위를 적는다.
- 배포 후 health check와 log 확인 방법을 적는다.
