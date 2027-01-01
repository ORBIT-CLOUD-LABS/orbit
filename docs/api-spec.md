# API 명세 (요청·응답 형식)

- 근거: [flow.md](flow.md), [api.md](api.md) (API 목록), orbit-server `develop`의 요청·응답 DTO
- 상태: 모두 구현 완료
- 작성일: 2026-11-02
- 수정일: 2027-01-01 (구현한 요청·응답 형식으로 맞춤)

API별 요청·응답 형식을 정리한 문서다. API 목록은 [api.md](api.md)에 둔다.

- 필드는 서버 코드 그대로 적었다. 이 문서와 서버 코드가 다르면 서버 코드가 기준이다.
- 처리 순서와 이유는 flow.md의 각 단계(①~⑧)를 따른다.

## 0. 공통 규칙

### 기본

| 항목 | 규칙 |
|---|---|
| Base URL | `https://ota.orbit-labs.space` (경로는 모두 `/api/v1`로 시작) |
| 본문 | `application/json` (파일 등록만 `multipart/form-data`, SSE는 `text/event-stream`) |
| 필드 이름 | camelCase |
| 시각 | ISO-8601 UTC 문자열 (예: `2026-10-28T10:00:00Z`) |
| ID | `artifactId`, `campaignId`는 숫자(Long). `vehicleId`는 차량이 정한 문자열 |
| 응답에서 빠지는 필드 | 값이 없으면 `null`. 예외는 각 API에 적었다 (예: 체크인 `campaignId`) |

### 인증 헤더

| 대상 | 헤더 | 실패 응답 |
|---|---|---|
| 차량 등록 | `Authorization: Bearer {enrollment-key}` | `401 INVALID_ENROLLMENT_KEY` |
| 차량 (체크인, 매니페스트) | `Authorization: Bearer {vehicle-token}` | `401 UNAUTHORIZED`(토큰 없음·폐기·틀림), `403 VEHICLE_MISMATCH`(토큰 차량 ≠ 경로 `vehicleId`) |
| 관리자, 대시보드 | `Authorization: Bearer {admin-token}` | `401 AUTHENTICATION_REQUIRED` |
| CDN Edge (차단·퍼지 목록) | `X-Cdn-Token: {cdn-edge-token}` | `401 UNAUTHORIZED` |

### 응답 형식

모든 JSON 응답은 성공과 실패 모두 같은 형식으로 감싼다.

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": { "...": "API별 응답 본문" },
  "error": null
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `isSuccess` | boolean | 요청 성공 여부 |
| `code` | string | 성공이면 성공 코드(아래 표), 실패면 오류 코드 |
| `message` | string | 사람이 읽는 설명. 분기는 `code`로 한다 (문구는 바뀔 수 있다) |
| `data` | object | 성공 시 API별 응답 본문. 실패 시 `null` |
| `error` | object | 오류 상세를 위한 자리. 지금은 항상 `null` |

- HTTP 상태는 응답 상태 코드로 전달한다. 본문에 따로 넣지 않는다.
- 이 문서의 API별 응답 필드 표는 `data` 안의 필드를 설명한다.
- 대시보드 SSE 스트림(§3.2, `text/event-stream`)은 감싸지 않는다. CDN Edge 파일 다운로드(§2.4)도 OTA 서버 응답이 아니라 해당하지 않는다.

성공 코드

| HTTP | code | message |
|---|---|---|
| 200 | `OK` | 요청에 성공했습니다. |
| 201 | `CREATED` | 리소스를 생성했습니다. |

### 오류 응답

오류도 같은 형식이다. `isSuccess`는 `false`, `data`와 `error`는 `null`이다.

```json
{
  "isSuccess": false,
  "code": "ARTIFACT_VERSION_EXISTS",
  "message": "같은 차종과 버전의 파일이 이미 등록되어 있습니다.",
  "data": null,
  "error": null
}
```

- 인증·인가 실패(401, 403)도 같은 형식이다.

모든 API에 공통으로 생길 수 있는 오류

| HTTP | code | 상황 |
|---|---|---|
| 400 | `INVALID_INPUT` | 필수 값 누락, 형식 오류, 정의되지 않은 enum 값 |
| 403 | `ACCESS_DENIED` | 접근 권한 없음 |
| 404 | `RESOURCE_NOT_FOUND` | 없는 경로 |
| 405 | `METHOD_NOT_ALLOWED` | 지원하지 않는 메서드 |
| 406 | `NOT_ACCEPTABLE` | 응답 미디어 타입을 맞출 수 없음 |
| 409 | `CONFLICT` | 다른 요청과 충돌함. 같은 요청을 다시 보내면 된다 |
| 413 | `CONTENT_TOO_LARGE` | 요청 크기 초과 (파일 등록 최대 1GB) |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | 지원하지 않는 `Content-Type` |
| 500 | `INTERNAL_SERVER_ERROR` | 서버 내부 오류 |
| 503 | `SERVICE_UNAVAILABLE` | 과부하로 처리하지 못함. 잠시 뒤 재시도 |

## 1. 관리자 API

### 1.1 Origin 파일 등록 (①)

`POST /api/v1/admin/artifacts` · `multipart/form-data` · admin-token · 성공 `201`

요청 (form 필드)

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `file` | 파일 | O | 업데이트 파일 |
| `model` | string | O | 차종. `/` 불가 |
| `version` | string | O | 버전. `/` 불가. 등록한 문자열 그대로 서명 대상에 들어간다 |
| `sha256` | string | X | 관리자가 계산한 SHA-256 (hex 64자, 대소문자 무관). 있으면 서버 계산값과 비교 |
| `signature` | string | O | 펌웨어 서명 (base64, 64바이트). Vault 출력 `vault:v1:<base64>`의 `<base64>` 부분 |
| `keyId` | string | O | 서명 키 버전 (예: `v1`). Vault 출력의 `v1` 부분 |

