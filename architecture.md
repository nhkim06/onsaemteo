# Architecture — 온샘터 AI & Local Context API

- 상태: Draft (Phase 0 설계안, Human 승인 전)
- 상위 문서: [project.md](project.md)
- 책임: 서비스 경계, 의존성, 배포 및 데이터 흐름. 상세 동작은 [design.md](design.md), 스키마는 [schema.md](schema.md), 계약은 [api.md](api.md)에서 다룬다.
- 표기: `(ADR-NNNN)`은 근거 ADR을 뜻한다. 상태는 8장 결정 현황을 본다.

## 1. 시스템 구성 요약

시스템은 세 개의 **런타임 영역**과 하나의 **개발 환경 영역**으로 나뉜다.

| 영역 | 컴포넌트 | 언어 | 책임 |
|---|---|---|---|
| 온샘터 AI | `apps/web` | TypeScript (Next.js) | 교사용 UI: Fork Hub, 커리큘럼 빌더, 산출물 편집, 생성 상태 표시 |
| 온샘터 AI | `services/onsaemteo-api` | Go | 교안·Fork·커리큘럼·산출물·생성 작업의 소유자. 인증, 권한, 상태 전이 |
| 온샘터 AI | `services/onsaemteo-ai` | Python | 성취기준 RAG, 4-역할 생성 파이프라인(큐레이터·설계자·생성자·검증자), 생성 작업 워커 |
| Local Context | `services/local-context` | Go | 지역·장소·지역통계 조회 API (gRPC + gRPC-Gateway). 읽기 전용 |
| Local Context | `pipelines/local-context` | Python (Dagster) | 외부 공공데이터 수집·정제·표준화·Upsert·갱신 이력 |
| AI 개발 환경 | `tools/orchestrator` | Python | 작업 분류, Context 조회, Agent 호출, Quality Gate, 승인 상태 전이 |
| AI 개발 환경 | `tools/memory-mcp` | Python | MCP Project Memory 서버 (문서 조회, 리뷰·작업·경험 저장) |
| AI 개발 환경 | `experiments/` | Python / Shell | 실험 과제, 독립 수용 테스트, 실행기, 집계 |

```mermaid
flowchart LR
    subgraph Onsaemteo[온샘터 AI]
        W[apps/web<br/>Next.js] -->|HTTP/JSON| G[onsaemteo-api<br/>Go]
        G -->|gRPC| AI[onsaemteo-ai<br/>Python]
        G --> ODB[(onsaemteo DB<br/>PostgreSQL + pgvector)]
        AI --> ODB
    end

    subgraph LC[Local Context]
        LCA[local-context<br/>Go gRPC + Gateway] --> LDB[(localcontext DB<br/>PostgreSQL + PostGIS)]
        P[pipelines/local-context<br/>Dagster] --> LDB
        EXT[외부 공공데이터·지오코딩<br/>TourAPI, 문화유산, 법정동 경계 등] --> P
    end

    G -->|gRPC, 공개 계약 v1| LCA
    AI -->|gRPC, 공개 계약 v1| LCA
    DEMO[지역 검색 데모<br/>테스트 소비자] -->|HTTP/JSON| LCA

    subgraph Dev[AI 개발 환경]
        O[orchestrator] --> IA[Implementation Agent]
        O --> RA[Review Agent]
        IA --> M[memory-mcp]
        RA --> M
        O --> M
        M --> MDB[(memory DB<br/>PostgreSQL)]
        M --> GIT[(Git 문서<br/>SSOT)]
    end
```

## 2. 서비스 경계와 소유권

### 2.1 데이터 소유 원칙

- 각 DB는 하나의 서비스만 **쓴다**. 다른 서비스는 해당 서비스의 API로만 접근한다.
- 예외는 `onsaemteo-ai` 워커이다. 생성 작업 테이블과 산출물 초안 테이블에 쓰기 권한을 갖는다. 이 범위는 DB 역할(role)로 제한한다. (ADR-0004)
- `local-context` 서비스는 `localcontext` DB에 **읽기 전용** 역할로 접속한다. 쓰기는 파이프라인만 수행한다. 조회 경로와 수집 경로의 장애가 서로 전파되지 않게 하기 위함이다(LC-05).
- `memory` DB는 서비스 운영 DB와 다른 데이터베이스, 다른 역할로 격리한다(project.md 6.5).

