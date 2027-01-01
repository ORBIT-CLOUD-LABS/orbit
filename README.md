<div align="center">

# ORBIT Docs

차량 OTA(Over-The-Air) 업데이트 서비스 ORBIT의 요구사항, 설계 문서, 실험 결과를 모은 저장소입니다.<br>
다른 저장소는 이 저장소의 `docs/`를 요구사항 원본으로 참조합니다.

</div>

## 저장소

| 저장소 | 내용 |
|---|---|
| [orbit](https://github.com/ORBIT-CLOUD-LABS/orbit) | 요구사항, 설계 문서, 실험 결과 (이 저장소) |
| [orbit-server](https://github.com/ORBIT-CLOUD-LABS/orbit-server) | OTA 서버 (Java) |
| [orbit-vehicle-agent](https://github.com/ORBIT-CLOUD-LABS/orbit-vehicle-agent) | 차량 에이전트 (Go) |
| [orbit-cdn-edge](https://github.com/ORBIT-CLOUD-LABS/orbit-cdn-edge) | CDN Edge 이미지 (nginx, njs) |
| [orbit-visualization](https://github.com/ORBIT-CLOUD-LABS/orbit-visualization) | 캠페인 대시보드 (React, Vite, TypeScript) |
| [orbit-infrastructure](https://github.com/ORBIT-CLOUD-LABS/orbit-infrastructure) | 호스트, VM, 네트워크, 클러스터 구성 자동화 (Ansible, Terraform) |
| [orbit-gitops](https://github.com/ORBIT-CLOUD-LABS/orbit-gitops) | 클러스터 배포 선언 (Argo CD) |
| [orbit-loadtest](https://github.com/ORBIT-CLOUD-LABS/orbit-loadtest) | 부하 시험과 장애 시험 (관리 앱, k6, 차량 에이전트 실행) |
| [presentation](https://github.com/ORBIT-CLOUD-LABS/presentation) | 최종 발표 자료 ([보기](https://orbit-cloud-labs.github.io/presentation/)) |

## Phase2 (`docs/`)

| 문서 | 내용 |
|---|---|
| [전체구성.md](docs/전체구성.md) | 클러스터 안팎의 구성 요소 요약 |
| [flow.md](docs/flow.md) | OTA 전체 흐름 (Edge 구성, 단계별 흐름, 카나리 배포, 인증, 확정 값) |
| [api.md](docs/api.md) | 구현 API 목록과 오류 코드 |
| [api-spec.md](docs/api-spec.md) | API별 요청과 응답 형식 |
| [infrastructure.md](docs/infrastructure.md) | 물리 호스트와 VM, k3s 클러스터, 모니터링, Vault, 리버스 프록시, 네트워크 |

## Phase1 기록 (`phase1(old)/`)

Phase1 문서는 당시 내용 그대로 보관합니다. Phase2 작업의 기준으로는 사용하지 않습니다.

### 문서 (`phase1(old)/docs/`)

| 문서 | 내용 |
|---|---|
| [phase1.md](phase1(old)/docs/phase1.md) | Phase1 범위와 공통 값 |
| [flow.md](phase1(old)/docs/flow.md) | OTA 전체 흐름 (Phase1) |
| [api.md](phase1(old)/docs/api.md) | 구현 API 목록 (Phase1) |
| [infrastructure-plan.md](phase1(old)/docs/infrastructure-plan.md) | 호스트별 VM 사양 |
| [runbook-alerts.md](phase1(old)/docs/runbook-alerts.md) | 알림 대응 Runbook |

### 실험 결과 (`phase1(old)/experiments/`)

| 문서 | 내용 |
|---|---|
| [server-hpa.md](phase1(old)/experiments/server-hpa.md) | 서버 부하, HPA, 복구 실험 결과 |
| [cdn.md](phase1(old)/experiments/cdn.md) | CDN 캐시, Edge replica, Edge 복구 실험 결과 |

### 발표 자료 (`phase1(old)/발표 자료/`)

[1차 발표](phase1(old)/발표%20자료/4조-ORBIT-1차.pdf), [2차 발표](phase1(old)/발표%20자료/4조-ORBIT-2차.pdf), [서버 HPA 시연 시나리오](phase1(old)/발표%20자료/서버-HPA-시연-시나리오.md), [측정 스크린샷](phase1(old)/발표%20자료/측정-스크린샷)
