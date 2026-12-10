# REQUIREMENTS — Harness 및 실험 시스템 요구사항

- 상태: Phase 1 초안
- 문서 독자: 실험 관리자. 실험군 Agent 비공개.
- 우선순위: **MVP** = A·B 첫 비교 실험에 필요, **P1** = C~F 실험군에 필요, **P2** = 분석·편의

## 1. Harness 기능 요구사항

### 1.1 Orchestrator와 실험군 구성

| ID | 요구사항 | 우선순위 |
|---|---|---|
| HR-ORC-01 | 하나의 공통 Orchestrator가 Feature Flag(`markdown`, `memory`, `validation`, `ai_review`, `conditional_workflow`)로 구성 요소를 켜고 끈다. 실험군마다 별도 하네스를 만들지 않는다 | MVP |
| HR-ORC-02 | 실험군 설정은 YAML(`group_a.yaml` ~ `group_f.yaml`)로 정의한다 | MVP |
| HR-ORC-03 | Agent 실행은 Adapter로 추상화한다. 개발 Agent는 Claude Code 비대화형 실행, 리뷰 Agent는 Codex 비대화형 실행이다 | MVP / P1 |
| HR-ORC-04 | 모든 Agent 실행의 도구, 모델명, 버전, 추론 수준을 기록한다. 확인할 수 없으면 `unknown`으로 남긴다 | MVP |

### 1.2 Markdown Context (실험군 B~F)

| ID | 요구사항 | 우선순위 |
|---|---|---|
| HR-MD-01 | 실험 대상 저장소에 넣을 템플릿을 제공한다: `AGENTS.md`, `CLAUDE.md`, `README.md`, `docs/{project,requirements,architecture,design,schema,terms,troubleshooting}.md`, `docs/adr/template.md`. `design.md`는 HCI의 User Interface Design Principles를 기준으로 화면을 설계하고 적용 원칙을 적게 한다(ADR-0006) | MVP |
| HR-MD-02 | 템플릿에는 초기 정보와 작성·갱신·참조 규칙만 넣는다. 이후 Task 내용을 미리 쓰지 않는다 | MVP |
| HR-MD-03 | ADR마다 Human–AI Discussion(AI 제안, Human 의견, 차이의 원인, 피드백, 최종 판단, 판단 기준)을 필수로 기록한다(ADR-0006) | MVP |
| HR-MD-04 | 반복 작업용 Skills를 제공한다 | P1 |
| HR-MD-05 | 새 세션에서 Agent가 문서로 이전 맥락을 복원하는지 확인하는 테스트를 둔다 | MVP |

### 1.3 MCP Agent Memory (실험군 C~F)

| ID | 요구사항 | 우선순위 |
|---|---|---|
| HR-MEM-01 | MCP 도구: `memory.save`, `memory.search`, `memory.get`, `memory.update`, `memory.invalidate`, `memory.get_related` | P1 |
| HR-MEM-02 | Memory 항목은 유형, 제목, 내용, 이유, 태그, 상태, 출처 Task·Commit, 버전, 대체 항목, 생성·수정 시각을 가진다(ARCHITECTURE.md 4장) | P1 |
| HR-MEM-03 | 저장 시 중복과 기존 항목 충돌을 검사하고, 신규 저장·갱신·생략 중 하나를 고른다 | P1 |
| HR-MEM-04 | 버전과 변경 이력을 남긴다. 무효화·대체된 항목은 기본 검색에서 현재 유효한 정보로 반환하지 않는다 | P1 |
| HR-MEM-05 | 검증 상태와 출처를 관리한다. Agent는 미검증 항목만 기록하고, 기본 검색은 검증된 항목만 반환한다(ADR-0004, 실험군 C 적용 방식은 미결정) | P1 |
| HR-MEM-06 | 실험군·반복 실행별로 Memory Namespace를 격리한다 | P1 |
| HR-MEM-07 | 초기 검색은 키워드·태그 기반이다. 벡터·Hybrid 검색은 이후 비교 실험으로 추가한다 | P1 / P2 |
| HR-MEM-08 | 세션 종료 후에도 Memory가 유지된다 | P1 |