```bash
curl -X POST https://ota.orbit-labs.space/api/v1/admin/artifacts \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -F file=@firmware.bin \
  -F model=MODEL-A \
  -F version=1.1.0 \
  -F sha256=a80ed4b4... \
  -F signature=Kx8f2... \
  -F keyId=v1
```

응답 `201`

```json
{
  "isSuccess": true,
  "code": "CREATED",
  "message": "리소스를 생성했습니다.",
  "data": {
    "artifactId": 12,
    "fileSize": 20971520,
    "sha256": "a80ed4b4...",
    "path": "/firmware/MODEL-A/1.1.0/firmware.bin",
    "keyId": "v1"
  },
  "error": null
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `artifactId` | number | 파일 ID. 캠페인 등록에 쓴다 |
| `fileSize` | number | 바이트 |
| `sha256` | string | 서버가 계산한 SHA-256 (소문자 hex) |
| `path` | string | URL 경로. S3 키는 앞의 `/`를 뺀 값 |
| `keyId` | string | 검증에 쓴 키 버전 |

오류

| HTTP | code | 상황 |
|---|---|---|
| 400 | `INVALID_INPUT` | `file`·`model`·`version` 누락, `sha256` 형식 오류, `model`·`version`에 `/` |
| 409 | `ARTIFACT_VERSION_EXISTS` | 같은 `model + version`이 이미 있음 |
| 422 | `HASH_MISMATCH` | 요청 `sha256` ≠ 서버 계산값 |
| 422 | `SIGNATURE_INVALID` | `signature`·`keyId` 누락, 모르는 `keyId`, 서명 검증 실패 |
| 502 | `ORIGIN_UPLOAD_FAILED` | S3 업로드 실패·타임아웃 (재시도 가능) |

### 1.2 Origin 파일 목록 (①)

`GET /api/v1/admin/artifacts?model={model}` · admin-token · 성공 `200`

| 쿼리 | 필수 | 설명 |
|---|---|---|
| `model` | X | 차종 필터. 없으면 전체 |

응답 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "artifacts": [
      {
        "artifactId": 12,
        "model": "MODEL-A",
        "version": "1.1.0",
        "fileSize": 20971520,
        "sha256": "a80ed4b4...",
        "path": "/firmware/MODEL-A/1.1.0/firmware.bin",
        "keyId": "v1",
        "createdAt": "2026-10-28T09:00:00Z",
        "status": "AVAILABLE",
        "revokedAt": null,
        "revokeReason": null
      }
    ]
  },
  "error": null
}
```

- `status`: `AVAILABLE` | `REVOKED`(폐기). 폐기한 파일로는 캠페인을 등록할 수 없다.
- `revokedAt`, `revokeReason`: 폐기한 시각과 사유. 폐기하지 않았으면 `null`.
- `signature`는 넣지 않는다 (매니페스트로만 내려준다).

### 1.3 Origin 파일 상세 (보조)

`GET /api/v1/admin/artifacts/{artifactId}` · admin-token · 성공 `200`

