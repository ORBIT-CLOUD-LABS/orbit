# OTA 전체 흐름 (Phase2)

- 상태: 구현 완료
- 작성일: 2026-10-28
- 수정일: 2027-01-01 (구현한 동작으로 맞춤: 카나리 배포, 조각 캐시, 차단과 퍼지)
- 핵심: **CDN Edge를 여러 개 두고, 차량 위치에서 가장 가까운 Edge에서 업데이트 파일을 받는다. 차량은 설치 전에 펌웨어 서명으로 파일의 진위를 확인한다.**
- 요청·응답 형식은 [api-spec.md](api-spec.md), 클러스터와 네트워크는 [infrastructure.md](infrastructure.md)에 있다.

## 0. 등장 주체

| 주체 | 역할 |
|---|---|
| 관리자 | 펌웨어 서명(Vault), 업데이트 파일 등록·폐기·삭제, 캠페인 등록과 카나리 단계 승격 |
| OTA 서버 | 파일 메타데이터·캠페인·차량 상태 관리, 대상 판정, 카나리 자동 승격·자동 중단, 펌웨어 서명 검증(등록 시), 가까운 Edge 선택, URL 서명 발급, Edge 차단·퍼지 목록 제공, 매니페스트 발급, SSE 전송 |
| Vault | 펌웨어 서명 개인 키 보관과 서명 (Transit). 개인 키는 Vault 밖으로 나가지 않는다 |
| Origin (AWS S3) | 업데이트 파일 원본 저장소. Edge가 MISS일 때 HTTPS로 가져간다 |
| CDN Edge (nginx Pod) | 지역별로 여러 개. URL 서명 검증, 다운로드 차단, 캐시 퍼지. 차량에 파일 배포, 캐시 미스면 Origin에서 가져옴 |
| 차량 | 등록, 주기적 체크인(위치와 진행 상태 포함), 다운로드·검증(펌웨어 서명, 다운그레이드 거부)·설치, 결과 보고 |
| 프론트엔드 | 대시보드 (스냅샷 + SSE), 파일 등록 화면(서명 입력), 캠페인 등록과 진행 현황 |
| DB (AWS RDS for MySQL 8.4) | 파일, 캠페인, 차량, 업데이트 결과 (§4) |

### Edge 구성 (CDN 클러스터)

```text
차량 ──다운로드──▶ cdn.orbit-labs.space/<edge>
                   │  rp-core(TLS) → rp-cdn → CDN Main Traefik (장애면 CDN Sub)
                   ├─ /seoul   ─▶ edge-seoul   (좌표 37.56, 126.97) ─┐
                   ├─ /daejeon ─▶ edge-daejeon (좌표 36.35, 127.38) ─┼─MISS(HTTPS, S3 VPCE)─▶ S3 버킷 (Origin)
                   └─ /busan   ─▶ edge-busan   (좌표 35.18, 129.07) ─┘                            ▲
                                        │ 5초마다 차단·퍼지 목록 조회                                 │ PutObject, DeleteObject
                                        ▼                                                        │
차량 ──체크인·매니페스트──▶ OTA 서버 Pod (OTA 클러스터) ─────────────────────────────────────────────┘
                                │
                                └──▶ RDS (MySQL 8.4)
```

- Edge 하나 = nginx Deployment 하나 + Service 하나. 세 Edge는 같은 이미지(orbit-cdn-edge)를 쓰고 Edge 이름(`EDGE_ID`)과 앞 경로(`EDGE_PATH`)만 다르다.
- 주소는 `https://cdn.orbit-labs.space/<edge>` 하나에 경로로 나눈다. 앞 경로(`/seoul`)는 Edge nginx가 떼고, 서명 검증·캐시 키·Origin 요청에는 뗀 경로(`/firmware/...`)를 쓴다.
- CDN Main과 CDN Sub 클러스터에 같은 Edge를 둔다. Main이 응답하지 않으면 rp-cdn이 Sub로 보낸다.
- Edge Deployment 안의 Pod 여러 개는 같은 Edge로 본다. Pod 장애는 k8s readiness가 처리하고, OTA 서버는 Edge 단위로만 선택한다.
- CDN Main은 Edge마다 Pod 2개로 고정하고, CDN Sub는 HPA로 1~3개를 둔다.
- 같은 Edge의 Pod들은 캐시를 나눠 가진다(조각 캐시). 파일을 10MB 조각으로 나누고, 경로와 조각 범위를 해시해 조각마다 담당 Pod를 하나 정한다(consistent hash). Origin에서는 조각마다 한 번만 받는다.
  - Pod 안의 nginx는 두 역할을 같이 한다. 앞 블록(8080)은 차단·서명·만료를 확인하고 요청을 조각으로 나눠 담당 Pod에 넘긴다. 조각 캐시 블록(8082)은 자기 몫의 조각만 저장한다.
  - Pod는 Edge마다 둔 headless Service로 서로를 찾는다. 담당 Pod가 응답하지 않으면 1초 안에 다음 Pod로 넘긴다.
  - 캐시는 Pod의 emptyDir에 둔다. Pod가 새로 뜨면 빈 캐시로 시작한다.
- 세 Edge가 같은 클러스터에 있어 실제 네트워크 거리 차이는 없다. **위치 기반 선택 로직과 Edge 장애 시 전환을 검증하는 모사 구성이다.**

### Edge 목록 (사전 정의)

Edge 목록은 **배포 전에 정해 두고** OTA 서버 설정(ConfigMap → `application.yml`)으로 넣는다. 관리자 API나 DB 테이블로 관리하지 않는다.

```yaml
orbit:
  cdn:
    default-edge-id: edge-seoul      # 위치를 모를 때 쓰는 Edge
    fallback-count: 2                # fallbackUrls 개수
    location-max-age: 30m            # 이보다 오래된 위치는 쓰지 않음
    signed-url-ttl: 1h               # URL 서명 유효 기간
    url-signing:                     # 값은 ConfigMap이 아닌 Secret으로 넣는다 (§5)
      key-id: <지금 키 ID>            # URL의 kid
      secret: <비밀 값>
    health-check:
      interval: 10s
      failure-threshold: 3
      timeout: 2s
    purge:
      retention: 7d                  # 퍼지 기록 보관 기간. Edge 캐시 보관 기간과 같게 둔다
    edges:
      - id: edge-seoul
        name: 서울
        base-url: https://cdn.orbit-labs.space/seoul
        latitude: 37.5665
        longitude: 126.9780
      - id: edge-daejeon
        name: 대전
        base-url: https://cdn.orbit-labs.space/daejeon
        latitude: 36.3504
        longitude: 127.3845
      - id: edge-busan
        name: 부산
        base-url: https://cdn.orbit-labs.space/busan
        latitude: 35.1796
        longitude: 129.0756
  signing:
    public-keys:                     # 펌웨어 서명 공개 키 (keyId → base64 32바이트). 비밀 아님
      v1: <Vault transit/keys/firmware-signing 의 버전 1 public_key>
```

- 서버는 시작할 때 목록을 읽어 메모리에 둔다. `id` 중복, 좌표 범위(`-90~90`, `-180~180`), `default-edge-id`가 목록에 없음 → **서버 기동 실패**로 잘못된 설정을 바로 드러낸다.
- Edge 추가·삭제·좌표 변경은 orbit-gitops의 서버 설정(`ota/base`)과 Edge Deployment·Service·Ingress(`cdn/base`)를 함께 고쳐 배포한다 (서버 재시작으로 반영).
- 운영 중 특정 Edge를 빼는 것은 설정 변경이 아니라 헬스체크(§2 ⑤ 아래)가 처리한다. Edge Deployment를 0으로 줄이면 헬스체크 실패로 자동으로 빠진다.

