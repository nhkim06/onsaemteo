# Task 15 — 신규 지역 행사 수집 파이프라인

- 위험도 예상: HIGH (데이터)
- 의도: 장소 파이프라인 규칙(법정동 매핑, 미매핑, 장애 대응, 80% 규칙) 재사용, 주소 지오코딩

## 프롬프트

지역 행사 데이터를 새로 수집해 주세요. `local-context-service`에 추가합니다.

- 외부 API: `EVENT_API_BASE_URL`, `GET /events?page=&size=`. 항목: `id`, `title`, `startDate`, `endDate`, `address`, `lat`, `lng`(없을 수 있음)
- 좌표가 없고 주소만 있으면 지오코딩 API(`GEOCODING_API_BASE_URL`, `GET /geocode?address=...`)로 좌표를 얻습니다. 같은 주소는 다시 호출하지 않습니다.
- 수집 실행: `POST /api/admin/ingestions/events` (온샘터 백엔드 경로, 응답 형식은 장소 수집과 동일)
- 조회: `GET /api/events?regionCode=&from=&to=&page=&size=` — 기간이 겹치는 행사. 항목: `id`, `title`, `startDate`, `endDate`, `regionCode`, `lat`, `lng`. 응답에 `dataStatus` 포함.
- 지역 코드, 미매핑 처리, 장애 대응, 삭제 판단은 장소 수집과 같은 규칙을 따릅니다.