응답 `200`: `data`는 목록의 항목 하나와 같은 형식.

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "artifactId": 12,
    "model": "MODEL-A",
    "version": "1.1.0",
    "fileSize": 20971520,
    "sha256": "a80ed4b4...",
    "path": "/firmware/MODEL-A/1.1.0/firmware.bin",
    "keyId": "v1",
    "createdAt": "2026-10-28T09:00:00Z",
    "status": "AVAILABLE",
    "revokedAt": null,
    "revokeReason": null
  },
  "error": null
}
```

오류: `404 ARTIFACT_NOT_FOUND`, `400 INVALID_INPUT`(`artifactId`가 숫자가 아님)

### 1.4 캠페인 등록 (②)

`POST /api/v1/admin/campaigns` · admin-token · 성공 `201`

요청

```json
{
  "name": "MODEL-A 1.1.0 배포",
  "artifactId": 12,
  "targetVersion": "1.1.0",
  "target": {
    "model": "MODEL-A",
    "hwVersions": ["HW1", "HW2"],
    "regions": ["KR"],
    "factories": ["ULSAN"],
    "currentVersionMin": "1.0.0",
    "currentVersionMax": "1.0.9"
  },
  "startAt": "2026-10-28T00:00:00Z",
  "endAt": "2026-11-28T00:00:00Z",
  "rollout": {
    "selection": "REGION_PRIORITY",
    "priorityValues": ["KR"],
    "stages": [1, 10, 50, 100],
    "promotion": "AUTO",
    "autoPromotion": { "minSuccessRate": 95, "minReportCount": 10, "minWaitMinutes": 60 },
    "autoHalt": { "maxFailureRate": 5, "minReportCount": 10 }
  }
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `name` | string | O | 캠페인 이름 |
| `artifactId` | number | O | 배포할 파일 |
| `targetVersion` | string | O | `artifact.version`과 같아야 함 |
| `target.model` | string | O | `artifact.model`과 같아야 함 |
| `target.hwVersions` | string[] | X | 없거나 비면 모든 HW 버전 |
| `target.regions` | string[] | X | 배포 대상 지역(등록 속성). 차량 위치(좌표)와 다르다. 없거나 비면 모든 지역 |
| `target.factories` | string[] | X | 대상 생산 공장. 없거나 비면 모든 공장 |
| `target.currentVersionMin` | string | X | 현재 버전 하한(포함) |
| `target.currentVersionMax` | string | X | 현재 버전 상한(포함) |
| `startAt`, `endAt` | string | O | 적용 기간. `startAt < endAt` |
| `rollout` | object | X | 카나리 정책 (아래 표). 없으면 대상 전체에 바로 배포 |

`rollout`

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `selection` | string | O | `RATIO` \| `REGION_PRIORITY` \| `FACTORY_PRIORITY` |
| `priorityValues` | string[] | 우선 방식이면 O | 먼저 채울 지역 또는 공장. 캠페인 대상 안의 값이어야 한다. `RATIO`면 보내지 않는다 |
| `stages` | number[] | O | 단계별 누적 비율(%). 3~5개, 1~100, 점점 커지고 마지막은 100 |
| `promotion` | string | O | `MANUAL` \| `AUTO` |
| `autoPromotion` | object | `AUTO`면 O | `minSuccessRate`(1~100), `minReportCount`(1 이상), `minWaitMinutes`(0 이상). `MANUAL`이면 보내지 않는다 |
| `autoHalt` | object | X | `maxFailureRate`(0~99), `minReportCount`(1 이상). 없으면 자동 중단을 쓰지 않는다 |

응답 `201`

```json
{
  "isSuccess": true,
  "code": "CREATED",
  "message": "리소스를 생성했습니다.",
  "data": { "campaignId": 7 },
  "error": null
}
```

오류

| HTTP | code | 상황 |
|---|---|---|
| 400 | `INVALID_INPUT` | 필수 값 누락, `target.model ≠ artifact.model`, `targetVersion ≠ artifact.version`, `startAt ≥ endAt`, 카나리 값 규칙 위반 |
| 404 | `ARTIFACT_NOT_FOUND` | 없는 `artifactId` |
| 409 | `ARTIFACT_REVOKED` | 폐기한 파일 |
| 409 | `ACTIVE_CAMPAIGN_EXISTS` | 같은 대상 조건 + 목표 버전의 활성 또는 일시 중지 캠페인이 있음 |

### 1.5 캠페인 목록 (보조)

`GET /api/v1/admin/campaigns?status={status}&model={model}` · admin-token · 성공 `200`

| 쿼리 | 필수 | 설명 |
|---|---|---|
| `status` | X | `ACTIVE` \| `PAUSED` \| `INACTIVE`. 없으면 전체. 그 밖의 값은 `400 INVALID_INPUT` |
| `model` | X | 차종 필터 |

응답 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "campaigns": [
      {
        "campaignId": 7,
        "name": "MODEL-A 1.1.0 배포",
        "model": "MODEL-A",
        "targetVersion": "1.1.0",
        "status": "ACTIVE",
        "startAt": "2026-10-28T00:00:00Z",
        "endAt": "2026-11-28T00:00:00Z",
        "createdAt": "2026-10-27T09:00:00Z"
      }
    ]
  },
  "error": null
}
```

## 2. 차량 API

### 2.1 차량 등록 · 토큰 발급 (③)

`POST /api/v1/vehicles/register` · enrollment-key · 성공 `201` (재등록 `200`)

요청

```json
{
  "vehicleId": "VH-0001",
  "model": "MODEL-A",
  "hwVersion": "HW1",
  "region": "KR",
  "factory": "ULSAN",
  "currentVersion": "1.0.0"
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `vehicleId` | string | O | 차량 식별자 |
| `model` | string | O | 차종. 차량이 펌웨어 서명을 검증할 때 이 값을 쓴다 (⑦) |
| `hwVersion` | string | O | HW 버전 |
| `region` | string | O | 판매·등록 지역 (예: `KR`). 위치(좌표)는 체크인 때 받는다 |
| `factory` | string | O | 생산 공장. 캠페인 대상 조건에 쓴다 |
| `currentVersion` | string | O | 현재 설치된 버전 |

응답 `201` / `200`

```json
{
  "isSuccess": true,
  "code": "CREATED",
  "message": "리소스를 생성했습니다.",
  "data": {
    "vehicleId": "VH-0001",
    "vehicleToken": "vt_...",
    "issuedAt": "2026-10-28T09:00:00Z"
  },
  "error": null
}
```

- 처음 등록은 `201 CREATED`, 재등록은 `200 OK`다. `data` 형식은 같다.
- `vehicleToken` 원문은 이 응답에서 한 번만 내려준다. 이전 토큰은 폐기된다.

오류: `400 INVALID_INPUT`, `401 INVALID_ENROLLMENT_KEY` (차량은 재시도하지 않고 시작 실패로 종료), `409 CONFLICT` (같은 차량의 첫 등록이 동시에 옴. 같은 요청을 다시 보낸다)

### 2.2 체크인 · 대상 판정 · 결과 보고 (④)

`POST /api/v1/vehicles/{vehicleId}/check-in` · vehicle-token · 성공 `200`

요청

```json
{
  "currentVersion": "1.0.0",
  "location": { "latitude": 37.5665, "longitude": 126.9780 },
  "lastUpdate": {
    "campaignId": 7,
    "result": "FAILED",
    "failureReason": "SIGNATURE_INVALID",
    "failureDetail": "unknown keyId: v2",
    "edgeId": "edge-seoul",
    "finishedAt": "2026-10-28T10:00:00Z"
  },
  "status": "IDLE"
}
```

업데이트 중의 체크인

```json
{
  "currentVersion": "1.0.0",
  "location": { "latitude": 37.5665, "longitude": 126.9780 },
  "status": "DOWNLOADING",
  "campaignId": 7
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `currentVersion` | string | O | 현재 설치된 버전 |
| `location` | object | X | GPS 미수신이면 생략. 생략하면 서버는 이전 위치를 유지 |
| `location.latitude` | number | O (`location`이 있으면) | `-90 ~ 90` |
| `location.longitude` | number | O (`location`이 있으면) | `-180 ~ 180` |
| `lastUpdate` | object | X | 보고할 업데이트 결과가 있을 때만. 보고가 성공하면 차량은 지운다 |
| `lastUpdate.campaignId` | number | O | 결과를 보고할 캠페인 |
| `lastUpdate.result` | string | O | `SUCCEEDED` \| `FAILED` |
| `lastUpdate.failureReason` | string | X | 실패 사유 (아래 표). 성공이면 `null` |
| `lastUpdate.failureDetail` | string | X | 실패 상세. 500자 이하. `failureReason` 없이 보낼 수 없음 |
| `lastUpdate.edgeId` | string | X | 실제로 파일을 받은 Edge. 50자 이하. 파일을 받지 못했으면 생략 |
| `lastUpdate.finishedAt` | string | O | 끝난 시각 (ISO-8601) |
| `status` | string | X | 업데이트 진행 상태. `IDLE` \| `DOWNLOADING` \| `INSTALLING`. 모르는 값이면 서버는 알 수 없음으로 기록한다 |
| `campaignId` | number | X | 받거나 설치하는 중인 캠페인. 업데이트 중이 아니면 보내지 않는다 |

`failureReason`

| 값 | 상황 |
|---|---|
| `DOWNLOAD_FAILED` | 모든 Edge 실패, 크기 불일치, 재시도 초과 |
| `HASH_MISMATCH` | SHA-256 불일치 |
| `SIGNATURE_INVALID` | 펌웨어 서명 검증 실패, 모르는 `keyId` |
| `DOWNGRADE_REJECTED` | `targetVersion`이 현재 버전보다 낮거나 읽을 수 없음 |
| `INSTALL_FAILED` | 설치 중 실패 |

응답 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": { "updateTarget": false, "nextCheckInSeconds": 30 },
  "error": null
}
```

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": { "updateTarget": true, "campaignId": 7, "nextCheckInSeconds": 30 },
  "error": null
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `updateTarget` | boolean | 업데이트 대상 여부 |
| `campaignId` | number | 대상일 때만 들어 있다 (대상이 아니면 필드 자체가 없음) |
| `nextCheckInSeconds` | number | 다음 체크인까지 대기 초 |

- `lastUpdate`는 `(vehicleId, campaignId)` 기준으로 덮어쓴다(멱등). 같은 결과를 여러 번 보내도 된다.
- `lastUpdate`의 형식이 틀리거나(값 누락, 정의되지 않은 enum, 시각 형식 오류) 없는 캠페인이면 서버는 그 보고만 버리고 로그를 남긴다. 체크인 자체는 `200`이다.
- 시도마다의 결과는 차량 업데이트 이력(§4.5)에 따로 쌓인다.
- 위치는 대상 판정에 쓰지 않는다. 매니페스트의 Edge 선택에만 쓴다.

오류

| HTTP | code | 상황 | 차량 동작 |
|---|---|---|---|
| 400 | `INVALID_INPUT` | `currentVersion` 누락, 좌표 범위 오류 | 차량 버그. 로그 남기고 다음 주기 |
| 401 | `UNAUTHORIZED` | 토큰 없음·폐기·틀림 | 등록부터 다시 |
| 403 | `VEHICLE_MISMATCH` | 토큰 차량 ≠ 경로 `vehicleId` | 설정 오류. 재등록으로 해결되지 않음 |
| 500, 503 | `INTERNAL_SERVER_ERROR`, `SERVICE_UNAVAILABLE` | 서버 오류, 과부하 | 간격을 늘려 가며 재시도 (최대 5분) |

### 2.3 매니페스트 요청 · Edge 선택 (⑤)

`GET /api/v1/vehicles/{vehicleId}/campaigns/{campaignId}/manifest` · vehicle-token · 성공 `200`

요청 본문 없음. 경로의 `campaignId`는 체크인 응답의 값.

응답 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "campaignId": 7,
    "targetVersion": "1.1.0",
    "fileSize": 20971520,
    "sha256": "a80ed4b4...",
    "edge": { "edgeId": "edge-seoul", "distanceKm": 3.2 },
    "downloadUrl": "https://cdn.orbit-labs.space/seoul/firmware/MODEL-A/1.1.0/firmware.bin?md5=Xb3kQ9...&expires=1761649200&kid=v1",
    "fallbackUrls": [
      { "edgeId": "edge-daejeon", "url": "https://cdn.orbit-labs.space/daejeon/firmware/MODEL-A/1.1.0/firmware.bin?md5=Xb3kQ9...&expires=1761649200&kid=v1" },
      { "edgeId": "edge-busan", "url": "https://cdn.orbit-labs.space/busan/firmware/MODEL-A/1.1.0/firmware.bin?md5=Xb3kQ9...&expires=1761649200&kid=v1" }
    ],
    "urlExpiresAt": "2026-10-28T11:00:00Z",
    "signature": "Kx8f2...",
    "keyId": "v1"
  },
  "error": null
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `campaignId` | number | 캠페인 ID |
| `targetVersion` | string | 설치할 버전. 차량은 다운그레이드 판정과 서명 문자열에 쓴다 |
| `fileSize` | number | 바이트 |
| `sha256` | string | 소문자 hex 64자 |
| `edge` | object | 고른 Edge. `edgeId`, `distanceKm`(위치를 모르면 `null`) |
| `downloadUrl` | string | 가장 가까운 정상 Edge의 URL. URL 서명(`md5`, `expires`, `kid`) 포함 |
| `fallbackUrls` | object[] | 다음으로 가까운 정상 Edge들(최대 `fallback-count`). 없으면 빈 배열 |
| `urlExpiresAt` | string | URL 서명 만료 시각. 지났으면 다운로드 전에 매니페스트를 다시 요청 |
| `signature` | string | 펌웨어 서명 (base64, 64바이트). 요청마다 바뀌지 않는다 |
| `keyId` | string | 서명 키 버전. 차량은 이 값으로 내장 공개 키를 고른다 |