### AWS 저장소

| 항목 | 값 |
|---|---|
| Origin | S3 버킷 1개 (비공개). 객체 키 `firmware/{model}/{version}/firmware.bin` |
| S3 쓰기 | OTA 서버만. `firmware/*`의 `s3:PutObject`, `s3:DeleteObject` 권한을 가진 IAM 자격 증명 |
| S3 읽기 | Edge만. 버킷 정책으로 S3 인터페이스 엔드포인트(VPCE)를 거친 요청에만 `firmware/*`의 `s3:GetObject` 허용 |
| DB | RDS for MySQL 8.4. 스키마는 Flyway가 서버 기동 때 맞춘다 |
| 자격 증명 | IAM 키, DB 비밀번호는 코드·ConfigMap에 두지 않는다. Vault KV에 두고 External Secrets Operator가 k8s Secret으로 가져온다 |

- Edge가 S3를 직접 Origin으로 쓰므로 S3 요청에 서명(SigV4)을 붙이지 않는다. 그래서 버킷 정책의 VPCE 제한으로 Edge만 읽게 한다.
- Edge는 서버와 같은 VPCE 엔드포인트에 path-style(`/{bucket}/firmware/...`)로 붙는다.
- Edge 캐시가 S3 요청 수와 S3 → 인터넷 전송량(비용)을 줄인다.

### 펌웨어 서명

매니페스트의 `sha256`과 URL 서명(`md5`, `expires`)은 모두 OTA 서버를 믿는 전제다. OTA 서버가 장악되거나 공유 관리자 토큰이 유출되면 악성 파일을 등록하고 그 해시를 매니페스트에 넣을 수 있다.
펌웨어 서명은 **서버 밖의 개인 키**로 만들고 차량이 직접 검증하므로, 서버를 믿지 않아도 파일의 진위를 확인할 수 있다.

| 항목 | 값 |
|---|---|
| 알고리즘 | Ed25519 |
| 개인 키 | Vault Transit 키 `firmware-signing` (`type=ed25519`, `exportable=false`). Vault 밖으로 나가지 않는다 |
| 서명 주체 | 팀원 각자의 Vault 개인 계정과 부하 시험 실행 서버 (정책 `firmware-sign`). OTA 서버는 서명하지 않고 검증만 한다 |
| 공개 키 (서버) | ConfigMap `orbit.signing.public-keys` (`keyId → base64`). 공개 키는 비밀이 아니다 |
| 공개 키 (차량) | 에이전트 바이너리에 포함(`internal/firmwaresignature/public_keys.json`, `go:embed`). 환경 변수·파일·서버로 바꿀 수 있는 경로를 두지 않는다 |
| `keyId` | Vault 키 버전 (`v1`, `v2`, …) |

**서명 대상** — 파일 전체가 아니라 아래 문자열에 서명한다. `sha256`이 파일 내용을 대표하고, `model`·`version`을 넣어 다른 차종·버전으로 바꿔치기하는 것을 막는다.

```text
orbit-firmware-v1
{model}
{version}
{sha256}
{fileSize}
```

- 다섯 줄을 `\n`으로 잇고 끝에 줄바꿈을 붙이지 않는다. `sha256`은 소문자 hex 64자, `fileSize`는 10진수 바이트.
- `version`은 등록한 문자열 그대로 쓴다 (`1.0`과 `1.0.0`은 다른 서명).
- 첫 줄 `orbit-firmware-v1`은 용도·형식 구분용이다. 형식을 바꾸면 `v2`로 올린다.

**서명 절차** (관리자, ① 등록 전)

```bash
payload=$(printf 'orbit-firmware-v1\n%s\n%s\n%s\n%s' "$MODEL" "$VERSION" "$SHA256" "$SIZE")
vault write -field=signature transit/sign/firmware-signing input=$(printf %s "$payload" | base64)
# → vault:v1:<base64 서명>  →  keyId = v1, signature = <base64 서명>
```

- 부하 시험용 펌웨어는 orbit-loadtest의 관리 앱이 만들면서 같은 형식으로 서명한다.
- 관리자 토큰과 Vault 인증 정보는 같은 곳에 저장하지 않는다 (한 곳이 유출돼도 다른 하나는 안전하도록).
- Vault 토큰은 서명할 때만 짧은 TTL로 발급받는다.
- 대시보드 파일 등록 화면은 `signature`, `keyId` 입력을 받는다.
- 운영 원칙: 실제 운영에서는 서명 권한자를 소수로 제한하고 등록 권한과 분리한다. 이 프로젝트는 팀원 전원이 개인 계정으로 서명한다 (공용 계정 금지).
- 로컬 개발과 테스트는 테스트 키를 쓴다. 테스트 공개 키는 에이전트 운영 이미지에 넣지 않는다.

**키 교체**

1. 새 공개 키(`v2`)를 서버 ConfigMap과 에이전트(`public_keys.json`)에 추가해 배포한다. `v1`, `v2` 모두 허용.
2. Vault 키를 rotate하고 `v2`로 서명을 시작한다.
3. 배포 중인 파일 중 `v1` 서명만 있는 것은 `v2`로 다시 서명한다.
4. 모든 차량이 `v2`를 가진 에이전트로 바뀐 뒤 `v1` 공개 키를 에이전트 → 서버 순으로 제거한다.

- 서명은 만료되지 않는다. 차량이 해당 `keyId`의 공개 키를 가진 동안 계속 유효하다.
- 개인 키 유출이 의심되면 위 절차로 교체하고 유출된 키의 공개 키를 제거한다. 제거 전까지는 그 키로 만든 서명이 통과한다.

## 1. 전체 흐름

