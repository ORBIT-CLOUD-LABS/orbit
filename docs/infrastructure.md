# 인프라 구성 (Phase2)

- 근거: orbit-infrastructure `ansible/inventory`, `docs/`, `aws/terraform/`, orbit-gitops `main`
- 작성일: 2026-10-28
- 수정일: 2027-01-01 (클러스터 4개 구성 반영)
- 2026-12-28 서버 반납 전까지 운영한 구성이다.

값을 바꾸는 곳은 orbit-infrastructure(호스트, VM, 네트워크)와 orbit-gitops(클러스터 안)다. 이 문서는 전체를 한 번에 보는 용도이고, 설치와 운영 절차는 각 저장소의 `docs/`에 있다.

## 1. 전체 배치

```text
        인터넷 / io (부하 발생기)                         AWS (ap-northeast-2)
                  │                                     S3, RDS (사설 서브넷)
                  │ 바깥 10.10.10.0/24                          │
        ┌─────────┴─────────┐        Site-to-Site VPN          │
        │  fw-1  ⇄  fw-2    ├──────────────────────────────────┘
        └─────────┬─────────┘
                  │ 10.10.0.0/16
        ┌─────────┴─────────┐
        │ rp-core-1 ⇄ -2    │  TLS 종료, 도메인별 분기 ──▶ 관측 화면 (log, metric, secure)
        └────┬─────────┬────┘
   ┌─────────┴───┐ ┌───┴─────────┐
   │ rp-ota ⇄    │ │ rp-cdn ⇄    │  Main 우선, 장애면 Sub
   └──┬───────┬──┘ └──┬───────┬──┘
   OTA Main OTA Sub CDN Main CDN Sub     k3s 클러스터 4개 (server 3대씩)
```

- 물리 호스트 6대 위에 VM 24대를 둔다. 앱은 모두 k3s 클러스터 4개 안에서 돈다.
- OTA와 CDN을 클러스터로 나누고, 각각 Main과 Sub를 둔다. 평소 요청은 Main이 받고, Sub는 떠 있는 상태로 대기한다(warm standby).
- `fw`, `rp-core`, `rp-ota`, `rp-cdn`은 2대씩이며 keepalived VIP로 한 대가 멈춰도 나머지 한 대가 이어받는다.
- 배포판은 k3s `v1.35.9+k3s1`, CNI는 Cilium `1.20.4`다. 이 문서의 "k8s"는 일반 명칭이며 kubeadm 클러스터가 아니다.
- 역할별 Ansible role과 적용 순서는 `orbit-infrastructure` `docs/`에 있다.

### 물리 호스트

| 호스트 | 기종 | CPU | RAM | 저장장치 | 주소 | 올린 VM |
|---|---|---|---|---|---|---|
| `astra` | 삼성 데스크톱 | i5-12400 (6C/12T) | 66 GB | NVMe 500 GB (사용 가능 423 GB) | `10.10.0.200` | vault, fw 2, rp 6, secure |
| `sol` | 노트북 | i5-1235U (10C/12T) | 32 GB | 210 GB | `10.10.0.201` | OTA Main 3 |
| `mercury` | 노트북 | i5-1235U (10C/12T) | 32 GB | 210 GB | `10.10.0.202` | OTA Sub 3 |
| `vesper` | 노트북 | i5-1235U (10C/12T) | 32 GB | 210 GB | `10.10.0.203` | CDN Main 3 |
| `terra` | 노트북 | i5-1235U (10C/12T) | 32 GB | 210 GB | `10.10.0.204` | CDN Sub 3 |
| `luna` | 노트북 | i5-1235U (10C/12T) | 32 GB | 210 GB | `10.10.0.205` | log, metric |

- NIC는 모두 1 Gbps다. 호스트를 넘는 전송은 이 속도를 넘지 못한다.
- 클러스터 하나의 노드 3대가 같은 물리 호스트에 있다. 노드(VM) 장애는 클러스터 안에서 견디고, 물리 호스트 장애는 다른 클러스터로 전환해 견딘다.

## 2. k8s 노드

| 클러스터 | 노드 | vCPU | RAM | Disk | 주소 | Pod 대역 | Service 대역 |
|---|---|---:|---:|---:|---|---|---|
| `ota-main` | 3 | 4 | 8 GB | 50 GB | `10.10.41.1~3` | `10.41.0.0/16` | `10.141.0.0/16` |
| `ota-sub` | 3 | 4 | 8 GB | 50 GB | `10.10.42.1~3` | `10.42.0.0/16` | `10.142.0.0/16` |
| `cdn-main` | 3 | 4 | 8 GB | 50 GB | `10.10.51.1~3` | `10.51.0.0/16` | `10.151.0.0/16` |
| `cdn-sub` | 3 | 4 | 8 GB | 50 GB | `10.10.52.1~3` | `10.52.0.0/16` | `10.152.0.0/16` |

- vCPU, RAM, Disk는 노드 한 대의 값이다.
- 노드 3대 모두 k3s server이고 내장 etcd를 쓴다. taint를 두지 않아 앱 Pod도 같은 노드에 뜬다. 한 대가 멈춰도 etcd 과반이 남는다.
- Cluster Mesh로 연결하므로 Pod, Service 대역이 클러스터끼리 겹치지 않는다.

