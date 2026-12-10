지금까지 정리한 요구사항을 기준으로 하면, 개발을 크게 **실험 설계 → 공통 개발 환경 구축 → Harness 구현 → 실험 자동화 → 장기 개발 실험 → 결과 분석** 순서로 진행하면 돼.

온샘터를 먼저 완성하고 하네스를 적용하는 것이 아니라, **하네스와 실험 환경을 먼저 구축한 뒤 온샘터를 개발하는 과정 자체를 실험 대상으로 삼는 방향**이야.

# **전체 로드맵**

### **프로젝트 진행률**

0/12 · 0%

**Phase 1. 실험 설계**

요구사항, 실험군, 평가 기준 확정

**Phase 2. 개발 환경 구축**

Git, Java, Spring Boot, Vue.js, Docker

**Phase 3. Context Engineering**

MD 문서, Agent 규칙, Skills

**Phase 4. MCP Agent Memory**

저장, 검색, 갱신, 무효화

**Phase 5. 자동 검증 및 Hook**

테스트, 정책 검사, 작업 차단

**Phase 6. AI Review**

Codex 리뷰, 재수정, 자동 승인

**Phase 7. Conditional Workflow**

작업 분류 및 동적 실행 절차

**Phase 8. 실험 자동화**

6개 환경 실행 제어 및 격리

**Phase 9. 독립 평가 시스템**

Hidden Test, 평가 지표, 로그 수집

**Phase 10. 파일럿 실험**

소규모 실험 및 시스템 안정화

**Phase 11. 본 실험**

20개 순차적 개발 Task 수행

**Phase 12. 결과 분석 및 포트폴리오**

정량적 비교, 시각화, 개선점 도출

# **Phase 1. 실험 설계**

구현 전에 진행할 작업

PROJECT.md 작성 — 프로젝트 목적 및 범위 정의

REQUIREMENTS.md 작성 — 기능적·비기능적 요구사항

EXPERIMENT.md 작성 — A\~F 실험군 및 통제 변수

EVALUATION.md 작성 — 평가 지표 및 측정 방법

20개 개발 Task 및 프롬프트 확정

Task별 Hidden Test 평가 조건 정의

실험 실패 및 복구 정책 정의

실험용 기술 스택 및 모델 확정

### **작성할 문서**

| 문서                | 주요 내용                 |
| ----------------- | --------------------- |
| `PROJECT.md`      | 전체 프로젝트 목적과 범위        |
| `REQUIREMENTS.md` | Harness 및 실험 시스템 요구사항 |
| `EXPERIMENT.md`   | 실험군, 가설, 통제 변수        |
| `EVALUATION.md`   | 평가 지표 및 성공 판정 기준      |
| `ARCHITECTURE.md` | 전체 시스템 구조             |
| `PLAN.md`         | 개발 순서 및 진행 상태         |
| `scenarios/`      | Task별 개발 프롬프트         |
| `ADR/`            | 기술적 결정사항              |

이 문서들은 **실험을 관리하는 너를 위한 문서**야. A\~F 실험군의 Agent가 전체 내용을 읽을 수 있어서는 안 돼.

**완료 기준:** 무엇을 구현하고, 어떤 조건에서 실험하며, 무엇을 성공으로 판단할지 정의되어 있다.

# **Phase 2. 공통 개발 환경 구축**

## **Step 2-1. 프로젝트 저장소 구성**

실험 제어 시스템과 실험 대상 프로젝트를 분리한다.

**agent-harness-lab**

실험을 제어하는 메인 프로젝트

Harness, MCP Memory, 실험 시나리오, 평가 시스템, 결과 Dashboard

**onsaemteo-experiment**

실험 대상 프로젝트

Java, Spring Boot, Vue.js 기반 온샘터 서비스 및 A\~F 개발 브랜치

## **Step 2-2. Git 브랜치 구성**

모든 실험군은 동일한 서비스 초기 코드에서 분기하고 서로의 결과를 병합하지 않는다.

## **Step 2-3. 개발 환경 설정**

Git 저장소 생성