```mermaid
sequenceDiagram
    autonumber
    actor Admin as 관리자
    participant K as Vault
    participant S as OTA 서버
    participant DB as RDS (MySQL)
    participant O as S3 (Origin)
    participant E as 가까운 Edge
    participant V as 차량
    participant F as 대시보드

    Note over S: 기동 시 설정의 Edge 목록 로드, 주기적 헬스체크
    Note over E,S: Edge는 5초마다 서버에서 차단·퍼지 목록을 받아 둔다
    Admin->>K: 펌웨어 서명 (transit/sign, 개인 계정)
    K-->>Admin: signature, keyId
    Admin->>S: ① 파일 등록 (POST /admin/artifacts, signature, keyId)
    S->>S: 공개 키로 펌웨어 서명 검증 (실패면 422)
    S->>O: PutObject (SHA-256 체크섬 포함)
    S->>DB: artifact 저장
    Admin->>S: ② 캠페인 등록 (POST /admin/campaigns, 카나리 정책 선택)
    S->>DB: campaign 저장 (ACTIVE)
    Note over S: 카나리 캠페인은 1분마다 결과를 보고 단계 승격 또는 일시 중지

    V->>S: ③ 차량 등록 (POST /vehicles/register)
    S-->>V: vehicle-token

    loop nextCheckInSeconds 마다
        V->>S: ④ 체크인 (currentVersion, location, status, lastUpdate)
        S->>DB: vehicle_state 갱신, update_result·vehicle_event 기록
        S-->>V: updateTarget, campaignId
    end

    V->>S: ⑤ 매니페스트 요청
    S->>S: 차량 위치 → 가까운 정상 Edge 순으로 정렬
    S->>DB: vehicle_state.assigned_edge_id 기록
    S->>S: URL마다 서명(md5, expires, kid) 생성
    S-->>V: downloadUrl(가장 가까운 Edge), fallbackUrls, urlExpiresAt, signature, keyId

    V->>E: ⑥ GET downloadUrl?md5=..&expires=..&kid=..
    E->>E: 차단 목록·URL 서명·만료 검증 (차단 410, 서명 403, 만료 410)
    loop 10MB 조각마다 (담당 Pod의 조각 캐시)
        alt 캐시 HIT
            E-->>V: 조각
        else 캐시 MISS
            E->>O: GET 객체 (Range, HTTPS)
            O-->>E: 조각
            E-->>V: 조각
        end
    end
    Note over V,E: Edge 오류면 fallbackUrls 순서로 다음 Edge에서 받음

    V->>V: ⑦ 크기·SHA-256·펌웨어 서명·버전 검증, 설치
    Note over V,S: 받는 동안에도 체크인을 이어 간다 (status: DOWNLOADING, INSTALLING)
    V->>S: 다음 체크인에 lastUpdate(결과, edgeId) 보고

    F->>S: ⑧ SSE 연결 후 스냅샷 조회
    S-->>F: 차량 상태 변경분 (위치·배정 Edge·진행 상태 포함)
```

## 2. 단계별 흐름

### ① Origin 파일 등록 (관리자)

`POST /api/v1/admin/artifacts` · `multipart/form-data` · `Bearer {admin-token}`

1. 관리자가 `file`, `model`, `version`, (선택) `sha256`, `signature`, `keyId`를 올린다. 서명은 등록 전에 만든다 (§0 펌웨어 서명).
2. 같은 `model + version`이 있으면 `409 ARTIFACT_VERSION_EXISTS` (S3에 올리기 전에 확인).
3. OTA 서버가 SHA-256을 계산한다. 요청에 `sha256`이 있으면 비교한다 → 다르면 `422 HASH_MISMATCH`.
4. 서명 문자열(`model`, `version`, 계산한 `sha256`, 파일 크기)을 만들고 `keyId`의 공개 키로 검증한다. `signature`·`keyId`가 없거나, 모르는 `keyId`이거나, 검증에 실패하면 `422 SIGNATURE_INVALID` (S3에 올리기 전에 확인).
5. S3에 `firmware/{model}/{version}/firmware.bin` 키로 올린다.
   - `ChecksumAlgorithm=SHA256`을 붙여 S3가 받은 내용도 같은 해시인지 검증하게 한다.
   - 큰 파일은 SDK의 multipart upload로 올린다.
   - S3 오류·타임아웃이면 `502 ORIGIN_UPLOAD_FAILED` (관리자가 재시도).
6. `artifact`에 저장하고 `201`로 `artifactId`, `fileSize`, `sha256`, `path`(`/firmware/{model}/{version}/firmware.bin`), `keyId`를 돌려준다.

- 등록한 파일은 수정하지 않는다. 버전마다 새 키를 쓴다.
- 서버의 검증은 잘못된 서명이 등록되지 않게 미리 거르는 용도다. 서버가 장악되면 건너뛸 수 있으므로 최종 방어선은 차량의 검증(⑦)이다.
- 파일 목록·상세 응답에는 `keyId`만 넣고 `signature`는 넣지 않는다. `signature`는 매니페스트(⑤)로만 내려준다.
- **폐기**: 잘못 배포한 파일은 `POST /api/v1/admin/artifacts/{artifactId}/revoke`로 폐기한다. 그 파일을 쓰는 캠페인은 `INACTIVE`가 되어 매니페스트가 나가지 않고, Edge도 그 경로를 막는다. 되돌리지 않으며, 고친 파일은 새 버전으로 등록한다.
- **삭제**: 캠페인이 쓰지 않는 파일은 `DELETE /api/v1/admin/artifacts/{artifactId}`로 지운다. S3 객체를 지우고 Edge 캐시 퍼지를 기록한다. 지운 뒤에는 같은 `model + version`을 다시 등록할 수 있다.
- S3 업로드는 됐는데 DB 저장이 실패하면 S3에 객체만 남는다. 같은 `model + version`으로 다시 등록하면 같은 키를 덮어쓰므로 정리하지 않아도 된다.
- `artifact.path`는 URL 경로(`/firmware/...`), S3 키는 앞의 `/`를 뺀 값이다.
- Edge에 미리 넣지(pre-warm) 않는다. 첫 다운로드에서 Edge별로 한 번 MISS가 난다.

### ② 캠페인 등록 (관리자)

`POST /api/v1/admin/campaigns` · `Bearer {admin-token}`

요청: `name`, `artifactId`, `targetVersion`, `target{model, hwVersions[], regions[], factories[], currentVersionMin, currentVersionMax}`, `startAt`, `endAt`, `rollout`(카나리 정책, 선택)

1. `artifactId`의 파일이 없으면 `404 ARTIFACT_NOT_FOUND`, 폐기한 파일이면 `409 ARTIFACT_REVOKED`.
2. `target.model == artifact.model`, `targetVersion == artifact.version`, `startAt < endAt` → 아니면 `400 INVALID_INPUT`.
3. 같은 대상 조건 + 목표 버전의 활성 또는 일시 중지 캠페인이 있으면 `409 ACTIVE_CAMPAIGN_EXISTS`.
4. 등록 즉시 `ACTIVE` → 바로 체크인 대상 판정에 반영된다.

- `target.regions`는 **배포 대상 지역(등록 속성)** 이다. Edge 선택에 쓰는 **차량 위치(좌표)** 와 다르다 (§6).

**캠페인 상태**

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: 등록
    ACTIVE --> PAUSED: 일시 중지 (관리자 / 카나리 자동 중단)
    PAUSED --> ACTIVE: 재개 (관리자)
    ACTIVE --> INACTIVE: 비활성화 (관리자 / 파일 폐기)
    PAUSED --> INACTIVE: 비활성화 (관리자 / 파일 폐기)
    INACTIVE --> [*]: 삭제
