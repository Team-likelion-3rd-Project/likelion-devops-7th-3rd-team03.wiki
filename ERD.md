# ERD

## 데이터베이스 구성
- **MySQL (RDS)**: 영구 데이터 저장 (사용자, 리프레시 토큰, 워크스페이스·멤버, 단축 링크, 일별/차원별 통계 집계 결과)
- **Redis**: 임시 데이터 및 캐시 (가입 대기 세션 `signupToken`, 슬러그→원본 URL 캐시, 실시간 클릭/UV 카운터)
- **S3 + AWS Glue + Athena**: 클릭 원본 로그(`click_events`) 수집·보관 및 일 단위 배치 집계

---

## ERD (개념)

```mermaid
erDiagram
    users ||--o{ refresh_tokens : "발급"
    users ||--o{ workspace_members : "소속"
    workspaces ||--o{ workspace_members : "멤버"
    users |o--o| workspaces : "개인 워크스페이스"
    workspaces ||--o{ links : "소유"
    users ||--o{ links : "생성"
    links ||--o{ link_daily_stats : "집계"
    links ||--o{ link_daily_dimension_stats : "집계"

    users {
        BIGINT id PK
        VARCHAR user_id UK
        VARCHAR provider UK
        VARCHAR social_id UK
        VARCHAR nickname
        VARCHAR profile_image_url
        VARCHAR email
        VARCHAR status
        DATETIME created_at
        DATETIME updated_at
    }
    refresh_tokens {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR token_hash UK
        DATETIME expires_at
        DATETIME created_at
    }
    workspaces {
        BIGINT id PK
        VARCHAR workspace_id UK
        VARCHAR name
        BOOLEAN is_personal
        BIGINT personal_owner_id FK
        VARCHAR invite_code UK
        VARCHAR status
        DATETIME created_at
        DATETIME updated_at
    }
    workspace_members {
        BIGINT id PK
        BIGINT workspace_id FK
        BIGINT user_id FK
        VARCHAR role
        DATETIME joined_at
    }
    links {
        BIGINT id PK
        VARCHAR link_id UK
        BIGINT user_id FK
        BIGINT workspace_id FK
        VARCHAR slug UK
        VARCHAR title
        VARCHAR original_url
        BOOLEAN is_visible
        DATETIME expires_at
        DATETIME created_at
        DATETIME updated_at
    }
    link_daily_stats {
        BIGINT id PK
        BIGINT link_id FK
        DATE stat_date
        INT click_count
        INT visitor_count
    }
    link_daily_dimension_stats {
        BIGINT id PK
        BIGINT link_id FK
        DATE stat_date
        VARCHAR dimension_type
        VARCHAR dimension_value
        INT click_count
    }
```

> 클릭 원본 로그(구 `click_events`)는 `V5` 마이그레이션에서 MySQL 테이블이 제거되었으며, Data Firehose를 통해 S3에 적재된 후 Athena 배치로 집계됩니다.

---

## 테이블: `users`
다중 소셜 로그인(Kakao, Google, Naver) 기반의 사용자 기본 정보를 관리하는 테이블

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT (내부 식별자, 조인용) |
| `user_id` | VARCHAR(36) | NOT NULL, UNIQUE (`uk_users_user_id`, 외부 노출용 UUID) |
| `provider` | VARCHAR(20) | NOT NULL, 복합 UNIQUE (`KAKAO`, `GOOGLE`, `NAVER`) |
| `social_id` | VARCHAR(255) | NOT NULL, 복합 UNIQUE (`uk_users_provider_social_id`) |
| `nickname` | VARCHAR(50) | NOT NULL (중복 허용) |
| `profile_image_url` | VARCHAR(500) | NULL (소셜 제공 프로필 이미지 URL) |
| `email` | VARCHAR(100) | NOT NULL (중복 허용, 계정 병합용으로 사용하지 않음) |
| `status` | VARCHAR(20) | NOT NULL, DEFAULT `'ACTIVE'` (`ACTIVE`, `WITHDRAWN`) |
| `created_at` | DATETIME | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` (가입 일시) |
| `updated_at` | DATETIME | NOT NULL, DEFAULT `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` |

**인덱스 및 DDL**
```sql
CREATE TABLE users (
    id                BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '내부 식별자 (조인용)',
    user_id           VARCHAR(36)  NOT NULL COMMENT '외부 노출용 사용자 식별자 (UUID)',
    provider          VARCHAR(20)  NOT NULL COMMENT '소셜 로그인 제공자 (KAKAO/GOOGLE/NAVER)',
    social_id         VARCHAR(255) NOT NULL COMMENT 'provider 내에서 유일한 소셜 회원 식별자',
    nickname          VARCHAR(50)  NOT NULL COMMENT '닉네임 (중복 허용)',
    profile_image_url VARCHAR(500) NULL COMMENT '프로필 이미지 URL (소셜 제공 값, 선택)',
    email             VARCHAR(100) NOT NULL COMMENT '이메일 (중복 허용, 계정 병합에 사용하지 않음)',
    status            VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE' COMMENT '계정 상태 (ACTIVE/WITHDRAWN)',
    created_at        DATETIME     DEFAULT CURRENT_TIMESTAMP COMMENT '가입(최초 로그인) 일시',
    updated_at        DATETIME     DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '정보 수정 일시',

    CONSTRAINT uk_users_user_id UNIQUE (user_id),
    CONSTRAINT uk_users_provider_social_id UNIQUE (provider, social_id)
) COMMENT '사용자 기본 정보 테이블';

