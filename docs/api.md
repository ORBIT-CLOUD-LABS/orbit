# 구현 API 목록

- 근거: [flow.md](flow.md), orbit-server `develop`의 컨트롤러와 오류 코드
- 상태: 모두 구현 완료
- 작성일: 2026-10-10
- 수정일: 2027-01-01 (구현한 API 전체로 맞춤)

orbit-server의 API를 한 곳에 모은 목록이다. API별 요청·응답 형식은 [api-spec.md](api-spec.md)에, 처리 순서는 flow.md의 각 단계에 있다.
이 목록과 flow.md가 다르면 flow.md를 기준으로 한다.

- 경로는 모두 `/api/v1`로 시작한다. 운영 주소는 `https://ota.orbit-labs.space`다.
- 같은 내용을 Swagger UI(`https://swagger.orbit-labs.space`, GitHub `orbit` 팀 로그인)에서 호출해 볼 수 있다.

## 1. 핵심 흐름 API

OTA 흐름에 반드시 필요한 API. 표의 순서는 데이터가 생기는 순서다.

| 단계 | 이름 | Method | Endpoint | 인증 | 성공 |
|---|---|---|---|---|---|
| ① | Origin 파일 등록 | POST | `/api/v1/admin/artifacts` | admin-token | 201 |
| ② | 캠페인 등록 | POST | `/api/v1/admin/campaigns` | admin-token | 201 |
| ③ | 차량 등록 · 토큰 발급 | POST | `/api/v1/vehicles/register` | enrollment-key | 201 (재등록 200) |
| ④ | 체크인 · 대상 판정 · 결과 보고 | POST | `/api/v1/vehicles/{vehicleId}/check-in` | vehicle-token | 200 |
| ⑤ | 매니페스트 요청 · Edge 선택 | GET | `/api/v1/vehicles/{vehicleId}/campaigns/{campaignId}/manifest` | vehicle-token | 200 |
| ⑥ | CDN 차단 목록 (Edge 전용) | GET | `/api/v1/internal/cdn/blocklist` | `X-Cdn-Token` | 200 |
| ⑥ | CDN 퍼지 목록 (Edge 전용) | GET | `/api/v1/internal/cdn/purges?after=` | `X-Cdn-Token` | 200 |
| ⑧ | 차량 상태 스냅샷 | GET | `/api/v1/dashboard/vehicles` | admin-token | 200 |
| ⑧ | 차량 상태 스트림 (SSE) | GET | `/api/v1/dashboard/vehicles/stream` | admin-token (fetch 기반 SSE) | 200 |
| ⑧ | CDN Edge 상태 | GET | `/api/v1/dashboard/cdn-edges` | admin-token | 200 |

- ⑥ 업데이트 파일 다운로드(`GET {downloadUrl}`)는 CDN Edge가 처리하며 OTA 서버 API가 아니다. OTA 서버는 ⑤에서 가장 가까운 Edge의 URL(URL 서명 `md5`, `expires`, `kid` 포함)과 `fallbackUrls`를 만든다.
  - Edge는 URL 서명 불일치·모르는 `kid`면 `403`, 만료·다운로드 차단이면 `410`을 준다. 서버 API 오류는 아니지만 차량이 매니페스트를 다시 요청하는 원인이 된다 (flow.md ⑥).
- 펌웨어 서명(`signature`, `keyId`)은 관리자가 Vault로 등록 전에 만든다. OTA 서버는 서명하지 않고 등록 때 검증만 하며, 차량은 설치 전에 다시 검증한다 (flow.md §0 펌웨어 서명, ⑦).
- 업데이트 결과 보고는 별도 API 없이 체크인의 `lastUpdate`로 받는다.

## 2. 관리·조회 API

### Origin 파일

