# Design — 기능 및 워크플로우 상세 설계

- 상태: Draft (Phase 0 설계안, Human 승인 전)
- 상위 문서: [project.md](project.md), [architecture.md](architecture.md)
- 책임: 기능 설계, 비즈니스 규칙, Agent Workflow, MCP 및 파이프라인의 상세 동작.
- 용어는 [glossary.md](glossary.md)를 따른다. 테이블·필드는 [schema.md](schema.md), 메시지는 [api.md](api.md)를 참조한다.

---

## 1. 설계 원칙

1. **원본 불변:** 교안 내용은 불변 리비전으로 저장한다. Fork는 특정 리비전을 참조하므로 원본 수정이 복제본에 영향을 주지 않고, 그 반대도 마찬가지다.
2. **근거 우선:** 생성 결과의 모든 성취기준 인용은 DB에 존재하는 코드여야 한다. 검증되지 않은 인용은 "근거 부족"으로 표시하고 숨기지 않는다.
3. **조회와 수집의 분리:** 지역 데이터 조회는 외부 API를 실시간 호출하지 않는다.
4. **강제는 코드로:** Agent 워크플로우의 필수 절차는 오케스트레이터와 CI가 강제한다. 프롬프트 지시만으로 보장하지 않는다.
5. **작게 시작:** P0는 소수 주차, 한두 개 데이터 출처, 파일·키워드 기반 메모리 검색으로 시작한다.

---

## 2. 온샘터 AI

### 2.1 교안, 리비전, Fork (OS-01)

```mermaid
erDiagram
    LESSON_PLAN ||--o{ LESSON_PLAN_REVISION : has
    LESSON_PLAN_REVISION ||--o{ LESSON_PLAN : "forked from"
    LESSON_PLAN ||--o| CURRICULUM : "current"
```

- `LessonPlan`은 소유자와 메타데이터(과목, 학년, 지역, 공개 범위)를 가진 컨테이너이다.
- `LessonPlanRevision`은 내용(JSON 문서)의 불변 스냅샷이다. 저장할 때마다 `revision_no`가 증가한다.
- **Fork 규칙**
  - Fork는 `PUBLIC` 교안의 특정 리비전을 대상으로 한다. 지정하지 않으면 최신 리비전이다.
  - 새 `LessonPlan`을 만들고 `forked_from_revision_id`를 기록한다. 원본 리비전 내용을 복사해 새 교안의 첫 리비전으로 만든다.
  - 검증 상태는 승계하지 않는다. 새 교안의 `verification_status`는 항상 `UNVERIFIED`로 시작한다(OS-08).
  - 원본이 삭제되어도 복제본은 유지된다. 원본 참조는 `ORIGIN_UNAVAILABLE`로 표시한다(soft delete).
- **검색:** 과목 코드, 학년, 지역 코드, 키워드(제목·요약 전문 검색)로 필터링한다. 정렬은 최신순과 Fork 수 순을 지원한다.
- **계보 조회:** 한 교안의 조상 체인과 직접 자식 목록을 반환한다. 깊은 트리 전체는 P1로 둔다.
- **결정 근거:** [ADR-0009](docs/adr/0009-lesson-plan-revisions.md). 저장·업로드된 리비전은 수정할 수 없다.
- **향후 개선 (범위 외):** GitHub처럼 버전 관리를 제공해 저장 후에도 수정 가능한 흐름을 지원한다. 리비전 비교, 되돌리기, 원본의 새 리비전 반영 제안 등이다. 이 기능도 기존 리비전을 바꾸지 않고 새 리비전을 만드는 방식으로 구현한다.

### 2.2 커리큘럼 빌더 (OS-02)

- 입력: 학생 수준(`BASIC`/`STANDARD`/`ADVANCED`), 총 차시, 주당 차시, 주차 수, 지역 코드, 평가 주차 목록.
- 출력: 주차별 계획(`CurriculumWeek`): 주제, 학습 목표, 연결 성취기준 코드, 지역 맥락 참조, 평가 주차 여부.
- 상태: `DRAFT` → `CONFIRMED`. 확정된 커리큘럼만 산출물 생성(OS-05)의 입력이 된다.
- 확정 후 수정하려면 새 DRAFT 버전을 만든다. 이미 생성된 산출물은 확정 당시 커리큘럼 버전을 참조한다.
- 편집 UI는 dnd-kit으로 주차 순서를 바꾼다. 서버는 `week_no` 전체 재배열 요청을 하나의 트랜잭션으로 처리한다.
- AI 채팅으로 블록을 수정하는 기능(해커톤 원안 5쪽)은 P1로 둔다. 채팅 결과는 바로 저장하지 않고 변경 제안으로 보여준 뒤 교사가 적용한다.

### 2.3 성취기준 RAG (OS-03)

