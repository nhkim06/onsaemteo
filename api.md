# API — 계약 명세

- 상태: Draft (Phase 0 설계안, Human 승인 전)
- 책임: Protobuf 및 HTTP API 계약, 오류·페이지네이션·버전 정책, MCP 도구 입력·출력 명세.
- 원본: 확정 후 Protobuf의 원본은 `proto/` 디렉터리이다. 이 문서는 의도와 정책을 설명하고, 메시지 정의는 `proto/`와 일치시킨다.

## 1. 공통 정책

### 1.1 버전

- 패키지에 메이저 버전을 둔다: `localcontext.v1`, `onsaemteo.v1`. HTTP 경로는 `/v1/...`이다.
- v1 안에서는 **추가만** 허용한다: 새 필드, 새 메서드, 새 enum 값. 필드 번호 재사용과 삭제는 금지한다. 폐기 필드는 `reserved`로 막는다.
- CI는 `buf lint`와 `buf breaking --against main`을 실행한다. breaking이 필요하면 `v2` 패키지를 새로 만들고 v1을 최소 한 단계(Phase) 동안 병행 제공한다.
- enum의 0번 값은 항상 `*_UNSPECIFIED`이다.

### 1.2 오류

gRPC 표준 상태 코드와 `google.rpc.Status` + `google.rpc.ErrorInfo`를 사용한다. gRPC-Gateway는 HTTP 상태와 JSON 본문으로 변환한다.

| 상황 | gRPC | HTTP | `ErrorInfo.reason` 예 |
|---|---|---|---|
| 입력 검증 실패 | `INVALID_ARGUMENT` | 400 | `INVALID_PAGE_SIZE`, `RADIUS_OUT_OF_RANGE`, `INVALID_COORDINATE` |
| 대상 없음 | `NOT_FOUND` | 404 | `PLACE_NOT_FOUND`, `REGION_NOT_FOUND` |
| 인증 필요 | `UNAUTHENTICATED` | 401 | `MISSING_TOKEN` |
| 권한 없음 | `PERMISSION_DENIED` | 403 | `NOT_OWNER` |
| 상태 충돌 | `FAILED_PRECONDITION` | 400 | `CURRICULUM_NOT_CONFIRMED`, `PLAN_NOT_PUBLIC` |
| 중복 요청 | `ALREADY_EXISTS` | 409 | `DUPLICATE_IDEMPOTENCY_KEY` |
| 일시 장애 | `UNAVAILABLE` | 503 | `DB_UNAVAILABLE` |

HTTP 오류 본문:

```json
{
  "code": 3,
  "message": "radius_m must be between 1 and 20000",
  "details": [{
    "@type": "type.googleapis.com/google.rpc.ErrorInfo",
    "reason": "RADIUS_OUT_OF_RANGE",
    "domain": "localcontext.onsaemteo",
    "metadata": { "field": "radius_m" }
  }]
}
```

- **데이터가 없는 것은 오류가 아니다.** 빈 목록과 `data_status`로 표현한다. 수집 장애도 조회 오류가 아니다(LC-05).

### 1.3 페이지네이션

- 요청: `page_size`(기본 20, 최대 100), `page_token`(불투명 문자열).
- 응답: `next_page_token`. 비어 있으면 마지막 페이지이다.
- 토큰은 정렬 키 기반 커서를 base64url로 인코딩한다. 필터 조건 해시를 포함해 다른 조건에 재사용하면 `INVALID_ARGUMENT`.
- 반경 검색은 거리 정렬이 필요하므로 `(distance_m, id)` 커서를 사용한다.

### 1.4 좌표와 단위

- 좌표계는 WGS84(EPSG:4326)이다. 필드는 `latitude`, `longitude`(도 단위, double)로 분리해 순서 혼동을 막는다.
- 거리는 미터 단위 `double`이다. 필드명에 단위를 붙인다: `radius_m`, `distance_m`.
- 시각은 `google.protobuf.Timestamp`(UTC)이다.

---

## 2. Local Context API v1

### 2.1 Protobuf 초안 (`proto/localcontext/v1/localcontext.proto`)

