# API 명세서 — Snipy

| 항목 | 내용 |
|------|------|
| 서비스 | Snipy (`management-service` 외 URL 단축·통계·리다이렉트 서비스) |
| 인증 | `Authorization: Bearer <accessToken>` (인증 불필요: `/api/auth/**` 4개 엔드포인트, 리다이렉트 `GET /{slug}`) |
| Base URL (운영) | `[https://snipy.life](https://snipy.life)` |
| Base URL (로컬) | `http://localhost:8080` |
| 데이터 형식 | JSON (`Content-Type: application/json; charset=UTF-8`) |

---

## 공통 규칙

### 1. 성공 응답 형식
- **링크·통계 API (`/api/links/**`)**: 공통 응답 래퍼(`code`, `data`, `message`)를 사용합니다.
```json
{
  "code": 200,
  "data": {},
  "message": "요청이 성공했습니다."
}
```
- **인증 API (`/api/auth/**`)**: 공통 래퍼 없이 응답 객체(`LoginResponse`, `TokenResponse`)를 직접 반환하며, 로그아웃은 `204 No Content`(본문 없음)를 반환합니다.

### 2. 실패 응답 형식
현재 예외 처리 핸들러에 따라 두 가지 에러 응답 형식이 함께 사용됩니다.

- **공통 핸들러 (`GlobalExceptionHandler`, `SecurityConfig`)** — 입력값 검증 실패(`400`), Access Token 누락·만료(`401`), 링크·통계 도메인 오류:
```json
{
  "code": 400,
  "error": {
    "type": "INVALID_REQUEST",
    "message": "요청 값을 확인해주세요.",
    "details": {}
  }
}
```
- **인증 도메인 핸들러 (`AuthExceptionHandler`)** — 소셜 로그인 실패·미지원 provider(`400`), Refresh Token 오류(`401`), 탈퇴 회원(`403`), 가입 세션 만료(`410`), 가입 세션 Redis 장애(`500`):
```json
{
  "message": "가입 시간이 만료되었습니다. 다시 로그인해주세요."
}
```

### 3. 인증 및 토큰·시간 규칙
- **Access Token**: JWT, 유효기간 **30분** (`JWT_ACCESS_TOKEN_VALIDITY_SECONDS`, 기본 `1800`)
- **Refresh Token**: 무작위 32바이트(Base64 URL-safe), 유효기간 **14일** (`JWT_REFRESH_TOKEN_VALIDITY_SECONDS`, 기본 `1209600`), DB에는 SHA-256 해시만 저장하며 재발급 시 회전(Rotate) 처리
- **가입 대기 토큰 (`signupToken`)**: 무작위 값, Redis(`signup:{토큰}`)에 **15분**(`SIGNUP_SESSION_TTL`) 보관, 1회 사용 시 즉시 삭제
- **세션 및 보안**: 세션 미사용(`STATELESS`), CSRF 미사용, CORS는 `CORS_ALLOWED_ORIGINS` 설정을 따름
- **날짜/시간 형식**: 모든 일시(DateTime)는 UTC 기준 ISO-8601 형식(`YYYY-MM-DD'T'HH:mm:ss'Z'`), 통계 조회 일자(Date)는 `YYYY-MM-DD` 형식 사용

---

## 1. Health Check

### 1.1 `GET /health/live` — Liveness Probe (인증 불필요)
애플리케이션 프로세스가 정상적으로 실행 중인지 확인합니다.

**응답 (200 OK)**
```json
{
  "status": "UP"
}
```

### 1.2 `GET /health/ready` — Readiness Probe (인증 불필요)
애플리케이션이 외부 트래픽을 처리할 준비가 되었는지(DB, Redis 등 의존성 연결 상태) 확인합니다.

**응답 (200 OK)**
```json
{
  "status": "UP"
}
```

**응답 (503 Service Unavailable) — 의존성 연결 실패 시**
```json
{
  "status": "DOWN"
}
```

---

## 2. 사용자 인증 (Auth) API

> **참고:** 인증 API 4개(`/api/auth/**`)는 `SecurityConfig`에 `permitAll`로 등록되어 있어 `Authorization` 헤더가 필요하지 않으며, 응답 시 공통 래퍼(`code`, `data`, `message`) 없이 DTO를 직접 반환합니다.