| 단계 | 동작 |
|---|---|
| 적재 | 2022 개정 교육과정 성취기준을 `achievement_standards`에 코드 단위로 적재한다. 해설·적용 시 고려사항은 청크로 나누어 `standard_chunks`에 임베딩과 함께 저장한다 |
| 검색 | Hybrid: (1) 코드 정확 일치, (2) 과목·학년군 필터 + 벡터 유사도, (3) 키워드(tsvector). 점수를 합산해 상위 k개 반환 |
| 인용 | 생성 결과의 인용은 `{standard_code, chunk_id}` 쌍으로 저장한다 |
| 검증 | 인용 코드가 `achievement_standards`에 존재하는지 **결정적으로** 검사한다. 존재하지 않으면 `INVALID_CITATION`. 존재하지만 내용 연관성이 낮으면 검증자 역할이 `WEAK_SUPPORT`로 표시 |

- 임베딩은 OpenAI `text-embedding-3-small`, 1536차원이다([ADR-0006](docs/adr/0006-agent-runtime-and-models.md)). 청크마다 `embed_model`을 저장해 모델 교체 시 재임베딩 대상을 찾는다.
- 성취기준 원문 출처와 이용 조건은 적재 전 확인한다. 적재 스크립트는 원문 버전과 적재 시각을 기록한다.
- 코드 존재 여부(결정적 검사)와 교육적 적합성(사람 평가)은 별도 지표로 보고한다(project.md 3.2).

### 2.4 지역 맞춤화 (OS-04)

- 생성 파이프라인의 큐레이터 역할이 `LocalContextPort`로 지역 장소·통계를 조회한다.
- 조회 조건: 교안 지역 코드, 과목별 카테고리 매핑(예: 사회 → 문화유산·관광지, 과학 → 자연 명소), 필요 시 학교 좌표 반경.
- 생성 결과에 사용된 지역 데이터는 `local_context_refs`에 `{source_id, source_record_id, name, as_of}`로 기록한다. 교사가 출처를 확인할 수 있게 하기 위함이다.
- 응답의 `data_status`가 `STALE`이면 UI에 기준 시점을 함께 표시한다. `NO_DATA`이면 지역 맞춤 섹션을 생략하고 그 사실을 표시한다. 지역 정보를 지어내지 않는다.

### 2.5 산출물 생성 파이프라인 (OS-05, OS-06)

생성 단위는 **주차 × 산출물 종류**이다. 하나의 생성 작업은 여러 섹션으로 구성된다.

| 역할 | 입력 | 출력 | 비고 |
|---|---|---|---|
| 큐레이터 | 확정 커리큘럼 주차, 원본 교안 리비전 | 근거 묶음: 성취기준 후보, 지역 데이터, 원본 교안 발췌 | 검색만 수행, 생성하지 않음 |
| 설계자 | 근거 묶음, 산출물 종류 | 섹션 개요: 섹션 키, 목적, 사용할 근거 ID | 근거 ID 밖의 인용 금지 |
| 생성자 | 섹션 개요, 근거 묶음 | 섹션 본문 + 인용 목록 | 섹션 단위 생성 |
| 검증자 | 섹션 본문, 근거 묶음 | 섹션별 판정: `PASS`/`FAIL` + 사유 | 결정적 검사 후 LLM 검사 |

**검증 순서**

1. 결정적 검사: 인용 코드 존재, 근거 묶음 내 ID만 사용, 필수 섹션 존재, 금지어·개인정보 패턴, 분량 범위.
2. LLM 검사: 본문 주장과 인용 근거의 연관성, 학생 수준·차시 조건 충족 여부.
3. `FAIL` 섹션만 생성자에게 재생성을 요청한다. 섹션당 최대 2회이다([ADR-0004](docs/adr/0004-generation-job-queue.md), TUN-06). 작업당 최대 재생성 섹션 수는 설정값으로 둔다.
4. 한도를 넘으면 해당 섹션을 `NEEDS_TEACHER_REVIEW`로 두고 작업은 `PARTIAL`로 끝낸다. 실패를 숨기지 않는다.

- 산출물 종류: `LESSON_GUIDE`(지도안), `WORKBOOK`(워크북), `RUBRIC`(평가 주차 전용 루브릭).
- 산출물 내용은 섹션 배열의 JSON 문서이다. 섹션은 `key`, `title`, `body`(Markdown), `citations`, `verification`을 갖는다.
- 교사가 편집한 섹션은 `edited_by_teacher = true`로 표시한다. 재생성 대상에서 제외한다.

### 2.6 안전 및 개인정보

