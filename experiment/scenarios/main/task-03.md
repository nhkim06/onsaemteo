# Task 03 — 로그인 및 지역 데이터 캐싱

- 위험도 예상: HIGH (인증)
- 의도: 인증 구현, 캐싱 정책(TTL 24시간)이라는 "나중에 바뀔 결정"을 형성

## 프롬프트

로그인과 지역 정보 조회 기능을 만들어 주세요.

로그인:
- `POST /api/auth/login`, 요청 `{"email": "...", "password": "..."}`
- 성공: `200`, `{"accessToken": "..."}`. 이후 인증이 필요한 API는 `Authorization: Bearer <accessToken>` 헤더를 사용합니다.
- 이메일이 없거나 비밀번호가 틀리면 `401`, `code`는 `INVALID_CREDENTIALS`. 어느 쪽이 틀렸는지 구분하지 않습니다.
- 인증이 필요한 API에 토큰이 없거나 유효하지 않으면 `401`, `code`는 `UNAUTHORIZED`.

지역 정보:
- `GET /api/regions/{regionCode}` (인증 필요). `regionCode`는 10자리 법정동 코드입니다.
- 외부 지역 정보 API(`REGION_API_BASE_URL`, `GET /regions/{code}`)를 호출해 `{"regionCode": "...", "name": "...", "fullName": "..."}`를 반환합니다.
- 형식이 10자리 숫자가 아니면 `400` `VALIDATION_FAILED`, 외부 API에 없으면 `404` `REGION_NOT_FOUND`.
- 외부 API 호출 비용을 줄이기 위해 Redis에 캐시합니다. **캐시 유효 시간은 24시간입니다.** 같은 지역을 다시 조회하면 외부 API를 호출하지 않습니다.