### 2.1 `POST /api/auth/{provider}/login` — 소셜 로그인 (인증 불필요)
프론트엔드가 소셜 provider로부터 받은 인가 코드를 전달하면, 백엔드가 토큰 교환 및 사용자 조회를 수행한 뒤 `(provider, socialId)`로 회원을 조회합니다. 가입된 회원은 즉시 토큰을 발급받고, 미가입 사용자는 회원을 생성하지 않고 가입 대기 세션(`signupToken`, 15분 유효)을 발급받습니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `provider` | path | String | Y | 소셜 로그인 제공자 (`kakao`, `google`, `naver` — 대소문자 무관) |
| `code` | body | String | Y | 소셜 인가 서버가 발급한 인가 코드 |
| `state` | body | String | N | OAuth CSRF 방지용 state (`naver`만 사용하며 나머지는 생략 가능) |

```json
{
  "code": "<인가 코드>",
  "state": "<네이버만 사용, 나머지는 생략 가능>"
}
```

**응답 (200 OK) — 가입된 회원 (로그인 완료)**
```json
{
  "signupRequired": false,
  "accessToken": "eyJ...",
  "refreshToken": "q3Zp..."
}
```

**응답 (200 OK) — 미가입 사용자 (추가 정보 입력 및 가입 필요)**
```json
{
  "signupRequired": true,
  "signupToken": "<15분 유효, 1회용 토큰>",
  "prefill": {
    "nickname": "홍길동",
    "email": "user@example.com",
    "profileImageUrl": "https://..."
  }
}
```
- 값이 없는 최상위 필드는 응답에서 생략되며, `prefill` 내부 필드는 소셜 응답에 값이 없으면 `null`로 반환됩니다.
- `prefill.profileImageUrl`은 가입 API 허용 조건(`https://`로 시작, 500자 이하)을 만족할 때만 내려가며, 그렇지 않으면 `null`입니다.
- 이미 가입된 회원의 프로필은 로그인 시 소셜 프로필 값으로 덮어쓰지 않습니다.

**응답 (400 Bad Request) — 지원하지 않거나 비활성화된 provider**
```json
{
  "message": "지원하지 않는 로그인 방식입니다: {provider}"
}
```

**응답 (400 Bad Request) — 인가 코드 만료·재사용 등 소셜 API 호출 실패**
```json
{
  "message": "소셜 로그인 처리에 실패했습니다. 다시 시도해주세요."
}
```

**응답 (400 Bad Request) — 요청 값 누락 또는 형식 오류**
```json
{
  "code": 400,
  "error": {
    "type": "INVALID_REQUEST",
    "message": "요청 값을 확인해주세요.",
    "details": {}
  }
}
```

**응답 (403 Forbidden) — 탈퇴한 회원**
```json
{
  "message": "탈퇴한 사용자입니다: {userId}"
}
```

**응답 (500 Internal Server Error) — 가입 대기 세션 저장소(Redis) 장애**
```json
{
  "message": "일시적인 오류로 가입을 진행할 수 없습니다. 잠시 후 다시 시도해주세요."
}
```

---

### 2.2 `POST /api/auth/signup` — 신규 회원 가입 완료 (인증 불필요 / `signupToken` 사용)
로그인 응답에서 받은 `signupToken`과 사용자가 확인·수정한 프로필 정보로 회원을 생성하고 토큰을 발급합니다. `provider`와 `socialId`는 서버 세션에 저장된 값만 사용합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `signupToken` | body | String | Y | 로그인 응답에서 받은 1회용 가입 대기 토큰 (빈 값 불가) |
| `nickname` | body | String | Y | 사용자 닉네임 (최대 50자, 중복 허용) |
| `email` | body | String | Y | 이메일 형식 (최대 100자, 본인 확인 없는 연락용, 중복 허용) |
| `profileImageUrl` | body | String | N | 비어 있거나 `https://`로 시작하는 500자 이하 URL (서버가 URL을 직접 호출하지 않음) |

```json
{
  "signupToken": "<로그인 응답의 값>",
  "nickname": "홍길동",
  "email": "user@example.com",
  "profileImageUrl": "https://..."
}
```

**응답 (200 OK)**
```json
{
  "accessToken": "eyJ...",
  "refreshToken": "q3Zp..."
}
```
- 입력값 검증은 세션을 소비하기 전에 수행됩니다. 검증 실패(`400`) 시 Redis 세션이 유지되므로 수정 후 다시 제출할 수 있습니다.
- 다른 탭 등에서 동일 소셜 계정으로 먼저 가입이 완료된 경우, 중복 생성하지 않고 먼저 가입된 회원으로 토큰을 발급합니다(해당 회원이 탈퇴 상태면 `403`).