- 입력 필터: 모델 호출 직전 정규식과 규칙으로 주민등록번호, 전화번호, 이메일, 학생 실명 목록 패턴을 탐지한다. 탐지되면 호출을 중단하고 사용자에게 수정을 요청한다.
- 교안 내용에 학생 개인식별정보 필드를 두지 않는다. 자유 텍스트 입력에만 필터를 적용한다.
- 모델 호출 로그(`model_calls`)에는 모델명, 프롬프트 해시, 토큰 수, 추정 비용, 지연, 결과 상태만 남긴다. 프롬프트 원문은 저장하지 않는다.

### 2.6.1 모델 추상화와 비용 관리

[ADR-0006](docs/adr/0006-agent-runtime-and-models.md)에 따라 서비스 AI는 OpenAI API를 사용한다.

| 인터페이스 | 용도 | 초기 어댑터 |
|---|---|---|
| `TextGenerator` | 교안 생성·편집·요약, 생성 파이프라인 4역할 | OpenAI 생성 모델 (세부 버전은 비교 후 확정) |
| `Embedder` | 성취기준 청크와 검색어 임베딩 | OpenAI `text-embedding-3-small`, 1536차원 |
| (테스트용) `FakeGenerator`, `FakeEmbedder` | 단위·통합 테스트, 로컬 개발 기본값 | 결정적 응답 |

- 도메인 코드는 인터페이스에만 의존한다. 모델·제공자는 설정으로 선택한다.
- 잔액이 $14로 제한되어 있으므로 실제 호출은 평가 세트 실행과 시연에 한정한다.
- 누적 비용이 상한(TUN-18)에 도달하면 새 생성 요청을 `FAILED_PRECONDITION`으로 거절하고 화면에 알린다.
- 서비스 AI 비용은 `onsaemteo.model_calls`에, 개발 Agent 비용은 `memory.agent_runs`에 따로 집계한다.

### 2.7 교사 인증 및 검증 배지 (OS-08, P1)

- P0에서는 시드된 테스트 사용자로 로그인한다. 인증 기능이 없다는 사실을 화면에 표시한다.
- P1: 학교 이메일 도메인 허용 목록과 이메일 인증 링크로 `teacher_verified_at`을 기록한다.
- 검증 배지는 **리비전 단위**이다. 인증된 교사가 특정 리비전을 검토 완료로 표시하면 `teacher_reviews`에 기록한다. 이후 리비전이 바뀌면 배지는 "이전 리비전 검증됨"으로 표시한다.
- 상태 구분: `AI_DRAFT`(AI 생성, 미검토) / `UNVERIFIED`(사람 작성 또는 편집, 미검토) / `TEACHER_VERIFIED`(현재 리비전 검증됨).

### 2.8 생성 작업 상태 (OS-07)

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> RUNNING: 워커 획득
    RUNNING --> SUCCEEDED
    RUNNING --> PARTIAL: 일부 섹션 검토 필요
    RUNNING --> FAILED: 복구 불가 오류
    RUNNING --> QUEUED: 일시 오류, attempt < max
    QUEUED --> CANCELED: 사용자 취소
    FAILED --> QUEUED: 사용자 재시도