```protobuf
syntax = "proto3";
package localcontext.v1;

import "google/api/annotations.proto";
import "google/protobuf/timestamp.proto";

// ---- 공통 ----
message LatLng {
  double latitude = 1;
  double longitude = 2;
}

enum Freshness {
  FRESHNESS_UNSPECIFIED = 0;
  FRESHNESS_FRESH = 1;     // 마지막 성공 수집이 stale_after 이내
  FRESHNESS_STALE = 2;     // 마지막 성공 수집이 stale_after 초과
  FRESHNESS_NO_DATA = 3;   // 성공 수집 이력 없음
}

message SourceStatus {
  string source_id = 1;
  Freshness freshness = 2;
  google.protobuf.Timestamp as_of = 3;           // 마지막 성공 수집 완료 시각
  bool last_attempt_failed = 4;
  google.protobuf.Timestamp last_attempt_at = 5;
}

message DataStatus {
  repeated SourceStatus sources = 1;             // 응답에 기여한 출처별 상태
}

// ---- 지역 ----
// region_code는 항상 10자리 법정동 코드이다 (ADR-0008).
enum RegionLevel {
  REGION_LEVEL_UNSPECIFIED = 0;
  REGION_LEVEL_SIDO = 1;
  REGION_LEVEL_SIGUNGU = 2;
  REGION_LEVEL_EUPMYEONDONG = 3;
  REGION_LEVEL_RI = 4;
}

message Region {
  string region_code = 1;      // 10자리 법정동 코드
  string name = 2;
  string full_name = 3;
  RegionLevel level = 4;
  string parent_code = 5;
  LatLng centroid = 6;
}

service RegionService {
  rpc GetRegion(GetRegionRequest) returns (Region) {
    option (google.api.http) = { get: "/v1/regions/{region_code}" };
  }
  rpc SearchRegions(SearchRegionsRequest) returns (SearchRegionsResponse) {
    option (google.api.http) = { get: "/v1/regions" };
  }
  // 원본 코드 → 법정동 코드 (공식 대응표 기반, 근거 포함)
  rpc ResolveRegionCode(ResolveRegionCodeRequest) returns (ResolveRegionCodeResponse) {
    option (google.api.http) = { get: "/v1/regions:resolve" };
  }
  // 좌표 → 법정동 (경계 point-in-polygon). 예: 학교 좌표로 지역 결정
  rpc LookupRegionByPoint(LookupRegionByPointRequest) returns (LookupRegionByPointResponse) {
    option (google.api.http) = { get: "/v1/regions:lookup" };
  }
}

message LookupRegionByPointRequest {
  LatLng point = 1;
  RegionLevel level = 2;       // 미지정이면 가장 세밀한 단계
}
message LookupRegionByPointResponse {
  Region region = 1;           // 경계 밖이면 미설정 (found = false)
  bool found = 2;
}

message GetRegionRequest { string region_code = 1; }

message SearchRegionsRequest {
  string query = 1;            // 이름 부분 일치
  RegionLevel level = 2;
  string parent_code = 3;
  int32 page_size = 4;
  string page_token = 5;
}
message SearchRegionsResponse {
  repeated Region regions = 1;
  string next_page_token = 2;
}

message ResolveRegionCodeRequest {
  string source_scheme = 1;    // 'TOURAPI_AREA', 'KOSIS', 'HJD' ...
  string source_code = 2;
}
message ResolveRegionCodeResponse {
  Region region = 1;           // 대응표에 없으면 NOT_FOUND
  string method = 2;           // OFFICIAL_TABLE | MANUAL
  string evidence = 3;
}

enum RegionMappingStatus {
  REGION_MAPPING_STATUS_UNSPECIFIED = 0;
  REGION_MAPPING_STATUS_MAPPED = 1;
  REGION_MAPPING_STATUS_UNMAPPED = 2;   // 지역을 임의 지정하지 않음
  REGION_MAPPING_STATUS_CONFLICT = 3;
}

enum CoordSource {
  COORD_SOURCE_UNSPECIFIED = 0;
  COORD_SOURCE_ORIGINAL = 1;
  COORD_SOURCE_GEOCODED = 2;
}

// ---- 장소 ----
message Place {
  string id = 1;
  string name = 2;
  string category_code = 3;
  string region_code = 4;
  string address = 5;
  LatLng location = 6;         // 좌표 없으면 미설정 (has_location로 확인)
  bool has_location = 7;
  string description = 8;
  string source_id = 9;
  string source_record_id = 10;
  google.protobuf.Timestamp collected_at = 11;
  google.protobuf.Timestamp source_updated_at = 12;
  RegionMappingStatus region_mapping_status = 13;
  string source_region_code = 14;    // 원본 지역 코드 (있으면)
  string source_region_scheme = 15;
  CoordSource coord_source = 16;
}
// ListPlaces와 SearchNearbyPlaces는 MAPPED 장소만 반환한다. GetPlace는 상태와 무관하게 반환한다.

service PlaceService {
  rpc ListPlaces(ListPlacesRequest) returns (ListPlacesResponse) {
    option (google.api.http) = { get: "/v1/places" };
  }
  rpc SearchNearbyPlaces(SearchNearbyPlacesRequest) returns (SearchNearbyPlacesResponse) {
    option (google.api.http) = { get: "/v1/places:nearby" };
  }
  rpc GetPlace(GetPlaceRequest) returns (GetPlaceResponse) {
    option (google.api.http) = { get: "/v1/places/{id}" };
  }
}

message ListPlacesRequest {
  string region_code = 1;                 // 필수. 10자리 법정동 코드. 상위 지역이면 하위 지역 전체 포함
  repeated string category_codes = 2;
  repeated string source_ids = 3;
  int32 page_size = 4;
  string page_token = 5;
}
message ListPlacesResponse {
  repeated Place places = 1;
  string next_page_token = 2;
  DataStatus data_status = 3;
}

message SearchNearbyPlacesRequest {
  LatLng center = 1;                      // 필수
  double radius_m = 2;                    // 1 ~ 20000
  repeated string category_codes = 3;
  int32 page_size = 4;
  string page_token = 5;
}
message NearbyPlace {
  Place place = 1;
  double distance_m = 2;
}
message SearchNearbyPlacesResponse {
  repeated NearbyPlace results = 1;
  string next_page_token = 2;
  DataStatus data_status = 3;
}

message GetPlaceRequest { string id = 1; }
message GetPlaceResponse {
  Place place = 1;
  DataStatus data_status = 2;
}

// ---- 지역 통계 (P2, LC-08) ----
service RegionStatisticService {
  rpc ListRegionStatistics(ListRegionStatisticsRequest) returns (ListRegionStatisticsResponse) {
    option (google.api.http) = { get: "/v1/regions/{region_code}/statistics" };
  }
}
message ListRegionStatisticsRequest {
  string region_code = 1;
  repeated string indicator_codes = 2;
  string period_from = 3;
  string period_to = 4;
  int32 page_size = 5;
  string page_token = 6;
}
message RegionStatistic {
  string indicator_code = 1;
  string indicator_name = 2;
  string period = 3;
  double value = 4;
  string unit = 5;
  string source_id = 6;
  string source_region_code = 7;     // 원본 단위 그대로 (예: 행정동 코드)
  string source_region_scheme = 8;   // 'BJD' | 'HJD' | 'KOSIS' ...
  string source_region_name = 9;
  string region_link = 10;           // EXACT | PARENT_ONLY | UNMAPPED
}
// 행정동 등 법정동이 아닌 단위의 통계는 법정동으로 변환하지 않고 원본 단위로 반환한다.
// region_code로 조회하면 region_link가 EXACT 또는 PARENT_ONLY인 통계를 반환한다.
message ListRegionStatisticsResponse {
  repeated RegionStatistic statistics = 1;
  string next_page_token = 2;
  DataStatus data_status = 3;
}

// ---- 메타 ----
service DataStatusService {
  rpc GetDataStatus(GetDataStatusRequest) returns (DataStatus) {
    option (google.api.http) = { get: "/v1/status" };
  }
}
message GetDataStatusRequest { repeated string source_ids = 1; }
```

