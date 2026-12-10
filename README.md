# 온샘터 AI & Local Context API

신뢰성 있는 AI Agent 기반 개발 환경을 구축하고, 이를 활용해 지역 맞춤형 교안 서비스(온샘터 AI)와 재사용 가능한 지역·공간 데이터 API(Local Context API)를 개발하는 프로젝트이다.

- 현재 상태: **Phase 0 — 설계** (코드 없음, 설계 문서 Human 검토 중)

## 문서 안내

| 문서 | 내용 |
|---|---|
| [project.md](project.md) | 목적, 문제 정의, 요구사항, 범위, 완료 기준 |
| [architecture.md](architecture.md) | 서비스 경계, 의존성, 데이터 흐름, 저장소 구조 |
| [design.md](design.md) | 기능·파이프라인·Agent Workflow·MCP Memory 상세 설계, 구현 순서 |
| [schema.md](schema.md) | 세 DB(onsaemteo, localcontext, memory)의 스키마와 변경 정책 |
| [api.md](api.md) | Protobuf/HTTP 계약, 오류·페이지네이션·버전 정책, MCP 도구 명세 |
| [glossary.md](glossary.md) | 표준 용어와 코드명 |
| [AGENTS.md](AGENTS.md) | AI Agent 필수 규칙 |
| [testing.md](testing.md) | Quality Gate, 테스트 계층, 수용 테스트 운영 |
| [docs/adr/](docs/adr/) | 기술 결정 기록. 0003–0010 Accepted, 0001–0002 Proposed |
| [docs/experiments/protocol.md](docs/experiments/protocol.md) | MD 기반 vs MCP·검증 환경 비교 실험 설계 |
| [docs/experiments/tunables.md](docs/experiments/tunables.md) | 실험으로 조정할 설정값과 변경 이력 |
| [troubleshooting.md](troubleshooting.md) | 검증된 문제 해결 기록 |

## 실행 방법

저장소 골격(Phase 0 2단계) 이후 작성한다.
