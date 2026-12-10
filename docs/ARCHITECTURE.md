# ARCHITECTURE — Agent Harness Lab 시스템 구조

- 상태: Phase 1 초안
- 문서 독자: 실험 관리자. 실험군 Agent 비공개.

## 1. 전체 구조

```mermaid
flowchart LR
    subgraph LAB[agent-harness-lab]
        R[Experiment Runner] --> O[Orchestrator]
        CFG[configurations/<br/>group_a~f.yaml] --> R
        SC[scenarios/<br/>Task 프롬프트] --> R
        O --> CTX[context<br/>MD 템플릿 주입]
        O --> MEM[memory-server<br/>MCP]
        O --> HK[hooks / validation]
        O --> RV[review<br/>Codex Adapter]
        O --> WF[workflows<br/>위험도 분류]
        O --> AG[agents<br/>Claude Code Adapter]
        EV[evaluator<br/>Hidden Test] --> RES[(results/)]
        OBS[observability] --> RES
        RES --> DB[dashboard]
    end

    subgraph WS[실험 작업 공간: 실험군 × 반복]
        CL[onsaemteo-experiment<br/>독립 Clone / Worktree]
        DC[Docker Compose<br/>PostgreSQL+PostGIS, Redis, Kafka, Mock API]
    end

    AG -->|코드 작성| CL
    RV -->|Diff 검토| CL
    HK -->|검증 실행| CL
    EV -->|세션 종료 후 별도 실행| CL
    AG -.MCP.-> MEM
```

## 2. 저장소

| 저장소 | 내용 |
|---|---|
| `agent-harness-lab` | 실험 관리 문서, Harness, Memory 서버, 시나리오, Hidden Test, 결과 |
| `onsaemteo-experiment` | 공통 초기 코드(`main`의 초기 Commit)와 실험군별 브랜치 `exp/<run_id>/<group>` |

- 모든 실험군은 같은 초기 Commit에서 분기한다. 서로의 결과를 병합하지 않는다.
- 공통 초기 코드에는 실행 골격만 둔다: Gradle 프로젝트, Spring Boot 기동, Vue + Vite 기동, Docker Compose, 외부 API Mock 서버. 서비스 기능은 넣지 않는다.

## 3. Orchestrator와 Feature Flag

```mermaid
flowchart TD
    T[Task 프롬프트] --> W{conditional_workflow?}
    W -- 예 --> CLS[위험도 분류 LOW/MEDIUM/HIGH]
    W -- 아니오 --> FIX[고정 절차]
    CLS --> PREP
    FIX --> PREP[Context 준비<br/>markdown / memory 플래그]
    PREP --> DEV[Claude Code 실행]
    DEV --> V{validation?}
    V -- 예 --> GATE[검증 명령 + Stop Hook]
    GATE -- 실패, 한도 내 --> DEV
    GATE -- 통과 --> RVQ
    V -- 아니오 --> RVQ{ai_review?}
    RVQ -- 예 --> CODEX[Codex 리뷰]
    CODEX -- 수정 요청, 한도 내 --> DEV
    CODEX -- 승인 --> RE
    RVQ -- 아니오 --> RE[Diff 기반 위험도 재분류<br/>F만]
    RE --> CM[Commit 생성]
    CM --> EVAL[Hidden Test 평가]
```

| 플래그 | 꺼져 있을 때 | 켜져 있을 때 |
|---|---|---|
| `markdown` | 작업 공간에 문서 템플릿 없음, 문서 지시 없음 | `templates/` 내용을 초기 Commit 위에 추가 |
| `memory` | MCP 서버 미연결 | 실험군·반복 전용 Namespace로 MCP 연결 |
| `validation` | Hook 없음. Agent가 자율적으로 테스트 | Hook 설치, 검증 실패 시 완료 차단 |
| `ai_review` | 리뷰 없음 | Codex 리뷰와 재수정 루프 |
| `conditional_workflow` | 켜진 모든 요소를 항상 최고 수준으로 | 위험도 등급별 설정 적용 |

**Workflow 등급 설정 (F)**

```yaml
workflows:
  low:    { context: minimal,  memory: optional, validation: basic,     review: optional }
  medium: { context: relevant, memory: required, validation: standard,  review: required }
  high:   { context: relevant, memory: required, validation: intensive, review: required, human_approval: required }
mandatory: [secret_scan, protected_path_check, risk_reassessment]
```

## 4. MCP Memory 서버

**항목 구조**

```json
{
  "id": "memory_001",
  "namespace": "run_20270110/C/r1",
  "type": "decision | experience | issue | convention",
  "title": "지역 데이터 캐싱 정책",
  "content": "TTL은 24시간으로 설정한다.",
  "reason": "외부 API 호출 비용 감소",
  "tags": ["redis", "cache", "region"],
  "status": "active | superseded | invalidated",
  "verification": "unverified | verified",
  "source_task": "task_03",
  "source_commit": "",
  "version": 1,
  "superseded_by": null,
  "created_at": "",
  "updated_at": ""
}
```