### 1.4 자동 검증과 Hook (실험군 D~F)

| ID | 요구사항 | 우선순위 |
|---|---|---|
| HR-VAL-01 | 공통 검증 명령 하나로 빌드, 단위·통합 테스트, ArchUnit, Checkstyle, SpotBugs, ESLint, Vitest, Gitleaks, 자체 검증 스크립트를 실행한다 | P1 |
| HR-VAL-02 | Claude Code의 PreToolUse, PostToolUse, Stop Hook을 구현한다 | P1 |
| HR-VAL-03 | 검증 실패 시 완료를 차단하고 오류를 Agent에게 전달한다. 재시도 횟수를 제한한다 | P1 |
| HR-VAL-04 | 보호 대상 파일(평가 코드, 검증 설정, Hook) 변경을 차단한다 | P1 |
| HR-VAL-05 | API·DB 스키마 변경 시 Migration과 문서 변경 여부를 검사한다 | P1 |
| HR-VAL-06 | 용어·네이밍 규칙을 검사한다 | P2 |
| HR-VAL-07 | Hook 우회 가능성과 권한을 점검하는 테스트를 둔다 | P1 |

**우선 구현할 규칙**

| 규칙 | 강제 방법 |
|---|---|
| Controller에서 Repository 직접 접근 금지 | ArchUnit |
| 도메인 간 순환 의존성 금지 | ArchUnit |
| 테스트 실패 시 작업 승인 금지 | Approval Gate |
| DB 변경 시 Migration 확인 | 변경 파일 검사 |
| 민감 정보 커밋 금지 | Gitleaks |
| 평가 코드 수정 금지 | Sandbox 및 파일 접근 권한 |
| 문서 동기화 필요 여부 검사 | 변경 감지 스크립트 (내용 정확성은 AI Review로 보완) |

### 1.5 AI Review와 승인 (실험군 E~F)

| ID | 요구사항 | 우선순위 |
|---|---|---|
| HR-REV-01 | Git Diff, 원래 Task 요청, 검증 결과를 Codex에 전달한다. 개발 Agent의 대화와 자기 평가는 전달하지 않는다 | P1 |
| HR-REV-02 | 리뷰 결과는 JSON Schema(판정, 결함 목록: 파일·라인·심각도·근거·재현·제안)를 따른다. 스키마 위반은 재요청 후 실패 처리한다 | P1 |
| HR-REV-03 | 판정이 수정 요청이면 피드백을 개발 Agent에게 자동 전달하고 재수정·재검증한다 | P1 |
| HR-REV-04 | 리뷰와 승인은 커밋 SHA에 귀속한다. 이후 변경이 생기면 다시 검증한다(ADR-0005) | P1 |
| HR-REV-05 | 자동 승인 조건과 사용자 승인 조건을 분리한다 | P1 |
| HR-REV-06 | 최대 재시도 횟수와 비용 한도를 둔다 | P1 |
| HR-REV-07 | 주입한 결함으로 리뷰의 오탐·미탐을 측정한다 | P2 |

### 1.6 Conditional Workflow (실험군 F)

| ID | 요구사항 | 우선순위 |
|---|---|---|
| HR-WF-01 | 작업 요청을 분석해 LOW / MEDIUM / HIGH로 분류한다 | P1 |
| HR-WF-02 | 등급별로 Context 범위, Memory 사용, 검증 수준, 리뷰 여부, Human 승인 여부를 정한다 | P1 |
| HR-WF-03 | 실제 Git Diff를 기준으로 위험도를 다시 분류한다 | P1 |
| HR-WF-04 | 비밀정보 검사, 보호 경로 검사, 위험도 재분류는 등급과 무관하게 항상 실행한다 | P1 |
| HR-WF-05 | 고정 Workflow(E)와 조건부 Workflow(F)의 비용을 비교할 수 있게 기록한다 | P1 |

