# Schema — 데이터 모델과 제약

- 상태: Draft (Phase 0 설계안, Human 승인 전)
- 책임: 서비스·공간 데이터·Memory 스키마, 제약, 변경 정책. 동작 규칙은 [design.md](design.md)를 따른다.
- 표기: 아래 DDL은 설계 의도를 보여주는 초안이다. 실제 원본은 `migrations/` 아래 파일이며, 확정 후 이 문서는 마이그레이션과 함께 갱신한다.

## 0. 공통 규칙

| 항목 | 규칙 |
|---|---|
| DB 엔진 | PostgreSQL 16 이상. 확장: `postgis`(localcontext), `vector`(onsaemteo), `pg_trgm` |
| 식별자 | 내부 PK는 `uuid` (UUIDv7, 애플리케이션 생성). 코드성 자연키는 `text` PK 허용 |
| 시간 | `timestamptz`, UTC. `created_at`, `updated_at`은 모든 가변 테이블에 둔다 |
| 열거형 | PostgreSQL `enum` 대신 `text` + `CHECK` 제약. 값 추가 마이그레이션을 단순화하기 위함 |
| 삭제 | 사용자 데이터와 지역 데이터는 soft delete(`deleted_at`). 로그성 데이터는 보존 정책에 따라 물리 삭제 |
| 명명 | 테이블은 복수형 snake_case. 용어는 [glossary.md](glossary.md)의 코드명을 따른다 |
| 마이그레이션 | 도구는 goose 제안(ADR 필요). 파일은 `migrations/<db>/NNNN_<desc>.sql`. up/down 모두 작성 |

### 변경 정책

- **추가 전용 변경**(새 테이블, NULL 허용 컬럼, 인덱스)은 단일 마이그레이션으로 수행한다.
- **파괴적 변경**(컬럼 삭제, 타입 변경, NOT NULL 추가)은 expand → migrate → contract 3단계로 나눈다. 각 단계는 별도 배포이다.
- 모든 마이그레이션은 Human 승인 대상이다([design.md](design.md) 4.6).
- 대용량 테이블 인덱스는 `CREATE INDEX CONCURRENTLY`로 만들고 별도 마이그레이션 파일로 분리한다.

---

## 1. `onsaemteo` DB