### k8s 위에서 도는 것

| 서비스 | 배치 | 복제본 |
|---|---|---|
| OTA 서버 | OTA Main, Sub | Main HPA 3~4, Sub HPA 1~4 (CPU 50%) |
| 캠페인 대시보드 (orbit-visualization) | OTA Main, Sub | Main 2, Sub 1 |
| CDN Edge (서울, 대전, 부산) | CDN Main, Sub | 지역마다 Main 2, Sub HPA 1~3 |
| Traefik | 모든 클러스터 | 3 (NodePort 30080, 30443) |
| Argo CD | 모든 클러스터 | 클러스터마다 하나, 자기 클러스터만 배포 |
| External Secrets Operator | 모든 클러스터 | Vault KV → k8s Secret |
| Cilium (Hubble 포함) | 모든 클러스터, DaemonSet | 노드마다 1 |
| Fluent Bit (수집) | 모든 클러스터, DaemonSet | 노드마다 1 (요청 0.1 CPU / 128Mi) |
| Prometheus agent, kube-state-metrics | 모든 클러스터 | namespace `monitoring` |

- CDN Edge Pod는 요청 250m / 512Mi, 한도 2 CPU / 1Gi이고 캐시는 emptyDir 6Gi다([flow.md](flow.md) §0).
- 클러스터로 들어오는 웹 요청은 Traefik 하나만 거친다. 예외는 Hubble UI로, `ota-main`의 전용 NodePort로 받는다.
- 이미지 태그, 복제본, 리소스 값의 원본은 orbit-gitops다.

## 3. 모니터링 VM

| VM | 호스트 | 서비스 | vCPU | RAM | Disk | 주소 | 화면 |
|---|---|---|---:|---:|---:|---|---|
| `log` | `luna` | Elasticsearch, Kibana | 4 | 14 GB | 90 GB | `10.10.30.1` | `kibana.orbit-labs.space` |
| `metric` | `luna` | Prometheus, Alertmanager, Grafana | 4 | 10 GB | 60 GB | `10.10.30.2` | `grafana.orbit-labs.space` |
| `secure` | `astra` | Wazuh 매니저, 인덱서, 대시보드 | 4 | 12 GB | 60 GB | `10.10.30.3` | `wazuh.orbit-labs.space` |

- 로그: 클러스터의 Fluent Bit이 Elasticsearch로 보낸다. 30일 보관, 힙 4 GB.
- 메트릭: 클러스터의 Prometheus agent가 `metric`으로 보내고, 호스트와 VM의 node-exporter는 `metric`이 직접 수집한다. 5초 간격, 60일 또는 45 GB까지 보관한다. 경보는 Alertmanager가 Discord로 보낸다.
- 보안: Wazuh agent와 node-exporter는 모든 호스트와 VM에 직접 설치한다.
- 수집은 내부망 안에서 끝나며 방화벽을 거치지 않는다. 바깥 구역에 있는 `io`만 예외다.

## 4. Vault

| 항목 | 값 |
|---|---|
| 배치 | VM `vault` (`astra`), 1 vCPU / 2 GB / 20 GB |
| 주소 | `https://vault.orbit-labs.space:8200` (`10.10.0.1`), 내부만 |
| 저장 | 단일 노드 Raft. 스냅샷은 S3에 보관 |
| 잠금 해제 | 시작할 때마다 수동. 키 5개 중 2개 필요 |

| 쓰는 곳 | 경로 |
|---|---|
| 앱 비밀값 (ESO가 읽음) | KV `orbit/k3s/*`: DB, S3, URL 서명, Edge 토큰 등 |
| 인프라 비밀값 | KV `orbit/infra/*` |
| 펌웨어 서명 | Transit `firmware-signing` ([flow.md](flow.md) §0) |
| 서버 SSH 접속 | SSH CA. 팀원은 GitHub 로그인으로 짧은 기간의 인증서를 발급받는다 |

- 클러스터마다 kubernetes auth를 따로 두어, 각 클러스터의 ESO가 자기 권한으로만 읽는다.

## 5. nginx (리버스 프록시)

| VM | 수 | vCPU | RAM | Disk | 주소 | VIP | 역할 |
|---|---:|---:|---:|---:|---|---|---|
| `rp-core` | 2 | 2 | 2 GB | 20 GB | `10.10.20.1~2` | 서비스 `.100`, 내부 화면 `.101` | TLS 종료, 도메인별 분기, GitHub 로그인 |
| `rp-ota` | 2 | 1 | 1 GB | 10 GB | `10.10.20.3~4` | `.102` | OTA Main, Sub 전환 |
| `rp-cdn` | 2 | 2 | 2 GB | 10 GB | `10.10.20.5~6` | `.103` | CDN Main, Sub 전환 |