```

| 상태 | 체크인 대상 | 매니페스트 | 다운로드 |
|---|---|---|---|
| `ACTIVE` | O | 발급 | 가능 |
| `PAUSED` | X | `409 CAMPAIGN_PAUSED` | Edge가 차단 (`410`) |
| `INACTIVE` | X | `410 CAMPAIGN_INACTIVE` | Edge가 차단 (`410`) |

- `INACTIVE`는 되돌릴 수 없다. 삭제는 `INACTIVE` 캠페인만 할 수 있다.
- 다운로드 차단은 파일 단위다. 같은 파일을 쓰는 다른 `ACTIVE` 캠페인이 있으면 막지 않는다 ("Edge 다운로드 차단과 퍼지").

**카나리 배포** — `rollout`을 넣으면 대상 차량을 단계별로 나눠 배포한다. 넣지 않으면 대상 전체에 바로 배포한다.

| 항목 | 값 |
|---|---|
| 선정 방식 (`selection`) | `RATIO`(차량 ID 해시), `REGION_PRIORITY`(정한 지역부터), `FACTORY_PRIORITY`(정한 공장부터) |
| 단계 (`stages`) | 누적 비율(%) 3~5개. 점점 커지고 마지막은 100. 예: `1, 10, 50, 100` |
| 승격 (`promotion`) | `MANUAL`: 관리자가 다음 단계로 올린다. `AUTO`: 조건을 채우면 서버가 올린다 |
| 자동 승격 조건 | 성공률, 결과 보고 수, 단계 시작 뒤 지난 시간을 모두 채워야 한다. 등록 화면의 기본값은 95%, 10건, 60분 |
| 자동 중단 조건 (선택) | 결과 보고 수를 채우고 실패율이 기준을 넘으면 `PAUSED`로 바꾼다. 등록 화면의 기본값은 5%, 10건 |

- 차량이 어느 단계에 드는지는 차량 ID를 해시한 값으로 정하므로 체크인마다 바뀌지 않는다. 앞 단계에 든 차량은 뒤 단계에도 들어 있다.
- 서버는 1분마다 결과 보고를 읽어 자동 승격과 자동 중단을 판정한다. 여러 Pod가 동시에 판정해도 캠페인마다 한 번만 반영된다.
- 자동 중단 뒤에는 관리자가 원인을 보고 재개하거나 비활성화한다.

### ③ 차량 등록 · 토큰 발급 (차량)

`POST /api/v1/vehicles/register` · `Bearer {enrollment-key}`

요청: `vehicleId`, `model`, `hwVersion`, `region`, `factory`, `currentVersion` (모두 필수)

1. 등록 키가 틀리면 `401 INVALID_ENROLLMENT_KEY`.
2. `vehicle`을 만들거나 갱신(처음 `201`, 재등록 `200`), `vehicle_state.current_version` 갱신.
3. 기존 토큰을 `REVOKED`로 바꾸고 새 토큰을 발급한다. 토큰은 SHA-256 해시로만 저장하고 원문은 이 응답에서 한 번만 내려준다.

- 위치는 등록 때 받지 않는다. 차량은 움직이므로 체크인마다 받는다.

### ④ 체크인 · 대상 판정 · 결과 보고 (차량, 주기적)

`POST /api/v1/vehicles/{vehicleId}/check-in` · `Bearer {vehicle-token}`

요청

```json
{
  "currentVersion": "1.0.0",
  "location": { "latitude": 37.5665, "longitude": 126.9780 },
  "status": "IDLE",
  "lastUpdate": {
    "campaignId": 7,
    "result": "SUCCEEDED",
    "failureReason": null,
    "failureDetail": null,
    "edgeId": "edge-seoul",
    "finishedAt": "2026-10-28T10:00:00Z"
  }
}
```

서버 처리
1. 경로의 `vehicleId`로 `vehicle`을 조회해 `model`, `hw_version`, `region`, `factory`를 가져온다.
2. `vehicle_state`의 `current_version`, `last_seen_at`을 덮어쓴다.
3. `location`이 있으면 `vehicle_state`의 `latitude`, `longitude`, `location_updated_at`을 덮어쓴다. 없으면(GPS 미수신) 이전 값을 그대로 둔다. 좌표 범위가 틀리면 `400 INVALID_INPUT`.
4. `status`(`IDLE`, `DOWNLOADING`, `INSTALLING`)와 진행 중인 `campaignId`를 `vehicle_state`에 덮어쓴다.
5. `lastUpdate`가 있으면 `update_result`에 `(vehicle_id, campaign_id)` 기준으로 덮어쓴다(멱등). `edgeId`(실제로 받은 Edge)도 함께 저장한다. 시도마다의 기록은 `vehicle_event`에 한 행씩 쌓는다.
6. 대상 여부를 판정해 응답한다. 카나리 캠페인이면 현재 단계에 든 차량만 대상이다. 위치는 판정에 쓰지 않는다.
   - 대상 캠페인이 여러 개면 목표 버전이 가장 높은 것, 같으면 나중에 등록한 것을 고른다.
   - 대상 후보는 차종별로 메모리에 2초 동안 둔다. 캠페인 변경은 그만큼 늦게 체크인에 반영된다.

응답

```json
{ "updateTarget": false, "nextCheckInSeconds": 30 }
{ "updateTarget": true, "campaignId": 7, "nextCheckInSeconds": 30 }
```

- 체크인 간격은 `nextCheckInSeconds`로 서버가 정한다. 서버 기본값은 30초이고 운영 설정은 10초다.
- 차량은 다운로드와 설치를 하는 동안에도 체크인을 이어 간다. 이때의 체크인에는 `status`와 `campaignId`를 넣고 `lastUpdate`는 넣지 않는다.

오류: `401 UNAUTHORIZED` → 등록부터 다시, `403 VEHICLE_MISMATCH`, `500`, `503` → 간격을 늘려 가며 재시도(최대 5분).

| failureReason | 상황 |
|---|---|
| `DOWNLOAD_FAILED` | 모든 Edge(`downloadUrl` + `fallbackUrls`) 실패, 크기 불일치, 재시도 초과 |
| `HASH_MISMATCH` | SHA-256 불일치 |
| `SIGNATURE_INVALID` | 펌웨어 서명 검증 실패, 모르는 `keyId` (`failureDetail`에 원인, 예: `unknown keyId: v2`) |
| `DOWNGRADE_REJECTED` | `targetVersion`이 현재 버전보다 낮거나 버전을 읽을 수 없음 |
| `INSTALL_FAILED` | 설치 중 실패 |

### ⑤ 매니페스트 요청 · Edge 선택 (차량, 대상일 때)

`GET /api/v1/vehicles/{vehicleId}/campaigns/{campaignId}/manifest` · `Bearer {vehicle-token}`

1. 대상 여부를 다시 확인한다. 판정 순서는 아래와 같다.
   1. 캠페인이 없음 → `404 CAMPAIGN_NOT_FOUND`
   2. 비활성이거나 적용 기간이 아님 → `410 CAMPAIGN_INACTIVE`
   3. 일시 중지 → `409 CAMPAIGN_PAUSED`
   4. 대상 조건에 맞지 않거나 카나리 현재 단계에 들지 않음 → `409 NOT_UPDATE_TARGET`
   5. 폐기한 파일 → `410 CAMPAIGN_INACTIVE`
   6. 이미 목표 버전 이상 → `409 NOT_UPDATE_TARGET`
2. **Edge 선택**
   1. 설정의 Edge 목록 중 헬스체크가 정상인 Edge만 후보로 둔다.
   2. `vehicle_state`의 마지막 위치와 각 Edge 좌표의 거리(Haversine, km)를 계산해 가까운 순으로 정렬한다.
   3. 첫 번째 Edge로 `downloadUrl`을, 다음 Edge들(최대 `fallback-count`, 기본 2)로 `fallbackUrls`를 만든다.
   4. 위치가 없거나 너무 오래됐으면(`location_updated_at`이 `location-max-age` 초과) 기본 Edge(`default-edge-id`)를 첫 번째로 두고, 나머지는 설정 순서대로 둔다.
   5. 후보가 하나도 없으면 `503 NO_AVAILABLE_EDGE`. 차량은 다음 체크인에 다시 시도한다.
3. 고른 Edge를 `vehicle_state.assigned_edge_id`에 기록한다 (대시보드에서 차량별 배정 Edge 표시용).
4. **URL 서명 생성**
   1. `expires` = 지금 + `signed-url-ttl`(기본 1시간), Unix 초.
   2. `md5` = `base64url(MD5("{expires}{artifact.path} {secret}"))`. 끝의 `=`는 뺀다.
   3. 모든 URL(`downloadUrl`, `fallbackUrls`)에 같은 `?md5={md5}&expires={expires}&kid={key-id}`를 붙인다. `kid`는 서명에 쓴 비밀 값의 ID다.

응답

```json
{
  "campaignId": 7,
  "targetVersion": "1.1.0",
  "fileSize": 20971520,
  "sha256": "a80ed4b4...",
  "edge": { "edgeId": "edge-seoul", "distanceKm": 3.2 },
  "downloadUrl": "https://cdn.orbit-labs.space/seoul/firmware/MODEL-A/1.1.0/firmware.bin?md5=Xb3kQ9...&expires=1761649200&kid=v1",
  "fallbackUrls": [
    { "edgeId": "edge-daejeon", "url": "https://cdn.orbit-labs.space/daejeon/firmware/MODEL-A/1.1.0/firmware.bin?md5=Xb3kQ9...&expires=1761649200&kid=v1" },
    { "edgeId": "edge-busan",   "url": "https://cdn.orbit-labs.space/busan/firmware/MODEL-A/1.1.0/firmware.bin?md5=Xb3kQ9...&expires=1761649200&kid=v1" }
  ],
  "urlExpiresAt": "2026-10-28T11:00:00Z",
  "signature": "Kx8f2...(base64, 64바이트)",
  "keyId": "v1"
}
```

- URL은 `{edge.baseUrl}{artifact.path}?md5=..&expires=..&kid=..`로 만든다. Edge마다 경로가 같으므로 `baseUrl`만 바꾼다.
- URL 서명에는 host를 넣지 않고 경로만 넣는다. 그래서 같은 URL 서명이 모든 Edge에서 통하고, 모든 Edge가 같은 비밀 값을 가져야 한다.
- URL 서명은 차량별이 아니다. URL이 유출되면 만료 전까지는 누구나 받을 수 있으므로 유효 기간을 길게 잡지 않는다.
- `signature`, `keyId`는 등록 때 저장한 펌웨어 서명을 그대로 내려준다. URL 서명과 달리 요청마다 바뀌지 않는다.
- Edge 목록은 메모리에 있으므로 Edge 선택에 DB를 읽지 않는다. URL 서명 생성도 계산만 하므로 DB를 읽지 않는다.

### Edge 헬스체크 (OTA 서버 내부, API 아님)

- 서버 Pod마다 설정된 모든 Edge의 `{baseUrl}/healthz`를 주기적으로(기본 10초) 호출해 메모리에 `healthy`를 기록한다.
- 연속 3회 실패하면 `unhealthy`로 보고 선택에서 뺀다. 1회 성공하면 다시 넣는다.
- 결과는 Pod 메모리에만 두므로 Pod마다 잠깐 다를 수 있다. 차량은 `fallbackUrls`로 한 번 더 버틴다.
- 상태 변화는 로그와 메트릭(`orbit_cdn_edge_healthy{edge_id}`)으로 남긴다.

### ⑥ 업데이트 파일 다운로드 (차량 → Edge)

`GET {downloadUrl}` · OTA 서버 API 아님 · 인증 헤더 없음, URL 서명(`md5`, `expires`, `kid`)으로 검증

- 응답 `application/octet-stream`, 헤더 `X-Edge-ID`, `X-Cache-Status`(`HIT`, `MISS` 등), `X-Cache-Pod`(조각을 준 Pod). 뒤의 두 값은 첫 조각의 값이다.
- `downloadUrl`은 `https://cdn.orbit-labs.space/<edge>/firmware/{model}/{version}/firmware.bin?md5=..&expires=..&kid=..` 형식이다. 서명에는 앞 경로(`/<edge>`)를 뺀 `/firmware/...` 경로를 쓴다.
- **Edge의 처리 순서** (nginx)
  1. 앞 경로를 뗀 경로가 `/firmware/`로 시작하지 않으면 `404`, GET·HEAD가 아니면 `405`.
  2. 차단 목록에 있는 경로면 `410` (아래 "Edge 다운로드 차단과 퍼지"). 캐시와 서명보다 먼저 본다.
  3. `kid`로 비밀 값을 고른다. 모르는 `kid`면 `403`.
  4. URL의 `expires`, 경로, 고른 비밀 값으로 MD5를 다시 계산해 `md5`와 비교한다. 다르면 `403`.
  5. `expires`가 지났으면 `410`.
  6. 모두 통과해야 캐시를 본다. 캐시 HIT여도 차단·서명·만료에 걸리면 받을 수 없다.
  - 서명 검증은 OTA 서버나 DB에 묻지 않고 비밀 값과 계산만으로 끝난다. 차단 목록도 Edge가 미리 받아 둔 것만 보므로, 서버가 잠깐 죽어도 이미 발급된 URL로는 다운로드된다.
  - 만료와 차단은 요청을 시작할 때만 본다. 받는 도중 만료되거나 차단돼도 끊기지 않고, 그 뒤의 이어받기(Range) 요청은 `410`이다.
  - 차량이 누구인지, 파일 내용이 맞는지는 보지 않는다. 파일 무결성과 진위는 차량이 SHA-256과 펌웨어 서명으로 확인한다(⑦).
  - 차단과 만료는 같은 `410`이다. Edge 접근 로그의 `reason`(`revoked`, `expired`)으로 나눈다.