```sql
CREATE TABLE users (
  id                  uuid PRIMARY KEY,
  email               text NOT NULL UNIQUE,
  display_name        text NOT NULL,
  school_domain       text,
  teacher_verified_at timestamptz,               -- OS-08 (P1)
  is_test_user        boolean NOT NULL DEFAULT false,
  created_at          timestamptz NOT NULL DEFAULT now(),
  updated_at          timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE lesson_plans (
  id                       uuid PRIMARY KEY,
  owner_id                 uuid NOT NULL REFERENCES users(id),
  title                    text NOT NULL,
  summary                  text NOT NULL DEFAULT '',
  subject_code             text NOT NULL,        -- 교육과정 과목 코드
  grade                    smallint NOT NULL CHECK (grade BETWEEN 1 AND 12),
  region_code              char(10),             -- 10자리 법정동 코드 (ADR-0008). FK 아님: 다른 DB
  visibility               text NOT NULL DEFAULT 'PRIVATE' CHECK (visibility IN ('PRIVATE','PUBLIC')),
  verification_status      text NOT NULL DEFAULT 'UNVERIFIED'
                             CHECK (verification_status IN ('AI_DRAFT','UNVERIFIED','TEACHER_VERIFIED')),
  forked_from_revision_id  uuid,                 -- FK는 아래 ALTER로 추가 (순환 참조)
  current_revision_no      integer NOT NULL DEFAULT 0,
  fork_count               integer NOT NULL DEFAULT 0,
  search_tsv               tsvector,
  created_at               timestamptz NOT NULL DEFAULT now(),
  updated_at               timestamptz NOT NULL DEFAULT now(),
  deleted_at               timestamptz
);

CREATE TABLE lesson_plan_revisions (
  id              uuid PRIMARY KEY,
  lesson_plan_id  uuid NOT NULL REFERENCES lesson_plans(id),
  revision_no     integer NOT NULL,
  content         jsonb NOT NULL,                 -- 교안 문서 (섹션 배열)
  created_by      uuid NOT NULL REFERENCES users(id),
  created_at      timestamptz NOT NULL DEFAULT now(),
  UNIQUE (lesson_plan_id, revision_no)
);
-- 리비전은 불변: UPDATE/DELETE를 막는 트리거를 둔다.

ALTER TABLE lesson_plans
  ADD CONSTRAINT fk_forked_from FOREIGN KEY (forked_from_revision_id)
  REFERENCES lesson_plan_revisions(id);

CREATE INDEX ON lesson_plans (subject_code, grade, region_code) WHERE deleted_at IS NULL AND visibility = 'PUBLIC';
CREATE INDEX ON lesson_plans USING gin (search_tsv);
CREATE INDEX ON lesson_plans (forked_from_revision_id);

CREATE TABLE teacher_reviews (                    -- 검증 배지 근거 (OS-08)
  id              uuid PRIMARY KEY,
  revision_id     uuid NOT NULL REFERENCES lesson_plan_revisions(id),
  reviewer_id     uuid NOT NULL REFERENCES users(id),
  note            text,
  created_at      timestamptz NOT NULL DEFAULT now(),
  UNIQUE (revision_id, reviewer_id)
);

CREATE TABLE curricula (
  id                uuid PRIMARY KEY,
  lesson_plan_id    uuid NOT NULL REFERENCES lesson_plans(id),
  version           integer NOT NULL,
  student_level     text NOT NULL CHECK (student_level IN ('BASIC','STANDARD','ADVANCED')),
  total_hours       smallint NOT NULL CHECK (total_hours > 0),
  hours_per_week    smallint NOT NULL CHECK (hours_per_week > 0),
  week_count        smallint NOT NULL CHECK (week_count BETWEEN 1 AND 20),
  region_code       char(10),               -- 10자리 법정동 코드
  status            text NOT NULL DEFAULT 'DRAFT' CHECK (status IN ('DRAFT','CONFIRMED')),
  confirmed_at      timestamptz,
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now(),
  UNIQUE (lesson_plan_id, version)
);

CREATE TABLE curriculum_weeks (
  id                  uuid PRIMARY KEY,
  curriculum_id       uuid NOT NULL REFERENCES curricula(id) ON DELETE CASCADE,
  week_no             smallint NOT NULL,
  topic               text NOT NULL,
  objectives          text[] NOT NULL DEFAULT '{}',
  standard_codes      text[] NOT NULL DEFAULT '{}',
  local_context_refs  jsonb NOT NULL DEFAULT '[]',  -- [{source_id, source_record_id, name, as_of}]
  is_assessment_week  boolean NOT NULL DEFAULT false,
  UNIQUE (curriculum_id, week_no) DEFERRABLE INITIALLY DEFERRED
);

CREATE TABLE generation_jobs (
  id               uuid PRIMARY KEY,
  requested_by     uuid NOT NULL REFERENCES users(id),
  curriculum_id    uuid NOT NULL REFERENCES curricula(id),
  week_no          smallint NOT NULL,
  artifact_kind    text NOT NULL CHECK (artifact_kind IN ('LESSON_GUIDE','WORKBOOK','RUBRIC')),
  idempotency_key  text NOT NULL UNIQUE,
  status           text NOT NULL DEFAULT 'QUEUED'
                     CHECK (status IN ('QUEUED','RUNNING','SUCCEEDED','PARTIAL','FAILED','CANCELED')),
  stage            text,                             -- CURATING | DESIGNING | GENERATING | VERIFYING
  progress         real NOT NULL DEFAULT 0 CHECK (progress BETWEEN 0 AND 1),
  attempt          smallint NOT NULL DEFAULT 0,
  max_attempts     smallint NOT NULL DEFAULT 3,
  locked_by        text,
  locked_until     timestamptz,
  error_code       text,
  error_message    text,
  created_at       timestamptz NOT NULL DEFAULT now(),
  started_at       timestamptz,
  finished_at      timestamptz
);
CREATE INDEX ON generation_jobs (status, created_at) WHERE status IN ('QUEUED','RUNNING');

CREATE TABLE artifacts (
  id                 uuid PRIMARY KEY,
  curriculum_id      uuid NOT NULL REFERENCES curricula(id),
  week_no            smallint NOT NULL,
  kind               text NOT NULL CHECK (kind IN ('LESSON_GUIDE','WORKBOOK','RUBRIC')),
  generation_job_id  uuid REFERENCES generation_jobs(id),
  status             text NOT NULL DEFAULT 'DRAFT' CHECK (status IN ('DRAFT','CONFIRMED')),
  created_at         timestamptz NOT NULL DEFAULT now(),
  updated_at         timestamptz NOT NULL DEFAULT now(),
  UNIQUE (curriculum_id, week_no, kind)
);

CREATE TABLE artifact_sections (
  id                   uuid PRIMARY KEY,
  artifact_id          uuid NOT NULL REFERENCES artifacts(id) ON DELETE CASCADE,
  section_key          text NOT NULL,
  position             smallint NOT NULL,
  title                text NOT NULL,
  body_md              text NOT NULL,
  verification         text NOT NULL DEFAULT 'PENDING'
                         CHECK (verification IN ('PENDING','PASS','FAIL','NEEDS_TEACHER_REVIEW')),
  verification_reason  text,
  regen_count          smallint NOT NULL DEFAULT 0,
  edited_by_teacher    boolean NOT NULL DEFAULT false,
  updated_at           timestamptz NOT NULL DEFAULT now(),
  UNIQUE (artifact_id, section_key)
);

CREATE TABLE citations (
  id             uuid PRIMARY KEY,
  section_id     uuid NOT NULL REFERENCES artifact_sections(id) ON DELETE CASCADE,
  standard_code  text NOT NULL,                     -- 존재 검사는 애플리케이션에서 수행하고 결과를 status로 저장
  chunk_id       uuid,
  status         text NOT NULL CHECK (status IN ('VALID','INVALID_CITATION','WEAK_SUPPORT'))
);

-- 성취기준 RAG (OS-03)
CREATE TABLE achievement_standards (
  code               text PRIMARY KEY,             -- 예: [9사(지리)01-01]
  curriculum_version text NOT NULL DEFAULT '2022',
  subject_code       text NOT NULL,
  grade_band         text NOT NULL,
  domain             text,
  statement          text NOT NULL,
  source_ref         text NOT NULL,                 -- 원문 출처·버전
  loaded_at          timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE standard_chunks (
  id             uuid PRIMARY KEY,
  standard_code  text NOT NULL REFERENCES achievement_standards(code),
  chunk_type     text NOT NULL CHECK (chunk_type IN ('STATEMENT','EXPLANATION','CONSIDERATION')),
  content        text NOT NULL,
  content_tsv    tsvector,
  embedding      vector(1536),                      -- text-embedding-3-small, 1536차원 (ADR-0006)
  embed_model    text NOT NULL                      -- 'openai/text-embedding-3-small'. 모델 교체 시 재임베딩 대상 식별
);
CREATE INDEX ON standard_chunks USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON standard_chunks USING gin (content_tsv);

-- 서비스 AI 호출 기록과 비용 (ADR-0006). 프롬프트 원문은 저장하지 않는다.
CREATE TABLE model_calls (
  id                 uuid PRIMARY KEY,
  provider           text NOT NULL,                 -- 'openai'
  model              text NOT NULL,                 -- 호출 응답에 담긴 실제 모델 버전
  purpose            text NOT NULL CHECK (purpose IN ('GENERATE','EDIT','SUMMARIZE','VERIFY','EMBED')),
  generation_job_id  uuid REFERENCES generation_jobs(id),
  prompt_hash        text,
  input_tokens       integer NOT NULL DEFAULT 0,
  output_tokens      integer NOT NULL DEFAULT 0,
  est_cost_usd       numeric(10,6) NOT NULL DEFAULT 0,
  latency_ms         integer,
  status             text NOT NULL CHECK (status IN ('OK','ERROR','BLOCKED_BY_FILTER','BLOCKED_BY_BUDGET')),
  created_at         timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON model_calls (created_at);

-- Phase 1 내부 지역 모듈 (internal/localcontext 전용 스키마, Phase 3 이후 제거)
CREATE SCHEMA lc_internal;
-- lc_internal.places 등은 2장 localcontext.places와 같은 구조로 둔다. 이전 시 데이터 이동 스크립트를 제공한다.
```