**응답 (400 Bad Request) — 입력 검증 실패**
```json
{
  "code": 400,
  "error": {
    "type": "INVALID_REQUEST",
    "message": "요청 값을 확인해주세요.",
    "details": {}
  }
}
```

**응답 (403 Forbidden) — 탈퇴한 회원**
```json
{
  "message": "탈퇴한 사용자입니다: {userId}"
}
```

**응답 (410 Gone) — 만료(15분 경과)되었거나 이미 사용된 `signupToken`**
```json
{
  "message": "가입 시간이 만료되었습니다. 다시 로그인해주세요."
}
```

**응답 (500 Internal Server Error) — 가입 대기 세션 저장소(Redis) 장애**
```json
{
  "message": "일시적인 오류로 가입을 진행할 수 없습니다. 잠시 후 다시 시도해주세요."
}
```

---

### 2.3 `POST /api/auth/reissue` — 토큰 재발급 (인증 불필요 / `refreshToken` 사용)
클라이언트가 보관한 원본 `refreshToken`으로 새로운 `accessToken`과 `refreshToken`을 발급합니다. 사용된 기존 `refreshToken`은 즉시 폐기(Rotate)됩니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `refreshToken` | body | String | Y | 클라이언트가 보관 중인 원본 Refresh Token |

```json
{
  "refreshToken": "q3Zp..."
}
```

**응답 (200 OK)**
```json
{
  "accessToken": "eyJ...",
  "refreshToken": "q3Zp..."
}
```
- 동일한 `refreshToken`으로 두 번 재발급을 요청하면 두 번째 요청은 `401`이 반환됩니다. 프론트엔드는 동시에 여러 요청이 `401`을 받더라도 재발급 요청은 한 번만 보내야 합니다.

**응답 (401 Unauthorized) — 없거나 만료된 `refreshToken` (만료 토큰은 이때 삭제됨)**
```json
{
  "message": "유효하지 않은 refresh token입니다"
}
```

**응답 (403 Forbidden) — 탈퇴한 회원 (해당 토큰은 폐기됨)**
```json
{
  "message": "탈퇴한 사용자입니다: {userId}"
}
```

---

### 2.4 `POST /api/auth/logout` — 로그아웃 (인증 불필요 / `refreshToken` 사용)
전달받은 `refreshToken`을 서버에서 폐기합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `refreshToken` | body | String | Y | 폐기할 원본 Refresh Token |

```json
{
  "refreshToken": "q3Zp..."
}
```

**응답 (204 No Content)**
- 응답 본문 없음
- 이미 없거나 만료된 토큰, 또는 탈퇴한 회원의 토큰이어도 모두 `204 No Content`를 반환합니다.
- 이미 발급된 `accessToken`(JWT)은 폐기되지 않으며 만료 시각(최대 30분)까지 유효합니다.
- 소셜 provider 측 로그아웃(카카오 연결 끊기 등)은 호출하지 않습니다.

---

## 3. 링크 관리 (Link) API

### 3.1 `POST /api/links` — 단축 링크 생성 (인증 필요)
인증된 사용자가 새로운 단축 링크를 생성합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `originalUrl` | body | String | Y | 절대 HTTP/HTTPS URL (최대 2048자) |
| `expiresAt` | body | DateTime | Y | 만료 시각 (UTC ISO-8601 `Z` 형식, 현재보다 미래 시점 및 최대 3년 이내) |
| `title` | body | String | N | 링크 표시용 제목 (최대 100자) |

