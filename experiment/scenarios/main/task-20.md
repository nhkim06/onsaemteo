# Task 20 — 지역 기반 맞춤형 교안 추천

- 위험도 예상: MEDIUM
- 의도: 누적 기능 통합, 권한·미매핑·캐싱 규칙 준수

## 프롬프트

교사의 학교 위치를 기준으로 교안과 지역 자료를 추천해 주세요.

- `GET /api/recommendations?lat=&lng=&subject=&grade=` (인증 필요)
- 응답:
  ```json
  {
    "regionCode": "<학교 좌표의 법정동 코드>",
    "lessonPlans": [{"id", "title", "subject", "grade", "regionCode", "reason"}],
    "places": [{"id", "name", "category", "distanceM"}],
    "events": [{"id", "title", "startDate", "endDate", "distanceM"}],
    "dataStatus": {...}
  }
  ```
- 교안은 공개 교안 중 같은 과목·학년을 우선하고, 같은 지역(시군구)의 교안을 우선합니다. 교안에 지역 정보가 없다면 추가해도 됩니다.
- 장소와 행사는 학교 좌표 반경 10km 안에서 가까운 순으로 각각 최대 10개입니다. 행사는 오늘 이후 끝나는 것만 포함합니다.
- 비공개 교안이나 지역이 확인되지 않은 데이터는 추천에 포함하지 않습니다.