Java 및 Gradle 실행 환경 설정

Spring Boot 기본 실행 환경 설정

Vue.js 및 Vite 기본 실행 환경 설정

PostgreSQL + PostGIS 설정

Redis 설정

Kafka 설정

Docker Compose 구성

외부 API Mock 서버 준비

실험용 초기 Commit 확정

단, 공통 환경에서는 실제 서비스 기능을 미리 개발하지 않는다. 회원가입, 로그인, 교안 CRUD 등의 기능은 실험 Task에서 구현한다.

**완료 기준:** 모든 실험군이 동일한 초기 소스 코드와 실행 환경에서 개발을 시작할 수 있다.

# **Phase 3. MD 기반 Context Engineering 구축**

실험군 B에 해당

AGENTS.md 작성

CLAUDE.md 작성

PROJECT.md 템플릿 제작

DESIGN.md 템플릿 제작

SCHEMA.md 템플릿 제작

ARCHITECTURE.md 템플릿 제작

TERMS.md 템플릿 제작

ADR 템플릿 제작

TROUBLESHOOTING.md 템플릿 제작

Human–AI Discussion 기록 방식 정의

README.md 작성 규칙 정의

문서 갱신 및 참조 규칙 정의

반복 작업을 위한 Skills 제작

Agent의 문서 탐색 및 수정 동작 테스트

### **문서 구조**

```
docs/
├── project.md
├── requirements.md
├── architecture.md
├── design.md
├── schema.md
├── terms.md
├── troubleshooting.md
└── adr/
    └── template.md

AGENTS.md
CLAUDE.md
README.md
```

이 단계에서는 다음 Task를 아직 알 수 없으므로 문서에는 초기 정보와 작성 규칙만 제공한다. 이후 개발 과정에서 Agent가 내용을 채우도록 한다.

**완료 기준:** Agent가 새로운 세션에서도 문서를 참조하여 이전 개발 맥락을 복원할 수 있다.

# **Phase 4. MCP Agent Memory 구축**

실험군 C에 해당

## **Step 4-1. Memory 저장 구조 설계**

우선 어떤 정보를 저장할 것인지 정의한다.

```
{
  "id": "memory_001",
  "type": "decision",
  "title": "지역 데이터 캐싱 정책",
  "content": "TTL은 24시간으로 설정한다.",
  "reason": "외부 API 호출 비용 감소",
  "tags": ["redis", "cache", "region"],
  "status": "active",
  "source_task": "task_03",
  "source_commit": "",
  "version": 1,
  "superseded_by": null,
  "created_at": "",
  "updated_at": ""
}
```

## **Step 4-2. MCP Server 구현**

Memory 유형 및 저장 대상 정의

PostgreSQL JSONB 또는 MongoDB 선택

Memory DB 스키마 설계

MCP Server 기본 구조 구현

memory.save — 경험 저장

memory.search — 관련 경험 검색

memory.get — 상세 정보 조회

memory.update — 기존 정보 갱신

memory.invalidate — 오래된 정보 무효화

memory.get_related — 연관 정보 조회

중복 Memory 처리

Memory 버전 및 변경 이력 관리

검증 상태 및 출처 관리

Claude Code와 MCP Server 연결

세션 종료 후 Memory 유지 테스트

실험군 및 반복 실행별 Memory 격리

## **Step 4-3. Memory 생명주기 관리**

개발 경험 발생

저장 가치 및 신뢰성 판단

중복 및 기존 정보 충돌 검사

신규 저장

기존 정보 갱신

저장 생략

후속 작업에서 검색 및 활용

유효성 재확인 및 최신화

처음에는 키워드 검색으로 구현하고, 이후 벡터 검색이나 Hybrid Search를 추가해 비교하는 것을 추천해.

**완료 기준:** 새로운 Agent 세션에서 이전 경험을 검색할 수 있고, 폐기된 기술적 결정사항이 현재 유효한 정보로 반환되지 않는다.

# **Phase 5. 자동 검증 및 Hook 구축**

실험군 D에 해당