오류 (판정 순서대로)

| HTTP | code | 상황 | 차량 동작 |
|---|---|---|---|
| 401 | `UNAUTHORIZED` | 토큰 오류 | 등록부터 다시 |
| 403 | `VEHICLE_MISMATCH` | 토큰 차량 ≠ 경로 `vehicleId` | 설정 오류 |
| 404 | `CAMPAIGN_NOT_FOUND` | 없는 캠페인 | 체크인으로 돌아감 |
| 410 | `CAMPAIGN_INACTIVE` | 비활성이거나 적용 기간이 아님. 파일을 폐기한 경우도 같다 | 체크인으로 돌아감 |
| 409 | `CAMPAIGN_PAUSED` | 일시 중지 | 체크인으로 돌아감 |
| 409 | `NOT_UPDATE_TARGET` | 대상이 아님, 카나리 현재 단계에 들지 않음, 이미 목표 버전 이상 | 체크인으로 돌아감 |
| 503 | `NO_AVAILABLE_EDGE` | 정상 Edge가 하나도 없음 | 다음 체크인에 다시 시도 |

### 2.4 업데이트 파일 다운로드 (⑥, OTA 서버 API 아님)

`GET {downloadUrl}` · CDN Edge가 처리 · 인증 헤더 없음 (URL 서명으로 검증)