```

- 워커는 `locked_until`을 주기적으로 연장한다. 만료된 RUNNING 작업은 다른 워커가 다시 획득한다.
- `progress`는 완료 섹션 수 / 전체 섹션 수로 계산한다. 단계명(`stage`)을 함께 저장한다.
- 동일 대상에 대한 중복 생성 요청은 `idempotency_key`로 막는다.

### 2.9 신규 교안 AI 인터뷰 (OS-09, P1)

- 고정 질문 세트(과목, 학년, 차시, 목표, 지역, 학생 수준)를 순서대로 묻는 대화형 폼으로 시작한다.
- 답변이 모이면 2.5의 파이프라인을 "원본 교안 없음" 모드로 실행해 초안을 만든다.

---

## 3. Local Context

### 3.1 데이터 유형

| 유형 | 설명 | 위치 정보 |
|---|---|---|
| `Region` | 법정동 행정구역(시도, 시군구, 읍면동, 리). 계층 구조 | 법정동 경계 폴리곤, 대표점 |
| `Place` | 관광지, 문화유산 등 좌표를 가질 수 있는 개체 | 점 좌표. 원본 또는 지오코딩. 없으면 NULL |
| `RegionStatistic` | 지역 단위 통계 지표 값 | 없음. 원본 지역 단위(예: 행정동)를 그대로 보존 |

장소와 통계는 다른 테이블, 다른 API로 관리한다(LC-01).

### 3.2 지역 코드 체계 (LC-02)

결정 근거: [ADR-0008](docs/adr/0008-region-code-system.md).

- 내부 표준은 행정안전부 **10자리 법정동 코드**이다. 시도 2 + 시군구 3 + 읍면동 3 + 리 2 자리로 구성된다.
- 상위 지역은 코드를 잘라서 얻는다. 예: 시도는 앞 2자리 + `00000000`, 시군구는 앞 5자리 + `00000`.
- 좌표계는 WGS84(EPSG:4326)로 통일한다.
- 법정동 경계는 국토교통부 공공데이터를 `regions.boundary`에 적재한다.
- 원본 지역 코드와 코드 체계는 레코드에 함께 보존한다(`source_region_code`, `source_region_scheme`).

**레코드 지역 매핑 순서**

| 순서 | 조건 | 방법 | `region_mapping_method` |
|---|---|---|---|
| 1 | 원본 좌표 있음 | 법정동 경계에 대한 point-in-polygon (`ST_Contains`) | `BOUNDARY` |
| 2 | 좌표 없음, 주소 있음 | 지오코딩 API로 좌표를 얻고(`coord_source = GEOCODED`) 1 수행 | `GEOCODE_BOUNDARY` |
| 3 | 공식 대응표가 있는 원본 코드 | `region_code_mappings` 대응표 조회 | `CODE_TABLE` |
| 4 | 위 모두 실패 | 지역을 지정하지 않음 | — (`UNMAPPED`) |

- 1과 3의 결과가 다르면 `region_mapping_status = CONFLICT`로 두고 검토 대상으로 표시한다.
- 이름 유사도만으로 자동 매핑하지 않는다.
- **미매핑 레코드는 버리지도 격리하지도 않는다.** `region_mapping_status = UNMAPPED`, `region_code = NULL`로 저장한다. 지역 조회 결과에는 나오지 않고, 원본 정보와 함께 관리 화면·지표로 추적한다.
- **원본 단위 존중:** 행정동 단위 통계처럼 원본 단위가 의미를 갖는 데이터는 법정동으로 변환하지 않는다. 원본 코드와 체계를 그대로 저장하고, 필요한 경우 참조용 상위 법정동(시군구)만 연결한다.
- 지오코딩 결과는 캐시해 같은 주소를 다시 호출하지 않는다. 지오코딩 호출도 외부 호출 횟수·할당량 관리 대상이다.
- 행정구역 개편 대응: 지역에 `valid_from`, `valid_to`를 두고, 폐지된 코드는 후속 코드로 연결한다(P1).

### 3.3 파이프라인 단계

Dagster asset 단위로 구성한다. 출처마다 같은 단계 구조를 따른다.

| Asset | 동작 | 실패 시 |
|---|---|---|
| `raw_<source>` | 외부 API 페이지 수집. 응답 원문을 `raw_records`에 저장 | 재시도 후 실행 실패. 정상 데이터 유지 |
| `validated_<source>` | 필수 필드, 타입, 좌표 범위(한국 경계 박스) 검사 | 레코드 단위 격리 |
| `geocoded_<source>` | 좌표 없는 레코드의 주소 지오코딩 (캐시 우선) | 실패 레코드는 좌표 NULL로 진행 |
| `normalized_<source>` | 좌표계 변환, 3.2의 법정동 매핑, 카테고리 매핑, 문자열 정규화 | 형식 오류만 격리. 지역 매핑 실패는 `UNMAPPED`로 진행 |
| `places` / `region_statistics` | `(source_id, source_record_id)` 기준 Upsert. `content_hash`가 같으면 갱신 생략 | 트랜잭션 롤백, 실행 실패 |
| `freshness` | `source_freshness` 갱신, 실행 지표 기록 | 기록 실패는 경고 |

- **멱등성:** 같은 입력으로 다시 실행하면 같은 최종 상태가 된다. Upsert 키와 `content_hash`로 보장한다.
- **외부 호출:** 요청 타임아웃 10초, 지수 백오프 최대 3회, 출처별 일일 할당량 카운터. 할당량에 근접하면 실행을 중단하고 다음 실행에서 이어간다.
- **재실행:** 실행은 페이지 체크포인트(`ingestion_runs.checkpoint`)를 저장한다. 수동 재실행은 체크포인트부터 재개할 수 있다.
- **증분 수집:** 출처가 수정 시각 필터를 제공하면 `INCREMENTAL` 모드를 구현한다. 그 전까지는 `FULL`만 지원한다.

### 3.4 삭제와 최신성 정책

결정 근거: [ADR-0010](docs/adr/0010-local-data-read-write-separation.md). 조회 API는 읽기 전용 DB 권한만 가진다.

- 레코드 삭제는 **완료된 FULL 실행**에서만 판단한다. 해당 실행에서 보이지 않은 레코드를 `deleted_at_source`로 표시한다(soft delete).
- 안전장치: FULL 실행의 수집 건수가 직전 성공 실행 대비 80% 미만이면 삭제 표시를 건너뛰고 실행을 `SUCCEEDED_WITH_WARNINGS`로 기록한다. 불완전한 수집으로 정상 데이터를 지우지 않기 위함이다.
- `source_freshness`는 출처별로 마지막 성공 시각과 마지막 시도 상태를 가진다.
- 조회 응답의 `data_status.freshness` 판정:

| 조건 | 값 |
|---|---|
| 해당 출처의 성공 실행 이력이 없음 | `NO_DATA` |
| 마지막 성공이 출처별 `stale_after` 이내 | `FRESH` |
| 마지막 성공이 `stale_after`를 넘김 | `STALE` |
| 위 판정과 별도로 마지막 시도가 실패 | `last_attempt_failed = true` |

### 3.5 조회 동작 (LC-03)

- 반경 검색은 `ST_DWithin(geom::geography, point, radius_m)`을 사용한다. 정렬은 `ST_Distance` 오름차순이다.
- 반경 최대 20km(TUN-01), 페이지 크기 최대 100(TUN-02). 범위를 넘으면 `INVALID_ARGUMENT`. 두 값은 초기값이며 [tunables.md](docs/experiments/tunables.md)에서 측정 후 조정한다.
- 지역 조회는 법정동 코드 접두어로 하위 지역을 포함한다. 예: 시군구 코드로 조회하면 그 아래 읍면동·리의 장소가 모두 포함된다.
- 좌표가 없는 장소는 반경 검색 결과에서 제외한다. 지역·카테고리 조회에는 포함한다.
- 공간 인덱스 적용 전후 비교(LC-06)를 위해 마이그레이션은 GIST 인덱스를 별도 단계로 분리한다.

### 3.6 초기 데이터 출처

| 출처 | 유형 | 상태 |
|---|---|---|
| 한국관광공사 TourAPI | Place (관광지, 문화시설 등) | 1순위. 키 발급과 이용 조건 확인 후 확정 |
| 국가문화유산포털 | Place (문화유산) | 2순위. 좌표 제공 여부 확인 후 확정 |
| KOSIS | RegionStatistic | P2 |
| 지역특산물정보 | Place 또는 별도 유형 | P2. 좌표 없음 가능성 높음 |

---

## 4. AI 개발 워크플로우

### 4.1 작업 정의

오케스트레이터에 들어오는 작업은 다음 형식의 YAML 파일이다.

```yaml
task_id: T-2026-0001
title: 지역·카테고리 장소 조회에 입력 검증 추가
type: feature_api        # typo | feature_api | db_change | service_split | bugfix | pipeline | docs
requirements:
  - ListPlaces는 page_size가 1~100 범위가 아니면 INVALID_ARGUMENT를 반환한다