### 역할(role)

| 역할 | 권한 |
|---|---|
| `onsaemteo_api` | `public` 스키마 전체 DML, `lc_internal` DML |
| `onsaemteo_ai` | `generation_jobs` UPDATE, `artifacts`·`artifact_sections`·`citations`·`model_calls` DML, 성취기준 테이블 SELECT/DML(적재), 그 외 SELECT |

---

## 2. `localcontext` DB

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE TABLE sources (
  source_id       text PRIMARY KEY,                -- 'tourapi', 'heritage', 'kosis'
  name            text NOT NULL,
  data_type       text NOT NULL CHECK (data_type IN ('PLACE','REGION_STATISTIC')),
  license         text NOT NULL,                   -- 이용 조건 요약
  terms_url       text,
  stale_after     interval NOT NULL DEFAULT '7 days',
  enabled         boolean NOT NULL DEFAULT true
);

-- 내부 표준: 행정안전부 10자리 법정동 코드 (ADR-0008)
CREATE TABLE regions (
  region_code    char(10) PRIMARY KEY CHECK (region_code ~ '^[0-9]{10}$'),
  name           text NOT NULL,
  full_name      text NOT NULL,                    -- '전라남도 완도군 완도읍'
  level          text NOT NULL CHECK (level IN ('SIDO','SIGUNGU','EUPMYEONDONG','RI')),
  parent_code    char(10) REFERENCES regions(region_code),
  boundary       geometry(MultiPolygon, 4326),     -- 국토교통부 법정동 경계. 리 단위는 없을 수 있음
  boundary_source text,                            -- 경계 데이터 출처·기준일
  centroid       geometry(Point, 4326),
  valid_from     date,
  valid_to       date,
  successor_code char(10) REFERENCES regions(region_code)
);
CREATE INDEX ON regions USING gist (boundary);
CREATE INDEX ON regions USING gin (name gin_trgm_ops);
CREATE INDEX ON regions (region_code text_pattern_ops);   -- 접두어 조회 (상위 지역 → 하위 포함)