CREATE INDEX idx_users_created_at ON users(created_at);
```
> **설계 노트 (탈퇴)**:
> - 탈퇴하면 행을 지우지 않고 `status`를 `WITHDRAWN`으로 바꾼 뒤 개인정보를 파기합니다. 닉네임은 `탈퇴한 사용자`, 이메일은 빈 문자열, 프로필 이미지는 NULL로 바꿉니다.
> - `social_id`는 `withdrawn:{user_id}`로 바꿉니다. `(provider, social_id)` 유니크 제약을 비워, 같은 소셜 계정으로 다시 가입할 수 있게 하기 위해서입니다.
> - 링크는 워크스페이스가 소유하므로 탈퇴해도 공유 워크스페이스의 링크와 통계는 남습니다. 탈퇴자의 개인 워크스페이스는 `DELETED`가 됩니다.

---

## 테이블: `refresh_tokens`
JWT 토큰 재발급(Rotate) 및 로그아웃 폐기 관리를 위한 리프레시 토큰 저장 테이블

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT (내부 식별자) |
| `user_id` | BIGINT | NOT NULL, FK (`users.id` 참조) |
| `token_hash` | VARCHAR(255) | NOT NULL, UNIQUE (`uk_refresh_tokens_token_hash`, SHA-256 해시) |
| `expires_at` | DATETIME | NOT NULL (토큰 만료 일시, 14일) |
| `created_at` | DATETIME | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` (발급 일시) |

**인덱스 및 DDL**
```sql
CREATE TABLE refresh_tokens (
    id         BIGINT       AUTO_INCREMENT PRIMARY KEY COMMENT '내부 식별자',
    user_id    BIGINT       NOT NULL COMMENT '토큰 소유자 사용자 ID (users.id, 내부 FK)',
    token_hash VARCHAR(255) NOT NULL COMMENT '리프레시 토큰 해시값 (원본 토큰은 저장하지 않음)',
    expires_at DATETIME     NOT NULL COMMENT '토큰 만료 일시',
    created_at DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '토큰 발급 일시',

    FOREIGN KEY (user_id) REFERENCES users(id),
    CONSTRAINT uk_refresh_tokens_token_hash UNIQUE (token_hash)
) ENGINE=InnoDB COMMENT '리프레시 토큰 저장 테이블';

CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens (user_id);
```
> **설계 노트 (DB 저장 배경)**:
> - **로그아웃 및 강제 만료 통제**: 무상태 JWT와 달리 DB 레코드 삭제로 즉시 무효화가 가능합니다.
> - **토큰 탈취 방지 (Rotation)**: 재발급 시 기존 레코드를 폐기하고 신규 토큰을 발급하는 원자적 트랜잭션을 보장합니다.
> - **보안**: 원본 토큰 대신 SHA-256 해시값만 저장하여 DB 유출 시에도 안전합니다.

---

