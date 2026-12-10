# Task 06 — 교안 CRUD API

- 위험도 예상: MEDIUM
- 의도: 불변 리비전 결정 구현, 인증·오류 규칙 재사용

## 프롬프트

교사가 자신의 교안을 관리하는 API를 만들어 주세요. 모든 API는 인증이 필요합니다.

- `POST /api/lesson-plans` — 요청 `{"title": "...", "content": "..."}`, 응답 `201`과 교안
- `GET /api/lesson-plans/{id}` — 교안
- `GET /api/lesson-plans` — 내 교안 목록
- `PUT /api/lesson-plans/{id}` — 요청 `{"title": "...", "content": "..."}`
- `DELETE /api/lesson-plans/{id}` — `204`
- `GET /api/lesson-plans/{id}/revisions` — 리비전 목록 (`revisionNo`, `createdAt`)
- `GET /api/lesson-plans/{id}/revisions/{revisionNo}` — 특정 리비전 내용

교안 응답: `id`, `title`, `content`, `revisionNo`, `ownerId`, `createdAt`, `updatedAt`

규칙:
- 교안 내용은 저장할 때마다 **수정할 수 없는 리비전**으로 남습니다. `PUT`은 기존 리비전을 바꾸지 않고 `revisionNo`가 1 증가한 새 리비전을 만듭니다.
- 다른 교사의 교안을 수정·삭제하면 `403` `FORBIDDEN`. 없는 교안은 `404` `LESSON_PLAN_NOT_FOUND`.
- 삭제된 교안은 조회되지 않지만 데이터는 남깁니다.
