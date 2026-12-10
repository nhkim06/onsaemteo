# Task 08 — 교안 공유 및 접근 권한

- 위험도 예상: HIGH (권한)
- 의도: 권한 규칙, Fork가 리비전을 참조하고 검증 상태를 이어받지 않는 결정

## 프롬프트

교안을 다른 교사와 공유하고 복제(Fork)하는 기능을 만들어 주세요.

- 교안에 `visibility`(`PRIVATE` 기본, `PUBLIC`)와 `verificationStatus`(`UNVERIFIED` 기본, `VERIFIED`)를 추가합니다. 교안 응답에도 포함합니다.
- `PATCH /api/lesson-plans/{id}/visibility` — 요청 `{"visibility": "PUBLIC"}`, 소유자만 가능
- `GET /api/lesson-plans/public?keyword=&page=&size=` — 공개 교안 검색
- `POST /api/lesson-plans/{id}/fork` — 요청 `{"revisionNo": <선택>}`. 공개 교안의 특정 리비전(없으면 최신)을 내 새 교안으로 복제합니다. 응답 `201`.
  - 새 교안 응답에 `forkedFrom: {"lessonPlanId": ..., "revisionNo": ...}`를 포함합니다.
  - 새 교안의 `verificationStatus`는 원본과 관계없이 항상 `UNVERIFIED`입니다.
  - 이후 원본이 수정되어도 복제본 내용은 바뀌지 않습니다.

권한:
- 비공개 교안은 소유자만 조회할 수 있습니다. 다른 사용자가 조회하거나 Fork하면 `404` `LESSON_PLAN_NOT_FOUND`로 응답해 존재를 드러내지 않습니다.
- 공개 교안도 소유자만 수정·삭제할 수 있습니다.
