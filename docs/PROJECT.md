# PROJECT — Agent Harness Lab

- 상태: Phase 1 (실험 설계)
- 문서 독자: 실험 관리자(Human). **실험군 A~F의 Agent는 이 문서를 읽을 수 없어야 한다.**
- 근거: 「2026년 제8회 K-디지털 트레이닝 해커톤 예선심사과제_시고르방범대」(온샘터 AI 기획서), 실험 계획(test.md).
- 원칙: 이 문서의 개선 효과는 검증할 가설이다. 구현 완료나 측정된 성과를 뜻하지 않는다.

## 1. 목적

AI 코딩 Agent에게 어떤 개발 환경(하네스)을 제공할 때 장기 개발의 신뢰성, 일관성, 효율이 달라지는지 통제된 실험으로 측정한다.

온샘터를 먼저 완성하고 하네스를 적용하는 것이 아니다. **하네스와 실험 환경을 먼저 구축한 뒤, 온샘터를 개발하는 과정 자체를 실험 대상으로 삼는다.**

## 2. 연구 질문

같은 개발 요청을 순서대로 20개 수행할 때, 하네스 구성 요소를 하나씩 추가하면 결과가 어떻게 달라지는가?

| 추가 요소 | 비교 | 질문 |
|---|---|---|
| Markdown 문서 | A → B | 문서 기반 Context Engineering이 맥락 유지에 도움이 되는가 |
| MCP Memory | B → C | 구조화된 경험 저장·검색이 문서만 쓸 때보다 나은가 |
| 자동 검증·Hook | C → D | 시스템이 검증을 강제하면 결함과 규칙 위반이 줄어드는가 |
| AI Review | D → E | 독립 리뷰가 자동 검증이 놓친 결함을 잡는가 |
| Conditional Workflow | E → F | 작업 위험도에 따라 절차를 조절하면 품질을 유지하며 비용이 줄어드는가 |

"효과 없음"이나 "비용 대비 이득이 작음"도 유효한 결론이다.

## 3. 구성

| 저장소 | 역할 | 기술 |
|---|---|---|
| `agent-harness-lab` (이 저장소) | 실험 제어: Harness, MCP Memory, 실험 시나리오, 독립 평가, 결과 Dashboard | Python(제안), Vue.js(Dashboard) |
| `onsaemteo-experiment` | 실험 대상: 온샘터 서비스와 A~F 개발 브랜치 | Java, Spring Boot, Vue.js |

저장소 분리와 Python Orchestrator는 제안 단계이다([ADR-0001](adr/0001-two-repositories.md), [ADR-0002](adr/0002-harness-stack.md)).

## 4. 실험 대상: 온샘터

온샘터는 지방 소규모 학교 교사의 다과목 수업 준비 부담을 줄이는 서비스이다. 교사가 동료의 검증된 교안을 Fork하고, 지역 공공데이터와 AI로 자기 학교에 맞게 고친다.

실험에서는 이 서비스를 20개 Task로 나눠 Agent가 순서대로 개발한다. 서비스 요구사항은 [REQUIREMENTS.md](REQUIREMENTS.md) 3장, Task 프롬프트는 [experiment/scenarios/](../experiment/scenarios/)에 있다.

## 5. 범위

**포함**
- 공통 Orchestrator와 Feature Flag 기반 6개 실험군 구성
- MD 문서 템플릿, MCP Memory 서버, 검증 Hook, Codex 리뷰 루프, 조건부 Workflow
- 실험 Runner, 작업 공간 격리, Hidden Test 기반 독립 평가, 실행 로그 수집
- 파일럿 실험(5 Task), 본 실험(20 Task × 6군 × 반복), 결과 분석과 Dashboard

**제외**
- 온샘터의 실서비스 운영, 결제, B2G 라이선스, 실사용자 평가
- 공통 초기 코드에 서비스 기능을 미리 구현하는 것. 회원가입, 로그인, 교안 CRUD 등은 실험 Task에서 Agent가 구현한다.

## 6. 문서 체계

| 문서 | 내용 |
|---|---|
| [PROJECT.md](PROJECT.md) | 목적, 연구 질문, 범위 |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Harness·실험 시스템 요구사항, 실험 대상 서비스 요구사항 |
| [EXPERIMENT.md](EXPERIMENT.md) | 실험군, 가설, 통제 변수, 실행·복구 정책, 조정 가능 설정값 |
| [EVALUATION.md](EVALUATION.md) | 평가 지표, 성공 판정, Task별 Hidden Test 조건 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 전체 시스템 구조 |
| [PLAN.md](PLAN.md) | 개발 순서와 진행 상태 |
| [adr/](adr/) | 기술 결정 기록 |
| [experiment/scenarios/](../experiment/scenarios/) | Task별 개발 프롬프트 |

## 7. 완료 기준 (프로젝트 전체)

- [ ] 하나의 명령으로 A~F 실험군이 같은 Task를 각자의 설정으로 수행한다.
- [ ] 실험군 간 코드, DB, Memory, 세션이 격리된다.
- [ ] 모든 실험군이 Agent가 접근할 수 없는 같은 Hidden Test로 평가된다.
- [ ] 토큰, 비용, 시간, 도구 호출, 리뷰, 재수정, 개입 기록이 자동 수집된다.
- [ ] 본 실험 결과가 원본 데이터, 집계, 실패 사례, 한계와 함께 보고된다.
- [ ] 측정 결과와 미검증 가설, 팀 기획 유래 내용과 개인 구현 범위를 구분해 설명할 수 있다.