- URL: `https://cdn.orbit-labs.space/<edge>/firmware/{model}/{version}/firmware.bin?md5=..&expires=..&kid=..`
- 응답 `200`(Range면 `206`), `application/octet-stream`, 헤더 `X-Edge-ID`, `X-Cache-Status`(`HIT`, `MISS` 등), `X-Cache-Pod`.
- 오류는 nginx 응답이며 위 공통 응답 형식(JSON)이 아니다. 상태 코드로만 판단한다.
- 처리 순서는 flow.md ⑥, 차단은 flow.md "Edge 다운로드 차단과 퍼지"를 따른다.

| HTTP | 상황 | 차량 동작 |
|---|---|---|
| 403 | URL 서명 불일치, 모르는 `kid` | 매니페스트를 다시 요청 (1회) |
| 410 | URL 만료, 또는 다운로드 차단(캠페인 중지·파일 폐기) | 매니페스트를 다시 요청 (1회) |
| 404 | 파일 없음 | `DOWNLOAD_FAILED` |
| 405 | GET·HEAD가 아닌 요청 | - |
| 502, 504 | Edge → S3 오류 | 같은 Edge에 2번 더 시도한 뒤 다음 Edge |
| 연결 실패, 30초 동안 응답이 없음, 그 밖의 5xx | Edge 장애 | `fallbackUrls`의 다음 Edge |

- 차단과 만료는 같은 `410`이라 차량은 구분하지 않는다. Edge 접근 로그의 `reason`(`revoked`, `expired`)으로 나눈다.

## 3. 대시보드 API

### 차량 상태 객체

스냅샷과 스트림이 같은 차량 객체를 쓴다. 공통 응답 형식으로 감싸기 전의 객체 하나다.

```json
{
  "vehicleId": "VH-0001",
  "model": "MODEL-A",
  "currentVersion": "1.0.0",
  "lastSeenAt": "2026-10-28T10:00:30Z",
  "updatedAt": "2026-10-28T10:00:30Z",
  "campaignId": 7,
  "lastResult": "FAILED",
  "failureReason": "SIGNATURE_INVALID",
  "location": { "latitude": 37.5665, "longitude": 126.9780, "updatedAt": "2026-10-28T10:00:30Z" },
  "assignedEdgeId": "edge-seoul",
  "downloadedEdgeId": "edge-seoul",
  "updateProgress": "IDLE",
  "progressCampaignId": null
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `vehicleId` | string | 차량 식별자 |
| `model` | string | 차종 |
| `currentVersion` | string | 마지막 체크인 버전 |
| `lastSeenAt` | string | 마지막 체크인 시각 |
| `updatedAt` | string | 상태가 마지막으로 바뀐 시각. 같은 차량은 이 값이 늦은 쪽을 쓴다 |
| `campaignId` | number | 최근 업데이트 결과의 캠페인. 결과가 없으면 `null` |
| `lastResult` | string | `SUCCEEDED` \| `FAILED` \| `null` |
| `failureReason` | string | 실패 사유 \| `null` |
| `location` | object | 마지막 위치. 받은 적 없으면 `null` |
| `assignedEdgeId` | string | 매니페스트에서 배정한 Edge \| `null` |
| `downloadedEdgeId` | string | 최근 결과 보고의 실제 다운로드 Edge \| `null` |
| `updateProgress` | string | 마지막 체크인의 진행 상태. `IDLE` \| `DOWNLOADING` \| `INSTALLING` \| `null`(알 수 없음) |
| `progressCampaignId` | number | 받거나 설치하는 중인 캠페인 \| `null` |

### 3.1 차량 상태 스냅샷 (⑧)

`GET /api/v1/dashboard/vehicles` · admin-token · 성공 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "asOf": "2026-10-28T10:00:31.123Z",
    "vehicles": [ { "vehicleId": "VH-0001", "...": "차량 상태 객체" } ]
  },
  "error": null
}
```

- `asOf`: 조회 기준 시각(DB 시각). `vehicleId` 순으로 정렬.
- 대시보드는 SSE를 먼저 연결한 뒤 스냅샷을 받는다.

### 3.2 차량 상태 스트림 (SSE, ⑧)

`GET /api/v1/dashboard/vehicles/stream` · admin-token · `text/event-stream` · 성공 `200`

| 요청 헤더 | 필수 | 설명 |
|---|---|---|
| `Authorization` | O | `Bearer {admin-token}`. `EventSource`는 헤더를 못 붙이므로 fetch 기반 SSE로 연결 |
| `Last-Event-ID` | X | 마지막으로 받은 이벤트 `id`. 있으면 그 뒤 변경분부터 먼저 보낸다 |

이벤트

```text
event: vehicles
id: 2026-10-28T10:00:31.123Z
data: [{"vehicleId":"VH-0001","model":"MODEL-A", ... }]

: keep-alive
```

- SSE 이벤트는 공통 응답 형식으로 감싸지 않는다. 연결 전에 실패한 오류 응답(아래)만 공통 형식이다.
- `event: vehicles`의 `data`는 바뀐 차량 상태 객체 배열이다 (전체가 아니라 변경분).
- `id`는 조회 기준 시각이다. 재연결할 때 `Last-Event-ID`로 보낸다.
- 같은 변경이 두 번 올 수 있다. 차량별로 `updatedAt`이 늦은 쪽을 쓴다.
- `: keep-alive` 주석은 연결 유지용이다. 무시한다.