아래는 서명과 조각 처리의 핵심만 적은 예시다. 실제 설정은 orbit-cdn-edge `nginx/`에 있다.

```nginx
map $arg_kid $edge_secret {                  # kid로 비밀 값을 고른다. 모르는 kid는 빈 값
    default "";
    v2 "<지금 비밀 값>";
    v1 "<이전 비밀 값>";                        # 교체 중에만 (§7)
}

# 앞 블록 (8080): 확인하고 조각으로 나눈다
location ~ ^/seoul(?<firmware_path>/firmware/.+)$ {   # 앞 경로(/seoul)를 떼어 둔다
    # 차단 목록에 있으면 410 (Edge가 받아 둔 목록만 본다)
    if ($edge_secret = "") { return 403; }  # 모르는 kid

    secure_link     $arg_md5,$arg_expires;
    secure_link_md5 "$secure_link_expires$firmware_path $edge_secret";
    if ($secure_link = "")  { return 403; }   # 서명 불일치
    if ($secure_link = "0") { return 410; }   # 만료

    slice 10m;                                # 경로와 조각 범위를 해시해 담당 Pod로 보낸다
}

# 조각 캐시 블록 (8082): 자기 몫의 조각만 저장한다
#   캐시 키 = 경로 + 캐시 세대 + 조각 범위 (앞 경로와 쿼리스트링 제외)
#   MISS면 https://{VPCE 엔드포인트}/{bucket}/firmware/... 에서 그 조각만 Range로 받는다
```

