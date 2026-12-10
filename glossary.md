# Glossary — 표준 용어

- 책임: 용어 정의와 코드·API 명명 일관성. 새 개념을 코드에 도입하기 전에 이 문서에 먼저 추가한다.
- 규칙: 같은 개념에 다른 이름을 쓰지 않는다. "금지 표현"은 코드 식별자, API 필드, DB 컬럼에 쓰지 않는다.

## 1. 온샘터 AI

| 한국어 | 코드명 (타입 / 테이블) | 정의 | 금지 표현 |
|---|---|---|---|
| 교안 | `LessonPlan` / `lesson_plans` | 교사가 소유하는 수업 자료의 컨테이너. 메타데이터와 리비전 목록을 가진다 | `Lesson`, `Plan`, `Course` |
| 리비전 | `LessonPlanRevision` / `lesson_plan_revisions` | 교안 내용의 불변 스냅샷 | `Version`(교안에 한해) |
| 복제(Fork) | `Fork`, `forked_from_revision_id` | 다른 교안의 특정 리비전을 자신의 새 교안으로 복사하는 행위 | `Copy`, `Clone` |
| 원본 | `origin` | Fork 대상이었던 리비전 | `parent`(계보 API의 직접 부모 외) |
| 커리큘럼 | `Curriculum` / `curricula` | 교안에 학생 수준·시수·지역을 적용한 주차별 계획 | `Syllabus`, `Schedule` |
| 주차 | `CurriculumWeek`, `week_no` | 커리큘럼의 한 주 단위 계획 | `Session`, `Lesson` |
| 차시 | `hours` | 수업 시간 단위 | `period` |
| 산출물 | `Artifact` / `artifacts` | 주차별로 생성되는 지도안·워크북·루브릭 | `Output`, `Document` |
| 지도안 | `LESSON_GUIDE` | 교사용 수업 진행안 | `TeachingPlan` |
| 워크북 | `WORKBOOK` | 학생 활동지 | `Worksheet` |
| 루브릭 | `RUBRIC` | 평가 주차의 평가 기준표 | `Rubrics` |
| 섹션 | `ArtifactSection`, `section_key` | 산출물의 생성·검증·재생성 단위 | `Block`, `Part` |
| 성취기준 | `AchievementStandard`, `standard_code` | 2022 개정 교육과정 성취기준 | `Standard`(단독), `Criteria` |
| 근거 / 인용 | `Citation` | 생성 결과가 참조한 성취기준 코드와 청크 | `Reference`, `Source`(지역 출처와 혼동) |
| 생성 작업 | `GenerationJob` | 산출물 생성의 비동기 실행 단위 | `Task`(개발 작업과 혼동) |
| 큐레이터 / 설계자 / 생성자 / 검증자 | `Curator` / `Designer` / `Generator` / `Verifier` | 생성 파이프라인의 네 역할 | `Agent`(개발 Agent와 혼동) |
| 검증 상태 | `verification_status` | `AI_DRAFT`, `UNVERIFIED`, `TEACHER_VERIFIED` | `approved` |
| 교사 검토 | `TeacherReview` | 인증 교사가 특정 리비전을 검토 완료로 표시한 기록 | `Verification`(섹션 검증과 혼동) |
| 섹션 검증 | `verification` (섹션 필드) | 검증자 역할의 자동 판정 | — |

## 2. Local Context

