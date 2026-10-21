# System Architecture

## 💡 개요
> ⚠️ 본 문서는 1단계 **온프레미스(VM 3대 + kubeadm)** 환경을 기준으로 구축을 완료한 인프라 아키텍처이며, 향후 클라우드(AWS EC2 및 EKS/ECS) 환경으로 확장되는 단계별 로드맵을 포함합니다.

- **전체 구조 (mini-MSA)**:
  - `management-service` (Spring Boot 모놀리스): 로그인/인증, 링크 생성/수정/삭제, 통계 조회 API
  - `redirect-service`: 단축 URL 접속 시 리다이렉트 전용, 클릭 로그 적재 (리다이렉트 핫패스 보호를 위해 관리 서비스와 분리)
- **아키텍처 전환 특징**: 
  - 저번 프로젝트의 AWS 관리형 서비스(Athena, Kinesis 등) 대신, 온프레미스 환경에서는 오픈소스 및 로컬 대안(예: FluentBit, DuckDB 등)을 유연하게 조합하여 로그 파이프라인 및 집계 구조를 실험·구축합니다.

---

## 단계별 환경
| 단계 | 환경 | 배포 대상 | 배포 방식 |
|------|------|-----------|-----------|
| **1 (현재)** | 온프레미스 VM (VMware, kubeadm 멀티노드 3대) | `develop` / `main` | 수동 및 스크립트 기반 배포 (`node-common.sh` 등) |
| **2** | AWS 3Tier (EC2 + kubeadm) | `main` | GitHub Actions → EC2 |
| **3** | AWS EKS / ECS (Terraform) | `main` | GitHub Actions + Terraform |

---

## 네트워크 구조
### 온프레미스 네트워크 (VMware NAT)
- **호스트 가상 네트워크**: VMware NAT (`192.168.122.0/24`)
- **노드 IP 할당 (고정)**:
  - `k8s-cp1` (Control-plane): `192.168.122.11`
  - `k8s-w1` (Worker Node 1): `192.168.122.21`
  - `k8s-w2` (Worker Node 2): `192.168.122.22`
- **Kubernetes 네트워크 요약**:
  - **Pod CIDR**: `10.244.0.0/16` (Calico CNI 적용, VM 서브넷 대역과 충돌 방지)
  - **Service CIDR**: `10.96.0.0/12` (kubeadm 기본값)

---

## 컴퓨트 (Compute)
- **클러스터 구성**: VMware Workstation Pro / Fusion 가상머신 3대 (Control-plane 1대 + Worker 2대)
- **OS 및 사양**: 
  - Ubuntu Server 26.04 LTS (amd64)
  - 각 노드당 2 vCPU / 4GB RAM / 30GB 디스크 (합계 6 vCPU, 12GB RAM)
- **컨테이너 런타임 및 CNI**:
  - Runtime: `containerd` (SystemdCgroup 활성화)
  - CNI: `Calico` (NetworkPolicy 지원으로 보안 정책 적용 용이)
- **부가 구성요소 (Add-ons)**:
  - `metrics-server`: `kubectl top` 리소스 모니터링 지원
  - `ingress-nginx`: 외부 HTTP 진입점 (NodePort 30080)
  - `local-path-provisioner`: 로컬 디스크 기반 볼륨 자동 생성

---

## 데이터 계층 (Data Layer)
- **데이터베이스 (MySQL)**: 
  - 온프레미스/로컬 개발 환경 기준 컨테이너 또는 VM 내 구성 (추후 AWS Multi-AZ RDS로 전환 예정)
- **캐시 및 실시간 카운터 (Redis)**: 
  - 용도: 슬러그→원본 URL 캐시(Cache-Aside), 실시간 클릭 카운터(INCR), 방문자 HyperLogLog(PFADD)
- **로그 및 집계 파이프라인**:
  - AWS 환경의 Kinesis/Athena 구성 대신, 온프레미스 환경에 맞춘 대체 솔루션(예: FluentBit, DuckDB 등)을 활용하여 로그 적재 및 통계 집계 처리 검증

---

## 인증 및 프론트엔드
- **인증**: JWT 기반 인증 체계 (`management-service` 처리)
- **프론트엔드**: 웹 클라이언트 및 API 연동 (CORS 정책 적용)

---

## CI/CD 및 IaC (Terraform)
- 향후 AWS 이관 단계에서 Terraform 모듈을 통한 인프라 자동화 적용 예정

| 모듈 | 역할 |
|------|------|
| `vpc` | 퍼블릭/프라이빗 서브넷, NAT Gateway, IGW 구성 |
| `eks` | EKS 클러스터 및 Managed Node Group 구성 |
| `rds` | MySQL Multi-AZ 및 서브넷 그룹 설정 |
| `cache` | ElastiCache Redis 클러스터 구성 |

---

## 모니터링 (Observability)
- **온프레미스 단계**: `metrics-server` 및 기본 `kubectl` 명령어를 통한 파드/노드 리소스 모니터링, 시스템 로그 확인
- **클라우드 확장 시**: CloudWatch, CloudTrail, VPC Flow Logs 연동 예정

---

## 실측 검증 결과 요약
| 시나리오 | 부하 | 실패율 | p95 응답시간 |
|----------|------|--------|--------------|
| 파드 자동 복구 및 분산 배치 | 기본 배포 (Replica 3) | 0% | - |
| 워커 노드 장애 대응 (Kubelet 중지) | 노드 1대 강제 정지 | - | 약 5분 내 타 워커 노드로 파드 재배치 완료 (NotReady 감지 후 약 44초 소요) |

---

## 알려진 한계
- 온프레미스 Control-plane이 1대로 구성되어 있어 **High Availability(고가용성)는 지원되지 않음** (Control-plane 장애 시 클러스터 제어 불가)
- 개인 호스트 PC 기반의 VMware 환경이므로, 대규모 프로덕션 급 부하 테스트 및 물리 네트워크 이중화 검증에는 한계가 존재함