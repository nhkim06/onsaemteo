# ADR-0002: Go / Python 서비스 배치

- 상태: Proposed
- 날짜: 2026-12-09
- 관련: architecture.md 1장, project.md 7장

## 배경
project.md는 Go(서비스 백엔드)와 Python(AI, 파이프라인, MCP) 중심 재구성을 초기안으로 둔다. 구체적인 배치가 필요하다.

## 대안
| 대안 | 장점 | 단점 |
|---|---|---|
| A. Go: 온샘터 API, Local Context API / Python: 생성·RAG, 파이프라인, MCP, 오케스트레이터 | 각 언어 생태계에 맞음 (Dagster, LLM SDK는 Python) | 온샘터 내부에 언어 경계 1개 추가 |
| B. 온샘터 전체를 Python | 언어 경계 감소 | project.md의 Go 서비스 백엔드 방향과 불일치 |
| C. 생성 파이프라인도 Go | 단일 언어 | RAG·평가 도구 생태계 약함 |

## 결정
대안 A. 온샘터 API와 생성 워커 사이는 동기 RPC 대신 DB 작업 큐로 연결해 언어 경계의 결합을 줄인다(ADR-0004).

## 결과
- Go와 Python 양쪽의 게이트를 유지해야 한다.
- 계약은 Protobuf로 양 언어 코드를 생성한다(buf generate).
