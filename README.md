# Agent Harness Lab

AI 코딩 Agent에게 주는 개발 환경(하네스)이 장기 개발의 신뢰성과 효율에 어떤 차이를 만드는지 측정하는 실험 저장소이다. 실험 대상은 온샘터 서비스 개발이며, 별도 저장소 `onsaemteo-experiment`에서 진행한다.

- 현재 상태: **Phase 1 — 실험 설계** (코드 없음)
- 실험군: A Baseline, B Markdown, C Memory, D Validation, E Review, F Harness. 각 실험군은 앞 실험군에 구성 요소 하나를 더한다.

> 이 저장소의 `docs/`, `experiment/scenarios/`, `evaluator/`는 실험 관리자용이다. 실험군 Agent의 작업 공간에 넣지 않는다.

## 문서

| 문서 | 내용 |
|---|---|
| [docs/PROJECT.md](docs/PROJECT.md) | 목적, 연구 질문, 범위 |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | Harness·실험 시스템 요구사항, 실험 대상 서비스 요구사항 |
| [docs/EXPERIMENT.md](docs/EXPERIMENT.md) | 실험군, 가설, 통제 변수, 실패·복구 정책, 조정 가능 설정값 |
| [docs/EVALUATION.md](docs/EVALUATION.md) | 평가 지표, 성공 판정, Task별 Hidden Test 조건 |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | 시스템 구조, 격리, 실행 기록 |
| [docs/PLAN.md](docs/PLAN.md) | 개발 순서와 진행 상태 |
| [docs/adr/](docs/adr/) | 기술 결정 기록 |
| [experiment/scenarios/](experiment/scenarios/) | 본 실험 20개, 파일럿 5개 Task 프롬프트 |

## 실행

Phase 8 이후 작성한다. 예정된 CLI:

```bash
python experiment/runner.py --groups all --scenario full --repeat 3
```