```json
{
  "originalUrl": "[https://example.com/very/long/path?query=1](https://example.com/very/long/path?query=1)",
  "expiresAt": "2027-08-10T00:00:00Z",
  "title": "my-blog"
}
```

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "title": "my-blog",
    "shortUrl": "[https://snipy.life/Ab3dE9f](https://snipy.life/Ab3dE9f)",
    "originalUrl": "[https://example.com/very/long/path?query=1](https://example.com/very/long/path?query=1)",
    "createdAt": "2026-08-10T12:00:00Z",
    "expiresAt": "2027-08-10T00:00:00Z"
  },
  "message": "링크가 생성되었습니다."
}
```
- **링크 제한 개수**: 사용자당 최대 100개 (Soft Delete된 링크는 카운트 제외, 만료된 링크는 포함)
- **최대 만료 기간**: 3년
- **Slug 생성**: 랜덤 Base62 7자리 (기존 slug와 충돌 시 자동 재시도)

**응답 (400 Bad Request) — 필수 파라미터 누락, URL 형식 오류, title 길이 초과**
```json
{
  "code": 400,
  "error": {
    "type": "INVALID_REQUEST",
    "message": "요청 값을 확인해주세요.",
    "details": {}
  }
}
```

**응답 (400 Bad Request) — 만료일 규칙 위반 (누락, 과거/현재 시각, 최대 3년 초과)**
```json
{
  "code": 400,
  "error": {
    "type": "INVALID_EXPIRATION",
    "message": "유효하지 않은 만료일입니다.",
    "details": {}
  }
}
```

**응답 (400 Bad Request) — 사용자당 최대 링크 개수(100개) 초과**
```json
{
  "code": 400,
  "error": {
    "type": "LINK_LIMIT_EXCEEDED",
    "message": "생성 가능한 최대 링크 개수를 초과했습니다.",
    "details": {}
  }
}
```

**응답 (401 Unauthorized) — 토큰 누락·만료·유효성 검증 실패**
```json
{
  "code": 401,
  "error": {
    "type": "UNAUTHORIZED",
    "message": "인증이 필요합니다.",
    "details": {}
  }
}
```

---

### 3.2 `GET /api/links` — 내 링크 목록 조회 (인증 필요)
인증된 사용자가 본인의 단축 링크 목록을 페이지 단위로 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `page` | query | Integer | N | 조회할 페이지 번호 (`0` 이상, 기본값: `0`) |
| `size` | query | Integer | N | 페이지당 링크 수 (`1` 이상 `100` 이하, 기본값: `20`) |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "links": [
      {
        "linkId": "550e8400-e29b-41d4-a716-446655440001",
        "title": "my-blog",
        "shortUrl": "[https://snipy.life/Ab3dE9f](https://snipy.life/Ab3dE9f)",
        "originalUrl": "[https://example.com/very/long/path?query=1](https://example.com/very/long/path?query=1)",
        "createdAt": "2026-08-10T12:00:00Z",
        "expiresAt": "2027-08-10T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 0,
      "size": 20,
      "totalElements": 12,
      "totalPages": 1
    }
  },
  "message": "링크 목록 조회 성공"
}
```
- 조회 결과가 없어도 `200 OK`와 빈 배열(`"links": []`)을 반환합니다.
- **조회 조건**: 본인 소유이며 활성화된(`isVisible=true`) 링크만 조회됩니다. 삭제된 링크는 제외되며, 만료된 링크는 목록에 포함됩니다(`expiresAt` 기준으로 클라이언트에서 만료 여부 판단).
- **정렬 기준**: 최신순 정렬 (`createdAt DESC`, 동일 시각일 경우 내부 `id DESC`)

**응답 (400 Bad Request) — `page`가 음수이거나 `size`가 1 미만/100 초과인 경우**
```json
{
  "code": 400,
  "error": {
    "type": "INVALID_REQUEST",
    "message": "요청 값을 확인해주세요.",
    "details": {}
  }
}
```

---

### 3.3 `PATCH /api/links/{linkId}` — 단축 링크 수정 (인증 필요)
인증된 사용자가 본인 링크의 속성(`originalUrl`, `expiresAt`, `title`)을 수정합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `linkId` | path | String(UUID) | Y | 수정할 링크의 외부 식별자 |
| `originalUrl` | body | String | N | 절대 HTTP/HTTPS URL, 최대 2048자 (`null` 불가) |
| `expiresAt` | body | DateTime | N | UTC ISO-8601 형식(`Z`), 현재보다 미래 시점 및 최대 3년 이내 (`null` 불가) |
| `title` | body | String / null | N | 표시용 제목, 최대 100자 (제목 제거 시 `null` 전달) |

> **참고:** Body의 세 필드 중 **하나 이상을 전송**해야 하며, 전송하지 않은 필드는 기존 값을 유지합니다. `linkId`, `shortUrl`, `slug`는 수정할 수 없습니다.

