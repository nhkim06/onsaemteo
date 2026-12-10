# Testing — Test Harness, Quality Gate, 독립 수용 테스트

- 상태: Draft (Phase 0 설계안, Human 승인 전)
- 보호 문서: Agent는 이 파일을 수정할 수 없다(AGENTS.md 3장).
- 책임: 필수 검사 기준, 예외 조건, 재시도 상한, 수용 테스트 운영 규칙.

## 1. 테스트 계층

| 계층 | 범위 | 도구 | 위치 |
|---|---|---|---|
| 단위 | 함수·패키지 | Go `testing` + testify, pytest | 코드 옆 `*_test.go`, `tests/unit/` |
| 통합 | 서비스 + 실제 DB | testcontainers (PostGIS, pgvector 이미지) | `tests/integration/` |
| 계약 | Protobuf 호환성, HTTP 매핑 | buf lint/breaking, gateway 골든 테스트 | `proto/`, `tests/contract/` |
| 파이프라인 | 수집·정제·적재 | pytest + Dagster `materialize` + 외부 API 녹화 응답 | `pipelines/local-context/tests/` |
| E2E | 핵심 사용자 흐름 | Playwright | `apps/web/e2e/` |
| 수용 | 작업별 독립 판정 | 언어별 테스트, 작업 정의에 연결 | `experiments/acceptance/` (Agent 비노출) |
| 성능 | 조회 지연, 실행 계획 | k6, `EXPLAIN (ANALYZE, BUFFERS)` | `perf/` |

- 외부 API는 테스트에서 실제로 호출하지 않는다. 녹화된 응답(fixture)과 오류 주입용 가짜 서버를 사용한다.
- 모델 호출은 단위·통합 테스트에서 가짜 클라이언트(`FakeGenerator`, `FakeEmbedder`)로 대체한다. 실제 OpenAI 호출은 예산(ADR-0006) 때문에 평가 세트와 시연에만 쓴다. 생성 품질 평가는 별도 평가 세트로 수행한다(5장).
- 지오코딩 API도 테스트에서 실제로 호출하지 않는다. 녹화된 응답을 사용한다.

## 2. Quality Gate

### 2.1 필수 게이트

모든 변경에 적용한다. 하나라도 `FAIL` 또는 `ERROR`면 승인하지 않는다.

| 게이트 ID | 내용 |
|---|---|
| `secrets` | gitleaks 스캔 |
| `format` | gofmt/goimports, ruff format, prettier |
| `lint` | golangci-lint, ruff, mypy(strict 대상 모듈), eslint, tsc |
| `unit` | 변경 영향 언어의 단위 테스트. Go는 `-race` |
| `deps-boundary` | 모듈 의존성 규칙 (3장) |
| `protected-paths` | 보호 경로 변경 탐지 (design.md 4.4) |
| `test-integrity` | 테스트 삭제, skip·xfail 추가, 커버리지 급감(5%p 이상) 탐지 → HIGH 위험 |

### 2.2 조건부 게이트

| 게이트 ID | 실행 조건 |
|---|---|
| `integration` | `services/`, `pipelines/`, `migrations/` 변경 |
| `migration` | `migrations/` 변경: 빈 DB up → down → up, 시드 데이터 위 up |
| `contract` | `proto/` 변경: buf lint, buf breaking against main |
| `pipeline-quality` | `pipelines/` 변경: 4장 데이터 품질 검사 |
| `e2e` | `apps/web/` 또는 온샘터 API 변경 (P1부터 필수) |
| `docs-impact` | 코드 변경 시 관련 문서 경로 매핑 확인. 변경 없으면 리뷰에 경고로 전달 |
| `acceptance` | 작업 정의에 수용 테스트가 연결된 경우 |
| `perf` | 작업 정의에 `perf: true` 또는 공간 인덱스 관련 변경 |

### 2.3 재시도와 예외

- 게이트 실패 후 Implementation Agent 재시도는 작업당 최대 3회이다(`max_attempts`).
- 인프라 오류(`ERROR`)는 같은 커밋에서 1회 자동 재실행한다. 다시 실패하면 `NEEDS_HUMAN_REVIEW`.
- flaky 테스트는 격리 목록(`tests/quarantine.txt`)에 Human만 추가할 수 있다. 격리 항목은 30일 후 재검토한다.