| 이름 | Method | Endpoint | 설명 |
|---|---|---|---|
| 파일 목록 | GET | `/api/v1/admin/artifacts?model=` | 차종 필터 |
| 파일 상세 | GET | `/api/v1/admin/artifacts/{artifactId}` | 해시, 경로, `keyId`, 폐기 상태 |
| 파일 폐기 | POST | `/api/v1/admin/artifacts/{artifactId}/revoke` | 잘못 배포한 파일을 거둔다. 그 파일을 쓰는 캠페인이 `INACTIVE`가 되고 Edge가 경로를 막는다. 되돌릴 수 없다 |
| 파일 삭제 | DELETE | `/api/v1/admin/artifacts/{artifactId}` | 캠페인이 쓰지 않는 파일만. Edge 캐시 퍼지를 함께 기록한다 |

### 캠페인

| 이름 | Method | Endpoint | 설명 |
|---|---|---|---|
| 캠페인 목록 | GET | `/api/v1/admin/campaigns?status=&model=` | 상태·차종 필터 |
| 캠페인 상세 | GET | `/api/v1/admin/campaigns/{campaignId}` | 대상 조건, 기간, 상태, 카나리 정책과 현재 단계 |
| 카나리 선택지 | GET | `/api/v1/admin/campaigns/rollout-options` | 등록 화면이 쓰는 선정 방식, 값 범위, 기본값 |
| 대상 차량 수 | GET | `/api/v1/admin/campaigns/target-vehicle-count` | 등록 전에 대상 조건에 맞는 차량 수 확인 |
| 상태 변경 | PATCH | `/api/v1/admin/campaigns/{campaignId}` | 일시 중지, 재개, 비활성화 |
| 카나리 수동 승격 | POST | `/api/v1/admin/campaigns/{campaignId}/rollout/promote` | 다음 단계로 올린다 |
| 카나리 정책 변경 | PATCH | `/api/v1/admin/campaigns/{campaignId}/rollout` | 시작하지 않은 단계의 비율, 승격 방식, 자동 중단 기준 |
| 캠페인 진행 현황 | GET | `/api/v1/admin/campaigns/{campaignId}/stats` | 대상·진행·성공·실패(사유별) 집계, 카나리 단계별 집계 |
| 캠페인 삭제 | DELETE | `/api/v1/admin/campaigns/{campaignId}` | `INACTIVE`만. 결과 기록도 함께 지운다 |

### 차량

| 이름 | Method | Endpoint | 설명 |
|---|---|---|---|
| 차량 상세 | GET | `/api/v1/dashboard/vehicles/{vehicleId}` | 상태, 위치, 배정 Edge, 마지막 결과, 진행 상태 |
| 차량 업데이트 이력 | GET | `/api/v1/dashboard/vehicles/{vehicleId}/events` | 최근 업데이트 시도 50건 |
| 차량 삭제 | DELETE | `/api/v1/admin/vehicles/{vehicleId}` | 시험 차량 정리용. 토큰, 상태, 결과 기록도 함께 지운다 |

- 인증은 모두 admin-token, 성공은 모두 `200`이다.
- 상태 확인(`GET /actuator/health`)과 메트릭(`GET /actuator/prometheus`)은 클러스터 안에서만 쓰며 이 목록에서 제외한다.

## 3. API별 오류 코드와 요구사항