-- 원본 코드 → 법정동 코드 공식 대응표 (CODE_TABLE 매핑에만 사용)
CREATE TABLE region_code_mappings (
  source_scheme  text NOT NULL,                    -- 'TOURAPI_AREA', 'KOSIS', 'HJD'(행정동) ...
  source_code    text NOT NULL,
  region_code    char(10) NOT NULL REFERENCES regions(region_code),
  method         text NOT NULL CHECK (method IN ('OFFICIAL_TABLE','MANUAL')),
  evidence       text NOT NULL,                    -- 대응표 출처·기준일
  created_at     timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (source_scheme, source_code)
);

-- 지오코딩 캐시: 같은 주소를 다시 호출하지 않는다
CREATE TABLE geocode_cache (
  address_normalized text PRIMARY KEY,
  provider           text NOT NULL,
  geom               geometry(Point, 4326),        -- 실패면 NULL
  status             text NOT NULL CHECK (status IN ('OK','NOT_FOUND','AMBIGUOUS','ERROR')),
  raw_response       jsonb,
  geocoded_at        timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE categories (
  category_code  text PRIMARY KEY,                 -- 'HERITAGE', 'TOURIST_SPOT', 'MUSEUM', ...
  name           text NOT NULL,
  parent_code    text REFERENCES categories(category_code)
);

CREATE TABLE category_mappings (
  source_id      text NOT NULL REFERENCES sources(source_id),
  source_category text NOT NULL,
  category_code  text NOT NULL REFERENCES categories(category_code),
  PRIMARY KEY (source_id, source_category)
);

CREATE TABLE places (
  id                 uuid PRIMARY KEY,
  source_id          text NOT NULL REFERENCES sources(source_id),
  source_record_id   text NOT NULL,
  name               text NOT NULL,
  category_code      text NOT NULL REFERENCES categories(category_code),
  -- 지역 매핑 (ADR-0008). 매핑 실패 시 region_code NULL + UNMAPPED. 임의 지정 금지
  region_code             char(10) REFERENCES regions(region_code),
  region_mapping_status   text NOT NULL CHECK (region_mapping_status IN ('MAPPED','UNMAPPED','CONFLICT')),
  region_mapping_method   text CHECK (region_mapping_method IN ('BOUNDARY','GEOCODE_BOUNDARY','CODE_TABLE')),
  source_region_code      text,                    -- 원본 지역 코드 (있으면 그대로 보존)
  source_region_scheme    text,                    -- 원본 코드 체계
  address            text,
  geom               geometry(Point, 4326),        -- 좌표 없으면 NULL. 임의 좌표 금지
  coord_source       text CHECK (coord_source IN ('ORIGINAL','GEOCODED')),   -- geom이 NULL이면 NULL
  description        text,
  attributes         jsonb NOT NULL DEFAULT '{}',  -- 출처 고유 필드
  content_hash       text NOT NULL,
  source_updated_at  timestamptz,
  first_seen_run_id  uuid NOT NULL,
  last_seen_run_id   uuid NOT NULL,
  collected_at       timestamptz NOT NULL,
  deleted_at_source  timestamptz,
  UNIQUE (source_id, source_record_id)
);
CREATE INDEX ON places (region_code text_pattern_ops, category_code) WHERE deleted_at_source IS NULL;
CREATE INDEX ON places (region_mapping_status) WHERE region_mapping_status <> 'MAPPED';
-- LC-06: 공간 인덱스는 별도 마이그레이션으로 분리해 전후 비교를 가능하게 한다.
-- CREATE INDEX CONCURRENTLY places_geom_gist ON places USING gist (geom);
-- 반경 검색은 geography 캐스팅을 쓰므로 표현식 인덱스도 비교 대상: USING gist ((geom::geography))

CREATE TABLE region_statistics (
  id              uuid PRIMARY KEY,
  source_id       text NOT NULL REFERENCES sources(source_id),
  -- 원본 단위 보존: 행정동 통계 등은 법정동으로 변환하지 않는다 (ADR-0008)
  source_region_code    text NOT NULL,
  source_region_scheme  text NOT NULL,             -- 'BJD'(법정동) | 'HJD'(행정동) | 'KOSIS' ...
  source_region_name    text,
  region_code     char(10) REFERENCES regions(region_code),  -- 원본이 법정동이면 동일 코드, 아니면 참조용 상위 법정동(시군구) 또는 NULL
  region_link     text NOT NULL CHECK (region_link IN ('EXACT','PARENT_ONLY','UNMAPPED')),
  indicator_code  text NOT NULL,
  indicator_name  text NOT NULL,
  period          text NOT NULL,                   -- '2025', '2025-Q3', '2025-10'
  value           numeric,
  unit            text NOT NULL,
  collected_at    timestamptz NOT NULL,
  last_seen_run_id uuid NOT NULL,
  UNIQUE (source_id, source_region_scheme, source_region_code, indicator_code, period)
);

CREATE TABLE ingestion_runs (
  run_id          uuid PRIMARY KEY,
  source_id       text NOT NULL REFERENCES sources(source_id),
  dagster_run_id  text,
  mode            text NOT NULL CHECK (mode IN ('FULL','INCREMENTAL')),
  trigger         text NOT NULL CHECK (trigger IN ('SCHEDULE','MANUAL','RETRY')),
  status          text NOT NULL CHECK (status IN ('RUNNING','SUCCEEDED','SUCCEEDED_WITH_WARNINGS','FAILED')),
  checkpoint      jsonb,
  fetched         integer NOT NULL DEFAULT 0,
  inserted        integer NOT NULL DEFAULT 0,
  updated         integer NOT NULL DEFAULT 0,
  unchanged       integer NOT NULL DEFAULT 0,
  quarantined     integer NOT NULL DEFAULT 0,
  marked_deleted  integer NOT NULL DEFAULT 0,
  api_calls       integer NOT NULL DEFAULT 0,
  geocode_calls   integer NOT NULL DEFAULT 0,
  unmapped        integer NOT NULL DEFAULT 0,       -- 지역 매핑 실패 (저장됨, 격리 아님)
  warnings        text[] NOT NULL DEFAULT '{}',
  error           text,
  started_at      timestamptz NOT NULL DEFAULT now(),
  finished_at     timestamptz
);
CREATE INDEX ON ingestion_runs (source_id, started_at DESC);

CREATE TABLE raw_records (
  run_id            uuid NOT NULL REFERENCES ingestion_runs(run_id),
  source_id         text NOT NULL,
  source_record_id  text NOT NULL,
  payload           jsonb NOT NULL,
  fetched_at        timestamptz NOT NULL,
  PRIMARY KEY (run_id, source_id, source_record_id)
);
-- 보존: 최근 성공 실행 3회분만 유지

CREATE TABLE quarantine_records (
  id                uuid PRIMARY KEY,
  run_id            uuid NOT NULL REFERENCES ingestion_runs(run_id),
  source_id         text NOT NULL,
  source_record_id  text,
  stage             text NOT NULL CHECK (stage IN ('VALIDATE','NORMALIZE')),
  reasons           text[] NOT NULL,               -- 'MISSING_NAME', 'COORD_OUT_OF_BOUNDS', 'INVALID_TYPE', ...
  payload           jsonb NOT NULL,
  created_at        timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE source_freshness (
  source_id             text PRIMARY KEY REFERENCES sources(source_id),
  last_success_run_id   uuid REFERENCES ingestion_runs(run_id),
  last_success_at       timestamptz,
  last_attempt_run_id   uuid REFERENCES ingestion_runs(run_id),
  last_attempt_at       timestamptz,
  last_attempt_status   text
);
```

### 역할

| 역할 | 권한 |
|---|---|
| `lc_pipeline` | 전체 DML |
| `lc_reader` | SELECT만. `local-context` 서비스가 사용 |

---

## 3. `memory` DB

```sql
CREATE TABLE tasks (
  task_id        text PRIMARY KEY,                 -- 'T-2026-0001'
  project        text NOT NULL,
  title          text NOT NULL,
  type           text NOT NULL,
  risk_level     text CHECK (risk_level IN ('LOW','MEDIUM','HIGH')),
  state          text NOT NULL,                    -- design.md 4.2 상태 기계
  base_commit    text NOT NULL,
  head_commit    text,
  attempt        smallint NOT NULL DEFAULT 0,
  max_attempts   smallint NOT NULL DEFAULT 3,
  experiment_id  text,                             -- 실험 실행이면 실험군·반복 ID
  definition     jsonb NOT NULL,
  open_issues    text[] NOT NULL DEFAULT '{}',
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE task_events (
  id          bigserial PRIMARY KEY,
  task_id     text NOT NULL REFERENCES tasks(task_id),
  from_state  text,
  to_state    text NOT NULL,
  actor       text NOT NULL,                       -- 'orchestrator', 'human:<id>'
  commit_sha  text,
  detail      jsonb,
  created_at  timestamptz NOT NULL DEFAULT now()
);

-- 개발 Agent 실행 기록: 재현성과 비용 집계 (ADR-0006)
CREATE TABLE agent_runs (
  id               uuid PRIMARY KEY,
  task_id          text NOT NULL REFERENCES tasks(task_id),
  role             text NOT NULL CHECK (role IN ('implementer','reviewer')),
  tool             text NOT NULL,                   -- 'claude-code' | 'codex'
  model            text NOT NULL,                   -- 값을 얻지 못하면 'unknown'
  model_version    text NOT NULL,
  reasoning_level  text NOT NULL,
  session_id       text NOT NULL,
  commit_sha       text,                            -- 실행 종료 시점 head
  input_tokens     integer,
  output_tokens    integer,
  est_cost_usd     numeric(10,4),
  duration_ms      integer,
  outcome          text NOT NULL,                   -- 'COMPLETED' | 'FAILED' | 'TIMEOUT' | 'BUDGET_EXCEEDED'
  verification     jsonb,                           -- 이 실행 이후 게이트·리뷰 결과 요약
  needs_backfill   boolean NOT NULL DEFAULT false,  -- 'unknown' 값이 있으면 true
  started_at       timestamptz NOT NULL,
  finished_at      timestamptz
);

CREATE TABLE gate_results (
  id          bigserial PRIMARY KEY,
  task_id     text NOT NULL REFERENCES tasks(task_id),
  commit_sha  text NOT NULL,
  gate        text NOT NULL,                       -- 'go-lint', 'unit', 'contract', 'acceptance', ...
  status      text NOT NULL CHECK (status IN ('PASS','FAIL','ERROR','SKIPPED')),
  duration_ms integer,
  log_ref     text,
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE review_results (
  id                 uuid PRIMARY KEY,
  task_id            text NOT NULL REFERENCES tasks(task_id),
  commit_sha         text NOT NULL,
  reviewer_session   text NOT NULL,
  verdict            text NOT NULL CHECK (verdict IN ('APPROVED','CHANGES_REQUESTED','NEEDS_HUMAN_REVIEW')),
  summary            text NOT NULL,
  reviewer_tool      text NOT NULL,                 -- 'codex' (ADR-0006)
  model              text NOT NULL,
  model_version      text NOT NULL,
  reasoning_level    text NOT NULL,
  created_at         timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE review_findings (
  id            uuid PRIMARY KEY,
  review_id     uuid NOT NULL REFERENCES review_results(id),
  file          text,
  line          integer,
  severity      text NOT NULL CHECK (severity IN ('BLOCKER','MAJOR','MINOR','NIT')),
  rule_ref      text,
  description   text NOT NULL,
  reproduction  text,
  suggestion    text,
  resolution    text CHECK (resolution IN ('FIXED','ACCEPTED_NOT_FIXED','REJECTED','OPEN')),
  resolved_in   text                                -- commit SHA
);

CREATE TABLE approvals (
  id              uuid PRIMARY KEY,
  task_id         text NOT NULL REFERENCES tasks(task_id),
  commit_sha      text NOT NULL,
  kind            text NOT NULL CHECK (kind IN ('AUTO','HUMAN')),
  approver        text NOT NULL,
  policy_version  text NOT NULL,
  signature       text NOT NULL,                    -- 오케스트레이터 서명 (design.md 4.7)
  created_at      timestamptz NOT NULL DEFAULT now(),
  UNIQUE (task_id, commit_sha)
);

CREATE TABLE memory_items (
  id                uuid PRIMARY KEY,
  project           text NOT NULL,
  kind              text NOT NULL CHECK (kind IN ('EXPERIENCE','REVIEW_LESSON','DECISION_NOTE','ISSUE')),
  title             text NOT NULL,
  problem           text,
  cause             text,
  resolution        text,
  applies_when      text,                           -- 적용 조건
  tags              text[] NOT NULL DEFAULT '{}',
  paths             text[] NOT NULL DEFAULT '{}',   -- 관련 코드·문서 경로
  status            text NOT NULL DEFAULT 'PROPOSED'
                      CHECK (status IN ('PROPOSED','VERIFIED','REJECTED','SUPERSEDED','ARCHIVED')),
  superseded_by     uuid REFERENCES memory_items(id),
  branch            text NOT NULL DEFAULT 'main',
  commit_sha        text,
  task_id           text REFERENCES tasks(task_id),
  author_role       text NOT NULL CHECK (author_role IN ('implementer','reviewer','orchestrator','human')),
  author_id         text NOT NULL,
  evidence          jsonb NOT NULL DEFAULT '{}',    -- {tests:[...], commit:..., review_id:...}
  review_after      date,
  search_tsv        tsvector,
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON memory_items (project, status);
CREATE INDEX ON memory_items USING gin (tags);
CREATE INDEX ON memory_items USING gin (paths);
CREATE INDEX ON memory_items USING gin (search_tsv);

CREATE TABLE memory_status_events (
  id          bigserial PRIMARY KEY,
  memory_id   uuid NOT NULL REFERENCES memory_items(id),
  from_status text,
  to_status   text NOT NULL,
  actor       text NOT NULL,
  reason      text NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE doc_sections (                        -- Git 문서 검색 인덱스 (SSOT 아님)
  path          text NOT NULL,
  anchor        text NOT NULL,
  heading       text NOT NULL,
  content       text NOT NULL,
  authority     text NOT NULL CHECK (authority IN ('RULE','DESIGN','ADR','OTHER')),
  adr_status    text,                               -- ADR이면 Proposed/Accepted/Superseded
  indexed_commit text NOT NULL,
  content_tsv   tsvector,
  PRIMARY KEY (path, anchor)
);

CREATE TABLE doc_update_proposals (
  id          uuid PRIMARY KEY,
  path        text NOT NULL,
  base_commit text NOT NULL,
  patch       text NOT NULL,
  rationale   text NOT NULL,
  task_id     text REFERENCES tasks(task_id),
  proposer    text NOT NULL,
  status      text NOT NULL DEFAULT 'OPEN' CHECK (status IN ('OPEN','APPLIED','REJECTED')),
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE access_logs (
  id              bigserial PRIMARY KEY,
  session_id      text NOT NULL,
  role            text NOT NULL,
  task_id         text,
  tool            text NOT NULL,
  args_hash       text NOT NULL,
  returned_ids    text[] NOT NULL DEFAULT '{}',
  result_tokens   integer,
  latency_ms      integer,
  status          text NOT NULL,
  created_at      timestamptz NOT NULL DEFAULT now()
);
-- 보존: 90일 후 집계본만 남기고 삭제 (기간은 ADR로 확정)
```

### 역할

| 역할 | 권한 |
|---|---|
| `memory_server` | 전체 DML. 역할별 도구 권한은 MCP 서버 애플리케이션에서 강제 |
| `memory_readonly` | SELECT. CI `review-gate`와 실험 집계용 |