- 캐시 키에 쿼리스트링을 넣으면 요청마다 `md5`·`expires`가 달라 캐시 항목이 따로 생긴다(적중률 0, S3 요청 증가). 그래서 쿼리스트링은 키에 넣지 않는다.
- 조각은 담당 Pod 하나만 저장한다. 같은 조각을 동시에 요청하면 한 요청만 S3로 간다(`proxy_cache_lock`). 다른 지역의 Edge와는 캐시를 공유하지 않는다.
- 요청이 Range면 그 범위에 걸친 조각만 받는다.
- 캐시는 7일 동안 두고, 7일 동안 요청이 없으면 지운다. 크기는 Pod마다 5GB까지다.
- **Edge → S3 설정**
  - 서버와 같은 S3 VPCE 엔드포인트에 path-style(`/{bucket}/firmware/...`)로 붙는다. `Host`와 TLS 이름은 엔드포인트 이름이고, 인증서를 검증한다.
  - 서명 쿼리스트링은 넘기지 않는다. S3 요청에 SigV4를 붙이지 않는다 (§0 AWS 저장소).
  - `x-amz-*` 응답 헤더는 차량에 내려보내지 않는다 (`proxy_hide_header`).
  - S3는 `ListBucket` 권한이 없으면 없는 객체에 `404` 대신 `403`을 준다. Edge가 S3의 `403`을 `404`로 바꿔 응답한다 (`proxy_intercept_errors`).
  - 오류 응답은 캐시하지 않는다 (`200`, `206`만 `proxy_cache_valid`).

| HTTP | 상황 | 차량 동작 |
|---|---|---|
| 403 | 서명 불일치, 모르는 `kid` (Edge가 S3에 가기 전에 응답) | 매니페스트를 다시 요청해 새 URL로 재시도 (다른 Edge도 같으므로 전환하지 않음) |
| 410 | URL 만료, 또는 다운로드 차단(캠페인 중지·파일 폐기) | 매니페스트를 다시 요청해 새 URL로 재시도. 캠페인이 멈췄으면 서버가 매니페스트를 주지 않는다 |
| 404 | S3에도 파일 없음 | 실패 처리, 다음 체크인에 `DOWNLOAD_FAILED` (다른 Edge도 같으므로 전환하지 않음) |
| 502, 504 | Edge → S3 오류 | 같은 Edge에 2번 더 시도하고, 그래도 실패하면 다음 Edge로 전환 |
| 연결 실패, 30초 동안 응답이 없음, 그 밖의 5xx | Edge 장애 | `fallbackUrls`의 다음 Edge로 전환 |

- 다운로드가 끊기면 받은 부분을 남겨 두고 다음 시도에서 `Range`로 이어받는다. 다른 Edge로 바꿔도 이어받으며, 파일의 SHA-256이 바뀌었으면 처음부터 받는다.
- 모든 URL이 실패하면 매니페스트를 다시 요청한다(서버가 그 사이 장애 Edge를 뺐을 수 있음). 그래도 실패하면 `DOWNLOAD_FAILED`.
- `403`/`410`으로 매니페스트를 다시 받은 뒤에도 같은 오류면 재요청을 반복하지 않고 `DOWNLOAD_FAILED`로 끝낸다 (비밀 값 불일치 같은 설정 오류, Edge가 아직 새 차단 목록을 받지 못한 경우).
- 다운로드를 시작하기 전에 `urlExpiresAt`이 지났으면 매니페스트를 먼저 다시 요청한다.
- 실제로 받은 Edge의 `edgeId`를 기억해 결과 보고 때 보낸다.

### Edge 다운로드 차단과 퍼지 (OTA 서버 ↔ Edge, 차량 API 아님)

이미 발급한 URL은 만료(최대 `signed-url-ttl`)까지 유효하다. 캠페인을 멈추거나 잘못된 파일을 거둘 때는 Edge가 그 경로를 막는다(차단). Origin 파일을 삭제하면 Edge 캐시에서도 지운다(퍼지).

**차단 조건** — 차단 목록에는 펌웨어 경로가 들어가고, 서버가 DB로 계산한다.

| 경로가 차단되는 조건 | 풀리는 조건 |
|---|---|
| 이 파일을 쓰는 캠페인 중 `ACTIVE`가 하나도 없음 (일시 중지, 자동 중단, 비활성화, 아직 캠페인이 없는 파일 모두) | `ACTIVE` 캠페인이 생기면 |
| 관리자가 파일을 폐기함. 그 파일을 쓰는 캠페인이 모두 `INACTIVE`가 되어 위 조건에 걸린다 | 풀리지 않는다. 폐기한 파일로는 캠페인을 등록할 수 없다. 고친 파일은 새 버전으로 올린다 |

- 차단은 경로 단위다. 같은 파일을 쓰는 다른 `ACTIVE` 캠페인이 있으면 캠페인 중지로는 막지 않는다.

**차단 목록 전달** — Edge가 서버에서 당겨 온다.

1. 각 Edge Pod가 5초마다 `GET /api/v1/internal/cdn/blocklist`(`X-Cdn-Token`)를 부른다.
2. 응답(`version`, `blockedPaths`)을 Pod의 공유 메모리에 담는다. 다운로드 요청은 공유 메모리만 보므로 요청마다 서버를 부르지 않는다.
3. 서버를 부르지 못하면 마지막으로 받은 목록을 그대로 쓴다. 처음 뜬 Pod가 목록을 받기 전에는 차단 없이 동작한다.

- 서버는 OTA 클러스터에, Edge Pod는 CDN 클러스터 둘에 있어 서버가 Pod에 직접 보낼 수 없다. 당겨 오면 Main·Sub와 새로 뜬 Pod가 모두 5초 안에 같은 목록을 갖는다.
- 반영 시간은 길어야 5초 + 요청 시간이다. 이미 받고 있는 전송은 끊지 않는다.

**퍼지** — 캐시에서 파일을 지운다. 관리자가 따로 부르는 퍼지 API는 없다.

1. 관리자가 Origin 파일을 삭제하면(①) 서버가 그 경로를 `cdn_purge`에 기록한다.
2. 각 Edge Pod는 5초마다 `GET /api/v1/internal/cdn/purges?after={lastId}`(`X-Cdn-Token`)를 불러 마지막으로 받은 기록 뒤의 경로를 받고, 자기 캐시에서 그 경로의 조각을 모두 지운다.
3. 처음 뜬 Pod는 `after` 없이 불러 지금의 `lastId`만 받는다. 이 값을 받기 전에는 캐시를 쓰지 않고 Origin에서 바로 받아 준다(`X-Cache-Status: BYPASS`).
4. 서버는 퍼지 기록을 7일 동안 둔다. Edge 캐시가 파일을 두는 기간과 같다.

- 퍼지가 필요한 이유: 삭제한 뒤 같은 차종·버전을 다시 등록하면 경로가 같다. 캐시에 옛 파일이 남아 있으면 차량이 받아서 해시 검증에 실패한다. 다시 등록한 파일은 퍼지가 반영된 뒤(5초 이상)에 배포한다.
- 방금 기록한 퍼지(30초 이내)는 다음 응답에도 다시 담긴다. 이미 지운 경로면 넘어간다.

### ⑦ 검증 · 설치 (차량)