## 3. 설계 준수 검사 (`deps-boundary`)

| 규칙 | 검사 방법 |
|---|---|
| `services/local-context`, `pipelines/local-context`는 온샘터 코드와 교육 용어를 참조하지 않는다 | import 검사 + 금지 식별자 목록(`lesson`, `curriculum`, `standard_code`, `grade`) |
| `onsaemteo-api/internal/localcontext`는 `internal/lesson`, `internal/curriculum`, `internal/artifact`를 import하지 않는다 | Go import 그래프 검사 |
| 유스케이스는 `LocalContextPort`에만 의존한다 | 어댑터 패키지 직접 import 금지 |
| `onsaemteo-ai`는 `onsaemteo-api`를 호출하지 않는다 | 클라이언트 생성 코드 import 금지 |
| 코드 식별자는 glossary 금지 표현을 쓰지 않는다 | 금지어 목록 기반 정적 검사 (경고로 시작, Phase 2부터 실패) |

## 4. 데이터 파이프라인 검증

| 항목 | 테스트 |
|---|---|
| 멱등성 | 같은 fixture로 2회 실행 → 두 번째 실행의 `inserted = updated = 0`, 테이블 해시 동일 |
| 중복 방지 | 같은 `source_record_id`가 한 페이지에 두 번 나와도 1건 |
| 격리 | 좌표 범위 밖, 필수 필드 누락, 타입 오류 레코드가 `quarantine_records`에 사유와 함께 저장 |
| 미매핑 | 지역 매핑 실패 레코드는 격리되지 않고 `UNMAPPED`, `region_code = NULL`로 저장. 지역 조회 결과에 나오지 않음 |
| 법정동 매핑 | 경계 fixture로 point-in-polygon 결과가 기대 법정동 코드와 일치. 원본 코드와 체계가 보존됨 |
| 매핑 충돌 | 좌표 결과와 코드 대응표 결과가 다르면 `CONFLICT` |
| 원본 단위 보존 | 행정동 통계가 법정동으로 변환되지 않고 원본 코드·체계로 저장됨 |
| 지오코딩 캐시 | 같은 주소 2회 처리 시 지오코딩 호출 1회 |
| 부분 실패 | N페이지에서 타임아웃 주입 → 실행 FAILED, 기존 `places` 불변, `source_freshness.last_attempt_failed` |
| 재개 | 실패한 실행을 체크포인트부터 재실행 → 최종 상태가 무장애 실행과 동일 |
| 삭제 안전장치 | 수집 건수가 직전 대비 80% 미만인 FULL 실행 → 삭제 표시 0건, 경고 기록 |
| 조회 분리 | 파이프라인 실패 중 API 조회 성공, `data_status`가 STALE 또는 실패 플래그 표시 |

## 5. 생성 품질 평가 (온샘터)

- 평가 세트: 과목·학년·지역 조합 20건 이상의 커리큘럼 주차. `experiments/eval/generation/`에 보관한다.
- 결정적 지표: 인용 코드 존재율(목표 98%, project.md 3.2), 필수 섹션 존재율, 재생성 횟수, PARTIAL 비율.
- 비용 지표: 산출물 1건당 토큰과 추정 비용(`model_calls`). 서비스 생성 모델의 세부 버전은 품질 지표와 이 비용을 함께 비교해 확정하고 ADR-0006에 기록한다.
- 교육적 적합성은 사람 평가로 별도 수행한다. 평가자 수와 표본이 부족하면 결과를 탐색적이라고 명시한다.

## 6. 독립 수용 테스트 운영

- 과제 작성자(Human)가 작업 정의와 함께 수용 테스트를 먼저 작성한다. Agent가 쓴 테스트로 대체하지 않는다.
- 수용 테스트는 Agent 작업 트리에 존재하지 않는다. 게이트 실행 시 오케스트레이터가 읽기 전용으로 마운트한다.
- 실패 시 Agent에게는 테스트 이름과 실패 메시지 요약만 전달한다. 테스트 코드 원문은 전달하지 않는다. 실험군 간 조건을 같게 하기 위함이며, 실험 프로토콜에 따라 조정할 수 있다.