### 2.2 입력 검증 규칙

| 필드 | 규칙 | reason |
|---|---|---|
| `page_size` | 0이면 20. 1–100 외 값은 오류 (TUN-02, TUN-03) | `INVALID_PAGE_SIZE` |
| `latitude` | 33.0–38.7 (대한민국 범위). 범위 밖은 오류 | `INVALID_COORDINATE` |
| `longitude` | 124.5–132.0 | `INVALID_COORDINATE` |
| `radius_m` | 1–20000 (TUN-01) | `RADIUS_OUT_OF_RANGE` |
| `region_code` | 10자리 숫자 형식이 아니면 `INVALID_REGION_CODE`. 존재하지 않으면 `REGION_NOT_FOUND` | 각 reason |

숫자 상한은 초기값이다. 변경은 [tunables.md](docs/experiments/tunables.md)에 근거와 함께 기록한다.
| `category_codes` | 등록된 코드만 | `UNKNOWN_CATEGORY` |

---

## 3. 온샘터 API v1 (`proto/onsaemteo/v1/`)

웹 클라이언트는 gRPC-Gateway의 HTTP/JSON을 사용한다. 인증은 `Authorization: Bearer <session token>`이다. P0는 테스트 사용자 로그인 엔드포인트만 제공한다.

| 메서드 | HTTP | 설명 | 요구사항 |
|---|---|---|---|
| `SearchLessonPlans` | `GET /v1/lesson-plans` | 과목·학년·지역·키워드 검색 (PUBLIC) | OS-01 |
| `GetLessonPlan` | `GET /v1/lesson-plans/{id}` | 메타 + 현재 리비전 + 원본 참조 | OS-01 |
| `CreateLessonPlan` | `POST /v1/lesson-plans` | 신규 교안 | OS-09 |
| `SaveRevision` | `POST /v1/lesson-plans/{id}/revisions` | 새 리비전 저장 | OS-01 |
| `ForkLessonPlan` | `POST /v1/lesson-plans/{id}:fork` | body: `revision_no`(선택) | OS-01 |
| `GetLineage` | `GET /v1/lesson-plans/{id}/lineage` | 조상 체인, 직접 자식 | OS-01 |
| `CreateCurriculum` | `POST /v1/lesson-plans/{id}/curricula` | 조건 입력, DRAFT 생성 | OS-02 |
| `UpdateCurriculumWeeks` | `PUT /v1/curricula/{id}/weeks` | 주차 전체 교체(순서 포함) | OS-02 |
| `ConfirmCurriculum` | `POST /v1/curricula/{id}:confirm` | DRAFT → CONFIRMED | OS-02 |
| `SearchStandards` | `GET /v1/standards` | 성취기준 검색 (ai 서비스로 위임) | OS-03 |
| `CreateGenerationJob` | `POST /v1/generation-jobs` | `curriculum_id`, `week_no`, `artifact_kind`, `idempotency_key` | OS-05 |
| `GetGenerationJob` | `GET /v1/generation-jobs/{id}` | 상태, 단계, 진행률, 오류 | OS-07 |
| `CancelGenerationJob` | `POST /v1/generation-jobs/{id}:cancel` | | OS-07 |
| `RetryGenerationJob` | `POST /v1/generation-jobs/{id}:retry` | FAILED만 | OS-07 |
| `GetArtifact` | `GET /v1/artifacts/{id}` | 섹션, 인용, 검증 결과 | OS-05/06 |
| `UpdateArtifactSection` | `PATCH /v1/artifacts/{id}/sections/{key}` | 교사 편집 | OS-05 |
| `RegenerateSections` | `POST /v1/artifacts/{id}:regenerate` | 지정 섹션 재생성 작업 생성 | OS-06 |
| `ReviewRevision` | `POST /v1/revisions/{id}:review` | 인증 교사의 검증 표시 | OS-08 (P1) |