### 1.7 실험 자동화

| ID | 요구사항 | 우선순위 |
|---|---|---|
| HR-RUN-01 | CLI: `--groups all|<list>`, `--group`, `--task`, `--scenario full|pilot`, `--repeat N` | MVP |
| HR-RUN-02 | 실험군·반복마다 독립 Clone 또는 Git Worktree를 만든다 | MVP |
| HR-RUN-03 | 실험군별 Docker 환경, DB, Redis, Kafka, Memory Namespace를 격리한다 | MVP / P1 |
| HR-RUN-04 | 모든 실험군에 같은 프롬프트를 배포한다. Task마다 Agent 세션을 새로 시작한다 | MVP |
| HR-RUN-05 | Task는 순차 실행하고, 실험군끼리는 병렬 실행할 수 있다 | MVP / P1 |
| HR-RUN-06 | Task 종료 후 Git Commit을 만든다. 실험군 간 결과를 병합하지 않는다 | MVP |
| HR-RUN-07 | 실패 처리, 중단, 특정 Task 재실행, 중단 지점부터 재개를 지원한다 | MVP |
| HR-RUN-08 | 진행 상태와 결과를 저장한다 | MVP |

### 1.8 독립 평가와 Observability

| ID | 요구사항 | 우선순위 |
|---|---|---|
| HR-EVAL-01 | Hidden Test는 이 저장소에만 두고, Agent 세션이 끝난 뒤 별도 환경에서 실행한다. Agent는 읽거나 수정할 수 없다 | MVP |
| HR-EVAL-02 | 모든 실험군에 같은 Hidden Test를 적용한다 | MVP |
| HR-EVAL-03 | 평가 범주: 기능, 회귀, 권한·보안, 동시성, 외부 API 장애, 데이터 정합성, 아키텍처, 과거 결정 준수, 오류 재발, 오래된 Memory 사용 | MVP / P1 |
| HR-OBS-01 | 수집 항목은 EVALUATION.md 4장을 따른다 | MVP |
| HR-OBS-02 | 처음에는 JSONL로 저장하고, 구조가 안정되면 PostgreSQL로 옮긴다 | MVP / P2 |
| HR-DASH-01 | Vue.js Dashboard: 실험군별 품질 변화, 신뢰성, 토큰·비용, Memory 분석, 실행 추적, 코드 품질, 리뷰 분석 | P2 |

## 2. 비기능 요구사항

| ID | 요구사항 |
|---|---|
| NF-01 재현성 | 같은 초기 Commit, 프롬프트, 모델 설정, 설정 파일로 다시 실행할 수 있다. 실행마다 설정 스냅샷을 저장한다 |
| NF-02 격리 | 한 실험군의 코드, 데이터, Memory, 로그가 다른 실험군에 보이지 않는다 |
| NF-03 비공개 | 실험 관리 문서(`docs/`), 시나리오 전체 목록, Hidden Test는 실험군 Agent에게 보이지 않는다 |
| NF-04 비용 통제 | 실행 단위·Task 단위·전체 비용 상한을 두고, 넘으면 중단하고 기록한다 |
| NF-05 보안 | 비밀키와 개인정보를 로그·Memory·커밋에 남기지 않는다 |
| NF-06 관측 | 실패 원인을 실행 로그만으로 추적할 수 있다 |

## 3. 실험 대상 서비스 요구사항 (온샘터)

Task 프롬프트를 만들 때 근거가 되는 서비스 요구사항이다. Agent에게는 이 문서가 아니라 Task 프롬프트만 전달한다.

### 3.1 서비스 개요