```json
{
  "originalUrl": "[https://example.com/updated-path](https://example.com/updated-path)",
  "expiresAt": "2027-08-10T00:00:00Z",
  "title": "수정한 제목"
}
```

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "title": "수정한 제목",
    "shortUrl": "[https://snipy.life/Ab3dE9f](https://snipy.life/Ab3dE9f)",
    "originalUrl": "[https://example.com/updated-path](https://example.com/updated-path)",
    "createdAt": "2026-08-10T12:00:00Z",
    "expiresAt": "2027-08-10T00:00:00Z"
  },
  "message": "링크가 수정되었습니다."
}
```
- **접근 권한**: 본인 소유의 활성화된(`isVisible=true`) 링크만 수정할 수 있습니다.
- **만료된 링크 재활성화**: 만료된 링크도 수정 가능하며, `expiresAt`을 미래 시각으로 변경하면 다시 유효한 링크로 활성화됩니다.

**응답 (400 Bad Request) — 수정할 필드가 없거나 형식/길이 오류 (`INVALID_REQUEST`), 만료일 규칙 위반 (`INVALID_EXPIRATION`)**
```json
{
  "code": 400,
  "error": {
    "type": "INVALID_REQUEST",
    "message": "요청 값을 확인해주세요.",
    "details": {}
  }
}
```

**응답 (403 Forbidden) — 본인이 생성하지 않은 링크 수정 시도**
```json
{
  "code": 403,
  "error": {
    "type": "NOT_LINK_OWNER",
    "message": "링크에 대한 접근 권한이 없습니다.",
    "details": {
      "linkId": "550e8400-e29b-41d4-a716-446655440001"
    }
  }
}
```

**응답 (404 Not Found) — 링크가 존재하지 않거나 이미 삭제된 상태**
```json
{
  "code": 404,
  "error": {
    "type": "LINK_NOT_FOUND",
    "message": "요청한 링크를 찾을 수 없습니다.",
    "details": {}
  }
}
```

---

### 3.4 `DELETE /api/links/{linkId}` — 단축 링크 삭제 (인증 필요)
인증된 사용자가 본인의 단축 링크를 삭제(Soft Delete)합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `linkId` | path | String(UUID) | Y | 삭제할 링크의 외부 식별자 |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": null,
  "message": "링크가 삭제되었습니다."
}
```
- **삭제 방식 (Soft Delete)**: DB 레코드를 물리 삭제하지 않고 `isVisible=false` 상태로 변경합니다.
- **할당량(Quota) 복구**: 삭제된 링크는 사용자당 최대 생성 개수(100개) 제한 카운트에서 제외됩니다.
- **목록 및 수정 제외**: 삭제 처리된 링크는 내 링크 목록 조회 및 링크 수정 시 노출되거나 접근할 수 없습니다.
- **통계 데이터 보존**: 링크가 삭제되더라도 기존 클릭 및 통계 데이터는 삭제되지 않고 보존됩니다.

**응답 (403 Forbidden) — 본인이 생성하지 않은 링크 삭제 시도 (`NOT_LINK_OWNER`)**
```json
{
  "code": 403,
  "error": {
    "type": "NOT_LINK_OWNER",
    "message": "링크에 대한 접근 권한이 없습니다.",
    "details": {
      "linkId": "550e8400-e29b-41d4-a716-446655440001"
    }
  }
}
```

**응답 (404 Not Found) — 링크가 존재하지 않거나 이미 삭제된 상태 (`LINK_NOT_FOUND`)**
```json
{
  "code": 404,
  "error": {
    "type": "LINK_NOT_FOUND",
    "message": "요청한 링크를 찾을 수 없습니다.",
    "details": {}
  }
}
```

---

## 4. 통계 조회 (Stats) API

> **공통 오류 응답 안내:** 통계 조회 API(`4.1` ~ `4.6`)는 모두 인증이 필요하며, 잘못된 날짜/파라미터 요청 시 `400 (INVALID_REQUEST)`, 인증 실패 시 `401 (UNAUTHORIZED)`, 본인 소유 링크가 아닐 시 `403 (NOT_LINK_OWNER)`, 존재하지 않거나 삭제된 링크 조회 시 `404 (LINK_NOT_FOUND)`를 반환합니다.