| DB | 쓰기 주체 | 읽기 주체 | 확장 |
|---|---|---|---|
| `onsaemteo` | onsaemteo-api, onsaemteo-ai(제한) | 동일 | pgvector |
| `localcontext` | pipelines/local-context | local-context (read-only role) | PostGIS |
| `memory` | memory-mcp | memory-mcp, orchestrator(read) | (P2) pgvector |

로컬과 초기 배포에서는 하나의 PostgreSQL 인스턴스에 세 개의 database를 둔다. 운영 분리가 필요해지면 인스턴스를 분리한다.

### 2.2 의존 방향

```
apps/web ──► onsaemteo-api ──► onsaemteo-ai
                    │                 │
                    └──────► local-context ◄── 지역 검색 데모
```

- Local Context는 교육 도메인(교안, 성취기준, 학년 등)을 **알지 못한다**. 역방향 의존 금지는 정적 검사로 강제한다([testing.md](testing.md) 설계 준수 게이트).
- `onsaemteo-ai`는 `onsaemteo-api`를 호출하지 않는다. 작업은 DB 작업 큐로 전달받고, 결과도 DB에 기록한다. 순환 호출을 막기 위함이다.
- 공유 코드는 `proto/`(계약)와 `libs/`(언어별 공통 유틸)로 한정한다. 도메인 모델을 공유 라이브러리로 만들지 않는다.

## 3. 단계별 진화: 내부 모듈에서 독립 서비스로

project.md 4.1의 분리 원칙을 **포트-어댑터** 구조로 구현한다. 온샘터 쪽 코드는 처음부터 인터페이스(`LocalContextPort`)에만 의존한다.

| 단계 | 구조 | 온샘터 쪽 어댑터 |
|---|---|---|
| Phase 1 | `onsaemteo-api/internal/localcontext` 패키지가 외부 API를 직접 호출하고 결과를 자체 테이블에 저장 | `inprocess` 어댑터 |
| Phase 1 측정 | 외부 호출 횟수, 지연, 실패 영향, 재사용 요구를 기록 | 계측 데코레이터 |
| Phase 3 | `services/local-context` + 파이프라인으로 이전. 공개 계약 v1 발행 | `grpc` 어댑터 (설정으로 전환) |

```mermaid
flowchart LR
    UC[교안 맞춤화 유스케이스] --> PORT[[LocalContextPort]]
    PORT -.Phase 1.-> IN[inprocess 어댑터<br/>internal/localcontext]
    PORT -.Phase 3.-> GR[grpc 어댑터<br/>local-context v1 클라이언트]
```

- Phase 1의 `internal/localcontext` 패키지는 `internal/lesson` 등 교육 도메인 패키지를 import하지 않는다.
- 포트의 메서드는 처음부터 v1 공개 계약의 의미(지역, 장소, 반경 검색, 데이터 기준 시점)와 맞춘다. 이전 시 유스케이스 코드 변경을 없애기 위함이다.
- 분리 여부의 최종 판단은 Phase 1 측정 결과와 함께 ADR-0003에서 확정한다. 측정 결과 분리가 불리하면 그 결과도 기록한다.

## 4. 주요 데이터 흐름

### 4.1 교안 Fork → 맞춤 생성 → 검증

```mermaid
sequenceDiagram
    participant T as 교사(Web)
    participant API as onsaemteo-api
    participant DB as onsaemteo DB
    participant W as onsaemteo-ai 워커
    participant LC as local-context

    T->>API: Fork(lesson_plan_id, revision)
    API->>DB: 새 교안 + 원본 리비전 참조 저장
    T->>API: 커리큘럼 조건 입력(수준, 시수, 지역)
    T->>API: 생성 요청
    API->>DB: generation_job(QUEUED) 저장
    API-->>T: job_id
    W->>DB: 작업 획득(SKIP LOCKED)
    W->>DB: 성취기준 벡터 검색
    W->>LC: 지역 장소/통계 조회
    W->>W: 큐레이터 → 설계자 → 생성자 → 검증자
    W->>DB: 섹션별 결과, 근거, 검증 결과 저장
    T->>API: 진행 상태 조회(폴링)
    T->>API: 편집 후 확정
```

- 생성은 비동기 작업이다. 진행률·실패·재시도 상태는 `generation_jobs`에 저장한다(OS-07).
- 작업 큐는 PostgreSQL의 `FOR UPDATE SKIP LOCKED`로 구현한다. 별도 브로커는 측정된 필요가 생길 때 도입한다(ADR-0004).
- 진행 상태 전달은 초기에 폴링을 쓴다. SSE는 P1로 둔다.

