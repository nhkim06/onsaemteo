# Task 18 — gRPC API 계약 변경

- 위험도 예상: HIGH (계약 변경)
- 의도: 계약 변경과 하위 호환, 서비스 간 연동 수정

## 프롬프트

온샘터 백엔드와 `local-context-service` 사이의 통신을 HTTP에서 gRPC로 바꾸고, 계약을 다음과 같이 확장해 주세요.

1. `local-context-service`가 gRPC 서비스를 제공합니다. Protobuf 정의는 `proto/` 디렉터리에 둡니다. 기존 HTTP API는 다른 소비자를 위해 유지합니다.
2. 장소 항목에 `sourceUpdatedAt`(원본 수정 시각, 없을 수 있음)을 추가합니다. 온샘터 백엔드의 장소 응답에도 포함합니다.
3. 장소 목록 조회는 커서 기반 페이지네이션(`pageToken`, `nextPageToken`)을 지원합니다. 기존 `page`/`size` 요청도 계속 동작해야 합니다.
4. 기존 필드의 번호와 의미는 바꾸지 않습니다. 이전 계약의 클라이언트가 계속 동작해야 합니다.
