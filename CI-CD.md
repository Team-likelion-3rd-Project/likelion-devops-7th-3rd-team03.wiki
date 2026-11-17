# CI/CD

GitHub Actions 워크플로 구성과 각 워크플로가 **언제, 무엇을 검사하고, 어디까지 하는지**를 정리합니다. 배포 이후의 카나리·롤백·릴리스 절차는 [배포 가이드](배포-가이드)에, 이 구조를 고른 이유는 [ADR](ADR)에 있습니다.

![Snipy CI/CD · GitOps 파이프라인](images/diagrams/cicd.drawio.png)

## 1. 원칙

| 원칙 | 내용 | 근거 |
|---|---|---|
| CI는 Git까지만 | Actions는 테스트·빌드·이미지 push·태그 커밋까지만 하고, 클러스터 반영은 Argo CD가 Git을 읽어 수행 | [ADR-005](ADR#adr-005-push가-아닌-pull-방식-gitops-argo-cd) |
| 이미지는 한 번만 빌드 | `develop`에서 만든 SHA 태그 이미지를 dev 검증 후 prod에 그대로 사용 | [ADR-006](ADR#adr-006-한-번-빌드한-이미지를-dev에서-prod로-승격) |
| 머지 전에 막는다 | 테스트·lint·시크릿 검사·overlay 렌더·Terraform plan을 PR 단계에서 실행 | — |
| 장기 자격증명 없음 | AWS는 GitHub OIDC로 역할을 받고, 태그 커밋은 GitHub App 토큰을 실행마다 발급 | #119, #157 |

## 2. 브랜치와 환경

| 브랜치 | 역할 | 연결된 환경 |
|---|---|---|
| `feature/*`, `fix/*` … | 작업 브랜치 → `develop`으로 PR | — |
| `develop` (기본, 보호) | 통합 브랜치. 머지되면 이미지 빌드 + dev 배포 | 온프렘 Argo CD (dev) |
| `main` (보호) | 릴리스 브랜치. `develop → main` 릴리스 PR 머지가 곧 prod 배포 | AWS Argo CD (prod), S3·CloudFront, Terraform |

```
feature/#12-xxx ──PR──▶ develop ──(이미지 빌드·태그 커밋)──▶ dev 클러스터
                           │
                           └──릴리스 PR──▶ main ──▶ prod (EKS · S3/CloudFront · Terraform apply)
```

## 3. 워크플로 한눈에 보기

| 워크플로 | 파일 | PR | develop push | main push | 수동 | 하는 일 |
|---|---|:-:|:-:|:-:|:-:|---|
| Management Service CI | `management-ci.yml` | ✅ | ✅ | ✅ | | 백엔드 테스트 (MySQL·Redis 서비스 컨테이너) |
| Redirect Service CI | `redirect-ci.yml` | ✅ | ✅ | ✅ | | 백엔드 테스트 |
| Frontend CI | `frontend-ci.yml` | ✅ | ✅ | ✅ 배포 | ✅ | lint·format·test·build, main이면 S3 배포 |
| Onprem Backend Images | `onprem-backend-ci.yml` | | ✅ | | ✅ | 백엔드 이미지 3종 빌드·스캔·push, overlay 태그 커밋 |
| Onprem Frontend Image | `onprem-frontend-ci.yml` | | ✅ | | ✅ | dev용 프론트 이미지 빌드·스캔·push, 태그 커밋 |
| K8s Render | `k8s-render.yml` | ✅ | | | | dev·prod overlay 렌더 검사 |
| Secret Scan | `secret-scan.yml` | ✅ | ✅ | ✅ | | gitleaks + `.env` 커밋 차단 (**필수 검사**) |
| Terraform (prod) | `terraform.yml` | ✅ plan | | ✅ apply | ✅ | plan 댓글 / 승인 후 apply / destroy |
| Notify Failure | `notify-failure.yml` | | | | ✅ | 위 워크플로 실패 시 Slack 알림 |

> 서비스별 CI와 이미지 워크플로는 `paths` 필터가 있어, 해당 디렉터리를 바꾼 경우에만 실행됩니다. 모든 PR에서 반드시 도는 검사는 Secret Scan뿐이라 이것만 브랜치 보호의 필수 검사로 지정합니다.

## 4. PR 단계 (머지 전 품질 게이트)

| 검사 | 트리거 경로 | 실패하면 |
|---|---|---|
| 백엔드 테스트 | `src/management-service/**`, `src/redirect-service/**` | 테스트 결과 리포트를 artifact로 업로드 (실패해도 확인 가능) |
| 프론트 `lint` · `format:check` · `test` · `build` | `src/frontend/**` | 빌드 실패 |
| Overlay 렌더 | `infra/k8s/**` | `kubectl kustomize` 실패 → Argo CD가 sync하지 못할 변경을 머지 전에 차단 |
| Terraform `fmt` · `validate` · `plan` | `infra/terraform/**` | plan 결과를 PR 댓글로 남김 (읽기 전용 역할, `-refresh=false -lock=false`) |
| Secret Scan | 전체 | `.env` 파일 커밋 또는 gitleaks 탐지 시 머지 불가 |

**백엔드 테스트 환경**: JDK 17 + Gradle 캐시, GitHub Actions 서비스 컨테이너로 `mysql:8.0`·`redis:7`을 띄우고 마이그레이션을 적용한 뒤 `./gradlew test`를 실행합니다. 테스트용 비밀번호·JWT 키는 CI 전용 더미 값입니다.

## 5. develop 머지 → dev 배포

### Onprem Backend Images

`src/management-service`, `src/redirect-service`, `src/db` 변경이 `develop`에 머지되면 실행됩니다.

1. **빌드**: 서비스 3종(`management-service`, `redirect-service`, `db-migration`)을 matrix로 `linux/amd64`·`linux/arm64` 멀티 아키텍처 빌드
2. **스캔**: `.github/scripts/trivy-scan.sh`로 패치가 나온 CRITICAL 취약점이 있으면 push 중단 (`--ignore-unfixed`, 예외는 `.trivyignore`에 사유·재검토일과 함께 기록)
3. **Push**: `ghcr.io/<소유자>/<저장소>-<서비스>:<커밋 SHA>` — 세 이미지가 같은 SHA
4. **Bump overlay tag**: CI 봇(GitHub App) 토큰으로 `overlays/dev`·`overlays/prod`의 백엔드 태그를 새 SHA로 바꿔 `develop`에 커밋 (`[skip ci]`)
5. **배포**: 온프렘 Argo CD가 변경을 감지 → 마이그레이션 Job → Argo Rollouts 카나리 → k6 검증 → 승격 또는 자동 롤백

**동시성 처리**
- 같은 브랜치에 연속 머지되면 앞선 빌드는 취소(`concurrency.cancel-in-progress`)하고 마지막 것만 올립니다.
- 태그 커밋 push가 다른 태그 커밋과 겹쳐 거부되면 최신 `develop`을 다시 받아 처음부터 다시 바꿉니다 (rebase 없음 → 충돌 없음).
- 이 실행보다 새로운 백엔드 변경이 이미 `develop`에 있으면 태그 커밋을 건너뜁니다. 늦게 끝난 실행이나 예전 실행의 Re-run이 최신 태그를 옛 SHA로 덮어쓰는 것을 막습니다.

### Onprem Frontend Image

`src/frontend` 변경이 `develop`에 머지되면 dev용 Nginx 이미지(`<저장소>-frontend:<SHA>`)를 같은 방식(멀티 아키텍처 · Trivy · 봇 태그 커밋)으로 올리고 `overlays/dev`의 프론트 태그만 바꿉니다.

## 6. main 머지 → prod 배포

릴리스 PR(`develop → main`)을 머지하면 아래가 동시에 진행됩니다.

| 대상 | 경로 |
|---|---|
| 백엔드 | 이미지는 새로 만들지 않음. `overlays/prod`에 이미 커밋된 SHA를 AWS Argo CD가 `main`에서 읽어 EKS에 카나리 배포 |
| 프론트엔드 | `frontend-ci.yml`의 deploy job이 빌드 결과를 S3에 업로드하고 CloudFront 캐시 무효화 |
| 인프라 | `infra/terraform` 변경이 있으면 `terraform.yml`이 plan → 승인 → apply |

### Frontend CI

- PR·`develop` push: 빌드까지만 확인합니다.
- `main` push: 빌드 후 GitHub OIDC로 AWS 역할을 받아 S3에 업로드합니다. CloudFront 배포 ID는 apply마다 바뀌므로 Variable로 두지 않고 `PROD_APP_URL` 호스트(별칭)로 찾습니다.
- Terraform apply 직후에도 `workflow_call`로 호출됩니다. 새 prod를 만드는 날 main push 시점에는 S3·CloudFront가 아직 없어 배포가 실패했던 문제(#276, #278)를 이렇게 해결했습니다.
- 빌드 시 주입하는 값(소셜 로그인 Client ID, API 주소 등)은 공개되어도 되는 값만 저장소 Variables로 관리합니다.

### Terraform (prod)

| 이벤트 | 동작 | 환경 / 승인 |
|---|---|---|
| PR | `fmt`·`validate`·`plan` → PR 댓글 | 읽기 전용 역할 |
| `main` push | `plan` → `apply` → 프론트 배포 | `production-plan`(승인 없음) → `production`(승인자 지정) |
| 수동 실행 | `plan` / `apply` / `destroy` × 사양(`test-lite`·`prod`) × Argo CD 브랜치(`main`·`develop`) | 동일 |

- **승인한 plan만 적용**: plan job이 변경 내용을 실행 요약(Summary)에 남기면 승인자가 보고 승인합니다. apply job은 plan을 다시 만들어 바뀌는 리소스·동작이 승인한 것과 같은지 비교하고, 다르면 적용하지 않습니다. 공개 저장소라 민감 값이 들어 있는 plan 파일은 artifact로 넘기지 않습니다.
- **destroy**: Argo CD 앱 → 쿠버네티스 리소스 → `monitoring` 네임스페이스(EBS PVC) 순서로 지우고 ALB 삭제를 기다린 뒤 Terraform destroy를 적용합니다 (Argo CD 앱을 먼저 지워야 리소스를 지우는 동안 다시 생성되지 않습니다).
- `develop`을 Argo CD 브랜치로 고르면 릴리스 전에 prod 인프라에서 develop 버전을 미리 검증할 수 있습니다.

## 7. 알림

`notify-failure.yml`이 `workflow_run` 이벤트로 아래 워크플로의 결과를 보고, `develop`·`main`에서 `failure`·`timed_out`이면 Slack으로 보냅니다 (#291).

| 실패한 워크플로 | 채널 |
|---|---|
| Onprem Backend Images, Onprem Frontend Image | dev (`SLACK_WEBHOOK_URL`) |
| Terraform (prod) — 브랜치 무관, `main`의 Frontend CI | prod (`SLACK_WEBHOOK_URL_PROD`), 메시지 앞에 `[prod]` |

웹훅은 저장소 Secret으로만 둡니다. 없으면 알림을 건너뛰고 경고만 남깁니다. 수동 실행(`Run workflow`)으로 채널별 시험 알림을 보낼 수 있습니다. Argo CD 동기화·배치·Alertmanager 알림은 클러스터 쪽에서 따로 보냅니다 → [배포 가이드 7장](배포-가이드#7-알림과-확인).

## 8. 설정 값 위치

| 종류 | 위치 | 예 |
|---|---|---|
| 공개 가능한 설정 | Actions **Variables** | `PROD_APP_URL`, `PROD_API_BASE_URL`, `PROD_FRONTEND_S3_BUCKET`, `AWS_CI_ROLE_ARN`, `TF_PLAN_ROLE_ARN`, `TF_APPLY_ROLE_ARN`, 소셜 로그인 Client ID |
| 비밀 값 | Actions **Secrets** | Slack 웹훅, CI 봇(GitHub App) 키 |
| 배포 환경 | Actions **Environments** | `production-plan`(승인 없음), `production`(승인자 지정), 둘 다 `main`·`develop`만 배포 가능 |
| 앱 시크릿 | 클러스터 | dev: Sealed Secrets / prod: Secrets Manager + ESO ([ADR-008](ADR#adr-008-시크릿은-git에-평문으로-두지-않는다)) |

## 9. 자주 겪은 문제

| 증상 | 원인과 해결 |
|---|---|
| 릴리스 PR을 머지했는데 main 워크플로가 하나도 안 돈다 | squash 머지 기본 본문에 봇 커밋의 `[skip ci]`가 포함됨 → 머지할 때 커밋 본문을 비웁니다. |
| 릴리스 PR에 예전 변경까지 diff로 잡히고 충돌 | squash 머지만 허용해 develop·main 이력이 끊김 → 릴리스 브랜치에서 `merge -s ours`로 main 이력을 먼저 연결 (#287) |
| Trivy에 막혀 이미지가 안 올라간다 | 표의 FixedVersion으로 의존성을 올리고, 당장 불가하면 `.trivyignore`에 CVE·사유·재검토일 기록 |
| GHCR push가 403 | 패키지의 *Manage Actions access*에 이 저장소가 Write로 등록되어 있는지 확인 |
| K8s Render가 필수 검사 목록에 없다 | `paths` 필터 때문에 infra/k8s를 안 건드린 PR에선 보고되지 않아 필수로 지정하지 않았습니다 (의도된 동작). |
| Terraform apply가 "plan이 다르다"며 멈춘다 | 승인 대기 중 코드나 자원이 바뀜 → 워크플로를 다시 실행해 새 plan을 승인합니다. |

더 많은 사례는 [트러블슈팅](트러블슈팅)과 [배포 가이드 8장](배포-가이드#8-자주-겪은-문제)에 있습니다.

<!-- page-nav:start (자동 생성: 순서는 _Sidebar 기준) -->

---

<table><tr>
<td width="260" align="left"><sub>⬅ 이전</sub><br><a href="API-Specification"><b>API Specification</b></a></td>
<td width="260" align="center"><sub>바로가기</sub><br><a href="#"><b>⬆ 맨 위로</b></a> · <a href="Home"><b>🏠 Home</b></a></td>
<td width="260" align="right"><sub>다음 ➡</sub><br><a href="배포-가이드"><b>배포 가이드</b></a></td>
</tr></table>

<!-- page-nav:end -->