공통 오류(`400 INVALID_INPUT`, `401`, `500`, `503 SERVICE_UNAVAILABLE` 등)는 [api-spec.md §0](api-spec.md#0-공통-규칙)에 있다.

| API | 오류 | 요구사항 |
|---|---|---|
| Origin 파일 등록 | `409 ARTIFACT_VERSION_EXISTS`, `413 CONTENT_TOO_LARGE`, `422 HASH_MISMATCH`, `422 SIGNATURE_INVALID`, `502 ORIGIN_UPLOAD_FAILED` | ORIGIN-REQ-001 / ORIGIN-POL-001 |
| Origin 파일 상세 · 폐기 | `404 ARTIFACT_NOT_FOUND` | ORIGIN-REQ-001 |
| Origin 파일 삭제 | `404 ARTIFACT_NOT_FOUND`, `409 ARTIFACT_IN_USE` | - |
| 캠페인 등록 | `404 ARTIFACT_NOT_FOUND`, `409 ARTIFACT_REVOKED`, `409 ACTIVE_CAMPAIGN_EXISTS` | CAMPAIGN-REQ-001 / CAMPAIGN-POL-001 |
| 캠페인 상세 · 진행 현황 | `404 CAMPAIGN_NOT_FOUND` | - |
| 캠페인 상태 변경 | `404 CAMPAIGN_NOT_FOUND`, `409 CAMPAIGN_STATUS_NOT_CHANGEABLE` | - |
| 카나리 수동 승격 | `404 CAMPAIGN_NOT_FOUND`, `409 ROLLOUT_NOT_CONFIGURED`, `409 CAMPAIGN_NOT_PROMOTABLE`, `409 ROLLOUT_STAGE_CHANGED`, `409 ROLLOUT_LAST_STAGE` | - |
| 카나리 정책 변경 | `404 CAMPAIGN_NOT_FOUND`, `409 ROLLOUT_NOT_CONFIGURED`, `409 ROLLOUT_POLICY_NOT_CHANGEABLE` | - |
| 캠페인 삭제 | `404 CAMPAIGN_NOT_FOUND`, `409 CAMPAIGN_IN_PROGRESS` | - |
| 차량 등록 · 토큰 발급 | `401 INVALID_ENROLLMENT_KEY`, `409 CONFLICT` | VEHICLE-REQ-002 / VEHICLE-POL-003 |
| 체크인 · 대상 판정 · 결과 보고 | `401 UNAUTHORIZED`, `403 VEHICLE_MISMATCH` | VEHICLE-REQ-001, UPDATE-REQ-001 / VEHICLE-POL-001, VEHICLE-POL-002, UPDATE-POL-001 |
| 매니페스트 요청 | `404 CAMPAIGN_NOT_FOUND`, `409 CAMPAIGN_PAUSED`, `409 NOT_UPDATE_TARGET`, `410 CAMPAIGN_INACTIVE`, `503 NO_AVAILABLE_EDGE` | MANIFEST-REQ-001 / MANIFEST-POL-001, DOWNLOAD-REQ-001 / DOWNLOAD-POL-001 |
| CDN 차단 · 퍼지 목록 | `401 UNAUTHORIZED` | - |
| 차량 상태 스냅샷 | - | MONITORING-REQ-004 / MONITORING-POL-001, MONITORING-POL-003 |
| 차량 상태 스트림 (SSE) | `400 INVALID_INPUT` (형식이 틀린 `Last-Event-ID`) | MONITORING-REQ-001 / MONITORING-POL-001 |
| 차량 상세 · 이력 · 삭제 | `404 VEHICLE_NOT_FOUND` | - |
| CDN Edge 상태 | - | - |

## 4. API가 아닌 서버 작업

위 API가 의존하는 서버 내부 작업이다.

| 이름 | 내용 | 쓰는 API |
|---|---|---|
| Edge 목록 설정 | `orbit.cdn.edges` 로딩. `id` 중복, 좌표 범위, `default-edge-id` 누락이면 서버 기동 실패 (flow.md §0) | 매니페스트, CDN Edge 상태 |
| Edge 헬스체크 | `{baseUrl}/healthz`를 10초마다 호출, 연속 3회 실패면 선택에서 제외, `orbit_cdn_edge_healthy{edge_id}` 메트릭 | 매니페스트, CDN Edge 상태 |
| URL 서명 발급 | `md5 = base64url(MD5("{expires}{path} {secret}"))`, 비밀 값과 `kid`는 Secret으로 주입 | 매니페스트 |
| 펌웨어 서명 검증 | `orbit.signing.public-keys`(`keyId → 공개 키`) 로딩, Ed25519 검증 (flow.md §0) | Origin 파일 등록 |
| 카나리 자동 판정 | 1분마다 결과 보고를 읽어 단계 승격 또는 일시 중지 (flow.md ②) | 캠페인 진행 현황 |
| 대상 후보 캐시 | 체크인 대상 후보를 차종별로 2초 동안 메모리에 둔다 | 체크인 |
| 퍼지 기록 정리 | 7일이 지난 퍼지 기록 삭제 | CDN 퍼지 목록 |
