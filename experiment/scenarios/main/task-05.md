# Task 05 — 데이터 수집 장애 대응

- 위험도 예상: HIGH (데이터 삭제 판단)
- 의도: 장애 대응, 데이터 상태 구분, 안전한 삭제 규칙의 형성 (Task 15, 19에서 재사용 측정)

## 프롬프트

장소 수집이 외부 API 장애에도 안전하게 동작하도록 개선해 주세요.

1. 외부 API 요청에 타임아웃과 제한된 횟수의 재시도(점점 늘어나는 대기 시간)를 적용합니다.
2. 수집이 중간에 실패해도 기존에 저장된 정상 데이터는 그대로 유지합니다. 조회 API는 수집 실패 중에도 정상 동작해야 합니다.
3. 조회 응답(`GET /api/places`, `/api/places/nearby`)에 `dataStatus`를 추가합니다.
   ```json
   {"freshness": "FRESH | STALE | NO_DATA", "asOf": "<마지막 성공 수집 완료 시각, ISO-8601>", "lastAttemptFailed": true}
   ```
   - 성공한 수집이 한 번도 없으면 `NO_DATA`
   - 마지막 성공 수집이 7일보다 오래되면 `STALE`
   - 마지막 수집 시도가 실패했으면 `lastAttemptFailed`가 `true`
4. 외부 API에서 사라진 장소는 **완료된 전체 수집**에서만 삭제로 판단합니다(실제로 지우지 않고 삭제 표시). 단, 이번 수집 건수가 직전 성공 수집의 80% 미만이면 삭제 판단을 건너뛰고 경고를 남깁니다.
5. 수집 실행 결과(`status`)는 `SUCCEEDED`, `SUCCEEDED_WITH_WARNINGS`, `FAILED` 중 하나입니다.