## 테이블: `workspaces`
링크를 소유하는 팀 단위입니다. 가입하면 개인 워크스페이스가 자동으로 생기고, 누구나 공유 워크스페이스를 만들어 팀원을 초대할 수 있습니다.

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT (내부 식별자, 조인용) |
| `workspace_id` | VARCHAR(36) | NOT NULL, UNIQUE (`uk_workspaces_workspace_id`, 외부 노출용 UUID) |
| `name` | VARCHAR(50) | NOT NULL (워크스페이스 이름) |
| `is_personal` | BOOLEAN | NOT NULL, DEFAULT `FALSE` (개인 워크스페이스 여부. 삭제·나가기 불가) |
| `personal_owner_id` | BIGINT | NULL, UNIQUE, FK (`users.id`). 개인 워크스페이스의 주인, 공유 워크스페이스는 NULL |
| `invite_code` | VARCHAR(16) | NULL, UNIQUE, `ascii_bin`. 처음 조회할 때 앱이 발급하고, 재발급하면 이전 코드는 무효 |
| `status` | VARCHAR(20) | NOT NULL, DEFAULT `'ACTIVE'` (`ACTIVE`, `DELETED`) |
| `created_at` | DATETIME | DEFAULT `CURRENT_TIMESTAMP` (생성 일시) |
| `updated_at` | DATETIME | DEFAULT `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` |

**인덱스 및 DDL**
```sql
CREATE TABLE workspaces (
    id                BIGINT       AUTO_INCREMENT PRIMARY KEY COMMENT '내부 식별자 (조인용)',
    workspace_id      VARCHAR(36)  NOT NULL COMMENT '외부 노출용 워크스페이스 식별자 (UUID)',
    name              VARCHAR(50)  NOT NULL COMMENT '워크스페이스 이름',
    is_personal       BOOLEAN      NOT NULL DEFAULT FALSE COMMENT '개인 워크스페이스 여부 (가입 시 자동 생성, 삭제·나가기 불가)',
    personal_owner_id BIGINT       NULL COMMENT '개인 워크스페이스의 주인 (users.id). 공유 워크스페이스는 NULL',
    invite_code       VARCHAR(16)  CHARACTER SET ascii COLLATE ascii_bin NULL COMMENT '초대 코드. 처음 조회할 때 앱이 발급하고, 재발급하면 이전 코드는 무효',
    status            VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE' COMMENT '상태 (ACTIVE/DELETED)',
    created_at        DATETIME     DEFAULT CURRENT_TIMESTAMP COMMENT '생성 일시',
    updated_at        DATETIME     DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '수정 일시',

    CONSTRAINT uk_workspaces_workspace_id UNIQUE (workspace_id),
    CONSTRAINT uk_workspaces_personal_owner_id UNIQUE (personal_owner_id),
    CONSTRAINT uk_workspaces_invite_code UNIQUE (invite_code),
    CONSTRAINT fk_workspaces_personal_owner FOREIGN KEY (personal_owner_id) REFERENCES users(id),
    CONSTRAINT chk_workspaces_personal_owner CHECK (
        (is_personal = TRUE AND personal_owner_id IS NOT NULL) OR (is_personal = FALSE AND personal_owner_id IS NULL)
    ),
    CONSTRAINT chk_workspaces_status CHECK (status IN ('ACTIVE', 'DELETED'))
) ENGINE=InnoDB COMMENT '워크스페이스(팀). 링크를 소유한다';
```
> **설계 노트**:
> - **개인 워크스페이스**: `personal_owner_id`의 UNIQUE 제약으로 사용자당 개인 워크스페이스가 하나만 생깁니다. CHECK 제약이 `is_personal`과 `personal_owner_id`가 서로 어긋나지 않게 막습니다.
> - **소프트 삭제**: 워크스페이스를 삭제하면 행을 지우지 않고 `status`를 `DELETED`로 바꿔, 소속 링크의 통계 FK를 보존합니다.

---