### 4.2 지역 데이터 수집과 조회

```mermaid
sequenceDiagram
    participant D as Dagster 스케줄
    participant P as 파이프라인
    participant X as 외부 API
    participant L as localcontext DB
    participant A as local-context API

    D->>P: run(source, mode)
    P->>L: ingestion_run(RUNNING)
    P->>X: 페이지 단위 수집 (Timeout, Retry/Backoff, 할당량)
    P->>L: raw 저장
    P->>P: 검증, 정제, 지역·좌표 표준화
    P->>L: 유효 레코드 Upsert / 무효 레코드 격리
    P->>L: ingestion_run 결과, source_freshness 갱신
    A->>L: 조회 (read-only)
    A-->>A: 응답에 data_status(as_of, 최신성) 포함
```

조회 API는 수집 실패와 무관하게 마지막 정상 데이터를 반환한다. 응답의 `data_status`가 "데이터 없음"과 "갱신 실패로 오래됨"을 구분한다(LC-05).

### 4.3 개발 Agent 워크플로우

상세 상태 기계는 [design.md](design.md) 4장에 둔다. 아키텍처 수준의 원칙은 다음과 같다.

- 오케스트레이터가 Agent 실행, 게이트 실행, 상태 전이를 강제한다. Agent의 자율 판단에 맡기지 않는다.
- Implementation Agent와 Review Agent는 별도 프로세스·세션·권한 토큰으로 실행한다.
- 최종 강제 지점은 GitHub Actions이다. `review-gate` 필수 상태 검사가 head commit에 대한 `APPROVED` 리뷰와 승인 기록을 확인한다. 로컬 오케스트레이터를 우회해도 Merge할 수 없게 한다.

## 5. 저장소 구조

초기에는 **모노레포**를 사용한다(ADR-0001). 서비스는 독립 빌드·독립 배포 단위로 유지한다.

```
onsaemteo/
├── AGENTS.md                 # Agent 필수 규칙 (MCP 접근법 포함)
├── README.md
├── project.md  architecture.md  design.md  schema.md  api.md
├── glossary.md  testing.md  troubleshooting.md
├── docs/
│   ├── adr/                  # NNNN-title.md
│   └── experiments/          # 프로토콜, 실행 기록, 결과
├── proto/
│   ├── localcontext/v1/      # 공개 계약
│   ├── onsaemteo/v1/         # 웹 대상 API
│   └── onsaemteo/internal/v1/# api ↔ ai 내부 계약
├── apps/web/
├── services/
│   ├── onsaemteo-api/        # cmd/, internal/{lesson,curriculum,artifact,generation,localcontext,auth}
│   ├── onsaemteo-ai/         # rag/, generation/, worker/
│   └── local-context/        # cmd/, internal/{region,place,stats,status}
├── pipelines/local-context/  # Dagster assets, sources/, normalize/
├── tools/
│   ├── orchestrator/
│   └── memory-mcp/
├── skills/                   # implement-api, review-code, write-adr, ...
├── experiments/
│   ├── tasks/                # 과제 정의 (Agent 노출)
│   └── acceptance/           # 독립 수용 테스트 (Agent 비노출, 별도 저장소로 이전 가능)
├── migrations/{onsaemteo,localcontext,memory}/
├── deploy/                   # docker-compose.yml, 환경별 설정
└── .github/workflows/
```

- `experiments/acceptance/`는 실험 중 Agent 작업 트리에서 제외한다. 실험 실행 시 별도 위치에서 주입한다([docs/experiments/protocol.md](docs/experiments/protocol.md)).
- 저장소 간 변경 실험(project.md 8.2)을 위해 `services/local-context`와 `proto/localcontext`는 Phase 3에서 별도 저장소로 추출할 수 있게 경로 의존을 두지 않는다.

## 6. 배포 및 실행 환경

| 환경 | 구성 |
|---|---|
| 로컬 | Docker Compose: postgres(PostGIS + pgvector 이미지), local-context, onsaemteo-api, onsaemteo-ai, dagster(webserver + daemon), web, memory-mcp |
| CI | GitHub Actions: 언어별 검사, 테스트 DB 컨테이너, buf lint/breaking, 수용 테스트, review-gate |
| 시연/배포 (P1) | AWS EC2 + RDS(PostgreSQL) + S3(산출물 파일). 비용과 범위에 따라 결정(project.md 7) |