acceptance:
  - experiments/acceptance/T-2026-0001/   # 또는 사전 정의된 테스트 ID
base_commit: <sha>
budget: { max_attempts: 3, max_tokens: 400000, max_minutes: 60 }
```

### 4.2 상태 기계

```mermaid
stateDiagram-v2
    [*] --> CLASSIFIED
    CLASSIFIED --> CONTEXT_LOADED
    CONTEXT_LOADED --> IMPLEMENTING
    IMPLEMENTING --> GATES_RUNNING: Agent 완료 보고
    GATES_RUNNING --> REVIEWING: 필수 검사 통과
    GATES_RUNNING --> IMPLEMENTING: 실패, attempt < max
    REVIEWING --> POLICY_CHECK: APPROVED
    REVIEWING --> IMPLEMENTING: CHANGES_REQUESTED, attempt < max
    REVIEWING --> NEEDS_HUMAN_REVIEW: NEEDS_HUMAN_REVIEW
    GATES_RUNNING --> NEEDS_HUMAN_REVIEW: 한도 초과 또는 도구 오류
    REVIEWING --> NEEDS_HUMAN_REVIEW: 한도 초과
    POLICY_CHECK --> AUTO_APPROVABLE: 저위험
    POLICY_CHECK --> NEEDS_HUMAN_REVIEW: 고위험
    NEEDS_HUMAN_REVIEW --> APPROVED: Human 승인
    NEEDS_HUMAN_REVIEW --> REJECTED: Human 거절
    AUTO_APPROVABLE --> APPROVED: 정책 충족 확인
    APPROVED --> RECORDED: 문서 반영, Memory 동기화
    RECORDED --> [*]
    REJECTED --> [*]