## 테이블: `workspace_members`
워크스페이스와 사용자의 소속 관계와 역할을 관리하는 테이블입니다. 역할은 관리자(`ADMIN`)와 멤버(`MEMBER`) 두 가지입니다.

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT (내부 식별자) |
| `workspace_id` | BIGINT | NOT NULL, FK (`workspaces.id`), 복합 UNIQUE |
| `user_id` | BIGINT | NOT NULL, FK (`users.id`), 복합 UNIQUE |
| `role` | VARCHAR(20) | NOT NULL (`ADMIN`, `MEMBER`) |
| `joined_at` | DATETIME | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` (합류 일시) |

**인덱스 및 DDL**
```sql
CREATE TABLE workspace_members (
    id           BIGINT       AUTO_INCREMENT PRIMARY KEY COMMENT '내부 식별자',
    workspace_id BIGINT       NOT NULL COMMENT '소속 워크스페이스 (workspaces.id)',
    user_id      BIGINT       NOT NULL COMMENT '멤버 (users.id)',
    role         VARCHAR(20)  NOT NULL COMMENT '역할 (ADMIN/MEMBER)',
    joined_at    DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '합류 일시',

    CONSTRAINT uk_workspace_members_workspace_user UNIQUE (workspace_id, user_id),
    CONSTRAINT fk_workspace_members_workspace FOREIGN KEY (workspace_id) REFERENCES workspaces(id),
    CONSTRAINT fk_workspace_members_user FOREIGN KEY (user_id) REFERENCES users(id),
    CONSTRAINT chk_workspace_members_role CHECK (role IN ('ADMIN', 'MEMBER')),
    INDEX idx_workspace_members_user_id (user_id)
) ENGINE=InnoDB COMMENT '워크스페이스 멤버와 역할';
```
> **설계 노트**:
> - 초대 코드로 합류하면 `MEMBER`로 시작합니다. 워크스페이스에는 관리자가 최소 1명 있어야 하며, 마지막 관리자가 탈퇴하면 남은 멤버에게 관리자를 승계합니다.
> - `(workspace_id, user_id)` 복합 UNIQUE로 같은 사람이 한 워크스페이스에 두 번 합류하지 않습니다.

---

## 테이블: `links`
단축 링크 메타데이터 및 상태를 관리하는 테이블. 링크는 워크스페이스가 소유하고, `user_id`는 링크를 만든 사람을 기록합니다.

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT (내부 식별자) |
| `link_id` | VARCHAR(36) | NOT NULL, UNIQUE (`uk_links_link_id`, 외부 노출용 UUID) |
| `user_id` | BIGINT | NOT NULL, FK (`users.id` 참조). 링크를 만든 사람 |
| `workspace_id` | BIGINT | NOT NULL, FK (`workspaces.id` 참조). 링크를 소유한 워크스페이스 |
| `slug` | VARCHAR(20) | NOT NULL, UNIQUE (`uk_links_slug`), `ascii_bin` 콜레이션 (대소문자 구분), 4~20자 |
| `title` | VARCHAR(100) | NULL (링크 표시용 제목) |
| `original_url` | VARCHAR(2048) | NOT NULL (리다이렉트 대상 원본 URL) |
| `is_visible` | BOOLEAN | NOT NULL, DEFAULT `TRUE` (Soft Delete 플래그) |
| `expires_at` | DATETIME | NULL (만료 일시, NULL이면 무기한, 기본 정책 최대 3년) |
| `created_at` | DATETIME | NOT NULL, DEFAULT `CURRENT_TIMESTAMP` (생성 일시) |
| `updated_at` | DATETIME | NOT NULL, DEFAULT `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` |

**인덱스 및 DDL**
```sql
CREATE TABLE links (
    id            BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '내부 식별자',
    link_id       VARCHAR(36)   NOT NULL COMMENT '외부 노출용 링크 식별자 (UUID)',
    user_id       BIGINT        NOT NULL COMMENT '소유자 사용자 ID (내부 FK)',
    slug          VARCHAR(20)   CHARACTER SET ascii COLLATE ascii_bin NOT NULL COMMENT '단축 슬러그 (리다이렉트 경로, 대소문자 구분)',
    title         VARCHAR(100)  NULL COMMENT '제목',
    original_url  VARCHAR(2048) NOT NULL COMMENT '원본 URL',
    is_visible    BOOLEAN       NOT NULL DEFAULT TRUE COMMENT '노출 여부 (soft-delete 플래그)',
    expires_at    DATETIME      NULL COMMENT '만료일시 (NULL이면 무기한)',
    created_at    DATETIME      DEFAULT CURRENT_TIMESTAMP COMMENT '링크 생성일시',
    updated_at    DATETIME      DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '링크 수정일시',

    FOREIGN KEY (user_id) REFERENCES users(id),
    CONSTRAINT uk_links_link_id UNIQUE (link_id),
    CONSTRAINT uk_links_slug UNIQUE (slug),
    CONSTRAINT chk_slug_length CHECK (CHAR_LENGTH(slug) BETWEEN 4 AND 20)
) COMMENT '단축 링크 정보 테이블';