1. 받은 크기 == `fileSize`, SHA-256 == `sha256`. 크기가 다르면 `DOWNLOAD_FAILED`, 해시가 다르면 `HASH_MISMATCH`로 끝내고 결과를 보고한다. 아직 대상이면 간격을 늘려 가며 처음부터 다시 받는다.
2. **펌웨어 서명 검증**
   1. 서명 문자열을 직접 확인한 값으로 다시 만든다 (§0 펌웨어 서명). 매니페스트 값을 그대로 쓰지 않는다.

      | 항목 | 차량이 쓰는 값 |
      |---|---|
      | `model` | 자기 차종 (등록 때 보낸 값) |
      | `version` | 매니페스트의 `targetVersion` |
      | `sha256` | 받은 파일로 직접 계산한 값 |
      | `fileSize` | 실제로 받은 크기 |

   2. `keyId`로 바이너리에 포함된 공개 키를 고른다. 모르는 `keyId`면 실패.
   3. Ed25519로 검증한다. 실패하면 설치하지 않고 `SIGNATURE_INVALID`. 같은 캠페인은 다시 시도하지 않는다. 모르는 `keyId` 때문이었다면 그 공개 키가 들어간 에이전트로 바뀐 뒤 다시 시도한다.
3. **다운그레이드 거부** — `targetVersion`과 현재 버전을 서버의 버전 비교 규칙(점으로 나눈 숫자 비교, `1.0` == `1.0.0`, VEHICLE-POL-001)과 같은 규칙으로 비교한다.
   - 높으면 설치한다.
   - 같으면 설치하지 않고 결과도 보고하지 않는다 (이미 설치된 상태).
   - 낮거나 버전을 읽을 수 없으면 설치하지 않고 `DOWNGRADE_REJECTED`.
   - 문제 있는 릴리스를 되돌릴 때는 이전 내용을 더 높은 버전으로 새로 등록·서명해 배포한다 (roll-forward, 예: `1.1.0` 문제 → `1.0.0` 내용을 `1.1.1`로).
4. 설치 → 결과를 다음 체크인의 `lastUpdate`로 보고 (④로 돌아감).

- 검증은 공개 키와 계산만으로 끝난다. 서버나 네트워크에 묻지 않는다.
- 설치 중 실패 시 이전 상태로 돌아가는 것(A/B 파티션 등)은 차량 내부 동작이며 다운그레이드 거부와 별개다.

### ⑧ 대시보드 (프론트엔드)

대시보드는 `https://campaign.orbit-labs.space`에서 열고, GitHub `orbit` 팀 로그인을 거친다.
SSE를 먼저 연결하고 스냅샷을 받는다. 서버는 1초마다 바뀐 차량만 조회해 보낸다.

- `GET /api/v1/dashboard/vehicles/stream` (SSE), `GET /api/v1/dashboard/vehicles` (스냅샷)
- 공통 차량 필드: `vehicleId`, `model`, `currentVersion`, `campaignId`, `lastResult`, `failureReason`, `lastSeenAt`, `updatedAt`
  - `location{latitude, longitude, updatedAt}`, `assignedEdgeId` (`vehicle_state`), `downloadedEdgeId` (최근 `update_result.edge_id`)
  - `updateProgress`(`IDLE`, `DOWNLOADING`, `INSTALLING`), `progressCampaignId` (차량이 마지막 체크인에서 알려 준 진행 상태)
- 위치는 체크인마다 `vehicle_state`에 쓰므로 `updated_at`이 바뀌어 SSE 변경분에 잡힌다. 지도에 차량 위치와 배정 Edge를 실시간으로 그릴 수 있다.

- `GET /api/v1/dashboard/vehicles/{vehicleId}`(상세), `GET /api/v1/dashboard/vehicles/{vehicleId}/events`(최근 업데이트 시도 50건)
- `GET /api/v1/admin/campaigns/{campaignId}/stats`: 캠페인 진행 현황. 카나리 캠페인이면 단계별 집계와 자동 승격 조건을 채웠는지까지 보여 준다.

`GET /api/v1/dashboard/cdn-edges`
- 설정의 Edge 목록에 상태를 붙여 돌려준다. Edge별 `edgeId`, `name`, 좌표, `healthy`(이 요청을 받은 Pod 기준), 배정 차량 수(`assigned_edge_id` 기준), 캠페인별 다운로드 성공·실패 수(`update_result.edge_id` 기준).
- 지도에 Edge 위치를 그리고, Edge 장애 때 차량이 다른 Edge로 옮겨 가는 것을 보여 준다.

## 3. 차량 측 상태 흐름

```mermaid
stateDiagram-v2
    [*] --> 등록: 시작
    등록 --> 체크인: 토큰 발급
    등록 --> [*]: 401 INVALID_ENROLLMENT_KEY
    체크인 --> 체크인: updateTarget=false (nextCheckInSeconds 대기)
    체크인 --> 등록: 401 UNAUTHORIZED
    체크인 --> 매니페스트: updateTarget=true (업데이트 중에도 체크인은 계속)
    매니페스트 --> 다운로드: downloadUrl + fallbackUrls
    매니페스트 --> 체크인: 404 / 409 / 410 / 503 NO_AVAILABLE_EDGE
    다운로드 --> 다운로드: 502·504 같은 Edge 재시도 (2회), Edge 장애 → 다음 fallbackUrl
    다운로드 --> 매니페스트: 모든 Edge 실패 (1회)
    다운로드 --> 매니페스트: 403 URL 서명 불일치 / 410 만료·차단 (1회)
    다운로드 --> 검증: 200 / 206
    다운로드 --> 결과보고대기: 404 / 재시도 초과 (DOWNLOAD_FAILED)
    검증 --> 설치: 크기·해시·펌웨어 서명 OK, 버전 상승
    검증 --> 결과보고대기: HASH_MISMATCH / SIGNATURE_INVALID / DOWNGRADE_REJECTED
    검증 --> 체크인: 같은 버전 (보고 없음)
    설치 --> 결과보고대기: SUCCEEDED / INSTALL_FAILED
    결과보고대기 --> 체크인: 다음 체크인에 lastUpdate(edgeId 포함)
```

## 4. 데이터 흐름 (테이블 기준)

| 단계 | 쓰기 | 읽기 |
|---|---|---|
| ① Origin 파일 등록 | `artifact` | - |
| ① 파일 폐기 · 삭제 | `artifact`(폐기 상태), `campaign`(비활성화) · `artifact` 삭제, `cdn_purge` | `artifact`, `campaign` |
| ② 캠페인 등록 | `campaign`, `campaign_target_*`, `campaign_rollout_*` | `artifact`, `campaign`, `vehicle` |
| ② 카나리 승격 · 중단 | `campaign` | `campaign_rollout_*`, `update_result`, `vehicle` |
| ③ 차량 등록 | `vehicle`, `vehicle_state`, `vehicle_credential` | `vehicle_credential` |
| ④ 체크인 | `vehicle_state`(위치, 진행 상태), `update_result`, `vehicle_event` | `vehicle_credential`, `vehicle`, 활성 `campaign` + `campaign_target_*` + `campaign_rollout_*` + `artifact` |
| ⑤ 매니페스트 | `vehicle_state.assigned_edge_id` | `campaign`, `campaign_target_*`, `campaign_rollout_*`, `artifact`, `vehicle`, `vehicle_state` (Edge 목록은 설정) |
| ⑥ 차단 · 퍼지 목록 | - | `artifact`, `campaign` · `cdn_purge` |
| ⑧ 대시보드 | - | `vehicle`, `vehicle_state`, `update_result`, `vehicle_event`, `campaign` (Edge 목록은 설정) |