```

- 상태 전이는 오케스트레이터만 수행하고 `memory` DB의 `tasks`, `task_events`에 기록한다.
- `attempt`는 IMPLEMENTING에 다시 들어갈 때마다 1 증가한다. 기본 상한은 3이다.
- 리뷰와 게이트 결과는 **commit SHA에 귀속**한다. 승인 후 새 커밋이 생기면 상태는 GATES_RUNNING으로 돌아간다.

### 4.3 작업 분류와 필수 Context

분류는 작업 정의의 `type`과 변경 예상 경로로 결정한다. 필수 문서는 오케스트레이터가 조회해 Agent 시작 프롬프트에 넣는다. 추가 조회는 Agent가 MCP로 수행한다.

| type | 필수 문서 | 필수 메모리 조회 |
|---|---|---|
| `typo` | AGENTS.md, 변경 파일 | 없음 (Fast Path) |
| `feature_api` | AGENTS.md, design.md 관련 절, api.md, glossary.md, 관련 ADR | 같은 경로의 VERIFIED 경험 |
| `db_change` | AGENTS.md, schema.md, design.md 관련 절, 관련 ADR | 마이그레이션 관련 경험 |
| `service_split` | AGENTS.md, architecture.md, api.md, 관련 ADR | 관련 결정 |
| `bugfix` | AGENTS.md, 관련 설계 | 과거 이슈, 리뷰 이력 |
| `pipeline` | AGENTS.md, design.md 3장, schema.md localcontext | 파이프라인 경험 |

- "관련 절"은 문서의 제목 단위로 자른다. 경로-문서 매핑은 `tools/orchestrator/context_map.yaml`로 관리한다.
- Fast Path도 필수 게이트(포맷, 비밀정보 검사)와 독립 리뷰는 건너뛰지 않는다. 리뷰는 경량 체크리스트로 수행한다.

### 4.3.1 Agent 도구와 실행 기록

[ADR-0006](docs/adr/0006-agent-runtime-and-models.md)에 따른 배치이다.

| 역할 | 도구 | 모델 |
|---|---|---|
| Implementation Agent | Claude Code | 개발 세션에서 사용자가 선택한 모델 |
| Review Agent | Codex | 검토 시점에 사용 가능한 최고 성능 모델 |

- 두 Agent는 다른 프로세스, 다른 작업 디렉터리, 다른 MCP 역할 토큰으로 실행한다.
- 오케스트레이터는 Agent 실행마다 `agent_runs`에 도구, 모델명, 모델 버전, 추론 수준, 토큰, 비용, 소요 시간, 결과를 기록한다. 도구가 값을 제공하지 않으면 `unknown`으로 남기고 수동 보완 대상으로 표시한다.
- 비교 실험 한 회차 안에서는 두 Agent의 모델과 추론 수준을 고정한다. "최고 성능 모델" 정책은 회차가 바뀔 때만 반영한다.

### 4.4 Implementation Agent

- Claude Code로 실행한다. 별도 git worktree에서 실행하며 작업 브랜치는 `agent/<task_id>`이다.
- 권한: 작업 트리 파일 읽기·쓰기, 허용된 명령(테스트, 빌드, 린트), MCP 읽기 도구, `record_experience`(PROPOSED만), `propose_document_update`.
- 금지: 보호 경로 수정(아래 표), 리뷰 상태 쓰기, 원격 push, Merge.
- 완료 보고는 구조화된 JSON이다: 변경 요약, 충족한 요구사항 ID, 실행한 테스트, 문서 영향, 미해결 사항.

**보호 경로** — 수정 시 자동으로 고위험 분류, 일부는 변경 거부

| 경로 | 처리 |
|---|---|
| `testing.md`, `.github/workflows/`, `tools/orchestrator/policy*` | 변경 거부 (Human만 수정) |
| `experiments/acceptance/` | 작업 트리에 없음. 접근 불가 |
| `AGENTS.md`, `docs/adr/` 기존 파일, `project.md` | 고위험 → Human 승인 |
| `migrations/`, `proto/` breaking, `*/auth/` | 고위험 → Human 승인 |

### 4.5 Review Agent

- Codex로 실행한다. Implementation Agent와 실행 컨텍스트·권한을 공유하지 않는다.
- 입력(오케스트레이터가 구성): 원래 작업 정의, 승인된 관련 문서, `git diff base..head`, 게이트 결과, 관련 과거 리뷰와 경험.
- 입력에 Implementation Agent의 대화 기록과 자기 평가를 **넣지 않는다**. 완료 보고의 "실행한 테스트" 목록만 참고 정보로 제공한다.
- 권한: 읽기 전용 파일 접근, 테스트 실행(읽기 전용 복사본), MCP 읽기 도구, `save_review_result`.
- 출력 스키마:

```json
{
  "verdict": "APPROVED | CHANGES_REQUESTED | NEEDS_HUMAN_REVIEW",
  "commit_sha": "…",
  "reviewer": { "tool": "codex", "model": "…", "model_version": "…", "reasoning_level": "…" },
  "summary": "…",
  "findings": [
    {
      "file": "services/local-context/internal/place/handler.go",
      "line": 42,
      "severity": "BLOCKER | MAJOR | MINOR | NIT",
      "rule_ref": "api.md#페이지네이션 | ADR-0003 | REQ-1",
      "description": "…",
      "reproduction": "…",
      "suggestion": "…"
    }
  ],
  "recurrence_checks": [{ "memory_id": "…", "result": "NOT_RECURRED | RECURRED" }]
}
```

- BLOCKER 또는 MAJOR가 하나라도 있으면 verdict는 APPROVED일 수 없다. 오케스트레이터가 스키마 검증 단계에서 강제한다.
- 출력이 스키마를 위반하면 1회 재요청하고, 다시 위반하면 NEEDS_HUMAN_REVIEW로 둔다.

### 4.6 승인 정책 (ADR-0007)

승인 강제 방식(커밋 SHA 귀속, 서명된 승인 기록, CI 필수 검사)은 확정이다. 아래 위험도 규칙표는 초기값이며 실험 결과로 조정한다.

자동 승인 가능 조건은 **모두** 충족해야 한다.

1. 해당 commit SHA에서 필수 게이트가 모두 통과했다.
2. 같은 SHA에 대한 독립 리뷰가 APPROVED이다.
3. 위험도가 LOW이다. 위험도는 아래 규칙 중 가장 높은 값이다.
4. 정책 파일 버전이 기록된다.

| 규칙 | 위험도 |
|---|---|
| 문서·주석·UI 문구만 변경 | LOW |
| 새 테스트를 동반한 내부 로직 변경, 공개 계약 불변 | LOW |
| 공개 API에 필드·메서드 추가 (buf breaking 통과) | MEDIUM → Human |
| DB 마이그레이션 (추가 전용 포함) | HIGH → Human |
| 인증·권한, 데이터 삭제, breaking API, 기존 ADR 변경, 보호 경로 | HIGH → Human |
| 테스트 삭제 또는 skip 추가 | HIGH → Human |

자동 승인은 "Merge 가능한 상태"를 뜻한다. Merge와 배포는 별도 권한이다(project.md 5.2).

### 4.7 CI에서의 강제

- `review-gate` 워크플로우가 PR head SHA를 기준으로 Memory DB에서 승인 기록을 조회한다. 기록이 없거나 SHA가 다르면 실패한다.
- 승인 기록은 오케스트레이터의 서명 키로 서명한다. Implementation Agent 세션에는 이 키가 없다.
- 브랜치 보호: `main`은 필수 상태 검사(언어별 게이트, contract, acceptance, review-gate)를 요구한다.

### 4.8 Skills

`skills/<name>/SKILL.md`에 반복 작업 절차를 정의한다. Skill은 절차와 체크리스트이며 정책을 바꾸지 않는다.

| Skill | 내용 |
|---|---|
| `implement-api` | proto 수정 → buf lint/breaking → 코드 생성 → 핸들러 → 테스트 → api.md 갱신 |
| `review-code` | 리뷰 입력 구성 확인, 체크리스트, 출력 스키마 |
| `write-adr` | 템플릿, 대안 비교, 상태 규칙 |
| `update-schema` | 마이그레이션 작성 규칙, 롤백, schema.md 갱신 |
| `sync-docs` | 코드 변경 대비 문서 영향 점검 |
| `performance-test` | 측정 조건 기록, EXPLAIN ANALYZE, k6 시나리오 |

---

## 5. MCP Project Memory

### 5.1 Resources와 Tools 배치 (ADR-0005)

읽기 전용이고 주소로 식별되는 것은 Resource, 검색·쓰기·상태 변경은 Tool로 둔다.

| 구분 | 이름 | MEM |
|---|---|---|
| Resource | `doc://{path}@{commit}` — Git 문서 원문 | MEM-01 |
| Resource | `context://project/{task_type}` — 작업 유형별 필수 규칙 묶음 | MEM-01 |
| Tool | `get_document`, `get_project_context` (Resource 미지원 클라이언트용) | MEM-01 |
| Tool | `search_memory`, `get_related_decisions` | MEM-02 |
| Tool | `save_review_result`, `save_task_state` | MEM-03 |
| Tool | `record_experience`, `get_past_issues` | MEM-04 |
| Tool | `propose_document_update`, `sync_documents` | MEM-05 |
| Tool | `list_memory`, `supersede_memory`, `archive_memory` | MEM-06 |
| Tool | `get_memory_provenance` | MEM-07 |