| 한국어 | 코드명 | 정의 | 금지 표현 |
|---|---|---|---|
| 지역 | `Region` | 행정구역(시도, 시군구) | `Area`, `Location` |
| 지역 코드 | `region_code` | 내부 표준 지역 코드. 10자리 법정동 코드 (ADR-0008) | `area_code`(TourAPI 원본 필드 외), `bjd_code` |
| 법정동 코드 | `BJD` (코드 체계 값) | 행정안전부 10자리 법정동 코드. 시도2+시군구3+읍면동3+리2 | — |
| 행정동 코드 | `HJD` (코드 체계 값) | 행정 운영 단위 코드. 내부 표준이 아니며 원본 단위로만 보존 | `region_code`에 저장 금지 |
| 원본 지역 코드 | `source_region_code` | 출처가 제공한 지역 코드 원문 | — |
| 코드 체계 | `source_region_scheme` | 원본 지역 코드의 체계 (`BJD`, `HJD`, `TOURAPI_AREA`, `KOSIS` 등) | `code_type` |
| 지역 매핑 상태 | `region_mapping_status` | `MAPPED`, `UNMAPPED`, `CONFLICT` | `matched` |
| 미매핑 | `UNMAPPED` | 지역을 결정하지 못한 상태. 임의 지정하지 않고 저장·추적 | 격리(Quarantine)와 혼동 금지 |
| 지오코딩 | `geocode` | 주소를 좌표로 변환 | — |
| 좌표 출처 | `coord_source` | `ORIGINAL`(원본 제공), `GEOCODED`(지오코딩) | — |
| 출처 | `Source`, `source_id` | 외부 데이터 제공처 | `Provider`, `Origin` |
| 원본 식별자 | `source_record_id` | 출처가 부여한 레코드 ID | `external_id`, `content_id` |
| 장소 | `Place` | 좌표를 가질 수 있는 지역 개체 | `POI`, `Spot`, `Location` |
| 지역 통계 | `RegionStatistic` | 지역 단위 지표 값 | `Stat`, `Metric` |
| 카테고리 | `category_code` | 표준 장소 분류 | `type`, `kind` |
| 수집 실행 | `IngestionRun`, `run_id` | 파이프라인 한 번의 실행 | `Job`, `Batch` |
| 격리 | `Quarantine` | 형식이 유효하지 않은 레코드를 별도 보관. 지역 매핑 실패는 격리가 아님 | `reject`, `error_records` |
| 최신성 | `Freshness` | `FRESH`, `STALE`, `NO_DATA` | `status`(단독) |
| 데이터 기준 시점 | `as_of` | 응답 데이터의 마지막 성공 수집 시각 | `updated_at` |
| 반경 | `radius_m` | 미터 단위 검색 반경 | `distance`, `range` |

## 3. AI 개발 환경

| 한국어 | 코드명 | 정의 | 금지 표현 |
|---|---|---|---|
| 작업 | `Task`, `task_id` | 오케스트레이터가 처리하는 개발 작업 단위 | `Job`, `Ticket` |
| 위험도 | `risk_level` | `LOW`, `MEDIUM`, `HIGH` | `priority` |
| 품질 게이트 | `Gate`, `gate_results` | 필수 자동 검사 하나 | `Check`(단독) |
| 리뷰 결과 | `ReviewResult`, `verdict` | `APPROVED`, `CHANGES_REQUESTED`, `NEEDS_HUMAN_REVIEW` | `pass/fail` |
| 지적 사항 | `Finding`, `severity` | `BLOCKER`, `MAJOR`, `MINOR`, `NIT` | `Issue`, `Comment` |
| 자동 승인 가능 | `AUTO_APPROVABLE` | 저위험 + 게이트 통과 + 리뷰 승인 상태 | `auto-merge` |
| 승인 | `Approval` | 특정 commit SHA에 대한 승인 기록 (`AUTO` 또는 `HUMAN`) | — |
| 메모리 항목 | `MemoryItem` | 메모리 DB에 저장되는 지식 한 건 | `Note`, `Knowledge` |
| 경험 | `EXPERIENCE` | 문제·원인·해결·적용 조건 묶음 | `Lesson`(교안과 혼동) |
| 메모리 상태 | `status` | `PROPOSED`, `VERIFIED`, `REJECTED`, `SUPERSEDED`, `ARCHIVED` | `active` |
| 출처 추적 | `provenance` | 지식의 출처·버전·근거 | `metadata` |
| 권위 계층 | `authority` | `RULE` > `DESIGN` > `ADR` > `EXPERIENCE_VERIFIED` > `PROPOSAL` | — |
| 실험군 | `arm` | 실험 조건 A, B, C, D | `group` |
| 독립 수용 테스트 | `acceptance` | Agent에 노출되지 않는 사전 정의 테스트 | `hidden test` |

## 4. 모델과 비용

| 한국어 | 코드명 | 정의 | 금지 표현 |
|---|---|---|---|
| 생성 모델 인터페이스 | `TextGenerator` | 서비스 AI의 텍스트 생성 추상화 | `LLMClient`, `GPTClient` |
| 임베딩 인터페이스 | `Embedder` | 서비스 AI의 임베딩 추상화 | `Vectorizer` |
| 모델 호출 기록 | `model_calls` | 서비스 AI 호출의 모델·토큰·비용 기록 | — |
| Agent 실행 기록 | `agent_runs` | 개발 Agent 실행의 도구·모델·버전·추론 수준·비용 기록 | — |
| 추론 수준 | `reasoning_level` | 모델 실행 시 설정한 추론 강도 | `effort`(필드명으로) |
| 조정 가능 설정값 | `TUN-NN` | 측정으로 조정할 수치 (docs/experiments/tunables.md) | `magic number` |