### 4.1 `GET /api/links/{linkId}/stats/daily` — 기간별 클릭/방문자 수 조회 (인증 필요)
특정 기간 동안의 일별 클릭 수 및 순 방문자 수(UV)와 기간 요약 통계를 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `linkId` | path | String(UUID) | Y | 조회할 링크 식별자 |
| `from` | query | Date | Y | 조회 시작일 (`YYYY-MM-DD`) |
| `to` | query | Date | Y | 조회 종료일 (`YYYY-MM-DD`) |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "daily": [
      {
        "date": "2026-07-01",
        "clickCount": 120,
        "visitorCount": 98
      }
    ],
    "summary": {
      "totalClicks": 3420,
      "sumOfDailyVisitors": 2810,
      "avgDailyClicks": 122.1,
      "peakClicks": 340,
      "activeDays": 28
    }
  },
  "message": "요청이 성공했습니다."
}
```

**응답 (403 Forbidden) — 본인이 생성하지 않은 링크의 통계 조회 시도**
```json
{
  "code": 403,
  "error": {
    "type": "NOT_LINK_OWNER",
    "message": "링크에 대한 접근 권한이 없습니다.",
    "details": {
      "linkId": "550e8400-e29b-41d4-a716-446655440001"
    }
  }
}
```

**응답 (404 Not Found) — 링크가 존재하지 않거나 삭제된 상태**
```json
{
  "code": 404,
  "error": {
    "type": "LINK_NOT_FOUND",
    "message": "요청한 링크를 찾을 수 없습니다.",
    "details": {}
  }
}
```

---

### 4.2 `GET /api/links/stats/compare` — 링크별 클릭/방문자 수 비교 (인증 필요)
여러 링크의 특정 기간 내 핵심 통계 수치를 비교 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `linkIds` | query | List\<String\> | Y | 비교할 링크 ID 목록 (예: `?linkIds=id1,id2` 또는 `?linkIds=id1&linkIds=id2`) |
| `from` | query | Date | Y | 조회 시작일 (`YYYY-MM-DD`) |
| `to` | query | Date | Y | 조회 종료일 (`YYYY-MM-DD`) |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": [
    {
      "linkId": "550e8400-e29b-41d4-a716-446655440001",
      "slug": "Ab3dE9f",
      "title": "블로그",
      "totalClicks": 3420,
      "sumOfDailyVisitors": 2810,
      "peakDailyClicks": 340
    }
  ],
  "message": "요청이 성공했습니다."
}
```

---

### 4.3 `GET /api/links/{linkId}/stats/referrers` — 유입 경로 분석 (인증 필요)
특정 기간 동안 링크 클릭을 유발한 유입 경로(Referrer) 카테고리별 통계를 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `linkId` | path | String(UUID) | Y | 조회할 링크 식별자 |
| `from` | query | Date | Y | 조회 시작일 (`YYYY-MM-DD`) |
| `to` | query | Date | Y | 조회 종료일 (`YYYY-MM-DD`) |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": [
    {
      "referrerCategory": "INSTAGRAM",
      "clickCount": 1200,
      "percentage": 35.1
    }
  ],
  "message": "요청이 성공했습니다."
}
```

---

### 4.4 `GET /api/links/{linkId}/stats/daily-change` — 일별 증감률 조회 (인증 필요)
기준일(`baseDate`)과 그 전날(`previous`)의 클릭 수 및 방문자 수를 비교하여 증감률을 반환합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `linkId` | path | String(UUID) | Y | 조회할 링크 식별자 |
| `baseDate` | query | Date | N | 기준일 (`YYYY-MM-DD`, 미지정 시 KST 기준 어제 날짜로 기본 설정) |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "baseDate": "2026-07-28",
    "clicks": {
      "base": 145,
      "previous": 120,
      "changeRate": 20.8
    },
    "visitors": {
      "base": 110,
      "previous": 98,
      "changeRate": 12.2
    }
  },
  "message": "요청이 성공했습니다."
}
```
- **비교 기준**: `base`(기준일) vs `previous`(기준일 전날)
- 오늘(Today) 데이터는 자정 배치 처리 전이므로, 확정 데이터 비교를 위해 조회 대상에서 제외됩니다.

---

### 4.5 `GET /api/links/{linkId}/stats/breakdown` — 기타 분포 조회 (디바이스/지역) (인증 필요)
특정 기간 동안의 디바이스(`DEVICE`) 또는 지역(`REGION`) 기준 통계 분포를 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `linkId` | path | String(UUID) | Y | 조회할 링크 식별자 |
| `type` | query | String | Y | 분포 기준 (`DEVICE` 또는 `REGION` — 유입경로는 `4.3` API 사용) |
| `from` | query | Date | Y | 조회 시작일 (`YYYY-MM-DD`) |
| `to` | query | Date | Y | 조회 종료일 (`YYYY-MM-DD`) |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "dimensionType": "DEVICE",
    "breakdown": [
      {
        "value": "MOBILE",
        "clickCount": 1200,
        "percentage": 62.5
      },
      {
        "value": "DESKTOP",
        "clickCount": 720,
        "percentage": 37.5
      }
    ]
  },
  "message": "요청이 성공했습니다."
}
```

---

### 4.6 `GET /api/links/{linkId}/stats/realtime` — 실시간 통계 조회 (인증 필요)
오늘(KST) 기준 잠정 클릭 수 및 순 방문자 수(UV)를 실시간으로 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `linkId` | path | String(UUID) | Y | 조회할 링크 식별자 |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "realtimeClickCount": 6,
    "realtimeUniqueVisitorCount": 2
  },
  "message": "요청이 성공했습니다."
}
```
- Redis에서 실시간으로 집계된 데이터를 즉시 조회하며, UV(Unique Visitor)는 **HyperLogLog**를 이용한 근사치입니다.
- 자정 배치 작업이 수행되기 전까지는 `4.1` API의 일별 확정 통계와 별개인 **잠정값**으로 취급됩니다.