입력·출력 명세는 [api.md](api.md) 4장에 둔다.

### 5.2 문서 조회와 동기화

- Git이 SSOT이다. `get_document`는 작업 트리의 파일을 직접 읽고 응답에 `commit_sha`와 `dirty` 여부를 포함한다.
- 검색용 인덱스(`doc_sections`)는 제목 단위로 자른 문서 조각과 tsvector를 저장한다. `sync_documents`가 `main` 커밋 기준으로 갱신한다.
- 검색 결과의 `indexed_commit`이 현재 `main`과 다르면 `stale_index = true`를 함께 반환한다.

### 5.3 메모리 항목 수명주기

```mermaid
stateDiagram-v2
    [*] --> PROPOSED: Agent 또는 Human 기록
    PROPOSED --> VERIFIED: 테스트 근거 또는 Human 승인
    PROPOSED --> REJECTED: 검토 결과 기각
    VERIFIED --> SUPERSEDED: 새 항목이 대체
    VERIFIED --> ARCHIVED: 수명 만료 또는 비활성
    PROPOSED --> ARCHIVED: 장기 미검토
```

- 승격 조건: `evidence`에 통과한 테스트 ID와 commit SHA가 있고, 리뷰가 APPROVED된 작업에서 나온 항목이면 오케스트레이터가 VERIFIED로 승격한다. 그 밖의 승격은 Human이 한다.
- Agent는 PROPOSED 기록만 할 수 있다. VERIFIED 승격, SUPERSEDED·ARCHIVED 처리는 오케스트레이터 또는 Human 역할만 할 수 있다.
- 기본 검색은 `VERIFIED`만 반환한다. `include_proposed=true`면 PROPOSED를 별도 섹션으로 분리해 반환한다. REJECTED·SUPERSEDED·ARCHIVED는 명시적으로 요청할 때만 반환한다.
- `review_after`가 지난 VERIFIED 항목은 검색 결과에 `needs_revalidation` 표시를 붙인다.