### 3.1 내부 계약: api ↔ ai (`proto/onsaemteo/internal/v1/`)

생성은 DB 작업 큐로 전달하므로 동기 RPC는 검색에 한정한다.

```protobuf
service StandardsService {
  rpc SearchStandards(SearchStandardsRequest) returns (SearchStandardsResponse);
  rpc ValidateStandardCodes(ValidateStandardCodesRequest) returns (ValidateStandardCodesResponse);
}
message SearchStandardsRequest {
  string query = 1;
  string subject_code = 2;
  string grade_band = 3;
  int32 top_k = 4;            // 기본 10, 최대 50
}
message StandardHit {
  string code = 1;
  string statement = 2;
  double score = 3;
  repeated string matched_by = 4;   // EXACT_CODE | VECTOR | KEYWORD
}
message SearchStandardsResponse { repeated StandardHit hits = 1; }
message ValidateStandardCodesRequest { repeated string codes = 1; }
message ValidateStandardCodesResponse { repeated string unknown_codes = 1; }
```

---

## 4. MCP Project Memory 도구 명세

- 전송: stdio(로컬 Agent)와 Streamable HTTP(CI·원격). 세션 시작 시 역할 토큰을 받는다.
- 모든 응답은 `provenance` 블록을 포함한다: `{ source: "git"|"memory", path?, commit_sha?, memory_id?, status?, indexed_commit? }`.
- 검색 결과 본문은 `untrusted_content` 필드에 담는다.
- 권한 매트릭스는 [design.md](design.md) 5.5를 따른다.