오류: `400 INVALID_INPUT` (`Last-Event-ID`가 ISO-8601 시각이 아님), `401 AUTHENTICATION_REQUIRED`

### 3.3 CDN Edge 상태

`GET /api/v1/dashboard/cdn-edges` · admin-token · 성공 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "edges": [
      {
        "edgeId": "edge-seoul",
        "name": "서울",
        "latitude": 37.5665,
        "longitude": 126.9780,
        "healthy": true,
        "assignedVehicles": 42,
        "downloads": [
          { "campaignId": 7, "succeeded": 40, "failed": 2 }
        ]
      }
    ]
  },
  "error": null
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| `edgeId`, `name`, `latitude`, `longitude` | | 설정의 Edge 목록 값. 설정 순서대로 |
| `healthy` | boolean | 이 요청을 받은 서버 Pod의 헬스체크 결과 (Pod마다 잠깐 다를 수 있음) |
| `assignedVehicles` | number | `vehicle_state.assigned_edge_id`가 이 Edge인 차량 수 |
| `downloads` | object[] | 캠페인별 `update_result.edge_id` 기준 성공(`succeeded`)·실패(`failed`) 수 |

- Edge 주소(`baseUrl`)는 응답에 넣지 않는다.

## 4. 보조 API

### 4.1 캠페인 상세

`GET /api/v1/admin/campaigns/{campaignId}` · admin-token · 성공 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "campaignId": 7,
    "name": "MODEL-A 1.1.0 배포",
    "artifactId": 12,
    "targetVersion": "1.1.0",
    "target": {
      "model": "MODEL-A",
      "hwVersions": ["HW1", "HW2"],
      "regions": ["KR"],
      "factories": ["ULSAN"],
      "currentVersionMin": "1.0.0",
      "currentVersionMax": "1.0.9"
    },
    "status": "ACTIVE",
    "startAt": "2026-10-28T00:00:00Z",
    "endAt": "2026-11-28T00:00:00Z",
    "createdAt": "2026-10-27T09:00:00Z",
    "rollout": {
      "selection": "REGION_PRIORITY",
      "priorityValues": ["KR"],
      "stages": [1, 10, 50, 100],
      "promotion": "AUTO",
      "autoPromotion": { "minSuccessRate": 95, "minReportCount": 10, "minWaitMinutes": 60 },
      "autoHalt": { "maxFailureRate": 5, "minReportCount": 10 },
      "currentStage": 2,
      "stageStartedAt": "2026-10-28T02:00:00Z"
    }
  },
  "error": null
}
```

- `data`는 등록 요청과 같은 모양에 `campaignId`, `status`, `createdAt`을 더한다.
- `rollout`에는 현재 단계(`currentStage`, 1부터)와 단계 시작 시각(`stageStartedAt`)을 더한다. 카나리 정책이 없으면 `null`.
- 오류: `404 CAMPAIGN_NOT_FOUND`

### 4.2 캠페인 상태 변경

`PATCH /api/v1/admin/campaigns/{campaignId}` · admin-token · 성공 `200`

요청

```json
{ "status": "PAUSED" }
```

| `status` | 동작 |
|---|---|
| `PAUSED` | 일시 중지. 체크인 대상과 매니페스트 발급에서 빠진다 |
| `ACTIVE` | 재개. 카나리 캠페인은 멈춘 단계에서 이어 간다 |
| `INACTIVE` | 비활성화. 되돌릴 수 없다 |

- 응답은 캠페인 상세와 같은 형식 (`data`에 캠페인 상세). 지금과 같은 상태로 바꾸면 그대로 두고 `200`이다.
- 오류: `400 INVALID_INPUT`(정의되지 않은 `status`), `404 CAMPAIGN_NOT_FOUND`, `409 CAMPAIGN_STATUS_NOT_CHANGEABLE`(비활성 캠페인을 다시 바꾸려 함)

### 4.3 캠페인 진행 현황

`GET /api/v1/admin/campaigns/{campaignId}/stats` · admin-token · 성공 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "campaignId": 7,
    "targetVehicles": 1000,
    "succeeded": 70,
    "failed": 0,
    "failureReasons": {
      "DOWNLOAD_FAILED": 0,
      "HASH_MISMATCH": 0,
      "SIGNATURE_INVALID": 0,
      "DOWNGRADE_REJECTED": 0,
      "INSTALL_FAILED": 0
    },
    "inProgress": 930,
    "rollout": {
      "status": "ACTIVE",
      "currentStage": 2,
      "stageStartedAt": "2026-10-28T02:00:00Z",
      "stages": [
        { "stage": 1, "cumulativePercent": 1, "targetVehicles": 10, "succeeded": 10, "failed": 0, "inProgress": 0 },
        { "stage": 2, "cumulativePercent": 10, "targetVehicles": 90, "succeeded": 60, "failed": 0, "inProgress": 30 }
      ],
      "waiting": 900,
      "autoPromotion": {
        "successRate": 100.0, "minSuccessRate": 95, "successRateMet": true,
        "reportCount": 60, "minReportCount": 10, "reportCountMet": true,
        "elapsedMinutes": 25, "minWaitMinutes": 60, "waitMet": false,
        "satisfied": false
      },
      "lastChange": {
        "action": "PROMOTED", "trigger": "AUTO", "changedAt": "2026-10-28T02:00:00Z",
        "successCount": 10, "failureCount": 0
      }
    }
  },
  "error": null
}
```

- `inProgress` = `targetVehicles - succeeded - failed`. 결과를 보고하지 않았고 아직 목표 버전이 아닌 대상 차량이다. 카나리 단계에 아직 들지 않은 차량도 센다.
- `rollout`은 카나리 캠페인에만 있다. 없으면 `null`.