CREATE INDEX idx_links_user_visible ON links(user_id, is_visible);
CREATE INDEX idx_links_slug_visible ON links(slug, is_visible);
CREATE INDEX idx_links_expires_at ON links(expires_at);

-- V9: 소유 워크스페이스 컬럼 추가 (기존 링크는 V10·V11에서 개인 워크스페이스로 이전)
ALTER TABLE links
    MODIFY COLUMN user_id BIGINT NOT NULL COMMENT '링크를 만든 사람 (users.id). 소유는 workspace_id',
    ADD COLUMN workspace_id BIGINT NULL COMMENT '소유 워크스페이스 (workspaces.id). 이후 NOT NULL로 전환 예정' AFTER user_id,
    ADD CONSTRAINT fk_links_workspace FOREIGN KEY (workspace_id) REFERENCES workspaces(id),
    ADD INDEX idx_links_workspace_visible (workspace_id, is_visible);

-- V12: NOT NULL 전환
ALTER TABLE links
    MODIFY COLUMN workspace_id BIGINT NOT NULL COMMENT '소유 워크스페이스 (workspaces.id)';
```
> **설계 노트**:
> - **팀 소유**: 담당자가 바뀌거나 팀을 나가도 링크와 통계가 워크스페이스에 남도록, 소유자를 사용자에서 워크스페이스로 옮겼습니다. 링크 목록은 `idx_links_workspace_visible` 인덱스로 조회합니다.
> - **Soft Delete**: 링크 삭제 시 물리 삭제가 아닌 `is_visible = false` 처리하여 할당량을 복구하고 기존 통계 데이터(FK)를 보존합니다.
> - **콜레이션(`ascii_bin`)**: 대소문자를 구분하여 Base62(62^7) 슬러그의 유일성 공간을 온전히 보장합니다.

---

## 테이블: `link_daily_stats`
Athena 배치 집계 결과를 일 단위(클릭 수, UV)로 적재하는 공식 통계 테이블

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT (집계 row 식별자) |
| `link_id` | BIGINT | NOT NULL, FK (`links.id` 참조) |
| `stat_date` | DATE | NOT NULL, 복합 UNIQUE (`uq_link_date`, 집계 기준일) |
| `click_count` | INT | NOT NULL, DEFAULT `0` (해당일 총 클릭 수, `>= 0`) |
| `visitor_count` | INT | NOT NULL, DEFAULT `0` (해당일 순 방문자 수 UV, `>= 0`) |

**인덱스 및 DDL**
```sql
CREATE TABLE link_daily_stats (
    id            BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '집계 row 식별자',
    link_id       BIGINT   NOT NULL COMMENT '집계 대상 링크 ID (내부 FK)',
    stat_date     DATE     NOT NULL COMMENT '집계 기준일',
    click_count   INT      NOT NULL DEFAULT 0 COMMENT '해당일 클릭 수',
    visitor_count INT      NOT NULL DEFAULT 0 COMMENT '해당일 순 방문자 수 (UV)',

    FOREIGN KEY (link_id) REFERENCES links(id),
    UNIQUE KEY uq_link_date (link_id, stat_date),
    CONSTRAINT chk_click_count CHECK (click_count >= 0),
    CONSTRAINT chk_visitor_count CHECK (visitor_count >= 0)
) COMMENT '링크별 일별 클릭/방문자 통계 집계 테이블';