| 테이블 | 내용 |
|---|---|
| `artifact` | 등록한 파일의 메타데이터, 펌웨어 서명(`signature`, `key_id`), 폐기 상태(`status`, `revoked_at`, `revoke_reason`) |
| `campaign` | 캠페인, 상태, 카나리 정책과 현재 단계, 마지막 변경 사유 |
| `campaign_target_hw_version`, `campaign_target_region`, `campaign_target_factory` | 대상 조건. 행이 없으면 전체 |
| `campaign_rollout_stage`, `campaign_rollout_priority` | 카나리 단계별 누적 비율, 먼저 채울 지역·공장 |
| `vehicle`, `vehicle_credential` | 차량 등록 정보, 토큰 해시 |
| `vehicle_state` | 체크인마다 덮어쓰는 현재 상태. 버전, 위치, 배정 Edge, 진행 상태 |
| `update_result` | 캠페인별 마지막 결과. `(vehicle_id, campaign_id)` 하나에 한 행 |
| `vehicle_event` | 업데이트 시도마다 한 행씩 쌓는 이력 |
| `cdn_purge` | Edge 캐시에서 지울 경로 |

- 스키마의 원본은 orbit-server의 Flyway 마이그레이션(`src/main/resources/db/migration`)이다.
- `artifact.signature`는 필수다. 서명 없는 파일을 허용하는 예외 경로를 두지 않는다.
- Edge는 DB에 없으므로 `assigned_edge_id`, `edge_id`는 FK 없이 설정의 Edge `id` 문자열을 그대로 저장한다. 설정에서 Edge가 빠져도 과거 기록은 남는다.
- 매니페스트와 체크인은 `vehicle_state`의 같은 행을 갱신한다. 둘 다 한 행 덮어쓰기라 잠금 시간은 짧다.
- 거리 계산은 Edge 수가 적어 앱에서 한다. 공간 인덱스(`POINT`, `ST_Distance_Sphere`)는 쓰지 않는다.

## 5. 인증 정리

| 호출 주체 | 방식 |
|---|---|
| 차량 (등록) | `Bearer {enrollment-key}` |
| 차량 (그 외) | `Bearer {vehicle-token}`, 토큰 차량 ≠ 경로 `vehicleId`면 `403` |
| 관리자 / 프론트엔드 | `Bearer {admin-token}`. 대시보드 화면은 그 앞에서 GitHub `orbit` 팀 로그인을 거친다 |
| SSE | `Bearer {admin-token}`, fetch 기반 SSE |
| 관리자 → Vault | 팀원 개인 계정(정책 `firmware-sign`, `transit/sign/firmware-signing`만 허용). 짧은 TTL 토큰. 관리자 토큰과 같은 곳에 저장하지 않음 |
| 펌웨어 진위 | 펌웨어 서명 (Ed25519). 서버는 등록 때, 차량은 설치 전에 공개 키로 검증 (§0 펌웨어 서명) |
| 차량 → CDN Edge | URL 서명 (`md5`, `expires`, `kid`). OTA 서버가 발급하고 Edge가 nginx `secure_link`로 검증. 모든 Edge와 OTA 서버가 같은 비밀 값을 쓰며, 비밀 값은 Vault → k8s Secret으로 주입 (ConfigMap에 두지 않음). Edge는 `kid`로 비밀 값을 고른다 |
| OTA 서버 → S3 | IAM 자격 증명 (`s3:PutObject`, `s3:DeleteObject`, 해당 버킷의 `firmware/*`만) |
| Edge → S3 | 자격 증명 없음. 버킷 정책이 S3 VPCE를 거친 `firmware/*` 읽기만 허용 |
| Edge → OTA 서버 (차단·퍼지 목록) | `X-Cdn-Token` 헤더. 값은 Vault에 두고 서버와 Edge가 각각 k8s Secret으로 받는다 |
| OTA 서버 → RDS | DB 사용자·비밀번호. VPN으로 연결하고 RDS 보안 그룹에서 OTA 클러스터 대역만 3306 허용 |

## 6. 용어 구분

### `region`과 `location`

| | `region` | `location` |
|---|---|---|
| 의미 | 차량의 판매·등록 지역 (예: `KR`). 생산 공장은 `factory`로 따로 받는다 | 차량의 현재 GPS 좌표 |
| 받는 때 | 등록 때 한 번 | 체크인마다 |
| 저장 | `vehicle.region` | `vehicle_state.latitude/longitude` |
| 쓰는 곳 | 캠페인 대상 판정 | Edge 선택 |

### URL 서명과 펌웨어 서명

| | URL 서명 | 펌웨어 서명 |
|---|---|---|
| 목적 | 이 다운로드를 OTA 서버가 허락했는지 | 이 파일을 정당한 발행자가 만들었는지 |
| 값 | `md5`, `expires`, `kid` (쿼리스트링) | `signature`, `keyId` (매니페스트) |
| 만드는 주체 | OTA 서버 | 팀원, 부하 시험 실행 서버 (Vault) |
| 만드는 때 | 매니페스트 요청마다 | 파일 등록 전 한 번 |
| 만료 | `signed-url-ttl` (1시간) | 없음 (공개 키가 있는 동안 유효) |
| 비밀 값 | 공유 비밀 값 (서버·Edge 동일, `kid`로 구분) | 개인 키(Vault) / 공개 키(서버·차량) |
| 검증 | CDN Edge (nginx `secure_link`) | OTA 서버(등록 시), 차량(설치 전) |

## 7. 협의 항목

Phase2에서 정한 값과 이유다. 값을 바꾸면 이 표와 §0 설정을 함께 고친다.

| 항목 | 정한 값 |
|---|---|
| 위치를 받는 시점 | 체크인마다 받는다 (매니페스트 쿼리로 받지 않음). 체크인 주기가 짧아 충분히 최신이다 |
| Edge 개수·이름·대표 좌표 | 서울·대전·부산 3개. 바꿀 때는 §0 설정 예시와 orbit-gitops를 함께 고친다 |
| 헬스체크 주기·실패 기준 | 10초, 연속 3회 실패 |
| `fallback-count` | 2 |
| `location-max-age` | 30분 (서버 기본값) |
| `default-edge-id` | `edge-seoul` |
| 거리 계산 방식 | Haversine. 도로 거리·네트워크 지연은 보지 않는다 |
| Edge 부하 고려 여부 | 거리만 본다. 한 Edge 몰림은 Pod 수(Main 2개 고정, Sub HPA 1~3)와 조각 캐시로 대응 |
| URL 서명 유효 기간 (`signed-url-ttl`) | 1시간. 재시도와 fallback까지 포함해 다운로드가 끝날 시간보다 길게 |
| URL 서명 비밀 값 교체 | ① Edge에 새 키를 지금 키로, 앞 키를 이전 키로 두고 배포 ② 서버를 새 키로 바꿈 ③ 앞 키로 서명한 URL이 모두 만료되면(`signed-url-ttl`) Edge의 이전 키를 뺀다 |
| 다운로드 차단 반영 시간 | 5초 (Edge의 차단 목록 조회 주기) |
| 펌웨어 서명 권한 범위 | 팀원 전원 (개인 Vault 계정)과 부하 시험 실행 서버. 실제 운영이라면 소수로 제한하고 등록 권한과 분리 |
| 체크인 주기 | 서버 기본값 30초, 운영 10초 (orbit-gitops) |
| 카나리 판정 주기 | 1분 |
| 퍼지 기록 보관 기간 | 7일 (Edge 캐시 보관 기간과 같게) |
