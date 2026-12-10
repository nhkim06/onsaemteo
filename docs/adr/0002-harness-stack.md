# ADR-0002: Harness와 실험 대상의 기술 스택

- 상태: Proposed
- 날짜: 2026-12-10
- 관련: REQUIREMENTS.md 3.2, PLAN.md Phase 2

## 결정 (제안)
| 영역 | 기술 |
|---|---|
| Harness·Runner·Evaluator | Python 3.12 (Orchestrator는 test.md의 제안) |
| MCP Memory 서버 | Python, 공식 MCP SDK, PostgreSQL JSONB |
| Dashboard | Vue.js 3 + Vite |
| 실험 대상 백엔드 | Java 21, Spring Boot 3, Gradle |
| 실험 대상 프론트엔드 | Vue.js 3 + Vite |
| 실험 대상 데이터 | PostgreSQL + PostGIS, Redis, Kafka |
| 실험 대상 검증 도구 | JUnit, Mockito, Testcontainers, ArchUnit, Checkstyle, SpotBugs, ESLint, Vitest, Gitleaks |
| 실행 환경 | Docker Compose, 외부 API Mock 서버 |

## 근거
- 이전 설계의 Go/Python 서비스 배치와 모노레포는 Proposed 상태였고 test.md에서 대체되었다.
- Python은 Claude Code·Codex CLI 실행과 결과 처리, MCP SDK에 적합하다.

## 확정 필요
버전, Redis와 Valkey 중 선택, Memory 저장소(PostgreSQL JSONB / MongoDB).

## Human–AI Discussion

| 항목 | 내용 |
|---|---|
| AI 제안 | 처음 설계는 서비스를 Go와 Python으로 나누었다 |
| Human 의견 | 실험 대상은 Java, Spring Boot, Vue.js로 한다 |
| 차이의 원인 | 기술 선택의 우선순위 차이. 근거는 아직 기록되지 않음 |
| 피드백 | 없음 |
| 최종 판단 | 미결정 (Proposed) |
| 판단 기준 | 미정 |