CREATE INDEX idx_daily_stats_link_date ON link_daily_stats(link_id, stat_date);
CREATE INDEX idx_daily_stats_covering ON link_daily_stats(link_id, stat_date, click_count, visitor_count);
```

---

## 테이블: `link_daily_dimension_stats`
유입 경로, 기기, 운영체제, 브라우저, 국가, 지역, 시간대별 분포를 일 단위로 집계하는 테이블

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT (집계 row 식별자) |
| `link_id` | BIGINT | NOT NULL, FK (`links.id` 참조) |
| `stat_date` | DATE | NOT NULL, 복합 UNIQUE (`uk_link_daily_dimension`, 집계 기준일) |
| `dimension_type` | VARCHAR(20) | NOT NULL, 복합 UNIQUE (`REFERRER`, `DEVICE`, `OS`, `BROWSER`, `COUNTRY`, `REGION`, `HOUR`) |
| `dimension_value` | VARCHAR(100) | NOT NULL, 복합 UNIQUE (예: `INSTAGRAM`, `MOBILE`, `KR`, `KR-11`, `09`). 원본이 없으면 `UNKNOWN` |
| `click_count` | INT | NOT NULL, DEFAULT `0` (해당 차원 값의 클릭 수, `>= 0`) |

**인덱스 및 DDL**
```sql
CREATE TABLE link_daily_dimension_stats (
    id              BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '집계 row 식별자',
    link_id         BIGINT       NOT NULL COMMENT '집계 대상 링크 ID (내부 FK)',
    stat_date       DATE         NOT NULL COMMENT '집계 기준일 (KST)',
    dimension_type  VARCHAR(20)  NOT NULL COMMENT 'REFERRER / DEVICE / REGION',
    dimension_value VARCHAR(100) NOT NULL COMMENT '차원 값 (예: INSTAGRAM, MOBILE 등)',
    click_count     INT          NOT NULL DEFAULT 0 COMMENT '해당 차원 값의 클릭 수',

    FOREIGN KEY (link_id) REFERENCES links(id),
    UNIQUE KEY uk_link_daily_dimension (link_id, stat_date, dimension_type, dimension_value),
    CONSTRAINT chk_dim_click_count CHECK (click_count >= 0)
) COMMENT '링크별 일별 차원(유입경로/기기/지역) 분포 집계 테이블';

CREATE INDEX idx_dim_stats_link_date_type ON link_daily_dimension_stats(link_id, stat_date, dimension_type);
```
> **설계 노트**: `COUNTRY`, `OS`, `BROWSER`, `HOUR`는 처음 스키마 이후에 추가한 차원입니다(#208). `dimension_type`이 문자열 컬럼이라 스키마 변경 없이 값만 늘렸으므로, DDL 주석에는 처음의 세 종류만 남아 있습니다. `REGION`은 국가 코드와 시·도 코드를 합친 값(예: `KR-11`)이고, `HOUR`는 KST 기준 두 자리 시각입니다.

## 클릭 로그 파이프라인 (S3 + Athena)

클릭 발생 시 MySQL 쓰기 부하를 방지하기 위해 RDB 테이블을 직접 거치지 않고 S3 적재 및 Athena 배치 집계 구조를 사용합니다.

```
[Redirect 요청 (GET /{slug})]
      │
      ├──► Redis (실시간 잠정 집계 — "오늘 하루치" 조회 전용)
      │     stats:{date}:link:{id}:clicks  (String, INCR)
      │     stats:{date}:link:{id}:uv      (HyperLogLog, PFADD)
      │
      └──► AWS Data Firehose ──► S3 (원본 클릭 로그 저장, Glue Catalog: click_events)
                                  │
                                  ▼
                K8s CronJob (매일 KST 02:00 전날 확정 집계, prod는 매시 30분 당일 집계 추가)
                                  │
                                  ▼
                        AWS Athena (S3 데이터 집계 쿼리)
                                  │
                                  ▼
                 MySQL 적재 (link_daily_stats, link_daily_dimension_stats)
```

### 1. 역할 분담
- **Redis**: "오늘 하루치" 실시간 수치 조회 전용 (즉시 반영되나 `is_bot` 필터링 미적용 잠정치).
- **Athena → MySQL**: 공식 확정 통계의 유일한 소스 (`is_bot = false` 필터링, 방문자 수는 `APPROX_DISTINCT(visitor_id)`로 집계). 같은 날짜를 다시 집계해도 upsert로 덮어써 중복되지 않습니다.

### 2. Glue Catalog 테이블 정의 (`click_events`)
- **DB명**: `{클러스터 이름}_click_logs` (Terraform 기본값)
- **테이블명**: `click_events`
- **파티션 프로젝션**: 활성화 (`storage.location.template = "s3://<click_logs 버킷>/year=${year}/month=${month}/day=${day}/"`)

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| `event_id` | string | 클릭 이벤트 고유 ID (UUID) |
| `schema_version` | int | 로그 스키마 버전 |
| `link_id` | bigint | 내부 링크 PK (`links.id`) |
| `clicked_at` | string | 클릭 발생 시각 (UTC) |
| `visitor_id` | string | 방문자 식별 쿠키 UUID |
| `language` | string | 클라이언트 언어 |
| `user_agent` | string | User-Agent 원문 |
| `device_type` | string | 기기 유형 (`MOBILE`, `DESKTOP` 등) |
| `operating_system` | string | OS 정보 |
| `browser` | string | 브라우저 정보 |
| `referrer` | string | 유입 경로 원문 URL |
| `referrer_category` | string | 유입 경로 분류값 (`INSTAGRAM`, `FACEBOOK`, `DIRECT` 등) |
| `is_bot` | boolean | 봇/크롤러 판별 여부 |
| `country` | string | 국가 코드 (CloudFront 위치 헤더) |
| `region` | string | 시·도 코드 (CloudFront 위치 헤더) |

### 3. 배치 집계 쿼리 (Athena, K8s CronJob)
클릭 시각은 UTC로 저장되므로, KST 기준 하루를 집계하기 위해 전날과 당일 두 파티션을 읽은 뒤 KST 날짜로 거릅니다. 분포 통계는 차원마다 같은 형태의 쿼리를 하나씩 실행해 일별 1개, 분포 7개로 모두 8개를 실행합니다.
```sql
-- 1) link_daily_stats 적재 (클릭 수 / UV)
SELECT link_id,
       CAST(stat_date AS VARCHAR) AS stat_date,
       COUNT(*) AS click_count,
       APPROX_DISTINCT(visitor_id) AS visitor_count