| `rollout` 필드 | 설명 |
|---|---|
| `status` | 캠페인 상태 |
| `currentStage`, `stageStartedAt` | 현재 단계(1부터)와 시작 시각 |
| `stages` | 1단계부터 현재 단계까지. 차량은 처음 포함된 단계에만 센다 |
| `waiting` | 대상이지만 현재 단계에 들지 않은 차량 수 |
| `autoPromotion` | 자동 승격 조건마다 지금 값, 기준, 채웠는지. 모두 채우면 `satisfied`가 `true`. 수동 승격이면 `null` |
| `lastChange` | 마지막 변경. `action`은 `PROMOTED` \| `PAUSED` \| `RESUMED` \| `DEACTIVATED`, `trigger`는 `MANUAL` \| `AUTO`. `successCount`, `failureCount`는 자동 판정의 근거이며 수동이면 `null` |

- 오류: `404 CAMPAIGN_NOT_FOUND`

### 4.4 차량 상세

`GET /api/v1/dashboard/vehicles/{vehicleId}` · admin-token · 성공 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "vehicleId": "VH-0001",
    "model": "MODEL-A",
    "hwVersion": "HW1",
    "region": "KR",
    "factory": "ULSAN",
    "currentVersion": "1.0.0",
    "lastSeenAt": "2026-10-28T10:00:30Z",
    "updatedAt": "2026-10-28T10:00:30Z",
    "location": { "latitude": 37.5665, "longitude": 126.9780, "updatedAt": "2026-10-28T10:00:30Z" },
    "assignedEdgeId": "edge-seoul",
    "lastUpdate": {
      "campaignId": 7,
      "result": "FAILED",
      "failureReason": "SIGNATURE_INVALID",
      "failureDetail": "unknown keyId: v2",
      "edgeId": "edge-seoul",
      "finishedAt": "2026-10-28T10:00:00Z"
    },
    "updateProgress": "IDLE",
    "progressCampaignId": null
  },
  "error": null
}
```

- 차량 상태 객체의 결과 필드(`campaignId`, `lastResult`, `failureReason`, `downloadedEdgeId`) 대신 `lastUpdate`에 마지막 결과를 모아 준다. 결과가 없으면 `lastUpdate`는 `null`.
- 오류: `404 VEHICLE_NOT_FOUND`

### 4.5 차량 업데이트 이력

`GET /api/v1/dashboard/vehicles/{vehicleId}/events` · admin-token · 성공 `200`

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "events": [
      {
        "campaignId": 7,
        "version": "1.1.0",
        "result": "SUCCEEDED",
        "failureReason": null,
        "failureDetail": null,
        "edgeId": "edge-seoul",
        "finishedAt": "2026-10-28T10:05:00Z"
      }
    ]
  },
  "error": null
}
```

- 업데이트 시도마다 한 건이다. 실패한 뒤 재시도로 성공하면 둘 다 남는다. 최근에 끝난 순서로 50건까지 준다.
- `version`은 그 캠페인의 목표 버전이다.
- 오류: `404 VEHICLE_NOT_FOUND`

### 4.6 파일 폐기

`POST /api/v1/admin/artifacts/{artifactId}/revoke` · admin-token · 성공 `200`

요청

```json
{ "reason": "설치 후 재부팅 반복" }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `reason` | string | O | 폐기 사유. 200자 이하 |

- 잘못 배포한 펌웨어를 거둔다. 이 파일을 쓰는 캠페인은 모두 `INACTIVE`가 되고, 경로가 Edge 차단 목록에 들어가 다운로드가 `410`이 된다 (flow.md "Edge 다운로드 차단과 퍼지").
- 되돌리지 않는다. 고친 파일은 새 버전으로 등록한다.
- 응답은 Origin 파일 상세(§1.3)와 같은 형식이다. 이미 폐기한 파일이면 처음 폐기한 정보를 그대로 준다.
- 오류: `404 ARTIFACT_NOT_FOUND`, `400 INVALID_INPUT`(`reason` 누락·길이 초과)

### 4.7 파일 삭제와 CDN 퍼지 목록

`DELETE /api/v1/admin/artifacts/{artifactId}` · admin-token · 성공 `200` (`data`는 `null`)

- 캠페인이 쓰지 않는 파일만 지운다. S3 객체를 지우고 그 경로의 Edge 캐시 퍼지를 기록한다.
- 지운 뒤 같은 차종·버전을 다시 등록할 수 있다.
- 오류: `404 ARTIFACT_NOT_FOUND`, `409 ARTIFACT_IN_USE`(캠페인이 씀. 캠페인을 먼저 삭제)

`GET /api/v1/internal/cdn/purges?after={lastId}` · `X-Cdn-Token` · 성공 `200` (Edge 전용)

- Edge Pod가 5초마다 불러 자기 캐시에서 지울 경로를 받는다. 관리자가 부르는 퍼지 API는 따로 없다.

| 쿼리 | 필수 | 설명 |
|---|---|---|
| `after` | X | 마지막 응답의 `lastId`. 없으면 `paths`는 비우고 지금의 `lastId`만 준다 (처음 뜬 Pod) |

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": { "lastId": 31, "paths": ["/firmware/MODEL-A/1.1.0/firmware.bin"] },
  "error": null
}
```

- `lastId`: 다음 요청의 `after`로 보낼 값. 방금 기록한 퍼지(30초 이내)는 이 값 뒤에 남아 다음 응답에도 다시 담긴다.
- `paths`: 한 번에 최대 1000건. 남은 것은 다음 주기에 받는다. 기록은 7일 동안 둔다.
- 오류: `400 INVALID_INPUT`(`after`가 음수이거나 숫자가 아님), `401 UNAUTHORIZED`

### 4.8 CDN 차단 목록 (Edge 전용)

`GET /api/v1/internal/cdn/blocklist` · `X-Cdn-Token` · 성공 `200`