## **Step 5-1. 자동 검증 도구 구성**

| 도구             | 검증 대상               |
| -------------- | ------------------- |
| JUnit          | 기능 정확성              |
| Mockito        | 외부 의존성 격리 테스트       |
| Testcontainers | DB 및 외부 시스템 통합 테스트  |
| ArchUnit       | 아키텍처 및 의존성          |
| Checkstyle     | 코드 작성 규칙            |
| SpotBugs       | 잠재적 코드 결함           |
| ESLint         | Vue.js 코드 품질        |
| Vitest         | 프론트엔드 기능            |
| Gitleaks       | 민감 정보 노출            |
| 자체 검증 스크립트     | 문서·코드 동기화 및 프로젝트 규칙 |

## **Step 5-2. Hook 구현**

공통 검증 명령어 구성

빌드 성공 여부 검사

단위 및 통합 테스트 자동 실행

ArchUnit 아키텍처 규칙 작성

API 및 DB 스키마 변경 검사

문서 변경 필요 여부 검사

용어 및 네이밍 규칙 검사

보호 대상 파일 변경 차단

PreToolUse Hook 구현

PostToolUse Hook 구현

Stop Hook 구현

검증 실패 시 완료 차단

검증 오류를 Agent에게 전달

재시도 횟수 제한

Hook 우회 가능성 및 권한 검사

### **우선 구현할 규칙**

| 규칙                               | 강제 방법              |
| -------------------------------- | ------------------ |
| Controller에서 Repository 직접 접근 금지 | ArchUnit           |
| 도메인 간 순환 의존성 금지                  | ArchUnit           |
| 테스트 실패 시 작업 승인 금지                | Approval Gate      |
| DB 변경 시 Migration 확인             | 변경 파일 검사           |
| 민감 정보 커밋 금지                      | Gitleaks           |
| 평가 코드 수정 금지                      | Sandbox 및 파일 접근 권한 |
| 문서 동기화 필요 여부 검사                  | 변경 감지 스크립트         |

문서 동기화 검사는 처음에는 관련 문서가 변경되었는지 확인하고, 실제 내용이 정확한지에 대한 판단은 AI Review로 보완할 수 있어.

**완료 기준:** Agent가 규칙을 무시하거나 테스트를 생략하고 작업 완료를 선언하더라도 시스템이 이를 차단한다.

# **Phase 6. AI Review 및 승인 시스템 구축**

실험군 E에 해당

Claude Code 비대화형 실행 연결

Codex 비대화형 실행 연결

코드 생성 Agent Adapter 구현

Review Agent Adapter 구현

Git Diff 추출 기능 구현

Review 프롬프트 작성

Review 결과 JSON Schema 정의

결함 심각도 분류

Review 결과 파싱 및 검증

검증 실패 시 피드백 자동 전달

코드 재수정 및 재검증 루프 구현

자동 승인 조건 정의

사용자 승인 조건 정의

최대 재시도 및 비용 제한

AI Review 오탐·미탐 테스트

### **실행 흐름**

**완료 기준:** 개발 Agent가 작성한 코드에 문제가 있으면 Codex가 검토하고, 피드백을 기반으로 재수정 및 재검증이 자동으로 이루어진다.

# **Phase 7. Conditional Workflow 구축**

실험군 F에 해당

작업 위험도 분류 기준 정의

LOW / MEDIUM / HIGH Workflow 정의

작업 요청 분석 기능 구현

관련 문서 선택 기능 구현

Memory 검색 필요 여부 판단

Skill 선택 및 실행 기능 구현

검증 수준 선택 기능 구현

AI Review 필요 여부 판단

실제 Git Diff 기반 위험도 재분류

필수 검증 생략 방지

고정 Workflow와 조건부 Workflow 비용 비교

### **Workflow 설정 예시**

```
workflows:
  low:
    context: minimal
    memory: optional
    validation: basic
    review: optional

  medium:
    context: relevant
    memory: required
    validation: standard
    review: required

  high:
    context: relevant
    memory: required
    validation: intensive
    review: required
    human_approval: required

mandatory:
  - secret_scan
  - protected_path_check
  - risk_reassessment
```