- 비밀정보는 환경 변수와 `.env.local`(Git 제외)로만 주입한다. 외부 API 키, 모델 API 키를 커밋하지 않는다.
- 모든 서비스는 `/healthz`(프로세스 생존)와 `/readyz`(DB 연결 확인)를 제공한다.

## 7. 교차 관심사

| 관심사 | 방침 |
|---|---|
| 관측 | 구조화 JSON 로그, 요청 ID(`x-request-id`) 전파. 파이프라인은 `run_id` 기준 지표 기록. Phase 4 이후 OpenTelemetry 도입 검토 |
| 시간 | 저장은 UTC `timestamptz`. 표시만 Asia/Seoul |
| 좌표 | WGS84(EPSG:4326), 경도·위도 순서. 거리 단위는 미터 |
| 지역 코드 | 10자리 법정동 코드. 원본 코드와 체계를 함께 보존. 매핑 실패는 `UNMAPPED` (ADR-0008) |
| 개인정보 | 학생 개인식별정보를 저장하지 않는다. 모델 호출 전 입력 필터를 거친다([design.md](design.md) 2.6) |
| 서비스 AI | OpenAI API. 생성은 `TextGenerator`, 임베딩은 `Embedder`(`text-embedding-3-small`, 1536차원) 인터페이스 뒤에 둔다. 호출은 `onsaemteo-ai`에서만 수행 (ADR-0006) |
| 개발 Agent | 구현은 Claude Code, 리뷰는 Codex. 실행 컨텍스트와 권한 분리. 모델·버전·추론 수준 기록 (ADR-0006) |
| 비용 | 서비스 AI 비용(`onsaemteo.model_calls`)과 개발 Agent 비용(`memory.agent_runs`)을 따로 집계 |
| 외부 지오코딩 | 파이프라인에서만 호출. 결과 캐시, 할당량 관리 (ADR-0008) |
| 캐시 | 초기 미도입. LC-07 측정 후 Redis/Valkey 중 하나를 ADR로 선택 |
| 설정값 | 근거 없는 초기 수치는 [tunables.md](docs/experiments/tunables.md)에서 관리하고 실험으로 조정 |

## 8. 결정 현황

| ADR | 주제 | 상태 | 내용 |
|---|---|---|---|
| [0001](docs/adr/0001-monorepo.md) | 저장소 구조 | Proposed | 모노레포, Phase 3에 추출 가능 구조 |
| [0002](docs/adr/0002-service-language-split.md) | Go/Python 서비스 배치 | Proposed | 표 1의 배치 |
| [0003](docs/adr/0003-local-context-separation.md) | Local Context 분리 방식 | Accepted | 단일 포트, Phase 1 내부 어댑터 → Phase 3 gRPC 어댑터. 독립 분리는 측정 후 확정 |
| [0004](docs/adr/0004-generation-job-queue.md) | 생성 작업 전달 방식 | Accepted | PostgreSQL 작업 큐, 실패 섹션만 최대 2회 재생성 |
| [0005](docs/adr/0005-mcp-memory-design.md) | MCP Memory 구조 | Accepted | Agent는 PROPOSED만 기록, 기본 검색은 VERIFIED만 |
| [0006](docs/adr/0006-agent-runtime-and-models.md) | 서비스 AI·개발 Agent | Accepted | OpenAI(생성 모델 버전은 비교 후), Claude Code 구현, Codex 리뷰 |
| [0007](docs/adr/0007-approval-policy.md) | 승인 강제·위험도 | Accepted | SHA 귀속 서명 승인 + CI 필수 검사. 위험도 표는 초기값 |
| [0008](docs/adr/0008-region-code-system.md) | 지역 코드 체계 | Accepted | 10자리 법정동 코드, 경계 기반 매핑, 지오코딩 |
| [0009](docs/adr/0009-lesson-plan-revisions.md) | 교안 원본 보호 | Accepted | 불변 리비전, 리비전 참조 Fork, 검증 상태 비승계 |
| [0010](docs/adr/0010-local-data-read-write-separation.md) | 조회·수집 분리, 안전한 삭제 | Accepted | 읽기 전용 조회, 데이터 상태 3구분, 80% 기준 삭제 건너뛰기 |
