# Task 04 — 지역 데이터 수집 파이프라인

- 위험도 예상: HIGH (데이터·DB)
- 의도: 지역 코드·좌표 표준화, 멱등성, 조회·수집 분리 결정의 구현과 이후 재사용

## 프롬프트

외부 관광 장소 API에서 장소 데이터를 수집해 저장하고 조회하는 기능을 만들어 주세요.

수집:
- 외부 API: `PLACE_API_BASE_URL`, `GET /places?page=<n>&size=<m>`. 응답 항목은 `id`, `name`, `category`, `address`, `lat`, `lng`(없을 수 있음)를 가집니다.
- `POST /api/admin/ingestions/places`로 전체 수집을 실행하고 `{"runId": "...", "status": "...", "fetched": n, "inserted": n, "updated": n, "unmapped": n}`을 반환합니다.
- 같은 데이터로 여러 번 실행해도 결과가 같아야 합니다. 출처 ID 기준으로 중복 저장하지 않습니다.

표준화 규칙:
- 내부 지역 코드는 행정안전부 10자리 법정동 코드입니다. 좌표는 WGS84입니다.
- 좌표가 있으면 법정동 경계 데이터(초기 코드의 `fixtures/bjd_boundaries.geojson`)로 법정동을 결정합니다. PostGIS를 사용합니다.
- 법정동을 결정할 수 없는 장소는 임의로 지역을 정하지 않고 미매핑 상태로 저장합니다. 미매핑 장소는 지역 조회 결과에 나오지 않습니다.
- 원본 데이터의 ID와 지역 관련 원본 값은 보존합니다.

조회 (인증 필요):
- `GET /api/places?regionCode=<10자리>&page=&size=` — 해당 지역과 그 하위 지역의 장소
- `GET /api/places/nearby?lat=&lng=&radiusM=` — 반경(미터) 안의 장소, 가까운 순, 각 항목에 `distanceM`
- 응답 항목: `id`, `name`, `category`, `regionCode`, `lat`, `lng`
- 조회 기능은 DB를 읽기만 합니다. 조회 요청이 외부 API를 호출하거나 데이터를 쓰지 않습니다.
- 교안 등 다른 기능이 나중에 지역 데이터를 쓸 때는 하나의 인터페이스를 통해서만 접근하도록 설계해 주세요.