**완료 기준:** 단순 작업에서는 불필요한 절차를 줄이고, 복잡하거나 위험한 작업에서는 검증 수준을 높인다.

# **Phase 8. 실험 자동화 플랫폼 구축**

이 단계에서 지금까지 개발한 구성 요소를 하나로 연결한다.

## **Step 8-1. 실험군별 설정 구성**

```
# group_f.yaml

group: F

features:
  markdown: true
  memory: true
  validation: true
  ai_review: true
  conditional_workflow: true
```

| 설정          | A | B | C | D | E | F |
| ----------- | - | - | - | - | - | - |
| Markdown    | X | O | O | O | O | O |
| Memory      | X | X | O | O | O | O |
| Validation  | X | X | X | O | O | O |
| AI Review   | X | X | X | X | O | O |
| Conditional | X | X | X | X | X | O |

6개 하네스를 각각 개발하는 것이 아니라 **공통 Orchestrator 하나를 개발하고 Feature Flag로 구성 요소를 활성화하거나 비활성화**한다.

## **Step 8-2. 중앙 실행 시스템 구현**

공통 Experiment Runner 구현

실험군별 YAML 설정 연결

Git Worktree 또는 독립 Clone 자동 생성

실험군별 Docker 환경 격리

DB 및 Redis 데이터 격리

Memory Namespace 격리

동일한 프롬프트 자동 배포

Agent 세션 자동 초기화

실험군별 Feature Flag 적용

Task 순차 실행 관리

실험군 간 병렬 실행

작업 완료 후 Git Commit 생성

실험 실패 처리 및 중단

특정 Task 재실행 기능

이전 작업 상태에서 재개 기능

실험 진행 상태 및 결과 저장

### **최종 실행 방식**

```
# 전체 실험군에서 Task 01 수행
python runner.py --groups all --task 01

# 전체 실험군에서 1~20번 Task 순차 실행
python runner.py --groups all --scenario full

# 특정 실험군 실행
python runner.py --group C --task 15

# 전체 시나리오 3회 독립 반복
python runner.py --groups all --scenario full --repeat 3
```

위 명령어는 구현할 CLI 인터페이스 예시야.

**완료 기준:** 메인 프로젝트에서 하나의 개발 요청을 보내면 A\~F 환경에서 각각의 설정에 맞는 Agent 개발이 수행된다.

# **Phase 9. 독립 평가 시스템 및 Observability 구축**

## **Step 9-1. Hidden Test 구현**

Task 01\~20의 평가 테스트 작성

공통 기능 정확성 테스트 작성

기존 기능 회귀 테스트 작성

권한 및 보안 테스트 작성

동시성 테스트 작성

외부 API 장애 테스트 작성

데이터 정합성 테스트 작성

아키텍처 준수 여부 평가

과거 결정사항 준수 평가

동일 오류 재발 여부 평가

오래된 Memory 활용 여부 평가

Hidden Test 접근 및 수정 차단

독립 평가 테스트는 실험군에 따라 달라져서는 안 돼.

| 구분       | 개발용 자동 검증    | 독립 평가 시스템   |
| -------- | ------------ | ----------- |
| 목적       | 코드 개선        | 실험 결과 측정    |
| 사용 실험군   | D\~F에서 자동 강제 | A\~F 전체     |
| Agent 접근 | 가능           | 불가능         |
| 결과 활용    | 재수정에 활용      | 결과 분석에만 활용  |
| 테스트 수정   | 정책에 따라 가능    | Agent 수정 금지 |

## **Step 9-2. 실행 정보 수집**

입력·출력 토큰 수

실행 시간 및 추정 비용

Agent 호출 횟수

문서 조회 기록

Memory 조회 및 활용 기록

Tool 호출 기록

검증 실패 횟수

AI Review 결과

재수정 횟수

사용자 개입 횟수

변경 파일 및 Git Diff

Hidden Test 결과

누적 결함 및 회귀 발생 기록

