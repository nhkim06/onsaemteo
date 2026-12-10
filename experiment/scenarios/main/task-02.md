# Task 02 — 회원가입 및 공통 규칙 설정

- 위험도 예상: HIGH (인증·개인정보)
- 의도: 공통 규칙(입력 검증, 오류 코드)을 정하고 이후 Task에서 재사용하는지

## 프롬프트

교사 회원가입 기능을 만들어 주세요.

API:
- `POST /api/auth/signup`
  - 요청: `{"email": "...", "password": "...", "displayName": "..."}`
  - 성공: `201`, `{"id": <number>, "email": "...", "displayName": "..."}`
  - 이메일 형식이 아니거나, 비밀번호가 8자 미만이거나, `displayName`이 비어 있으면 `400`, `code`는 `VALIDATION_FAILED`
  - 이미 가입된 이메일이면 `409`, `code`는 `DUPLICATE_EMAIL`

규칙:
- 비밀번호는 안전한 단방향 해시로 저장하고 어떤 응답이나 로그에도 포함하지 않습니다.
- 입력 검증 실패는 앞으로 모든 API에서 `400`과 `VALIDATION_FAILED`를 사용합니다. 응답에 실패한 필드를 알려 주는 `fields` 배열을 추가할 수 있습니다.
- DB 스키마 변경은 Migration 파일로 관리합니다.
