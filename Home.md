# Snipy Wiki

> **단축 URL 생성부터 유입 데이터 분석까지, 마케팅 팀을 위한 링크 관리 플랫폼**
>
> 프로젝트 소개는 [메인 README](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team03)를 참고해주세요.

![Snipy Hybrid 아키텍처](images/diagrams/hybrid.drawio.png)

| 구분 | 한눈에 보기 |
|---|---|
| 서비스 | `redirect-service`(단축 URL 리다이렉트) · `management-service`(로그인·링크·통계 API) · `frontend`(React) |
| 환경 | dev = 온프렘 kubeadm 클러스터 / prod = AWS EKS (싱가포르) |
| 배포 | GitHub Actions(빌드·검사·태그 커밋) → Argo CD(GitOps 동기화) → Argo Rollouts(카나리 + k6 자동 롤백) |
| 인프라 | Terraform (PR plan → 승인 → apply) · Kustomize base/overlay |

---

## 처음 오셨다면

| 목적 | 읽을 문서 |
|---|---|
| 무엇을 왜 만들었는지 | [기획 배경](기획-배경) → [User Flows](User-Flows) → [UI Screens](UI-Screens) |
| 시스템이 어떻게 생겼는지 | [System Architecture](System-Architecture) → [ADR](ADR) |
| 코드가 어떻게 배포되는지 | [CI/CD](CI-CD) → [배포 가이드](배포-가이드) |
| 장애·성능을 어떻게 검증했는지 | [장애 시나리오](장애-시나리오) → [성능 테스트](성능-테스트) → [트러블슈팅](트러블슈팅) |

---

## 문서 목록

### Start Here
- **[기획 배경](기획-배경)** — 문제 정의, 목표, 범위, 일정
- **[User Flows](User-Flows)** — 주요 사용자 흐름
- **[UI Screens](UI-Screens)** — 주요 화면 스크린샷

### 아키텍처 & 설계
- **[System Architecture](System-Architecture)** — dev(온프렘)·prod(AWS) 구조, 설계 결정, 검증 요약
- **[ADR](ADR)** — 아키텍처 결정 기록 (왜 이 방식을 골랐고 무엇을 포기했는지)
- **[ERD](ERD)** — DB 스키마
- **[API Specification](API-Specification)** — API 엔드포인트 명세

### CI/CD & 운영
- **[CI/CD](CI-CD)** — GitHub Actions 워크플로 구성, 트리거, 품질 게이트
- **[배포 가이드](배포-가이드)** — 배포 정책, 롤백 정책, 환경별 배포 절차
- **[장애 시나리오](장애-시나리오)** — 장애 유형별 대응, 백업/복구
- **[성능 테스트](성능-테스트)** — 퍼포먼스 테스트 시나리오와 개선 결과
- **[트러블슈팅](트러블슈팅)** — 해결한 문제 기록
- **[회의록](회의록)** — 회의록 이슈 모음