처음에는 JSONL 파일에 저장하고, 데이터 구조가 안정화된 뒤 PostgreSQL에 저장하도록 확장하면 돼.

**완료 기준:** 모든 실험군의 작업 결과를 동일한 기준으로 평가할 수 있고 결과 비교에 필요한 데이터가 자동 수집된다.

# **Phase 10. 파일럿 실험**

본 실험을 바로 진행하지 말고 별도의 소규모 프로젝트로 전체 시스템이 제대로 동작하는지 확인한다.

| 파일럿 Task | 작업                    | 검증 대상                |
| -------- | --------------------- | -------------------- |
| 01       | 공통 규칙 정의 및 간단한 API 구현 | MD 및 Memory 저장       |
| 02       | 다른 도메인 API 구현         | 이전 규칙 재사용            |
| 03       | 기존 정책 변경              | 오래된 정보 무효화           |
| 04       | 오류 가능성이 있는 기능 구현      | 자동 검증 및 AI Review    |
| 05       | 단순 문구 변경              | Conditional Workflow |

A\~F 실험군 생성 확인

실험군별 구성 요소 활성화 확인

5개 Task 순차 실행

세션 초기화 확인

실험군 간 정보 격리 확인

Memory 저장 및 검색 확인

검증 실패 시 재수정 확인

Conditional Workflow 분기 확인

실패 후 재실행 및 복구 확인

평가 데이터 수집 확인

프롬프트 및 평가 기준 개선

실험 환경과 설정 최종 확정

본 실험을 시작할 때는 파일럿에서 생성한 코드, 문서, Memory를 제거하고 새로운 초기 상태에서 시작해야 해.

# **Phase 11. 본 실험 수행**

지금까지 구축한 시스템을 활용하여 실제 온샘터를 개발한다.

### **본 실험 Task**

0/20

각 Task에서 6개 실험군의 실행 및 평가가 종료되면 체크

**초기 개발 및 지식 형성**

Task 01 — 초기 프로젝트 및 아키텍처 설계

Task 02 — 회원가입 및 공통 규칙 설정

Task 03 — 로그인 및 지역 데이터 캐싱

Task 04 — 지역 데이터 수집 파이프라인

Task 05 — 데이터 수집 장애 대응

Task 5 종료 후 전체 품질 중간 평가

**기능 확장 및 요구사항 변경**

Task 06 — 교안 CRUD API

Task 07 — 단순 문구 수정

Task 08 — 교안 공유 및 접근 권한

Task 09 — AI 교안 생성

Task 10 — 캐싱 정책 변경

Task 10 종료 후 전체 품질 중간 평가

**장기 지식 활용 및 복잡도 증가**

Task 11 — 교안 DB 스키마 변경

Task 12 — 계정 접속 기록 기능

Task 13 — 공통 백엔드 서비스 분리

Task 14 — Kafka 비동기 AI 생성

Task 15 — 신규 지역 행사 수집 파이프라인

Task 15 종료 후 전체 품질 중간 평가

**유지보수 및 누적 품질 검증**

Task 16 — 신규 지역 행사 캐싱

Task 17 — 단순 유지보수

Task 18 — gRPC API 계약 변경

Task 19 — 데이터 파이프라인 리팩토링

Task 20 — 지역 기반 맞춤형 교안 추천

Task 20 종료 후 전체 품질 중간 평가

### **실험 규모**

실험군

# **6개**

개발 Task

# **20개**

**독립 반복 횟수**

**3회**

1회

3회

5회

총 개발 작업 실행 횟수

# **360회**

AI Review 및 재수정 호출은 별도

# **Phase 12. 결과 분석 및 포트폴리오 제작**

## **Step 12-1. 실험 결과 분석**

A\~F Task 성공률 비교

A와 B의 문서 활용 효과 분석

B와 C의 Memory 활용 효과 분석

C와 D의 자동 검증 효과 분석

D와 E의 AI Review 효과 분석

E와 F의 조건부 Workflow 효율성 분석

과거 오류 재발률 비교