| 도메인 | VIP | 도착 | 로그인 |
|---|---|---|---|
| `ota.orbit-labs.space` | `10.10.20.100` | OTA 서버 | API별 토큰 ([flow.md](flow.md) §5) |
| `cdn.orbit-labs.space` | `10.10.20.100` | CDN Edge | URL 서명 |
| `campaign.orbit-labs.space` | `10.10.20.100` | 캠페인 대시보드 | GitHub `orbit` 팀 |
| `swagger.orbit-labs.space` | `10.10.20.100` | OTA 서버 API 문서 | GitHub `orbit` 팀 |
| `grafana`, `kibana`, `wazuh`, `hubble` | `10.10.20.101` | 관측 화면 | 서비스별 계정. Hubble은 로그인이 없어 접속 출발지로 제한 |

- 도메인은 Cloudflare DNS에 내부 주소로 등록했다(DNS only). 내부망과 팀원만 접속하며 바깥에 공개하지 않는다.
- TLS 인증서는 Let's Encrypt 와일드카드이고 `rp-core`에서 끝난다.
- Main에서 Sub로 넘기는 조건: 연결 실패(3초), 응답 시간 초과, `502`, `504`. CDN은 `503`도 포함한다. 10초 안에 3번 실패한 Main은 10초 동안 제외한다.
- 펌웨어를 배포하는 CDN Edge nginx와는 다르다. Edge는 CDN 클러스터 안의 Pod다 ([flow.md](flow.md) §0).

## 6. 부하 발생기

| 호스트 | 기종 | CPU | RAM | 저장장치 | 주소 |
|---|---|---|---|---|---|
| `io` | 홈서버 | i5-10400 (6C/12T) | 32 GB | 500 GB | `10.10.10.207` |

- 바깥 구역에 두어 실제 차량처럼 방화벽과 리버스 프록시를 거쳐 접속한다.
- 차량 에이전트와 k6를 실행하며, 관리는 orbit-loadtest의 앱으로 한다. Ansible 대상이 아니다.

## 7. 네트워크

| 구역 | 대역 | 두는 것 |
|---|---|---|
| 관리 | `10.10.0.0/24` | 물리 호스트, Vault |
| 바깥 | `10.10.10.0/24` | 방화벽 바깥쪽, `io` |
| 리버스 프록시 | `10.10.20.0/24` | `rp` 6대 |
| 관측 | `10.10.30.0/24` | `log`, `metric`, `secure` |
| OTA | `10.10.41.0/24`, `10.10.42.0/24` | OTA Main, Sub |
| CDN | `10.10.51.0/24`, `10.10.52.0/24` | CDN Main, Sub |
| AWS VPC | `10.20.0.0/16` | S3 엔드포인트, RDS |

- 주소 끝자리: VM `.1`부터, VIP `.100`부터, 물리 호스트 `.200`부터, 방화벽 `.252`와 `.253`, 구역 게이트웨이(방화벽 VIP) `.254`.
- 구역 사이의 통신은 방화벽 VIP를 거치며 허용한 것만 통과한다.

### 방화벽

| VM | 수 | vCPU | RAM | Disk | 역할 |
|---|---:|---:|---:|---:|---|
| `fw` | 2 | 2 | 2 GB | 10 GB | NAT, 구역 사이 방화벽, AWS Site-to-Site VPN(strongSwan) |

- 활성 방화벽이 멈추면 대기 방화벽이 VIP를 이어받는다. conntrackd로 연결 상태를 맞춰 두어 기존 연결도 이어받는다.

### VIP

| VIP | 대상 |
|---|---|
| `10.10.41.100`, `10.10.42.100` | OTA 클러스터 API |
| `10.10.41.101`, `10.10.42.101` | OTA 입구. 준비된 OTA 서버 Pod가 없으면 내려놓아 `rp-ota`가 바로 Sub로 넘기게 한다 |
| `10.10.51.100`, `10.10.52.100` | CDN 클러스터 API와 입구 |

- 리버스 프록시의 VIP는 §5에 있다.

### 접속

- 팀원은 Tailscale로 내부망에 들어와 Vault에서 받은 SSH 인증서로 접속한다. 열리는 구역과 포트는 Tailscale 정책으로 제한한다.
- 기기 이름은 SSH에, 서비스 도메인은 화면에만 쓴다.

### AWS (관리형)

| 항목 | 값 |
|---|---|
| 리전 | `ap-northeast-2`, 사설 서브넷 2개 |
| S3 | 펌웨어 Origin 버킷, Vault 스냅샷 버킷. VPC 인터페이스 엔드포인트로 접근 |
| RDS | MySQL 8.4, `db.t4g.small`, 단일 가용 영역. OTA 클러스터 대역만 접속 허용 |
| 연결 | 방화벽과 Site-to-Site VPN |

## 8. 운영체제

| 장비 | OS | 계정 |
|---|---|---|
| 물리 호스트 | Ubuntu 24.04.5 LTS | `orbit`, 팀원 개인 계정 |
| VM | Ubuntu 24.04 클라우드 이미지 (cloud-init) | `orbit`, 팀원 개인 계정 |

- 개인 계정은 Vault가 발급한 SSH 인증서로만 접속한다. 비밀번호와 등록된 공개 키로는 접속할 수 없다.