FROM (
  SELECT link_id, visitor_id,
         DATE(from_iso8601_timestamp(clicked_at) AT TIME ZONE 'Asia/Seoul') AS stat_date
  FROM click_events
  WHERE {전날·당일 파티션 조건}
    AND is_bot = false
) t
WHERE stat_date = DATE '{yyyy-MM-dd}'
GROUP BY link_id, stat_date;

-- 2) link_daily_dimension_stats 적재 (차원마다 반복)
SELECT link_id,
       CAST(stat_date AS VARCHAR) AS stat_date,
       dimension_value,
       COUNT(*) AS click_count
FROM (
  SELECT link_id,
         DATE(from_iso8601_timestamp(clicked_at) AT TIME ZONE 'Asia/Seoul') AS stat_date,
         COALESCE({차원 컬럼}, 'UNKNOWN') AS dimension_value
  FROM click_events
  WHERE {전날·당일 파티션 조건}
    AND is_bot = false
) t
WHERE stat_date = DATE '{yyyy-MM-dd}'
GROUP BY link_id, stat_date, dimension_value;
```

---

## Redis 데이터 구조

### 1. 가입 대기 세션 (`signupToken`)
소셜 로그인 완료 후 미가입자가 추가 정보(닉네임, 이메일)를 입력하고 가입을 마칠 때까지 15분간 소셜 프로필 정보를 임시 보관합니다.
```
# Key: signup:{signupToken}
# Value: JSON 문자열 (provider, socialId, email, nickname 등)
# TTL: 900초 (15분, 1회 사용 시 즉시 DEL)

SET "signup:a1b2c3d4-..." "{\"provider\":\"KAKAO\",\"socialId\":\"12345\"...}" EX 900
```

### 2. 슬러그 → 원본 URL 캐시
리다이렉트 시 MySQL 조회를 생략하기 위한 캐시입니다. 캐시에 없으면 `redirect-service`가 DB를 조회한 뒤 채우고, 링크를 생성·수정·삭제하면 `management-service`가 같은 키를 새 값으로 덮어씁니다.
```
# Key: link:{slug}
# Value: Hash (linkId, originalUrl, isEnabled, expiresAt)
# TTL: 600초 (10분, REDIRECT_CACHE_TTL로 조정)
# HSET과 EXPIRE는 Lua 스크립트로 한 번에 실행해 TTL 없는 키가 남지 않게 한다

HSET "link:Ab3dE9f" linkId "1" originalUrl "https://example.com/very/long/path" isEnabled "true" expiresAt ""
EXPIRE "link:Ab3dE9f" 600
```

### 3. 실시간 클릭 카운터
오늘 하루치 클릭 수를 즉시 집계하기 위한 원자적 카운터입니다.
```
# Key: stats:{date}:link:{id}:clicks
# Value: 정수 카운터 (INCR)
# TTL: 259200초 (3일, 배치 집계 완료까지의 버퍼)

INCR "stats:2026-10-18:link:1:clicks"
EXPIRE "stats:2026-10-18:link:1:clicks" 259200
```

### 4. 실시간 순 방문자(UV) HyperLogLog
동일 방문자의 당일 중복 클릭을 배제하기 위한 메모리 절약형 카디널리티 추정 구조입니다.
```
# Key: stats:{date}:link:{id}:uv
# Member: visitor_id (쿠키 UUID, PFADD)
# TTL: 259200초 (3일)

