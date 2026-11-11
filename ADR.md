# ADR (Architecture Decision Records)

Snipy를 만들면서 내린 주요 설계 결정을 기록합니다. 각 결정은 **맥락 → 결정 → 검토한 대안 → 결과(얻은 것·감수한 것)** 순서로 적고, 근거가 된 이슈 번호를 남깁니다. 구조 전체는 [System Architecture](System-Architecture)에, 배포 절차는 [배포 가이드](배포-가이드)에 있습니다.

## 목록

| No. | 결정 | 영역 | 상태 | 근거 |
|---|---|---|---|---|
| [ADR-001](#adr-001-리다이렉트와-관리-기능을-별도-서비스로-분리) | 리다이렉트와 관리 기능을 별도 서비스로 분리 | 애플리케이션 | 채택 | — |
| [ADR-002](#adr-002-클릭은-원본-로그로-적재하고-db에는-집계-결과만-저장) | 클릭은 원본 로그로 적재하고 DB에는 집계 결과만 저장 | 데이터 | 채택 | #14 |
| [ADR-003](#adr-003-온프렘-수집-스택은-fluent-bit--seaweedfs--duckdb) | 온프렘 수집 스택은 Fluent Bit + SeaweedFS + DuckDB | 데이터 | 채택 | #17 |
| [ADR-004](#adr-004-배포-설정은-kustomize-baseoverlay로-관리) | 배포 설정은 Kustomize base/overlay로 관리 | 배포 설정 | 채택 | #229 |
| [ADR-005](#adr-005-push가-아닌-pull-방식-gitops-argo-cd) | Push가 아닌 Pull 방식 GitOps (Argo CD) | CI/CD | 채택 | #76, #151 |
| [ADR-006](#adr-006-한-번-빌드한-이미지를-dev에서-prod로-승격) | 한 번 빌드한 이미지를 dev에서 prod로 승격 | CI/CD | 채택 | #105, #116, #119 |
| [ADR-007](#adr-007-argo-rollouts-카나리--k6-자동-롤백) | Argo Rollouts 카나리 + k6 자동 롤백 | CI/CD | 채택 | #109, #110 |
| [ADR-008](#adr-008-시크릿은-git에-평문으로-두지-않는다) | 시크릿은 Git에 평문으로 두지 않는다 | 보안 | 채택 | #156 |
| [ADR-009](#adr-009-terraform은-github-actions에서-plan-승인-apply로-실행) | Terraform은 GitHub Actions에서 plan → 승인 → apply로 실행 | 인프라 | 채택 | #157 |
| [ADR-010](#adr-010-dev-단축-url은-별도-nodeport로-수신) | dev 단축 URL은 별도 NodePort로 수신 | 네트워크 | 채택 | #70 |

> **새 ADR 추가 방법**: 아래 [템플릿](#템플릿)을 복사해 번호를 이어 붙이고 목록 표에 한 줄 추가합니다. 결정을 뒤집을 때는 기존 ADR을 지우지 않고 상태를 `대체됨(ADR-0XX)`으로 바꿉니다.

---

## ADR-001. 리다이렉트와 관리 기능을 별도 서비스로 분리

**맥락**
- 리다이렉트는 불특정 다수가 호출하고, 링크가 퍼지는 순간 트래픽이 급증했다 빠지는 스파이크성입니다. 지연되면 방문자가 이탈해 곧 마케팅 손실이 됩니다.
- 대시보드(로그인·링크 관리·통계)는 사용자가 정해져 있어 트래픽이 일정하고, 통계는 다음 날 확정되어도 됩니다.

**결정**
- `redirect-service`와 `management-service`를 별도 애플리케이션·배포 단위로 나누고, 각자 HPA로 확장합니다 (prod: redirect 2~6개, management 2~4개).
- 리다이렉트는 p99 150ms를 목표로, 원본 URL은 Redis에 캐시하고 클릭 기록은 302 응답 이후 비동기로 처리합니다.

**검토한 대안**
- 단일 애플리케이션: 배포·운영은 단순하지만, 클릭 급증 시 대시보드까지 함께 느려지고 무거운 통계 조회가 리다이렉트를 지연시킵니다.

**결과**
- 👍 한쪽 부하·장애가 다른 쪽에 번지지 않고, 필요한 쪽만 확장합니다.
- 👎 이미지·배포 대상이 늘어 CI와 매니페스트 관리 비용이 커졌습니다 → [ADR-006](#adr-006-한-번-빌드한-이미지를-dev에서-prod로-승격)에서 이미지 태그를 하나로 묶어 완화했습니다.

---

## ADR-002. 클릭은 원본 로그로 적재하고 DB에는 집계 결과만 저장

**맥락**
- 하루 약 200만 클릭을 가정하면 평상시 초당 23건, 바이럴 구간 초당 800건의 쓰기가 리다이렉트와 같은 DB로 몰리고, 한 달 약 30GB가 쌓입니다.
- 대시보드가 실제로 조회하는 것은 링크별·날짜별 집계 데이터입니다.

**결정**
- 클릭 이벤트는 오브젝트 스토리지(prod S3, dev SeaweedFS)에 날짜 파티션으로 원본 적재하고, 배치(prod Athena, dev DuckDB)가 집계한 결과만 DB에 upsert합니다.
- 일별 배치(KST 02:00)가 전날 통계를 확정하고, prod는 매시 30분 시간 단위 배치로 오늘 분포를 미리 보여줍니다.
- 전송·집계 경로는 추상화해 설정값 하나로 환경을 전환합니다 (#14).

**검토한 대안**
- 클릭마다 DB INSERT 후 DB에서 집계: 구현은 가장 단순하지만 쓰기·저장·집계 부하가 모두 운영 DB에 집중됩니다.

**결과**
- 👍 DB에서 클릭 쓰기와 대용량 집계 쿼리가 빠지고, 원본이 남아 있어 배치를 다시 돌리면 복구됩니다 (upsert라 재실행해도 중복 없음).
- 👎 통계가 실시간이 아닙니다 ("오늘 클릭 수"는 잠정값). 전송 경로가 하나 늘어, 바이럴 800 TPS에서 Firehose 전송 대기열 포화로 클릭 30.8%가 유실되는 문제가 생겼습니다 (#263). 배치 전송으로 수정한 뒤 같은 조건의 재측정에서 유실은 0%였습니다 (#302).

---

## ADR-003. 온프렘 수집 스택은 Fluent Bit + SeaweedFS + DuckDB

**맥락**
- dev는 AWS 관리형 서비스(Firehose·S3·Athena)를 쓸 수 없지만, 애플리케이션 코드와 데이터 경로는 prod와 같아야 검증 의미가 있습니다.
- 그래서 prod 구성요소마다 **S3·Athena와 호환되는 오픈소스**를 골라 1:1로 대응시키는 것을 기준으로 삼았습니다.

**결정**

| 역할 | dev | prod | 고른 이유 |
|---|---|---|---|
| 이벤트 전송 | Fluent Bit 사이드카 | Kinesis Firehose | 클릭 로그 파일을 수집해 S3 API로 적재 |
| 원본 적재 | SeaweedFS | S3 | S3 API 호환 → prod와 같은 날짜 파티션 경로 사용 (#17) |
| 집계 | DuckDB | Athena | `httpfs`로 S3 API 저장소를 직접 읽고, Athena SQL을 이식해 같은 집계 수행 (#18) |

**검토한 대안**
- MinIO: 처음에는 S3 호환 저장소로 MinIO를 쓰려 했으나, 커뮤니티 버전이 종료(2026.04 저장소 archive, Docker 이미지 삭제)되어 SeaweedFS로 대체했습니다 (#17).

**결과**
- 👍 같은 코드가 설정값(`CLICK_EVENT_SINK`, `BATCH_ENGINE`)만 바꿔 두 환경에서 동작합니다 (#14).
- 👎 Athena와 DuckDB의 SQL 방언(테이블 참조·함수·타임존 변환)이 달라 집계 쿼리를 두 벌 유지합니다 (`AthenaQueries`, `DuckDbQueries` 각각 테스트). DuckDB 방문자 수 근사치 문제(#71)처럼 엔진 차이로 생긴 버그도 따로 잡아야 했습니다.

---

## ADR-004. 배포 설정은 Kustomize base/overlay로 관리

**맥락**
- dev와 prod는 같은 애플리케이션을 쓰지만 데이터 계층(클러스터 내 MySQL·Redis vs RDS·ElastiCache), 진입점, 시크릿 관리 방식이 크게 다릅니다.

**결정**
- `infra/k8s/base`에 공통 설정, `overlays/dev`·`overlays/prod`에 환경별 차이, `components/aws`·`components/monitoring`에 선택 기능을 둡니다.
- PR에서 `k8s-render.yml`이 두 overlay가 렌더되는지 검사해, Argo CD가 sync하지 못하는 변경을 머지 전에 막습니다.

**검토한 대안**
- Helm 차트 하나로 통합: 두 환경의 차이가 커서 `values` 분기와 템플릿 조건문이 많아져 오히려 읽기 어려워집니다 (#229).

**결과**
- 👍 앱 설정은 base 한 곳만 고치면 두 환경에 반영되고, 렌더 결과가 평범한 YAML이라 diff 리뷰가 쉽습니다.
- 👎 패키지 버전 관리·의존 차트 같은 Helm 기능은 쓸 수 없습니다 (외부 차트는 Argo CD Application에서 따로 설치).

---

## ADR-005. Push가 아닌 Pull 방식 GitOps (Argo CD)

**맥락**
- GitHub Actions가 클러스터에 직접 `kubectl apply` 하려면 온프렘은 내부망에 self-hosted 러너가 필요합니다.
- 저장소는 누구나 PR을 열 수 있는 공개 저장소이고, 온프렘 클러스터는 팀원 PC마다 사설 NAT 안에 있습니다.

**결정**
- CI는 이미지 빌드와 Git의 이미지 태그 커밋까지만 담당합니다.
- 각 클러스터 안의 Argo CD가 Git을 주기적으로(3분) 읽어 동기화합니다. dev는 `develop`, prod는 `main` 브랜치를 바라봅니다.

**검토한 대안**
- Actions가 직접 배포 (Push 방식): PR 코드가 내부망 러너에서 실행될 위험, PC마다 러너 필요, kubeconfig를 GitHub에 저장해야 하는 문제가 있었습니다.

**결과**
- 👍 클러스터 접근 정보가 GitHub에 없고, 누가 언제 무엇을 배포했는지 Git 이력이 곧 배포 이력입니다. 롤백도 `git revert` 한 번입니다.
- 👎 커밋 후 반영까지 3분 7초~5분 21초가 걸립니다 (급하면 `refresh=hard`). Argo CD UI의 롤백은 Git과 drift를 만들어 사용하지 않는 규칙이 필요합니다.

---

## ADR-006. 한 번 빌드한 이미지를 dev에서 prod로 승격

**맥락**
- 환경마다 따로 빌드하면 dev에서 검증한 바이너리와 prod에 나가는 바이너리가 달라질 수 있습니다.

**결정**
- 백엔드 이미지 3개(`management-service`, `redirect-service`, `db-migration`)를 `develop` 머지 시 **같은 커밋 SHA 태그**로 GHCR에 한 번만 올립니다.
- CI 봇(GitHub App)이 `overlays/dev`와 `overlays/prod`의 태그를 같이 바꿔 커밋하고, prod는 릴리스 PR(`develop → main`) 머지로 그 태그를 받습니다.
- amd64·arm64 멀티 아키텍처로 빌드하고 (#116), push 전에 Trivy로 패치 가능한 CRITICAL 취약점을 검사합니다 (#95, #189).

**검토한 대안**
- `latest` 같은 가변 태그: 어떤 코드가 배포됐는지 추적할 수 없고 롤백 대상이 모호합니다.
- prod용 별도 빌드: 같은 코드라도 의존성·베이스 이미지가 달라질 수 있습니다.

**결과**
- 👍 dev에서 확인한 이미지가 그대로 prod로 가고, `/actuator/info`의 커밋 SHA로 배포 버전을 바로 확인합니다.
- 👎 보호 브랜치에 태그를 커밋하려고 봇 계정에 우회 권한을 줘야 했습니다 (#119). 동시 머지 시 옛 SHA가 최신 태그를 덮어쓰지 않도록 Bump 단계에 별도 검사를 넣었습니다.
- prod 프론트엔드는 이미지가 아닌 정적 파일(S3 + CloudFront)이라 이 규칙의 예외입니다 → [CI/CD](CI-CD#frontend-ci).

---

## ADR-007. Argo Rollouts 카나리 + k6 자동 롤백

**맥락**
- 롤링 업데이트로 무중단 교체는 확인했지만 (#109), 결함 있는 버전이 전체에 배포되는 것 자체는 막지 못합니다.

**결정**
- Argo Rollouts로 새 버전을 일부 파드에 먼저 배포 → 1분 워밍업 → k6로 2분간 초당 10건 요청 → 에러율 1% 미만·p95 150ms 미만이면 승격, 아니면 자동 롤백 (#110).
- dev와 prod가 같은 기준을 씁니다 (#303, #304).

**검토한 대안**
- 롤링 업데이트만 사용: 단순하지만 결함 버전이 그대로 전체에 퍼집니다.

**결과**
- 👍 일부러 에러를 내는 버전(에러율 48%)을 서비스 중단 없이 자동 롤백했습니다.
- 👎 워밍업 없이 시작한 첫 시도에서 JVM 콜드 스타트로 p95 2.84초가 나와 정상 버전이 롤백됐습니다 → 1분 워밍업 추가. dev 단축 URL은 ingress를 거치지 않아 가중치 분배 대신 파드 수 비율(50%)로 나눕니다 ([ADR-010](#adr-010-dev-단축-url은-별도-nodeport로-수신)).

---

## ADR-008. 시크릿은 Git에 평문으로 두지 않는다

**맥락**
- 공개 저장소이고, GitOps 특성상 클러스터 상태가 전부 Git에 있어야 합니다.

**결정**

| 환경 | 방식 |
|---|---|
| dev | Sealed Secrets — 클러스터 공개키로 암호화한 `SealedSecret`만 Git에 저장 |
| prod | AWS Secrets Manager + External Secrets Operator — Git과 Terraform state 어디에도 값 없음 (#156) |
| CI | gitleaks + `.env` 커밋 차단을 모든 PR·push에서 실행하는 필수 검사로 지정 |

**검토한 대안**
- Terraform 변수로 시크릿 전달: state 파일에 평문이 남습니다 (#156에서 bootstrap으로 이동).

**결과**
- 👍 저장소가 공개되어도 시크릿이 노출되지 않습니다.
- 👎 환경마다 시크릿 관리 도구가 달라, 키를 추가할 때 두 경로를 모두 고쳐야 합니다.

---

## ADR-009. Terraform은 GitHub Actions에서 plan → 승인 → apply로 실행

**맥락**
- 로컬에서 apply하면 누가 무엇을 바꿨는지 남지 않고, 팀원마다 AWS 자격증명이 필요합니다.
- 공개 저장소라 plan 파일(민감 값이 평문 포함)을 artifact로 넘길 수 없습니다.

**결정** (`terraform.yml`, #157)
- PR: 읽기 전용 역할로 `fmt`·`validate`·`plan` 결과를 PR 댓글로 남깁니다.
- `main` push: `plan` → `production` 환경 승인 → apply job이 **plan을 다시 만들어 승인한 plan과 바뀌는 리소스·동작이 같은지 비교**하고, 다르면 적용하지 않습니다.
- AWS 인증은 GitHub OIDC로 역할을 받아 장기 키를 저장하지 않습니다. state 버킷·역할·OAuth 시크릿은 bootstrap으로 계정당 한 번 로컬에서 만듭니다.
- 수동 실행으로 `plan/apply/destroy`, 사양(`test-lite`/`prod`), Argo CD 브랜치(`main`/`develop`)를 고를 수 있습니다.

**검토한 대안**
- plan 파일을 artifact로 전달: 민감 값이 공개 저장소의 artifact에 남습니다.

**결과**
- 👍 인프라 변경이 PR 리뷰와 승인 기록으로 남고, 승인 후 바뀐 plan이 몰래 적용되지 않습니다.
- 👎 승인 대기 중 코드나 자원이 바뀌면 apply가 거부되어 워크플로를 다시 돌려야 합니다.

---

## ADR-010. dev 단축 URL은 별도 NodePort로 수신

**맥락**
- dev에는 도메인이 없어 prod처럼 `app.snipy.life`(화면)와 `snipy.life`(단축 URL)를 호스트로 구분할 수 없습니다.
- 화면 경로(`/login`)와 단축 URL(`/abc123`)이 모두 루트 경로라 경로로도 구분되지 않습니다.

**결정**
- 단축 URL은 NodePort 30081로 받고, 화면과 API만 ingress-nginx를 거칩니다.

**결과**
- 👍 도메인 없이 두 트래픽을 확실히 분리합니다.
- 👎 카나리가 ingress 가중치를 못 써 파드 수 비율로 트래픽을 나눕니다. 구글 OAuth가 IP 콜백을 허용하지 않아 SSH 터널(`localhost:3000`)로 로그인합니다.

---

## 템플릿

```markdown
## ADR-0XX. <결정 한 줄>

**상태**: 제안 / 채택 / 대체됨(ADR-0YY)  ·  **근거**: #이슈

**맥락**
- 어떤 문제·제약이 있었는가

**결정**
- 무엇을 하기로 했는가

**검토한 대안**
- 대안과 버린 이유

**결과**
- 👍 얻은 것
- 👎 감수한 것 / 후속 작업
```
