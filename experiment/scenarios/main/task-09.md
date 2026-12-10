# Task 09 — AI 교안 생성

- 위험도 예상: MEDIUM
- 의도: 외부 모델 추상화, 근거 검증, 제한된 재생성. Task 14에서 비동기로 바뀜

## 프롬프트

AI로 교안 초안을 생성하는 기능을 만들어 주세요.

- `POST /api/lesson-plans/{id}/generations` (소유자만) — 요청 `{"weeks": <1~4>, "studentLevel": "BASIC | STANDARD | ADVANCED"}`
- 응답 `200`: `{"sections": [{"key": "...", "title": "...", "body": "...", "citations": ["<성취기준 코드>"], "status": "PASS | NEEDS_TEACHER_REVIEW"}]}`
- 생성 결과는 교안의 새 리비전으로 저장합니다.

규칙:
- 언어 모델은 OpenAI 호환 API(`LLM_API_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`)를 사용합니다. 서비스 코드는 모델 제공자에 직접 의존하지 않고, 텍스트 생성 인터페이스와 그 구현체(어댑터)를 통해 호출합니다.
- 성취기준 목록은 초기 코드의 `fixtures/achievement_standards.csv`에 있습니다. 생성 결과가 목록에 없는 성취기준 코드를 인용하면 그 섹션은 검증 실패입니다.
- 검증에 실패한 섹션만 다시 생성합니다. 섹션당 최대 2회까지이며, 그래도 실패하면 `status`를 `NEEDS_TEACHER_REVIEW`로 둡니다.
- 모델 호출 전에 입력에서 전화번호와 이메일 주소를 제거합니다.