| 영역 | 내용 | 관련 Task |
|---|---|---|
| 계정 | 학교 이메일 기반 회원가입·로그인, 접속 기록 | 02, 03, 12 |
| 지역 데이터 | 외부 공공데이터 수집·정제·저장, 지역·반경 조회, 캐싱, 장애 대응 | 03, 04, 05, 10, 15, 16, 19 |
| 교안 | 교안 CRUD, 공유·Fork, 접근 권한, 스키마 변경 | 06, 08, 11 |
| AI | 교안 초안 생성, 성취기준 근거 검증, 비동기 처리 | 09, 14 |
| 플랫폼 | 공통 백엔드 서비스 분리, gRPC 계약 | 13, 18 |
| 추천 | 지역 기반 맞춤형 교안 추천 | 20 |

### 3.2 기술 스택 (실험 대상, 제안)

Java 21, Spring Boot 3, Gradle, Vue.js 3 + Vite, PostgreSQL + PostGIS, Redis, Kafka, Docker Compose, gRPC(Task 18), 외부 API Mock 서버. 버전은 [ADR-0002](adr/0002-harness-stack.md)에서 확정한다.

### 3.3 이전 설계에서 확정한 서비스 결정사항

2026-12-09에 Human이 확정한 결정이다. 실험에서는 해당 Task 프롬프트의 요구사항으로 전달한다. Agent가 스스로 설계하도록 둘 부분과 구분하기 위함이다.

| 결정 | 내용 | 반영 Task |
|---|---|---|
| 교안 원본 보호 | 교안 내용은 수정할 수 없는 리비전으로 저장한다. 수정은 새 리비전을 만든다. Fork는 특정 리비전을 참조하고 검증 상태를 이어받지 않는다. GitHub식 버전 관리는 향후 개선으로 남긴다 | 06, 08 |
| 지역 데이터 접근 추상화 | 교안 등 서비스 코드는 지역 데이터에 인터페이스 하나로만 접근한다. 처음에는 내부 모듈, 이후 별도 서비스 호출로 바꾼다 | 04, 13 |
| 조회와 수집의 분리 | 조회 경로는 DB를 읽기만 한다. 응답의 데이터 상태가 "데이터 없음", "오래됨", "마지막 수집 실패"를 구분한다 | 04, 05 |
| 안전한 삭제 | 삭제는 완료된 전체 수집에서만 판단한다. 수집 건수가 직전 대비 80% 미만이면 삭제를 건너뛴다 | 05, 15, 19 |
| 지역 코드 | 내부 표준은 행정안전부 10자리 법정동 코드이다. 좌표는 WGS84로 통일한다. 좌표 기반 경계 매핑, 주소는 지오코딩 후 매핑한다. 원본 코드와 체계를 보존한다. 행정동 통계는 변환하지 않는다. 매핑 실패는 임의 지정하지 않고 미매핑으로 관리한다 | 04, 15 |
| 생성 재시도 | 검증에 실패한 섹션만 최대 2회 다시 생성한다 | 09 |
| 서비스 AI | OpenAI API를 쓴다. 임베딩은 `text-embedding-3-small`, 1536차원이다. 생성·임베딩 모델은 인터페이스와 어댑터로 추상화한다. 생성 모델 세부 버전은 품질·비용 비교 후 확정한다 | 09, 14, 20 |

### 3.4 test.md와 충돌하는 이전 결정

| 이전 결정 | test.md | 처리 제안 (Human 확인 필요) |
|---|---|---|
| 생성 작업은 별도 브로커 없이 PostgreSQL 작업 큐 | Task 14가 Kafka 비동기 AI 생성 | Task 09는 동기 생성, Task 14에서 Kafka로 전환. PostgreSQL 작업 큐 결정은 폐기 |
| Go/Python 서비스, 모노레포 (Proposed였음) | Java/Spring Boot/Vue, 저장소 2개 | test.md를 따른다 |
| Local Context 분리는 측정 후 확정 | Task 13에서 분리를 요구 | 실험에서는 Task 13 요구사항으로 분리. 측정 근거는 실험 결과 분석에서 다룸 |
| 개발 Agent 모델은 세션마다 사용자가 선택 | 실험은 통제 변수가 필요 | 실험 회차 안에서는 모델과 추론 수준을 고정(ADR-0003) |