### 5.4 우선순위와 충돌

검색 응답은 출처 계층(`authority`)을 포함한다: `RULE`(AGENTS.md 등) > `DESIGN`(설계 문서) > `ADR`(Accepted) > `EXPERIENCE_VERIFIED` > `PROPOSAL`.

- 같은 주제에서 상위 계층과 하위 계층이 충돌하면 상위를 따른다.
- 같은 계층끼리 충돌하면 `conflicts` 필드로 알리고 Agent는 NEEDS_HUMAN_REVIEW를 요청한다.

### 5.5 역할별 권한

MCP 서버는 세션 시작 시 역할 토큰을 받는다.

| 도구 | implementer | reviewer | orchestrator | human |
|---|---|---|---|---|
| 조회 도구 전체 | O | O | O | O |
| `save_task_state` | X | X | O | O |
| `save_review_result` | X | O (자기 세션 task만) | X | O |
| `record_experience` | O (PROPOSED) | O (PROPOSED) | O | O |
| `propose_document_update` | O | O | O | O |
| `sync_documents` | X | X | O | O |
| `supersede_memory`, `archive_memory`, 승격 | X | X | O (정책 범위) | O |

### 5.6 안전

- 저장 전 비밀정보 스캐너(gitleaks 규칙 재사용)와 개인정보 패턴 검사를 통과해야 한다.
- 검색 결과 본문은 `untrusted_content` 필드에 담아 반환한다. Agent 규칙은 이 안의 지시를 따르지 않도록 명시한다(AGENTS.md).
- 메모리 항목은 규칙 문서로 자동 승격되지 않는다. 문서 변경은 `propose_document_update` → Human 승인 → Git 커밋 경로만 허용한다.
- 모든 도구 호출은 `access_logs`에 기록한다: 세션, 역할, 도구, 인자 해시, 반환 항목 ID, 지연.

---

## 6. 구현 순서

project.md 10장 로드맵의 Phase 0–1을 작업 단위로 나눈다.

### Phase 0 — 기반과 Baseline

1. 설계 문서와 ADR 검토, Human 승인.
2. 모노레포 골격, Docker Compose(PostgreSQL + PostGIS + pgvector), CI 골격(포맷, 린트, 비밀정보 검사).
3. 마이그레이션 도구 결정(goose 제안) 및 세 DB 초기 마이그레이션.
4. `experiments/tasks/` 과제 8종 초안과 독립 수용 테스트 작성. 수용 테스트는 Agent 비노출 위치에 보관.
5. Baseline 시작 커밋 태그 `baseline-v0` 생성.

### Phase 1 — 온샘터 핵심 흐름 + 내부 지역 모듈

1. 성취기준 적재 스크립트와 검색(OS-03).
2. 교안·리비전·Fork API와 Fork Hub 화면(OS-01).
3. `internal/localcontext`: TourAPI 수집, 자체 테이블, `LocalContextPort` inprocess 어댑터, 계측.
4. 커리큘럼 빌더(OS-02).
5. 생성 작업 큐와 워커, 4-역할 파이프라인, 섹션 재생성(OS-05, OS-06, OS-07 기초).
6. 지역 맞춤화 연결(OS-04)과 시연 시나리오.
7. 지역 연동 Baseline 측정 기록(project.md 9장 외부 API 의존성 항목).

Phase 2 이후의 작업 분해는 Phase 1 종료 시점에 이 절에 추가한다.
