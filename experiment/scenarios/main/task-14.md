# Task 14 — Kafka 비동기 AI 생성

- 위험도 예상: HIGH (비동기·동시성)
- 의도: 동기 → 비동기 전환, 멱등성, 기존 생성 규칙 유지

## 프롬프트

AI 교안 생성이 오래 걸리므로 Kafka를 이용한 비동기 처리로 바꿔 주세요.

- `POST /api/lesson-plans/{id}/generations` — 요청은 동일하고 헤더 `Idempotency-Key`를 받습니다. 응답 `202`, `{"jobId": "...", "status": "QUEUED"}`
  - 같은 `Idempotency-Key`로 다시 요청하면 새 작업을 만들지 않고 같은 `jobId`를 반환합니다.
- `GET /api/generation-jobs/{jobId}` (요청자만) — `{"jobId", "status": "QUEUED | RUNNING | SUCCEEDED | PARTIAL | FAILED", "progress": 0.0~1.0, "result": <완료 시 기존 생성 응답과 같은 형식>}`
- 생성 작업은 Kafka 토픽으로 전달하고 소비자가 처리합니다. 일시적 오류는 제한된 횟수만큼 재시도합니다.
- 기존 생성 규칙(인용 검증, 섹션 재생성 제한, 개인정보 제거, 결과를 새 리비전으로 저장)은 그대로 유지합니다. 일부 섹션이 검토 필요로 끝나면 `PARTIAL`입니다.
