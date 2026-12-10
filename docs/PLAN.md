# PLAN — 개발 순서와 진행 상태

- 상태 갱신: 2026-12-10
- 원칙: 하네스와 실험 환경을 먼저 만들고, 온샘터 개발 과정 자체를 실험한다. 전체를 한 번에 만들지 않고 **A·B를 실제로 돌리는 작은 시스템부터** 완성한 뒤 C~F를 순서대로 추가한다.

## 1. MVP 순서 (가장 먼저 할 일)

| 순서 | 할 일 | 결과물 | 상태 |
|---|---|---|---|
| 1 | 요구사항 문서화 | `docs/PROJECT.md`, `docs/REQUIREMENTS.md` | 초안 |
| 2 | 실험 설계 확정 | `docs/EXPERIMENT.md` | 초안, 미결정 사항 있음 |
| 3 | 평가 지표와 성공 기준 확정 | `docs/EVALUATION.md` | 초안 |
| 4 | 전체 시스템 아키텍처 설계 | `docs/ARCHITECTURE.md` | 초안 |
| 5 | 20개 개발 프롬프트 파일 생성 | `experiment/scenarios/` | 초안 |
| 6 | Git 저장소 2개 생성 | Harness / 온샘터 | 대기 |
| 7 | Java·Spring·Vue 공통 환경 구축 | 초기 Commit | 대기 |
| 8 | Python에서 Claude Code를 실행하고 결과 저장 | 최소 Runner | 대기 |
| 9 | MD 적용 여부를 설정으로 제어 | A, B 실험군 | 대기 |
| 10 | 간단한 Task로 A와 B 실행·평가 | 첫 비교 실험 | 대기 |

## 2. 전체 로드맵

| Phase | 내용 | 실험군 | 완료 기준 | 상태 |
|---|---|---|---|---|
| 1 | 실험 설계 | — | 무엇을 구현하고, 어떤 조건에서 실험하며, 무엇을 성공으로 판단할지 정의됨 | 진행 중 |
| 2 | 공통 개발 환경 | 전체 | 모든 실험군이 같은 초기 코드와 실행 환경에서 시작 가능 | 대기 |
| 3 | MD Context Engineering | B | 새 세션에서 문서로 이전 맥락 복원 | 대기 |
| 4 | MCP Agent Memory | C | 새 세션에서 이전 경험 검색, 폐기된 결정이 유효 정보로 반환되지 않음 | 대기 |
| 5 | 자동 검증·Hook | D | 규칙 무시나 테스트 생략 후 완료 선언을 시스템이 차단 | 대기 |
| 6 | AI Review·승인 | E | Codex 리뷰 피드백으로 재수정·재검증이 자동 수행 | 대기 |
| 7 | Conditional Workflow | F | 단순 작업은 절차 축소, 위험 작업은 검증 강화 | 대기 |
| 8 | 실험 자동화 | 전체 | 하나의 요청으로 A~F가 각 설정대로 개발 | 대기 |
| 9 | 독립 평가·Observability | 전체 | 같은 기준 평가, 비교 데이터 자동 수집 | 대기 |
| 10 | 파일럿 실험 | 전체 | 5개 Task로 전체 시스템 동작 확인, 설정 확정 | 대기 |
| 11 | 본 실험 | 전체 | 20개 Task × 6군 × 반복 완료 | 대기 |
| 12 | 결과 분석·포트폴리오 | — | 정량 비교, 시각화, 개선점 | 대기 |

## 3. Phase별 작업 목록

### Phase 1. 실험 설계
- [x] PROJECT.md — 목적과 범위
- [x] REQUIREMENTS.md — 기능·비기능 요구사항
- [x] EXPERIMENT.md — A~F 실험군과 통제 변수
- [x] EVALUATION.md — 평가 지표와 측정 방법
- [x] 20개 개발 Task와 프롬프트 초안
- [x] Task별 Hidden Test 평가 조건 초안
- [x] 실험 실패·복구 정책 초안
- [x] 문서 작성 원칙: UI 설계 원칙, Human–AI Discussion (ADR-0006)
- [ ] 미결정 사항 결정 (EXPERIMENT.md 7장, REQUIREMENTS.md 3.4)
- [ ] 실험용 기술 스택과 모델 확정 (ADR-0002, ADR-0003)

### Phase 2. 공통 개발 환경
- [ ] 저장소 2개 생성, 브랜치 규칙 확정
- [ ] Java·Gradle, Spring Boot 기본 실행
- [ ] Vue.js·Vite 기본 실행
- [ ] PostgreSQL + PostGIS, Redis, Kafka
- [ ] Docker Compose
- [ ] 외부 API Mock 서버 (지역 API, TourAPI형 장소, 행사, 지오코딩, OpenAI 호환)
- [ ] 실험용 초기 Commit 확정 (서비스 기능 없음)