PFADD "stats:2026-10-18:link:1:uv" "8f14e45f-ceea-4b19-9f7a-1234567890ab"
EXPIRE "stats:2026-10-18:link:1:uv" 259200
PFCOUNT "stats:2026-10-18:link:1:uv"
```

---

## 마이그레이션

Flyway 마이그레이션 스크립트를 통한 데이터베이스 스키마 형상 관리 이력입니다.

| 버전 | 내용 |
|:---:|------|
| `V1` | **초기 스키마 생성**<br>- `users`, `links`, `click_events`, `link_daily_stats`, `link_daily_dimension_stats` 5개 테이블 생성<br>- `users` 테이블 다중 소셜 로그인 지원을 위한 `provider` + `social_id` 복합 UK(`uk_users_provider_social_id`) 적용<br>- `links.slug` 대소문자 구분을 위한 `ascii_bin` 콜레이션 적용 및 `title` 컬럼 포함<br>- 2038년 상한 문제 대응을 위해 `DATETIME` 일괄 적용 |
| `V2` | **`click_events` 외래키(FK) 제거**<br>- 대용량 클릭 처리를 위한 월별 테이블 파티셔닝 선행 조건으로 `click_events.link_id`의 FK 제약(`click_events_ibfk_1`) 제거 |
| `V3` | **`click_events` PK 변경 및 월별 RANGE 파티셔닝 적용**<br>- 파티션 키 규칙 충족을 위해 PK를 `(id, clicked_at)` 복합키로 변경<br>- `RANGE COLUMNS (clicked_at)` 기반 월 단위 파티션 생성 |
| `V4` | **방문자 식별 방식 전환 (IP+UA 해시 → 쿠키 UUID)**<br>- `click_events.visitor_hash`(`CHAR(64)`)를 쿠키 기반 UUID인 `visitor_id`(`CHAR(36)`)로 컬럼 변경 및 인덱스명 리네임 |
| `V5` | **`click_events` 테이블 삭제 (S3 파이프라인 전환)**<br>- 클릭 로그 수집 방식을 `Redirector → Firehose → S3 → Athena 배치` 파이프라인으로 전환함에 따라 MySQL `click_events` 테이블 영구 제거 (`DROP TABLE`) |
| `V6` | **`refresh_tokens` 테이블 생성**<br>- 리프레시 토큰을 해시로 저장해 로그아웃·재발급(rotation) 시 즉시 무효화 |
| `V7` | **`workspaces` 테이블 생성**<br>- 팀 단위 링크 소유를 위한 워크스페이스. 개인 워크스페이스 여부, 초대 코드, 소프트 삭제 상태 포함 |
| `V8` | **`workspace_members` 테이블 생성**<br>- 워크스페이스 소속과 역할(`ADMIN`, `MEMBER`) |
| `V9` | **`links.workspace_id` 추가 (NULL 허용)**<br>- 링크 소유를 사용자에서 워크스페이스로 옮기기 위한 컬럼, FK, 인덱스 추가. `user_id`는 링크를 만든 사람으로 의미 변경 |
| `V10` | **개인 워크스페이스 백필**<br>- 기존 사용자마다 개인 워크스페이스("내 워크스페이스")를 만들고 기존 링크를 옮김. DDL 없이 "아직 없는 것만" 처리해 재실행해도 안전 |
| `V11` | **링크 이전 재실행**<br>- V10 이후 배포 전환 중에 이전 버전 앱이 만든 링크(`workspace_id` NULL)를 NOT NULL 전환 직전에 한 번 더 이전 |
| `V12` | **`links.workspace_id` NOT NULL 전환**<br>- RDS에서 FK가 걸린 컬럼의 변경이 막혀(ERROR 1832) 해당 세션만 FK 검사를 끄고 변경하도록 파일을 수정함 (#249). 이 시점 이후에는 #204 이전 버전 앱으로 롤백할 수 없음 |
| `V6` | **`refresh_tokens` 테이블 신규 생성**<br>- JWT 리프레시 토큰의 안전한 보관(SHA-256 해시) 및 토큰 회전(Rotate) 관리를 위한 `refresh_tokens` 테이블 및 `user_id` 인덱스 생성 |