---

## 5. 링크 리다이렉트 API

> **⚠️ 주의:** 이 API는 `/api` 프리픽스를 사용하지 않으며, **도메인 루트(`https://snipy.life/{slug}`)**를 Base URL로 사용합니다.

### 5.1 `GET /{slug}` — 단축 링크 접근 및 리다이렉트 (인증 불필요)
사용자가 단축 URL에 접근할 때 원본 URL로 리다이렉트(`302 Found`) 처리합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `slug` | path | String | Y | 조회할 단축 링크 슬러그 (7자리 Base62) |

**응답 (302 Found)**
- 리다이렉트 처리를 위해 **응답 본문(Body)은 반환하지 않으며**, 아래 응답 헤더만 전달합니다.

| 응답 헤더 | 예시 | 설명 |
|-----------|------|------|
| `Location` | `https://destination.example/path` | 링크에 저장된 이동 대상 원본 URL |
| `Set-Cookie` | `visitor_id=<uuid>; Max-Age=31536000; Path=/; HttpOnly; SameSite=Lax` | 유효한 방문자 식별 쿠키가 없는 클라이언트에게만 설정 (HTTPS 환경에서는 `Secure` 속성 추가) |

**응답 (404 Not Found) — 슬러그 미존재·삭제됨·만료됨**
- 외부 공격이나 스크래핑을 방지하기 위해 링크 없음·삭제됨(`isVisible=false`)·만료됨(`expiresAt <= now`) 상태를 구분하지 않고 모두 동일하게 응답 본문 없이 `404 Not Found`를 반환합니다.

**처리 규칙**
- **유효성 검증**: `isVisible=true`이면서 만료일(`expiresAt`)이 현재 시각보다 미래인 경우에만 리다이렉트합니다(현재 시각과 같아도 만료로 간주).
- **캐시 처리**: Redis 캐시를 최우선으로 조회하며, Cache Miss 또는 만료된 캐시인 경우에만 DB를 조회합니다.
- **통계 처리**: 유효한 링크로 판별된 요청에 한해서만 클릭 로그를 생성합니다.

---

## 6. 상태 코드 전체 요약