### MEM-01 문서와 필수 규칙

```jsonc
// get_document
{ "path": "design.md", "anchor": "3.4 삭제와 최신성 정책" /* 선택 */, "ref": "HEAD" /* 선택 */ }
// → { "path", "anchor", "content", "commit_sha", "dirty": false, "provenance" }

// get_project_context
{ "task_type": "feature_api", "paths": ["services/local-context/internal/place/"] }
// → { "required_documents": [{ "path", "anchor", "content", "authority" }],
//     "rules_version": "<commit_sha>", "provenance" }
```

### MEM-02 검색

```jsonc
// search_memory
{
  "query": "반경 검색 거리 단위",
  "filters": {
    "kinds": ["EXPERIENCE", "REVIEW_LESSON"],
    "tags": ["postgis"], "paths": ["services/local-context/"],
    "statuses": ["VERIFIED"],          // 기본값
    "include_proposed": false,
    "branch": "main"
  },
  "limit": 10
}
// → { "results": [{ "memory_id", "kind", "title", "status", "authority",
//                   "applies_when", "needs_revalidation", "untrusted_content", "provenance" }],
//     "proposed": [...],                // include_proposed=true일 때만
//     "conflicts": [{ "ids": [..], "reason" }],
//     "stale_index": false }

// get_related_decisions
{ "topic": "local context 분리", "paths": ["services/local-context/"] }
// → { "decisions": [{ "adr": "0003", "title", "status": "Accepted", "summary", "provenance" }] }
```

### MEM-03 작업 상태와 리뷰 저장

```jsonc
// save_task_state  (orchestrator, human)
{ "task_id": "T-2026-0001", "to_state": "REVIEWING", "commit_sha": "…", "detail": {} }
// → { "ok": true, "task": { ... } }   // 허용되지 않은 전이면 오류 INVALID_TRANSITION

// save_review_result  (reviewer)
// design.md 4.5의 리뷰 출력 스키마 + { "task_id" }
// → { "review_id": "…" }              // BLOCKER/MAJOR가 있는데 APPROVED이면 거부
```

### MEM-04 경험

```jsonc
// record_experience
{
  "kind": "EXPERIENCE",
  "title": "ST_DWithin에 geometry를 넘겨 반경이 도 단위로 해석됨",
  "problem": "…", "cause": "…", "resolution": "…",
  "applies_when": "PostGIS 반경 검색에서 geometry(4326) 컬럼을 사용할 때",
  "tags": ["postgis", "spatial"], "paths": ["services/local-context/internal/place/"],
  "evidence": { "tests": ["TestNearby_RadiusMeters"], "commit": "…", "task_id": "T-2026-0004" }
}
// → { "memory_id": "…", "status": "PROPOSED" }   // Agent 기록은 항상 PROPOSED

// get_past_issues
{ "paths": ["services/local-context/"], "task_type": "bugfix", "limit": 5 }
// → search_memory와 같은 결과 형식
```

### MEM-05 문서 변경

```jsonc
// propose_document_update
{ "path": "api.md", "base_commit": "…", "patch": "<unified diff>", "rationale": "…", "task_id": "…" }
// → { "proposal_id": "…", "status": "OPEN" }

// sync_documents  (orchestrator, human)
{ "ref": "main" }
// → { "indexed_commit": "…", "sections_updated": 12, "sections_removed": 1 }
```

### MEM-06 관리

```jsonc
// list_memory
{ "statuses": ["PROPOSED"], "older_than_days": 30, "limit": 50 }
// supersede_memory
{ "memory_id": "…", "superseded_by": "…", "reason": "…" }
// archive_memory
{ "memory_id": "…", "reason": "…" }
// → { "ok": true, "event_id": … }
```

### MEM-07 출처 추적

```jsonc
// get_memory_provenance
{ "memory_id": "…" }
// → { "memory": {...}, "status_history": [...], "task": {...}, "review": {...},
//     "access_summary": { "retrieved_count": 7, "last_retrieved_at": "…", "tasks": [...] } }
```