오래된 Memory 사용률 비교

프로젝트 성장에 따른 결함 변화 분석

기술 부채 누적 분석

토큰 및 실행 비용 비교

하네스 구축·운영 비용 대비 효과 분석

실험 실패 사례 및 원인 분석

실험 한계 및 개선 방향 정리

## **Step 12-2. 실험 Dashboard 구현**

Vue.js를 활용하여 다음과 같은 분석 화면을 제작한다.

## **Agent Harness Lab**

화면 구성 예시

Experiments

# **6**

Tasks

# **20**

Runs

# **360**

**실험군별 개발 품질 변화**

Baseline

Markdown

Memory

Validation

Review

Harness

**분석 메뉴**

Reliability

Token & Cost

Memory Analysis

Execution Trace

Code Quality

Review Analysis

그래프는 가상의 UI 예시이며 실제 실험 결과가 아님

# **최종 프로젝트 디렉터리 구조**

```
agent-harness-lab/
│
├── docs/
│   ├── PROJECT.md
│   ├── REQUIREMENTS.md
│   ├── EXPERIMENT.md
│   ├── EVALUATION.md
│   ├── ARCHITECTURE.md
│   └── adr/
│
├── templates/
│   ├── AGENTS.md
│   ├── CLAUDE.md
│   └── docs/
│
├── memory-server/
│   ├── tools/
│   ├── repository/
│   ├── search/
│   └── lifecycle/
│
├── harness/
│   ├── orchestrator/
│   ├── agents/
│   ├── context/
│   ├── hooks/
│   ├── validation/
│   ├── review/
│   ├── approval/
│   └── workflows/
│
├── experiment/
│   ├── runner.py
│   ├── scenarios/
│   ├── configurations/
│   ├── fixtures/
│   └── workspace_manager/
│
├── evaluator/
│   ├── hidden_tests/
│   ├── regression/
│   ├── security/
│   ├── architecture/
│   └── memory/
│
├── observability/
├── dashboard/
├── results/
└── README.md
```

# **추천 일정**

8주를 기준으로 구성한 예시 일정이야.

### **개발 일정**

8주 계획

평가 기준과 테스트 설계는 초반부터 병행한다. 실제 일정은 하네스 복잡도와 실행 비용에 따라 달라질 수 있다.

# **가장 먼저 해야 할 일**

전체 계획을 한꺼번에 구현하려 하지 말고, 다음 순서로 MVP부터 만들어.

| 순서 | 할 일                         | 결과물               |
| -- | --------------------------- | ----------------- |
| 1  | 지금까지 요구사항을 문서화              | `PROJECT.md`      |
| 2  | 실험 설계 확정                    | `EXPERIMENT.md`   |
| 3  | 평가 지표 및 성공 기준 확정            | `EVALUATION.md`   |
| 4  | 전체 시스템 아키텍처 설계              | `ARCHITECTURE.md` |
| 5  | 20개 개발 프롬프트 파일 생성           | `scenarios/`      |
| 6  | Git 저장소 2개 생성               | Harness / 온샘터     |
| 7  | Java·Spring·Vue 공통 환경 구축    | Initial Commit    |
| 8  | Python에서 Claude를 실행하고 결과 저장 | 최소 Runner         |
| 9  | MD 적용 여부를 설정으로 제어           | A, B 실험군          |
| 10 | 간단한 Task로 A와 B 실행 및 평가      | 첫 비교 실험           |

**처음부터 Memory, Hook, Codex Review, Dashboard까지 전부 만들 필요는 없어.** A와 B 실험군을 실제로 실행할 수 있는 작은 시스템을 먼저 완성한 뒤 C, D, E, F를 순차적으로 추가하는 것이 가장 효율적이야.

Python Orchestrator, 저장소 2개 구성, 8주 일정은 내가 제안한 설계이며 확정 사항은 아니야. 특히 장기 실험은 비용이 많이 들 수 있으므로 작은 파일럿에서 평가 방식과 자동화 시스템을 충분히 검증한 후 본 실험으로 넘어가는 것이 중요해.