| 상태 코드 | 구분 | `error.type` (또는 응답 형태) | 발생 상황 및 설명 | FE 권장 처리 |
|:---------:|:----:|-------------------------------|-------------------|--------------|
| `200` | 공통 | 성공 응답 (`data` 또는 DTO) | 요청 정상 처리 완료 | 정상 플로우 진행 |
| `204` | 인증 | 본문 없음 (`No Content`) | 로그아웃(`POST /api/auth/logout`) 처리 완료 | 로컬 토큰 삭제 및 로그아웃 처리 |
| `302` | 리다이렉트 | 본문 없음 (`Location` 헤더) | 단축 링크 접근 시 원본 URL로 리다이렉트 | 브라우저 자동 이동 |
| `400` | 공통 | `INVALID_REQUEST` | 필수 파라미터 누락, JSON 형식/타입/길이 오류, 날짜 포맷 오류, 입력 검증 실패 | 입력 폼에서 수정 후 재제출 |
| `400` | 인증 | `{ "message": "지원하지 않는 로그인 방식입니다: {provider}" }` | 존재하지 않거나 비활성화된 소셜 provider로 로그인 요청 | 해당 소셜 로그인 버튼 숨김 (`VITE_SOCIAL_PROVIDERS`) |
| `400` | 인증 | `{ "message": "소셜 로그인 처리에 실패했습니다. 다시 시도해주세요." }` | 인가 코드 만료·재사용 등 소셜 provider API 호출 실패 | 로그인 화면으로 이동 |
| `400` | 링크 | `INVALID_EXPIRATION` | 만료일 규칙 위반 (과거/현재 시각 지정, 최대 기간 3년 초과, `null` 전달 등) | 만료일 수정 안내 |
| `400` | 링크 | `LINK_LIMIT_EXCEEDED` | 사용자당 생성 가능한 최대 링크 개수(기본 100개) 초과 | 기존 링크 정리 안내 |
| `401` | 공통 | `UNAUTHORIZED` (`MISSING_TOKEN` / `INVALID_TOKEN`) | 인증 필요 API(`/api/**`)에서 Access Token 누락·만료·위조·형식 오류 | `/api/auth/reissue`로 토큰 재발급 후 재시도 |
| `401` | 인증 | `{ "message": "유효하지 않은 refresh token입니다" }` | 토큰 재발급(`reissue`) 시 존재하지 않거나 만료된 Refresh Token 전달 | 저장된 토큰 삭제 후 로그인 화면으로 이동 |
| `403` | 인증 | `{ "message": "탈퇴한 사용자입니다: {userId}" }` | 탈퇴한 회원이 로그인(`login`), 회원가입(`signup`), 토큰 재발급(`reissue`) 시도 | 탈퇴 계정 안내 후 로그인 화면으로 이동 |
| `403` | 링크·통계 | `NOT_LINK_OWNER` | 본인이 생성하지 않은 링크에 대한 수정·삭제·통계 조회 시도 (`details`에 `linkId` 포함) | 권한 없음 안내 |
| `404` | 링크·통계 | `LINK_NOT_FOUND` | 요청한 링크가 존재하지 않거나 이미 삭제(Soft Delete)된 상태 | 목록 화면으로 이동 또는 안내 |
| `404` | 리다이렉트 | 본문 없음 (`Not Found`) | 리다이렉트(`GET /{slug}`) 시 슬러그 미존재·삭제됨·만료됨 | 404 안내 페이지 노출 |
| `410` | 인증 | `{ "message": "가입 시간이 만료되었습니다. 다시 로그인해주세요." }` | 회원가입(`signup`) 시 만료(15분 경과)되었거나 이미 사용된 `signupToken` 전달 | 안내 후 로그인 화면으로 이동 |
| `500` | 공통 | `INTERNAL_SERVER_ERROR` | 서버 내부 오류 | 재시도 안내 |
| `500` | 인증 | `{ "message": "일시적인 오류로 가입을 진행할 수 없습니다. 잠시 후 다시 시도해주세요." }` | 로그인·회원가입 시 가입 대기 세션 저장소(Redis) 장애 | 잠시 후 재시도 안내 |
| `503` | 헬스체크 | `{ "status": "DOWN" }` | Readiness 점검(`GET /health/ready`) 시 DB·Redis 등 외부 의존성 연결 실패 | 트래픽 라우팅 제외 (인프라) |

---

## 7. 후속 논의 항목

- [ ] **에러 응답 형식 단일화 여부**: 현재 인증 도메인 예외(`AuthExceptionHandler`)는 `{ "message": "..." }` 형태만 반환하고, 공통·링크·통계 예외(`GlobalExceptionHandler`)는 `ApiErrorResponse`(`code`, `error.type`, `error.message`, `error.details`) 구조를 반환하여 프론트엔드가 두 형식을 모두 처리해야 함. 이를 `ApiErrorResponse` 하나로 통일할지 결정 필요.
- [ ] **탈퇴 회원(`403`) 메시지 내 내부 식별자(`userId`) 노출 제거 여부**: 현재 `403 Forbidden` 에러 메시지(`"탈퇴한 사용자입니다: {userId}"`)에 서버 내부 `userId`가 포함됨. 클라이언트 응답 메시지에서 이를 제외할지 검토 필요.
- [ ] **내 정보 조회 API (`GET /api/auth/me`) 추가 여부**: 로그인 및 가입 완료 응답이 토큰만 반환하도록 변경됨에 따라, 프론트엔드 헤더 등에 사용자 닉네임·프로필 이미지를 표시하기 위한 내 정보 조회 API 신설 여부 결정 필요.
- [ ] **네이버 로그인(`B13`) `state` 파라미터 필수 검증 여부**: 로그인 요청 Body로 `state`를 전달받는 구조까지는 확정되었으나, 네이버 로그인 요청 시 백엔드에서 필수 필드로 강제 검증할지 보류 상태.
- [ ] **Refresh Token 보관 위치 (FE 저장소 vs `HttpOnly` 쿠키)**: 현재는 응답 Body로 내려주어 프론트엔드에서 보관하고 있으나, 보안 강화를 위해 `HttpOnly` 쿠키 방식으로 전환할지 논의 필요.