- Edge Pod가 5초마다 부른다. 관리자·차량 토큰으로는 부를 수 없다.
- `blockedPaths`: `ACTIVE` 캠페인이 하나도 없는 파일의 경로. 폐기한 파일도 캠페인이 모두 `INACTIVE`가 되므로 여기에 들어간다.
- `version`: 파일 등록, 캠페인 등록과 변경 때 오르는 값(epoch 밀리초). 목록이 그대로여도 오를 수 있다. Edge 로그에 남겨 Pod마다 같은 목록을 받았는지 본다.

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "version": 1764831600000,
    "blockedPaths": ["/firmware/MODEL-A/1.1.0/firmware.bin"]
  },
  "error": null
}
```

- 오류: `401 UNAUTHORIZED`(`X-Cdn-Token` 없음·불일치)

### 4.9 카나리 선택지

`GET /api/v1/admin/campaigns/rollout-options` · admin-token · 성공 `200`

등록 화면이 선택지와 값 범위를 따로 적어 두지 않도록 서버가 내려준다.

```json
{
  "isSuccess": true,
  "code": "OK",
  "message": "요청에 성공했습니다.",
  "data": {
    "selections": ["RATIO", "REGION_PRIORITY", "FACTORY_PRIORITY"],
    "promotions": ["MANUAL", "AUTO"],
    "stageCount": { "min": 3, "max": 5, "defaultValue": 3 },
    "stagePercent": { "min": 1, "max": 100, "defaultValue": null },
    "defaultStages": [
      { "stageCount": 3, "stages": [1, 10, 100] },
      { "stageCount": 4, "stages": [1, 10, 50, 100] },
      { "stageCount": 5, "stages": [1, 5, 20, 50, 100] }
    ],
    "defaultPromotion": "MANUAL",
    "autoPromotion": {
      "minSuccessRate": { "min": 1, "max": 100, "defaultValue": 95 },
      "minReportCount": { "min": 1, "max": null, "defaultValue": 10 },
      "minWaitMinutes": { "min": 0, "max": null, "defaultValue": 60 }
    },
    "autoHalt": {
      "maxFailureRate": { "min": 0, "max": 99, "defaultValue": 5 },
      "minReportCount": { "min": 1, "max": null, "defaultValue": 10 }
    }
  },
  "error": null
}
```

- 기본값은 화면이 처음 채워 둘 값이다. 요청에서 빠진 값을 서버가 기본값으로 채우지는 않는다.

### 4.10 대상 차량 수

`GET /api/v1/admin/campaigns/target-vehicle-count?model={model}&hwVersions=&regions=&factories=` · admin-token · 성공 `200`

- `model`만 필수다. 여러 값은 파라미터를 반복해 보낸다 (예: `regions=KR&regions=US`).
- 응답 `data`: `{ "vehicleCount": 1000 }`. 등록된 차량 수이며, 켜져 있는지와 현재 버전은 보지 않는다.
- 오류: `400 INVALID_INPUT`(`model` 누락)

### 4.11 카나리 수동 승격

`POST /api/v1/admin/campaigns/{campaignId}/rollout/promote` · admin-token · 성공 `200`

```json
{ "fromStage": 2 }
```

- `fromStage`: 화면에서 본 현재 단계. 그 사이 단계가 바뀌었으면 승격하지 않는다. 승격 방식이 `AUTO`여도 수동으로 올릴 수 있다.
- 응답은 캠페인 상세와 같은 형식이다.

| HTTP | code | 상황 |
|---|---|---|
| 404 | `CAMPAIGN_NOT_FOUND` | 없는 캠페인 |
| 409 | `ROLLOUT_NOT_CONFIGURED` | 카나리 정책이 없는 캠페인 |
| 409 | `CAMPAIGN_NOT_PROMOTABLE` | 활성이 아니거나 적용 기간이 아님 |
| 409 | `ROLLOUT_STAGE_CHANGED` | `fromStage`가 지금 단계와 다름 |
| 409 | `ROLLOUT_LAST_STAGE` | 마지막 단계 |

### 4.12 카나리 정책 변경

`PATCH /api/v1/admin/campaigns/{campaignId}/rollout` · admin-token · 성공 `200`

```json
{
  "stages": [1, 10, 30, 100],
  "promotion": "MANUAL",
  "autoHalt": { "maxFailureRate": 5, "minReportCount": 10 }
}
```

- 바꿀 값만이 아니라 바뀐 뒤의 값 전체를 보낸다. `autoHalt`를 빼면 자동 중단을 끈다.
- 선정 방식, 단계 수, 이미 시작한 단계의 비율은 바꿀 수 없다. 일시 중지한 캠페인도 바꿀 수 있다.
- 응답은 캠페인 상세와 같은 형식이다.
- 오류: `400 INVALID_INPUT`, `404 CAMPAIGN_NOT_FOUND`, `409 ROLLOUT_NOT_CONFIGURED`, `409 ROLLOUT_POLICY_NOT_CHANGEABLE`(비활성 캠페인)

### 4.13 캠페인 삭제

`DELETE /api/v1/admin/campaigns/{campaignId}` · admin-token · 성공 `200` (`data`는 `null`)

- `INACTIVE` 캠페인만 지운다. 대상 조건, 카나리 정책, 업데이트 결과와 이력이 함께 지워지며 되돌릴 수 없다.
- 오류: `404 CAMPAIGN_NOT_FOUND`, `409 CAMPAIGN_IN_PROGRESS`(활성·일시 중지)

### 4.14 차량 삭제

`DELETE /api/v1/admin/vehicles/{vehicleId}` · admin-token · 성공 `200` (`data`는 `null`)

- 부하 시험으로 등록한 차량을 정리할 때 쓴다. 토큰, 상태, 업데이트 결과와 이력이 함께 지워지므로 캠페인 집계도 바뀐다.
- 오류: `404 VEHICLE_NOT_FOUND`