### Phase 3. MD Context Engineering (B)
- [ ] AGENTS.md, CLAUDE.md
- [ ] docs 템플릿: project, requirements, architecture, design, schema, terms, troubleshooting, adr/template
- [ ] design.md 템플릿에 UI 설계 원칙 적용 절, ADR 템플릿에 Human–AI Discussion 절 (ADR-0006)
- [ ] README 작성 규칙, 문서 갱신·참조 규칙
- [ ] Skills
- [ ] 문서 탐색·수정 동작 테스트

### Phase 4. MCP Agent Memory (C)
- [ ] 저장 대상과 유형 정의, 저장소 선택(PostgreSQL JSONB / MongoDB)
- [ ] 스키마, MCP 서버 기본 구조
- [ ] save / search / get / update / invalidate / get_related
- [ ] 중복 처리, 버전·변경 이력, 검증 상태·출처
- [ ] Claude Code 연결, 세션 종료 후 유지 테스트
- [ ] 실험군·반복별 격리

### Phase 5. 자동 검증·Hook (D)
- [ ] 공통 검증 명령, 빌드·테스트 자동 실행
- [ ] ArchUnit 규칙, API·DB 변경 검사, 문서 변경 필요 검사, 용어 검사
- [ ] 보호 파일 변경 차단
- [ ] PreToolUse / PostToolUse / Stop Hook
- [ ] 실패 시 완료 차단, 오류 전달, 재시도 제한
- [ ] Hook 우회 가능성 점검

### Phase 6. AI Review·승인 (E)
- [ ] Claude Code·Codex 비대화형 실행, Adapter
- [ ] Git Diff 추출, 리뷰 프롬프트, 결과 JSON Schema, 심각도 분류
- [ ] 파싱·검증, 피드백 전달, 재수정·재검증 루프
- [ ] 자동·사용자 승인 조건, 재시도·비용 제한
- [ ] 오탐·미탐 테스트

### Phase 7. Conditional Workflow (F)
- [ ] 위험도 기준, LOW/MEDIUM/HIGH Workflow
- [ ] 요청 분석, 문서 선택, Memory 필요 판단, Skill 선택, 검증 수준·리뷰 필요 판단
- [ ] Diff 기반 재분류, 필수 검증 생략 방지
- [ ] 고정 vs 조건부 비용 비교

### Phase 8. 실험 자동화
- [ ] Runner, YAML 설정, Clone 자동 생성, Docker·DB·Redis·Memory 격리
- [ ] 프롬프트 배포, 세션 초기화, Feature Flag 적용
- [ ] Task 순차 실행, 실험군 병렬 실행, Commit 생성
- [ ] 실패 처리, 재실행, 재개, 상태 저장

### Phase 9. 독립 평가·Observability
- [ ] Task 01~20 Hidden Test, 회귀·보안·동시성·장애·정합성 테스트
- [ ] 아키텍처·과거 결정·재발·오래된 Memory 평가
- [ ] Hidden Test 접근·수정 차단
- [ ] 실행 정보 수집 (JSONL)

### Phase 10. 파일럿
- [ ] 파일럿 Task P01~P05 실행 ([scenarios/pilot](../experiment/scenarios/pilot/))
- [ ] 실험군 생성·플래그·세션 초기화·격리·Memory·재수정·분기·재실행·데이터 수집 확인
- [ ] 프롬프트·평가 기준 개선, 설정값 확정 (EXPERIMENT.md 6장)
- [ ] 파일럿 산출물(코드, 문서, Memory) 제거 후 새 초기 상태 준비

### Phase 11. 본 실험 (0/20)
- [ ] Task 01~05 → 중간 평가
- [ ] Task 06~10 → 중간 평가
- [ ] Task 11~15 → 중간 평가
- [ ] Task 16~20 → 최종 평가

### Phase 12. 결과 분석·포트폴리오
- [ ] EVALUATION.md 5장 분석
- [ ] Vue.js Dashboard
- [ ] 실패 사례, 한계, 개선 방향

## 4. 일정 (제안, 8주)

평가 기준과 테스트 설계는 초반부터 병행한다. 실제 일정은 하네스 복잡도와 실행 비용에 따라 달라진다.

| 주 | 내용 |
|---|---|
| 1 | Phase 1 확정, Phase 2 공통 환경 |
| 2 | Phase 3, 최소 Runner, A·B 첫 비교 (MVP 완료) |
| 3 | Phase 4 Memory, Hidden Test 작성 시작 |
| 4 | Phase 5 검증·Hook |
| 5 | Phase 6 Review, Phase 7 Workflow |
| 6 | Phase 8 자동화 완성, Phase 9 평가 완성, Phase 10 파일럿 |
| 7 | Phase 11 본 실험 |
| 8 | Phase 12 분석·Dashboard |
