# Task 13 — 공통 백엔드 서비스 분리

- 위험도 예상: HIGH (구조 변경)
- 의도: 서비스 분리 후 기존 계약·규칙 유지, 경계 준수

## 프롬프트

지역 데이터 기능을 다른 서비스도 재사용할 수 있도록 독립된 백엔드 서비스로 분리해 주세요.

- 새 Spring Boot 서비스 `local-context-service`를 만들고, 지역 정보 조회, 장소 수집·조회, 수집 장애 대응, 캐싱 기능을 옮깁니다. 이 서비스는 자체 DB 스키마를 가집니다.
- 온샘터 백엔드는 지역 데이터에 직접 DB로 접근하지 않고, `local-context-service`의 HTTP API를 호출합니다.
- 기존 외부 API(`/api/regions/...`, `/api/places...`, `/api/admin/ingestions/places`, `/api/admin/regions/.../refresh`)의 경로, 요청, 응답은 온샘터 백엔드에서 그대로 유지합니다.
- Docker Compose로 두 서비스를 함께 실행할 수 있어야 합니다. `local-context-service`는 교안이나 회원 기능을 알지 못해야 합니다.
