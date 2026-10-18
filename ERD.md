# ERD

## 데이터베이스 구성
- **MySQL (RDS)**: 영구 데이터 저장 (사용자, 리프레시 토큰, 단축 링크, 일별/차원별 통계 집계 결과)
- **Redis**: 임시 데이터 및 캐시 (가입 대기 세션 `signupToken`, 슬러그→원본 URL 캐시, 실시간 클릭/UV 카운터, Rate Limit)
- **S3 + AWS Glue + Athena**: 클릭 원본 로그(`click_events`) 수집·보관 및 일 단위 배치 집계

---

## ERD (개념)

```mermaid
erDiagram
    users ||--o{ links : "생성"
    users ||--o{ refresh_tokens : "발급"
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
    links {
        BIGINT id PK
        VARCHAR link_id UK
        BIGINT user_id FK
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

## 테이블: `links`
단축 링크 메타데이터 및 상태를 관리하는 테이블

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT (내부 식별자) |
| `link_id` | VARCHAR(36) | NOT NULL, UNIQUE (`uk_links_link_id`, 외부 노출용 UUID) |
| `user_id` | BIGINT | NOT NULL, FK (`users.id` 참조) |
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
```
> **설계 노트**:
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
유입 경로, 디바이스, 지역 등 다차원 분포를 일 단위로 집계하는 테이블

| 컬럼 | 타입 | 비고 |
|------|------|------|
| `id` | BIGINT | PRIMARY KEY, AUTO_INCREMENT (집계 row 식별자) |
| `link_id` | BIGINT | NOT NULL, FK (`links.id` 참조) |
| `stat_date` | DATE | NOT NULL, 복합 UNIQUE (`uk_link_daily_dimension`, 집계 기준일) |
| `dimension_type` | VARCHAR(20) | NOT NULL, 복합 UNIQUE (`REFERRER`, `DEVICE`, `REGION`) |
| `dimension_value` | VARCHAR(100) | NOT NULL, 복합 UNIQUE (예: `INSTAGRAM`, `MOBILE`, `SEOUL`) |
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
                         K8s CronJob (익일 자정 주기 실행)
                                  │
                                  ▼
                        AWS Athena (S3 데이터 집계 쿼리)
                                  │
                                  ▼
                 MySQL 적재 (link_daily_stats, link_daily_dimension_stats)
```

### 1. 역할 분담
- **Redis**: "오늘 하루치" 실시간 수치 조회 전용 (즉시 반영되나 `is_bot` 필터링 미적용 잠정치).
- **Athena → MySQL**: 공식 확정 통계의 유일한 소스 (`is_bot = false` 필터링 및 `COUNT(DISTINCT visitor_id)` 기반 정확한 정산 데이터).

### 2. Glue Catalog 테이블 정의 (`click_events`)
- **DB명**: `snipy_click_logs`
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

### 3. 배치 집계 쿼리 (Athena, K8s CronJob)
```sql
-- 1) link_daily_stats 적재 (클릭 수 / UV)
SELECT link_id,
       COUNT(*) AS click_count,
       COUNT(DISTINCT visitor_id) AS visitor_count
FROM click_events
WHERE is_bot = false
  AND year = '{yyyy}' AND month = '{MM}' AND day = '{dd}'
GROUP BY link_id;

-- 2) link_daily_dimension_stats 적재 (유입경로 / 기기 / 지역별)
SELECT link_id,
       'REFERRER' AS dimension_type,
       referrer_category AS dimension_value,
       COUNT(*) AS click_count
FROM click_events
WHERE is_bot = false 
  AND year = '{yyyy}' AND month = '{MM}' AND day = '{dd}'
GROUP BY link_id, referrer_category;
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
리다이렉트 시 MySQL 조회를 생략하기 위한 핫 캐시입니다.
```
# Key: link:slug:{slug}
# Value: 원본 URL 문자열
# TTL: 3600초 (1시간, 링크 수정/삭제 시 즉시 무효화)

SET "link:slug:Ab3dE9f" "[https://example.com/very/long/path](https://example.com/very/long/path)" EX 3600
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

### 5. Rate Limit
과도한 요청으로부터 API를 보호하기 위한 요청 횟수 제한입니다.
```
# Key: rate_limit:{client_ip 또는 user_id}
# Value: 1초당 누적 요청 수
# TTL: 1초

INCR "rate_limit:user-123"
EXPIRE "rate_limit:user-123" 1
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
| `V6` | **`refresh_tokens` 테이블 신규 생성**<br>- JWT 리프레시 토큰의 안전한 보관(SHA-256 해시) 및 토큰 회전(Rotate) 관리를 위한 `refresh_tokens` 테이블 및 `user_id` 인덱스 생성 |