| 도구 | 동작 |
|---|---|
| `memory.save` | 중복·충돌 검사 후 신규 저장, 기존 항목 갱신 제안, 생략 중 하나 |
| `memory.search` | 키워드·태그·유형 검색. `active`만 반환. 검증 상태 표시 |
| `memory.get` | 상세와 변경 이력 |
| `memory.update` | 새 버전 생성, 이전 버전 보존 |
| `memory.invalidate` | `invalidated` 또는 `superseded`로 변경, 대체 항목 연결 |
| `memory.get_related` | 태그·출처 Task 기준 연관 항목 |

- 저장소: PostgreSQL JSONB를 제안한다. MongoDB와의 선택은 ADR로 확정한다.
- Namespace는 `run_id/group/repeat`이다. 다른 Namespace는 조회되지 않는다.
- 검증 상태 정책은 [ADR-0004](adr/0004-memory-governance.md)와 EXPERIMENT.md 7장의 미결정 사항을 따른다.

## 5. 검증과 Hook

| Hook | 역할 |
|---|---|
| PreToolUse | 보호 경로 쓰기 차단, 금지 명령 차단 |
| PostToolUse | 파일 변경 후 빠른 검사(포맷, 비밀정보) |
| Stop | 공통 검증 명령 실행. 실패하면 완료를 거부하고 오류를 Agent에게 돌려줌 |

- 공통 검증 명령은 실험 대상 저장소의 스크립트 하나(`./verify.sh`)로 묶는다. Hook과 Approval Gate가 같은 명령을 쓴다.
- 보호 경로: Hook 설정, 검증 스크립트, 평가 관련 파일. Agent의 쓰기 권한 밖에 둔다.

## 6. AI Review와 승인

- Codex 입력: Task 프롬프트, `git diff`, 검증 결과, (Memory 사용 시) 관련 Memory. 개발 Agent의 대화는 넣지 않는다.
- 출력 JSON: `verdict`(`APPROVED`/`CHANGES_REQUESTED`/`NEEDS_HUMAN_REVIEW`), `findings[]`(파일, 라인, 심각도, 근거, 재현, 제안), 리뷰 모델 정보.
- 심각도 BLOCKER·MAJOR가 있으면 승인할 수 없다. Orchestrator가 강제한다.
- 승인 기록은 커밋 SHA에 묶는다. 승인 후 변경이 생기면 다시 검증한다([ADR-0005](adr/0005-approval-gate.md)).

## 7. 작업 공간 격리

| 자원 | 격리 방법 |
|---|---|
| 코드 | 실험군·반복마다 독립 Clone (Worktree는 `.git` 공유로 정보가 새지 않는지 확인 후 선택) |
| 컨테이너 | Docker Compose 프로젝트 이름 `exp_<run>_<group>_<repeat>`, 포트 자동 할당 |
| DB·Redis·Kafka | 컨테이너별 독립 볼륨. Task 사이에는 유지, 회차 사이에는 폐기 |
| Memory | Namespace |
| Agent 설정 | 작업 공간마다 독립 홈 디렉터리. 사용자 전역 설정·메모리를 읽지 않게 함 |
| Hidden Test | 이 저장소에만 존재. 평가 시 읽기 전용으로 별도 컨테이너에 마운트 |

**주의:** Claude Code의 사용자 전역 설정과 자동 메모리가 실험 작업 공간에 섞이면 A 실험군에도 Memory가 생긴다. 실험 실행 시 전역 설정을 비운 별도 환경을 쓴다.

## 8. 실행 기록

`results/<run_id>/<group>/<repeat>/task_<NN>/`

```
config.json        # 설정 스냅샷, 모델·버전·추론 수준
events.jsonl       # Agent 메시지, 도구 호출, Hook 결과, Memory 조회
diff.patch
validation.json    # D~F
review.json        # E~F
hidden_test.json
metrics.json       # 토큰, 비용, 시간, 재시도, 개입
```

## 9. 디렉터리 구조

```
agent-harness-lab/
├── docs/            PROJECT, REQUIREMENTS, EXPERIMENT, EVALUATION, ARCHITECTURE, PLAN, adr/
├── templates/       AGENTS.md, CLAUDE.md, docs/    (Phase 3)
├── memory-server/   tools/, repository/, search/, lifecycle/    (Phase 4)
├── harness/         orchestrator/, agents/, context/, hooks/, validation/, review/, approval/, workflows/
├── experiment/      runner.py, scenarios/, configurations/, fixtures/, workspace_manager/
├── evaluator/       hidden_tests/, regression/, security/, architecture/, memory/    (Phase 9)
├── observability/
├── dashboard/       (Phase 12)
├── results/         (Git 제외)
└── README.md
```

## 10. CLI

```bash
python experiment/runner.py --groups all --task 01
python experiment/runner.py --groups all --scenario full
python experiment/runner.py --group C --task 15
python experiment/runner.py --groups all --scenario full --repeat 3
```
