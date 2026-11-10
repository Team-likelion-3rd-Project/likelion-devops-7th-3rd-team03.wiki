# API 명세서 — Snipy

| 항목 | 내용 |
|------|------|
| 서비스 | Snipy (`management-service`: 인증·워크스페이스·링크·통계·알림, `redirect-service`: 리다이렉트) |
| 인증 | `Authorization: Bearer <accessToken>` (인증 불필요: `/api/auth/**` 4개 엔드포인트, `/actuator/health/**`, `/actuator/info`, 리다이렉트 `GET /{slug}`) |
| Base URL (운영) | `https://snipy.life` (`/api/**`는 `management-service`, 나머지 경로는 `redirect-service`로 라우팅) |
| Base URL (로컬) | `http://localhost:8080` |
| 데이터 형식 | JSON (`Content-Type: application/json; charset=UTF-8`) |

---

## 공통 규칙

### 1. 성공 응답 형식
- **인증 API와 회원 탈퇴를 제외한 모든 `/api/**`**: 공통 응답 래퍼(`code`, `data`, `message`)를 사용합니다. 반환할 데이터가 없는 삭제·나가기 요청은 `data`가 `null`입니다.
```json
{
  "code": 200,
  "data": {},
  "message": "요청이 성공했습니다."
}
```
- **인증 API (`/api/auth/**`)**: 공통 래퍼 없이 응답 객체(`LoginResponse`, `TokenResponse`)를 직접 반환하며, 로그아웃은 `204 No Content`(본문 없음)를 반환합니다.
- **회원 탈퇴 (`DELETE /api/users/me`)**: `204 No Content`(본문 없음)를 반환합니다.

### 2. 실패 응답 형식
현재 예외 처리 핸들러에 따라 두 가지 에러 응답 형식이 함께 사용됩니다.

- **공통 형식 (`ApiErrorResponse`)** — 입력값 검증 실패(`400`), Access Token 누락·만료(`401`), 워크스페이스·링크·통계 도메인 오류:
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
- **인증 도메인 형식 (`AuthExceptionHandler`)** — 소셜 로그인 실패·미지원 provider(`400`), Refresh Token 오류(`401`), 탈퇴 회원(`403`), 가입 세션 만료(`410`), 가입 세션 Redis 장애(`500`), 소셜 provider 응답 지연(`504`):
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
- **날짜/시간 형식**: 모든 일시(DateTime)는 UTC 기준 ISO-8601 형식(`YYYY-MM-DD'T'HH:mm:ss'Z'`), 통계 조회 일자(Date)는 KST 기준 `YYYY-MM-DD` 형식 사용

### 4. 워크스페이스 권한 규칙
링크·통계·알림·멤버 API는 모두 경로의 `workspaceId`(UUID) 기준으로 권한을 확인합니다.

| 필요 권한 | API |
|-----------|-----|
| 로그인한 사용자 | 내 워크스페이스 목록, 워크스페이스 생성, 초대 코드로 합류 |
| 워크스페이스 멤버 (`ADMIN`, `MEMBER`) | 링크 생성·목록·수정·삭제, 통계 조회, 알림 조회, 멤버 목록 조회, 나가기 |
| 워크스페이스 관리자 (`ADMIN`) | 이름 변경, 삭제, 멤버 역할 변경, 멤버 내보내기, 초대 코드 조회·재발급 |

- 워크스페이스가 없거나, 삭제됐거나, 요청한 사용자가 멤버가 아니면 세 경우를 구분하지 않고 모두 `404 WORKSPACE_NOT_FOUND`를 반환합니다. 멤버가 아닌 사용자에게 다른 워크스페이스의 존재 여부를 드러내지 않기 위해서입니다.
- 멤버이지만 관리자 권한이 필요한 작업을 요청하면 `403 WORKSPACE_ACCESS_DENIED`를 반환합니다.
- 링크는 워크스페이스가 소유하므로, 멤버라면 다른 멤버가 만든 링크도 수정·삭제할 수 있습니다.

---

## 1. Health Check

> 두 서비스(`management-service`, `redirect-service`) 모두 같은 경로를 제공하며, 쿠버네티스 probe가 사용합니다.

### 1.1 `GET /actuator/health/liveness` — Liveness Probe (인증 불필요)
애플리케이션 프로세스가 정상적으로 실행 중인지 확인합니다.

**응답 (200 OK)**
```json
{
  "status": "UP"
}
```

### 1.2 `GET /actuator/health/readiness` — Readiness Probe (인증 불필요)
애플리케이션이 트래픽을 처리할 준비가 되었는지 확인합니다. 준비 상태와 함께 DB, Redis 연결 상태를 포함해 판단하며, 상세 항목은 응답하지 않습니다(`show-details: never`).

**응답 (200 OK)**
```json
{
  "status": "UP"
}
```

**응답 (503 Service Unavailable) — DB 또는 Redis 연결 실패**
```json
{
  "status": "DOWN"
}
```

### 1.3 `GET /actuator/info` — 빌드 정보 (인증 불필요)
실행 중인 애플리케이션 이름과 빌드 커밋 SHA를 반환합니다. 배포 후 어떤 버전이 실행 중인지 확인할 때 사용합니다.

**응답 (200 OK)**
```json
{
  "app": {
    "name": "management-service",
    "commit": "3367437..."
  }
}
```

---

## 2. 사용자 인증·회원 API

> **참고:** 인증 API 4개(`/api/auth/**`)는 `SecurityConfig`에 `permitAll`로 등록되어 있어 `Authorization` 헤더가 필요하지 않으며, 응답 시 공통 래퍼(`code`, `data`, `message`) 없이 DTO를 직접 반환합니다.

### 2.1 `POST /api/auth/{provider}/login` — 소셜 로그인 (인증 불필요)
프론트엔드가 소셜 provider로부터 받은 인가 코드를 전달하면, 백엔드가 토큰 교환 및 사용자 조회를 수행한 뒤 `(provider, socialId)`로 회원을 조회합니다. 가입된 회원은 즉시 토큰을 발급받고, 미가입 사용자는 회원을 생성하지 않고 가입 대기 세션(`signupToken`, 15분 유효)을 발급받습니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `provider` | path | String | Y | 소셜 로그인 제공자 (`kakao`, `google`, `naver` — 대소문자 무관) |
| `code` | body | String | Y | 소셜 인가 서버가 발급한 인가 코드 |
| `state` | body | String | 조건부 | OAuth CSRF 방지용 state (`naver`는 필수, 나머지는 생략 가능) |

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

**응답 (400 Bad Request) — `naver` 로그인에서 `state` 누락**
```json
{
  "message": "로그인 요청에 state가 필요합니다: naver"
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

**응답 (504 Gateway Timeout) — 소셜 provider가 제한 시간 안에 응답하지 않음**
```json
{
  "message": "소셜 로그인 서비스가 응답하지 않습니다. 잠시 후 다시 시도해 주세요."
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
- 가입과 같은 트랜잭션에서 개인 워크스페이스("내 워크스페이스")가 만들어지고, 가입한 사용자가 그 워크스페이스의 관리자로 등록됩니다.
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

### 2.5 `DELETE /api/users/me` — 회원 탈퇴 (인증 필요)
로그인한 사용자를 탈퇴 처리합니다. 성공하면 프론트엔드는 보관 중인 토큰을 지우고 로그인 화면으로 이동합니다.

**요청**
- 요청 본문 없음 (`Authorization` 헤더의 Access Token으로 사용자를 식별)

**응답 (204 No Content)**
- 응답 본문 없음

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

**처리 규칙**
- **개인정보 파기**: 회원 행은 지우지 않고 `status`를 `WITHDRAWN`으로 바꾼 뒤 닉네임(`탈퇴한 사용자`), 이메일(빈 문자열), 프로필 이미지(`null`)를 파기합니다. `social_id`를 비워 같은 소셜 계정으로 다시 가입할 수 있습니다.
- **토큰**: 해당 사용자의 Refresh Token을 모두 삭제합니다.
- **워크스페이스 정리**
  - 본인의 개인 워크스페이스는 삭제하고 소속 링크를 비활성화합니다. 초대된 멤버도 더 이상 접근할 수 없습니다.
  - 혼자 남은 공유 워크스페이스는 삭제하고 소속 링크를 비활성화합니다.
  - 유일한 관리자인 공유 워크스페이스는 가장 먼저 합류한 멤버에게 관리자를 넘긴 뒤 빠집니다.
  - 그 밖의 공유 워크스페이스에서는 본인의 멤버십만 지웁니다. 본인이 만든 링크는 워크스페이스 소유라 그대로 남습니다.

---

## 3. 워크스페이스 (Workspace) API

### 3.1 `GET /api/workspaces` — 내 워크스페이스 목록 조회 (인증 필요)
로그인한 사용자가 속한 워크스페이스 목록을 조회합니다.

**요청**
- 파라미터 없음

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": [
    {
      "workspaceId": "3f2b8c1a-1d2e-4f5a-9b6c-7d8e9f0a1b2c",
      "name": "내 워크스페이스",
      "personal": true,
      "role": "ADMIN",
      "createdAt": "2026-10-20T01:00:00Z"
    },
    {
      "workspaceId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "name": "마케팅팀",
      "personal": false,
      "role": "MEMBER",
      "createdAt": "2026-11-01T03:00:00Z"
    }
  ],
  "message": "워크스페이스 목록 조회 성공"
}
```
- `role`은 요청한 사용자의 역할(`ADMIN`, `MEMBER`)입니다.
- **정렬 기준**: 개인 워크스페이스가 먼저 오고, 나머지는 합류한 순서(`joinedAt ASC`)입니다.
- 삭제된 워크스페이스는 목록에 나오지 않습니다.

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

### 3.2 `POST /api/workspaces` — 워크스페이스 생성 (인증 필요)
새 공유 워크스페이스를 만들고, 요청한 사용자를 관리자로 등록합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `name` | body | String | Y | 워크스페이스 이름 (공백만 불가, 최대 50자, 앞뒤 공백은 제거해 저장) |

```json
{
  "name": "마케팅팀"
}
```

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "workspaceId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "name": "마케팅팀",
    "personal": false,
    "role": "ADMIN",
    "createdAt": "2026-11-01T03:00:00Z"
  },
  "message": "워크스페이스가 생성되었습니다."
}
```

**응답 (400 Bad Request) — 이름 누락·공백·50자 초과**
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

### 3.3 `PATCH /api/workspaces/{workspaceId}` — 워크스페이스 이름 변경 (인증 필요 / 관리자)
워크스페이스 이름을 바꿉니다. 개인 워크스페이스도 이름은 바꿀 수 있습니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
| `name` | body | String | Y | 새 이름 (공백만 불가, 최대 50자, 앞뒤 공백은 제거해 저장) |

```json
{
  "name": "퍼포먼스 마케팅팀"
}
```

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "workspaceId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "name": "퍼포먼스 마케팅팀",
    "personal": false,
    "role": "ADMIN",
    "createdAt": "2026-11-01T03:00:00Z"
  },
  "message": "워크스페이스 이름이 변경되었습니다."
}
```

**응답 (400 Bad Request) — 이름 누락·공백·50자 초과**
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

**응답 (403 Forbidden) — 멤버이지만 관리자 권한이 필요한 작업**
```json
{
  "code": 403,
  "error": {
    "type": "WORKSPACE_ACCESS_DENIED",
    "message": "워크스페이스 관리자만 할 수 있습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```


---

### 3.4 `DELETE /api/workspaces/{workspaceId}` — 워크스페이스 삭제 (인증 필요 / 관리자)
공유 워크스페이스를 삭제하고 소속 링크를 모두 비활성화합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": null,
  "message": "워크스페이스가 삭제되었습니다."
}
```
- **소프트 삭제**: 워크스페이스는 `status = DELETED`로 바꾸고, 소속 링크는 `is_visible = false`로 바꿉니다. 비활성화된 링크의 단축 URL은 즉시 `404`를 반환합니다.
- 다른 멤버가 남아 있으면 삭제할 수 없습니다. 멤버를 모두 내보낸 뒤 삭제합니다.

**응답 (403 Forbidden) — 멤버이지만 관리자 권한이 필요한 작업**
```json
{
  "code": 403,
  "error": {
    "type": "WORKSPACE_ACCESS_DENIED",
    "message": "워크스페이스 관리자만 할 수 있습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (409 Conflict) — 개인 워크스페이스 삭제 시도**
```json
{
  "code": 409,
  "error": {
    "type": "PERSONAL_WORKSPACE_UNDELETABLE",
    "message": "개인 워크스페이스는 삭제할 수 없습니다.",
    "details": {}
  }
}
```

**응답 (409 Conflict) — 요청한 관리자 외에 다른 멤버가 남아 있음**
```json
{
  "code": 409,
  "error": {
    "type": "WORKSPACE_HAS_MEMBERS",
    "message": "다른 멤버가 남아 있는 워크스페이스는 삭제할 수 없습니다. 멤버를 모두 내보낸 뒤 삭제해주세요.",
    "details": {}
  }
}
```


---

## 4. 멤버·초대 (Member) API

### 4.1 `GET /api/workspaces/{workspaceId}/members` — 멤버 목록 조회 (인증 필요)
워크스페이스의 멤버와 역할을 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": [
    {
      "userId": "9b2f0c1e-3a4d-4e5f-8a6b-7c8d9e0f1a2b",
      "nickname": "홍길동",
      "email": "user@example.com",
      "profileImageUrl": "https://...",
      "role": "ADMIN",
      "joinedAt": "2026-11-01T03:00:00Z",
      "me": true
    },
    {
      "userId": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
      "nickname": "김철수",
      "email": "kim@example.com",
      "profileImageUrl": "https://...",
      "role": "MEMBER",
      "joinedAt": "2026-11-03T05:00:00Z",
      "me": false
    }
  ],
  "message": "멤버 목록 조회 성공"
}
```
- 닉네임은 중복될 수 있어 팀원끼리 구분할 수 있도록 이메일을 함께 반환합니다.
- `me`는 요청한 사용자 본인인지 여부입니다.
- **정렬 기준**: 관리자가 먼저 오고, 같은 역할 안에서는 합류한 순서(`joinedAt ASC`)입니다.

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```


---

### 4.2 `PATCH /api/workspaces/{workspaceId}/members/{targetUserId}` — 멤버 역할 변경 (인증 필요 / 관리자)
멤버를 관리자로 지정하거나, 관리자를 멤버로 바꿉니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
| `targetUserId` | path | String | Y | 대상 멤버의 사용자 UUID (멤버 목록의 `userId`) |
| `role` | body | String | Y | `ADMIN` 또는 `MEMBER` |

```json
{
  "role": "ADMIN"
}
```

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "userId": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
    "nickname": "김철수",
    "email": "kim@example.com",
    "profileImageUrl": "https://...",
    "role": "ADMIN",
    "joinedAt": "2026-11-03T05:00:00Z",
    "me": false
  },
  "message": "멤버 역할이 변경되었습니다."
}
```
- 이미 같은 역할이면 아무것도 바꾸지 않고 `200 OK`를 반환합니다.
- 다른 관리자가 남아 있다면 관리자가 자기 자신을 멤버로 바꿀 수도 있습니다.

**응답 (400 Bad Request) — `role` 누락 또는 허용하지 않는 값**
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

**응답 (403 Forbidden) — 멤버이지만 관리자 권한이 필요한 작업**
```json
{
  "code": 403,
  "error": {
    "type": "WORKSPACE_ACCESS_DENIED",
    "message": "워크스페이스 관리자만 할 수 있습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 대상 사용자가 이 워크스페이스의 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_MEMBER_NOT_FOUND",
    "message": "워크스페이스 멤버를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (409 Conflict) — 개인 워크스페이스 주인을 멤버로 강등**
```json
{
  "code": 409,
  "error": {
    "type": "PERSONAL_WORKSPACE_OWNER",
    "message": "개인 워크스페이스의 주인은 강등하거나 내보낼 수 없습니다.",
    "details": {}
  }
}
```

**응답 (409 Conflict) — 마지막 관리자를 멤버로 강등**
```json
{
  "code": 409,
  "error": {
    "type": "LAST_ADMIN",
    "message": "마지막 관리자는 강등하거나 나갈 수 없습니다. 다른 멤버를 관리자로 지정한 뒤 다시 시도해주세요.",
    "details": {}
  }
}
```


---

### 4.3 `DELETE /api/workspaces/{workspaceId}/members/{targetUserId}` — 멤버 내보내기 (인증 필요 / 관리자)
관리자가 다른 멤버를 워크스페이스에서 내보냅니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
| `targetUserId` | path | String | Y | 대상 멤버의 사용자 UUID (멤버 목록의 `userId`) |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": null,
  "message": "멤버를 내보냈습니다."
}
```
- 내보낸 사람이 알고 있는 코드로 바로 다시 합류하지 못하도록, 초대 코드가 발급돼 있으면 새 코드로 재발급합니다.
- 내보낸 멤버가 만든 링크는 워크스페이스 소유라 그대로 남습니다.

**응답 (400 Bad Request) — 관리자가 자기 자신을 내보냄**
```json
{
  "code": 400,
  "error": {
    "type": "CANNOT_REMOVE_SELF",
    "message": "자기 자신은 내보낼 수 없습니다. 나가기를 이용해주세요.",
    "details": {}
  }
}
```

**응답 (403 Forbidden) — 멤버이지만 관리자 권한이 필요한 작업**
```json
{
  "code": 403,
  "error": {
    "type": "WORKSPACE_ACCESS_DENIED",
    "message": "워크스페이스 관리자만 할 수 있습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 대상 사용자가 이 워크스페이스의 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_MEMBER_NOT_FOUND",
    "message": "워크스페이스 멤버를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (409 Conflict) — 개인 워크스페이스 주인을 내보냄**
```json
{
  "code": 409,
  "error": {
    "type": "PERSONAL_WORKSPACE_OWNER",
    "message": "개인 워크스페이스의 주인은 강등하거나 내보낼 수 없습니다.",
    "details": {}
  }
}
```


---

### 4.4 `POST /api/workspaces/{workspaceId}/leave` — 워크스페이스 나가기 (인증 필요)
요청한 사용자가 워크스페이스에서 스스로 나갑니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": null,
  "message": "워크스페이스에서 나갔습니다."
}
```
- 남의 개인 워크스페이스에 초대된 멤버는 나갈 수 있습니다.
- 본인이 만든 링크는 워크스페이스 소유라 그대로 남습니다.

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (409 Conflict) — 개인 워크스페이스 주인이 나가기 시도**
```json
{
  "code": 409,
  "error": {
    "type": "PERSONAL_WORKSPACE_LEAVE",
    "message": "개인 워크스페이스는 나갈 수 없습니다.",
    "details": {}
  }
}
```

**응답 (409 Conflict) — 혼자 남은 멤버가 나가기 시도**
```json
{
  "code": 409,
  "error": {
    "type": "SOLE_MEMBER_CANNOT_LEAVE",
    "message": "혼자 남은 워크스페이스는 나갈 수 없습니다. 워크스페이스를 삭제해주세요.",
    "details": {}
  }
}
```

**응답 (409 Conflict) — 마지막 관리자가 나가기 시도**
```json
{
  "code": 409,
  "error": {
    "type": "LAST_ADMIN",
    "message": "마지막 관리자는 강등하거나 나갈 수 없습니다. 다른 멤버를 관리자로 지정한 뒤 다시 시도해주세요.",
    "details": {}
  }
}
```


---

### 4.5 `GET /api/workspaces/{workspaceId}/invite-code` — 초대 코드 조회 (인증 필요 / 관리자)
워크스페이스의 초대 코드를 조회합니다. 아직 발급된 코드가 없으면 이때 발급합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "inviteCode": "K7MNP2QRS4TV"
  },
  "message": "초대 코드 조회 성공"
}
```
- **코드 형식**: 대문자와 숫자 12자리입니다. 손으로 옮겨 적을 때 헷갈리는 `0`/`O`, `1`/`I`는 쓰지 않습니다.
- 워크스페이스당 코드는 하나이며, 처음 조회할 때 발급됩니다.

**응답 (403 Forbidden) — 멤버이지만 관리자 권한이 필요한 작업**
```json
{
  "code": 403,
  "error": {
    "type": "WORKSPACE_ACCESS_DENIED",
    "message": "워크스페이스 관리자만 할 수 있습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```


---

### 4.6 `POST /api/workspaces/{workspaceId}/invite-code` — 초대 코드 재발급 (인증 필요 / 관리자)
초대 코드를 새로 발급합니다. 이전 코드로는 더 이상 합류할 수 없습니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "inviteCode": "W3XYZ5ABC6DE"
  },
  "message": "초대 코드가 재발급되었습니다."
}
```

**응답 (403 Forbidden) — 멤버이지만 관리자 권한이 필요한 작업**
```json
{
  "code": 403,
  "error": {
    "type": "WORKSPACE_ACCESS_DENIED",
    "message": "워크스페이스 관리자만 할 수 있습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```


---

### 4.7 `POST /api/workspaces/join` — 초대 코드로 합류 (인증 필요)
초대 코드를 입력해 워크스페이스에 합류합니다. 합류한 사용자는 멤버(`MEMBER`)로 시작합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `inviteCode` | body | String | Y | 초대 코드 (최대 16자, 앞뒤 공백 제거·대문자 변환 후 비교) |

```json
{
  "inviteCode": "k7mnp2qrs4tv"
}
```

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "workspaceId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "name": "마케팅팀",
    "personal": false,
    "role": "MEMBER",
    "createdAt": "2026-11-01T03:00:00Z"
  },
  "message": "워크스페이스에 참여했습니다."
}
```

**응답 (400 Bad Request) — 코드 누락·공백·16자 초과**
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

**응답 (404 Not Found) — 형식이 맞지 않거나, 없거나, 재발급으로 무효가 됐거나, 삭제된 워크스페이스의 코드**
```json
{
  "code": 404,
  "error": {
    "type": "INVALID_INVITE_CODE",
    "message": "유효하지 않은 초대 코드입니다.",
    "details": {}
  }
}
```

**응답 (409 Conflict) — 이미 멤버인 워크스페이스**
```json
{
  "code": 409,
  "error": {
    "type": "ALREADY_MEMBER",
    "message": "이미 참여 중인 워크스페이스입니다.",
    "details": {}
  }
}
```


---

## 5. 링크 관리 (Link) API

> 링크는 워크스페이스가 소유하므로 모든 링크 API는 `/api/workspaces/{workspaceId}/links` 아래에 있습니다. 멤버라면 누구나 워크스페이스의 모든 링크를 관리할 수 있습니다.

### 5.1 `POST /api/workspaces/{workspaceId}/links` — 단축 링크 생성 (인증 필요)
워크스페이스에 새 단축 링크를 만듭니다. 요청한 사용자는 링크를 만든 사람으로 기록됩니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
| `originalUrl` | body | String | Y | 호스트가 있는 절대 HTTP/HTTPS URL (최대 2048자) |
| `expiresAt` | body | DateTime | Y | 만료 시각 (UTC `Z` 형식, 현재보다 미래이며 최대 3년 이내) |
| `title` | body | String | N | 링크 표시용 제목 (최대 100자) |

```json
{
  "originalUrl": "https://example.com/very/long/path?query=1",
  "expiresAt": "2027-11-05T00:00:00Z",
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
    "shortUrl": "https://snipy.life/Ab3dE9f",
    "originalUrl": "https://example.com/very/long/path?query=1",
    "createdAt": "2026-11-05T12:00:00Z",
    "expiresAt": "2027-11-05T00:00:00Z",
    "status": "ACTIVE"
  },
  "message": "링크가 생성되었습니다."
}
```
- **링크 제한 개수**: 워크스페이스당 최대 100개 (삭제된 링크는 제외, 만료된 링크는 포함)
- **최대 만료 기간**: 3년
- **Slug 생성**: 랜덤 Base62 7자리 (기존 slug와 충돌하면 최대 10번까지 다시 생성)
- `status`는 응답 전용 값(`ACTIVE`, `EXPIRED`)이며 DB에 저장하지 않습니다.
- 생성한 링크는 즉시 리다이렉트 캐시에 반영됩니다.

**응답 (400 Bad Request) — 필수 값 누락, URL 형식 오류, `expiresAt` 누락 또는 UTC가 아닌 오프셋, title 100자 초과**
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

**응답 (400 Bad Request) — 만료일 규칙 위반 (현재 시각 이전·같음, 최대 3년 초과)**
```json
{
  "code": 400,
  "error": {
    "type": "INVALID_EXPIRATION",
    "message": "만료일은 현재보다 미래이며 허용 기간 이내여야 합니다.",
    "details": {}
  }
}
```

**응답 (400 Bad Request) — 워크스페이스의 최대 링크 개수(100개) 초과**
```json
{
  "code": 400,
  "error": {
    "type": "LINK_LIMIT_EXCEEDED",
    "message": "생성 가능한 링크 개수를 초과했습니다.",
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

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```


---

### 5.2 `GET /api/workspaces/{workspaceId}/links` — 링크 목록 조회 (인증 필요)
워크스페이스의 링크 목록을 페이지 단위로 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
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
        "shortUrl": "https://snipy.life/Ab3dE9f",
        "originalUrl": "https://example.com/very/long/path?query=1",
        "createdAt": "2026-11-05T12:00:00Z",
        "expiresAt": "2027-11-05T00:00:00Z",
        "createdBy": {
          "userId": "9b2f0c1e-3a4d-4e5f-8a6b-7c8d9e0f1a2b",
          "nickname": "홍길동",
          "profileImageUrl": "https://..."
        }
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
- `createdBy`는 링크를 만든 사람입니다. 회원 정보를 찾을 수 없거나 탈퇴한 사용자면 `null`입니다.
- 조회 결과가 없어도 `200 OK`와 빈 배열(`"links": []`)을 반환합니다.
- **조회 조건**: 삭제되지 않은(`is_visible = true`) 링크만 조회합니다. 만료된 링크는 목록에 포함되며, 만료 여부는 `expiresAt`으로 판단합니다.
- **정렬 기준**: 최신순 (`createdAt DESC`, 같은 시각이면 내부 `id DESC`)

**응답 (400 Bad Request) — `page`가 음수이거나 `size`가 1 미만·100 초과**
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

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```


---

### 5.3 `PATCH /api/workspaces/{workspaceId}/links/{linkId}` — 단축 링크 수정 (인증 필요)
링크의 원본 URL, 제목, 만료일 중 원하는 값만 수정합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
| `linkId` | path | String | Y | 링크 UUID |
| `originalUrl` | body | String | N | 새 원본 URL (생성과 같은 규칙) |
| `title` | body | String | N | 새 제목 (최대 100자) |
| `expiresAt` | body | DateTime | N | 새 만료 시각 (생성과 같은 규칙) |

```json
{
  "title": "my-blog-2026",
  "expiresAt": "2028-01-01T00:00:00Z"
}
```

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "linkId": "550e8400-e29b-41d4-a716-446655440001",
    "title": "my-blog-2026",
    "shortUrl": "https://snipy.life/Ab3dE9f",
    "originalUrl": "https://example.com/very/long/path?query=1",
    "createdAt": "2026-11-05T12:00:00Z",
    "expiresAt": "2028-01-01T00:00:00Z"
  },
  "message": "링크가 수정되었습니다."
}
```
- 세 필드 중 하나 이상은 보내야 합니다. 보내지 않거나 `null`인 필드는 기존 값을 유지하며, 제목을 지우는 기능은 지원하지 않습니다.
- slug는 바뀌지 않으며, 수정한 값은 즉시 리다이렉트 캐시에 반영됩니다.

**응답 (400 Bad Request) — 수정할 필드 없음, URL 형식 오류, UTC가 아닌 오프셋, title 100자 초과**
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

**응답 (400 Bad Request) — 만료일 규칙 위반 (현재 시각 이전·같음, 최대 3년 초과)**
```json
{
  "code": 400,
  "error": {
    "type": "INVALID_EXPIRATION",
    "message": "만료일은 현재보다 미래이며 허용 기간 이내여야 합니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 링크가 없거나 이미 삭제됐거나 다른 워크스페이스의 링크**
```json
{
  "code": 404,
  "error": {
    "type": "LINK_NOT_FOUND",
    "message": "링크를 찾을 수 없습니다.",
    "details": {}
  }
}
```


---

### 5.4 `DELETE /api/workspaces/{workspaceId}/links/{linkId}` — 단축 링크 삭제 (인증 필요)
링크를 삭제합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
| `linkId` | path | String | Y | 링크 UUID |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": null,
  "message": "링크가 삭제되었습니다."
}
```
- **소프트 삭제**: 행을 지우지 않고 `is_visible = false`로 바꿔 통계 데이터(FK)를 보존합니다. 삭제한 링크는 워크스페이스 링크 개수에서 빠집니다.
- 삭제 즉시 리다이렉트 캐시에 반영되어 단축 URL은 `404`를 반환합니다.
- 삭제한 링크는 목록·통계·알림 조회 대상에서 제외됩니다.

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — 링크가 없거나 이미 삭제됐거나 다른 워크스페이스의 링크**
```json
{
  "code": 404,
  "error": {
    "type": "LINK_NOT_FOUND",
    "message": "링크를 찾을 수 없습니다.",
    "details": {}
  }
}
```


---

## 6. 통계 (Stats) API

> 통계는 워크스페이스 단위로 조회합니다. 응답은 항상 `groups` 배열로 감싸며, 묶는 방식은 아래와 같습니다.
>
> - `linkIds`를 생략하면 워크스페이스의 삭제되지 않은 링크 전체를 합산한 묶음 하나를 반환합니다(`linkId`, `projectId` 모두 `null`).
> - `linkIds`를 보내면 링크마다 묶음 하나를 요청한 순서대로 반환합니다(같은 ID는 한 번만).
> - 여러 링크를 합산하는 묶음에서 클릭 수는 더하고, 방문자 수는 링크별 방문자의 합이라 여러 링크를 방문한 사람을 중복해서 셉니다(실시간 API 제외).

### 6.1 `GET /api/workspaces/{workspaceId}/stats/daily` — 일별 클릭·방문자 조회 (인증 필요)
기간 안의 날짜별 클릭 수와 방문자 수, 기간 요약을 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
| `linkIds` | query | String[] | N | 조회할 링크 UUID 목록 (1~20개, `linkIds=a&linkIds=b` 또는 `linkIds=a,b`). 생략하면 워크스페이스 전체 |
| `projectIds` | query | String[] | N | 현재 미지원. 보내면 `400` |
| `from` | query | Date | Y | 조회 시작일 (KST, `YYYY-MM-DD`) |
| `to` | query | Date | Y | 조회 종료일 (KST, `YYYY-MM-DD`, `from` 이후이며 최대 90일 범위) |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "groups": [
      {
        "linkId": null,
        "projectId": null,
        "daily": [
          {
            "date": "2026-11-03",
            "clickCount": 120,
            "visitorCount": 95
          },
          {
            "date": "2026-11-04",
            "clickCount": 0,
            "visitorCount": 0
          },
          {
            "date": "2026-11-05",
            "clickCount": 210,
            "visitorCount": 160
          }
        ],
        "summary": {
          "totalClicks": 330,
          "sumOfDailyVisitors": 255,
          "avgDailyClicks": 165.0,
          "peakClicks": 210,
          "activeDays": 2
        }
      }
    ]
  },
  "message": "통계 조회 성공"
}
```
- 기간 안의 모든 날짜를 반환하며, 클릭이 없는 날은 `0`입니다.
- **확정값과 잠정값**: 어제까지는 배치가 집계한 확정값이고, 기간에 오늘(KST)이 들어 있으면 오늘 값은 Redis의 실시간 잠정값으로 채웁니다. Redis가 응답하지 않으면 오늘 값은 `0`으로 반환합니다.
- **요약(`summary`)**
  - `totalClicks`: 기간 클릭 합계
  - `sumOfDailyVisitors`: 일별 방문자 수의 합 (같은 방문자가 여러 날 방문하면 날마다 셉니다)
  - `avgDailyClicks`: 클릭이 있었던 날(`activeDays`) 기준 일평균, 소수 첫째 자리
  - `peakClicks`: 하루 최대 클릭 수
  - `activeDays`: 클릭이 1건 이상 있었던 날 수

**응답 (400 Bad Request) — `from`·`to` 누락 또는 형식 오류, `from`이 `to`보다 늦음, 90일 초과, `linkIds` 20개 초과, `projectIds` 전달**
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

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — `linkIds` 중 이 워크스페이스에 없거나 삭제된 링크가 있음 (하나라도 있으면 전체 거절)**
```json
{
  "code": 404,
  "error": {
    "type": "LINK_NOT_FOUND",
    "message": "링크를 찾을 수 없습니다.",
    "details": {
      "linkIds": [
        "550e8400-e29b-41d4-a716-446655440009"
      ]
    }
  }
}
```


---

### 6.2 `GET /api/workspaces/{workspaceId}/stats/breakdown` — 분포 조회 (인증 필요)
기간 안의 클릭을 유입 경로, 기기, 운영체제, 브라우저, 국가, 지역, 시간대 중 하나의 기준으로 나눠 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
| `linkIds` | query | String[] | N | 조회할 링크 UUID 목록 (1~20개, `linkIds=a&linkIds=b` 또는 `linkIds=a,b`). 생략하면 워크스페이스 전체 |
| `projectIds` | query | String[] | N | 현재 미지원. 보내면 `400` |
| `type` | query | String | Y | 분포 기준 (`REFERRER`, `DEVICE`, `OS`, `BROWSER`, `COUNTRY`, `REGION`, `HOUR`, 대소문자 무관) |
| `from` | query | Date | Y | 조회 시작일 (KST, `YYYY-MM-DD`) |
| `to` | query | Date | Y | 조회 종료일 (KST, `YYYY-MM-DD`, `from` 이후이며 최대 90일 범위) |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "type": "REFERRER",
    "groups": [
      {
        "linkId": "550e8400-e29b-41d4-a716-446655440001",
        "projectId": null,
        "breakdown": [
          {
            "value": "INSTAGRAM",
            "clickCount": 180,
            "percentage": 54.5
          },
          {
            "value": "DIRECT",
            "clickCount": 100,
            "percentage": 30.3
          },
          {
            "value": "UNKNOWN",
            "clickCount": 50,
            "percentage": 15.2
          }
        ]
      }
    ]
  },
  "message": "통계 조회 성공"
}
```
- **값의 의미**

| `type` | `value` 예시 | 설명 |
|--------|-------------|------|
| `REFERRER` | `INSTAGRAM`, `DIRECT` | 수집 시점에 분류한 유입 경로 카테고리 |
| `DEVICE` | `MOBILE`, `DESKTOP`, `TABLET` | User-Agent로 판별한 기기 유형 |
| `OS` | `iOS`, `Android` | User-Agent로 판별한 운영체제 |
| `BROWSER` | `Chrome`, `Safari` | User-Agent로 판별한 브라우저 |
| `COUNTRY` | `KR` | 국가 코드 (CloudFront 위치 헤더, 없으면 언어 태그의 국가) |
| `REGION` | `KR-11` | 국가 코드와 시·도 코드를 합친 값 |
| `HOUR` | `09` | 클릭 시각(KST)의 시간, `00`~`23` |

- 원본 값이 없으면 `UNKNOWN`으로 집계합니다.
- **정렬 기준**: 클릭 수가 많은 순, 같으면 `value` 순입니다.
- `percentage`는 묶음 안의 비율(소수 첫째 자리)이며, 여러 링크를 합산하는 묶음은 클릭 수를 먼저 합한 뒤 비율을 다시 계산합니다.
- 분포는 배치가 집계한 값만 사용하므로 오늘 클릭은 포함되지 않습니다. 운영 환경은 1시간마다 오늘 날짜를 미리 집계합니다.

**응답 (400 Bad Request) — `type` 누락 또는 허용하지 않는 값, `from`·`to` 오류, 90일 초과, `linkIds` 20개 초과, `projectIds` 전달**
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

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — `linkIds` 중 이 워크스페이스에 없거나 삭제된 링크가 있음 (하나라도 있으면 전체 거절)**
```json
{
  "code": 404,
  "error": {
    "type": "LINK_NOT_FOUND",
    "message": "링크를 찾을 수 없습니다.",
    "details": {
      "linkIds": [
        "550e8400-e29b-41d4-a716-446655440009"
      ]
    }
  }
}
```


---

### 6.3 `GET /api/workspaces/{workspaceId}/stats/realtime` — 오늘 실시간 통계 조회 (인증 필요)
오늘(KST) 지금까지의 클릭 수와 순 방문자 수를 Redis에서 조회합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |
| `linkIds` | query | String[] | N | 조회할 링크 UUID 목록 (1~20개, `linkIds=a&linkIds=b` 또는 `linkIds=a,b`). 생략하면 워크스페이스 전체 |
| `projectIds` | query | String[] | N | 현재 미지원. 보내면 `400` |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "groups": [
      {
        "linkId": null,
        "projectId": null,
        "clickCount": 342,
        "uniqueVisitorCount": 280
      }
    ]
  },
  "message": "통계 조회 성공"
}
```
- **잠정값**: 봇 필터링을 적용하지 않은 실시간 값이며, 다음 날 배치가 원본 클릭 로그로 다시 집계한 값이 확정값입니다.
- `uniqueVisitorCount`는 링크별 HyperLogLog를 합쳐 계산하므로, 여러 링크를 합산하는 묶음에서도 같은 방문자를 한 번만 셉니다(근사값).

**응답 (400 Bad Request) — `linkIds` 20개 초과, `projectIds` 전달**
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

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```

**응답 (404 Not Found) — `linkIds` 중 이 워크스페이스에 없거나 삭제된 링크가 있음 (하나라도 있으면 전체 거절)**
```json
{
  "code": 404,
  "error": {
    "type": "LINK_NOT_FOUND",
    "message": "링크를 찾을 수 없습니다.",
    "details": {
      "linkIds": [
        "550e8400-e29b-41d4-a716-446655440009"
      ]
    }
  }
}
```


---

## 7. 알림 (Alert) API

### 7.1 `GET /api/workspaces/{workspaceId}/alerts` — 팀 알림 조회 (인증 필요)
워크스페이스 링크 중 확인이 필요한 링크(만료 임박, 방문자 급증)를 조회합니다. 알림은 저장하지 않고 조회할 때 계산합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `workspaceId` | path | String | Y | 워크스페이스 UUID |

**응답 (200 OK)**
```json
{
  "code": 200,
  "data": {
    "alerts": [
      {
        "type": "EXPIRING_SOON",
        "level": "ACTION",
        "link": {
          "linkId": "550e8400-e29b-41d4-a716-446655440001",
          "title": "my-blog",
          "shortUrl": "https://snipy.life/Ab3dE9f"
        },
        "detail": {
          "expiresAt": "2026-11-12T00:00:00Z",
          "daysLeft": 2
        }
      },
      {
        "type": "TRAFFIC_SPIKE",
        "level": "WATCH",
        "link": {
          "linkId": "550e8400-e29b-41d4-a716-446655440002",
          "title": "campaign-nov",
          "shortUrl": "https://snipy.life/Xy7kP2m"
        },
        "detail": {
          "todayClicks": 450,
          "avgDailyClicks": 120.5,
          "ratio": 3.7
        }
      }
    ]
  },
  "message": "알림 조회 성공"
}
```
- **대상**: 삭제되지 않았고 아직 만료되지 않은 링크

| `type` | 조건 | `level` | `detail` |
|--------|------|---------|----------|
| `EXPIRING_SOON` (만료 임박) | 지금부터 7일 안에 만료 (정확히 7일 뒤 포함) | 남은 일수 3일 이하면 `ACTION`, 아니면 `WATCH` | `expiresAt`(UTC), `daysLeft`(KST 날짜 기준, `0`이면 오늘 만료) |
| `TRAFFIC_SPIKE` (방문자 급증) | 오늘 클릭이 최근 7일(어제까지, KST) 일평균의 3배 이상 | `WATCH` | `todayClicks`, `avgDailyClicks`, `ratio`(소수 첫째 자리) |

- **급증 판단 기준**
  - 일평균은 최근 7일 클릭 합계를 7과 링크가 존재한 날 수 중 작은 값으로 나눕니다. 7일 안에 만든 링크의 평균이 낮게 계산되지 않게 하기 위해서입니다.
  - 일평균이 최소 기준(기본 10, `app.alerts.spike-min-avg-daily-clicks`) 미만이면 3배 비교가 의미가 없어 제외하며, 오늘 만든 링크도 비교할 과거가 없어 제외합니다.
  - Redis가 응답하지 않으면 오늘 클릭을 알 수 없어 급증 알림은 건너뛰고, 만료 임박 알림만 반환합니다.
- **정렬 기준**: `ACTION`이 먼저 오고, 같은 단계에서는 만료 임박(만료가 빠른 순), 방문자 급증(비율이 큰 순) 순서입니다.

**응답 (404 Not Found) — 워크스페이스가 없거나 삭제됐거나 멤버가 아님**
```json
{
  "code": 404,
  "error": {
    "type": "WORKSPACE_NOT_FOUND",
    "message": "워크스페이스를 찾을 수 없습니다.",
    "details": {}
  }
}
```


---

## 8. 링크 리다이렉트 API

> **⚠️ 주의:** 이 API는 `/api` 프리픽스를 사용하지 않으며, **도메인 루트(`https://snipy.life/{slug}`)**를 Base URL로 사용합니다.

### 8.1 `GET /{slug}` — 단축 링크 접근 및 리다이렉트 (인증 불필요)
사용자가 단축 URL에 접근할 때 원본 URL로 리다이렉트(`302 Found`) 처리합니다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|:---:|------|
| `slug` | path | String | Y | 조회할 단축 링크 슬러그 (생성 시 7자리 Base62, 대소문자 구분) |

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
- **캐시 처리**: Redis 캐시(`link:{slug}`, 10분)를 먼저 조회하며, Cache Miss인 경우에만 DB를 조회해 캐시를 채웁니다. 링크를 생성·수정·삭제하면 `management-service`가 캐시를 즉시 갱신합니다.
- **통계 처리**: 유효한 링크로 판별된 요청에 한해서만 클릭 이벤트를 만들며, 응답을 반환한 뒤 별도 스레드에서 실시간 카운터(Redis)와 원본 로그(운영: Firehose → S3, dev: 로그 파일 → SeaweedFS)에 기록합니다.
- **위치 정보**: 운영 환경에서는 CloudFront가 붙이는 `CloudFront-Viewer-Country`, `CloudFront-Viewer-Country-Region` 헤더로 국가·지역을 기록합니다. 응답에는 영향을 주지 않습니다.

---

---

## 9. 상태 코드 전체 요약

| 상태 코드 | 구분 | `error.type` (또는 응답 형태) | 발생 상황 및 설명 | FE 권장 처리 |
|:---------:|:----:|-------------------------------|-------------------|--------------|
| `200` | 공통 | 성공 응답 (`data` 또는 DTO) | 요청 정상 처리 완료 | 정상 플로우 진행 |
| `204` | 인증·회원 | 본문 없음 (`No Content`) | 로그아웃(`POST /api/auth/logout`), 회원 탈퇴(`DELETE /api/users/me`) 처리 완료 | 로컬 토큰 삭제 후 로그인 화면으로 이동 |
| `302` | 리다이렉트 | 본문 없음 (`Location` 헤더) | 단축 링크 접근 시 원본 URL로 리다이렉트 | 브라우저 자동 이동 |
| `400` | 공통 | `INVALID_REQUEST` | 필수 파라미터 누락, JSON 형식/타입/길이 오류, 날짜 형식·범위 오류, 입력 검증 실패 | 입력 폼에서 수정 후 재제출 |
| `400` | 인증 | `{ "message": "지원하지 않는 로그인 방식입니다: {provider}" }` | 존재하지 않거나 비활성화된 소셜 provider로 로그인 요청 | 해당 소셜 로그인 버튼 숨김 (`VITE_SOCIAL_PROVIDERS`) |
| `400` | 인증 | `{ "message": "로그인 요청에 state가 필요합니다: naver" }` | 네이버 로그인에서 `state` 누락 | 로그인 화면으로 이동 |
| `400` | 인증 | `{ "message": "소셜 로그인 처리에 실패했습니다. 다시 시도해주세요." }` | 인가 코드 만료·재사용 등 소셜 provider API 호출 실패 | 로그인 화면으로 이동 |
| `400` | 링크 | `INVALID_EXPIRATION` | 만료일 규칙 위반 (과거·현재 시각, 최대 기간 3년 초과) | 만료일 수정 안내 |
| `400` | 링크 | `LINK_LIMIT_EXCEEDED` | 워크스페이스의 최대 링크 개수(100개) 초과 | 기존 링크 정리 안내 |
| `400` | 멤버 | `CANNOT_REMOVE_SELF` | 관리자가 자기 자신을 내보내려 함 | 나가기 기능 안내 |
| `401` | 공통 | `UNAUTHORIZED` | 인증 필요 API(`/api/**`)에서 Access Token 누락·만료·위조·형식 오류 | `/api/auth/reissue`로 토큰 재발급 후 재시도 |
| `401` | 인증 | `{ "message": "유효하지 않은 refresh token입니다" }` | 토큰 재발급(`reissue`) 시 존재하지 않거나 만료된 Refresh Token 전달 | 저장된 토큰 삭제 후 로그인 화면으로 이동 |
| `403` | 인증 | `{ "message": "탈퇴한 사용자입니다: {userId}" }` | 탈퇴한 회원이 로그인(`login`), 회원가입(`signup`), 토큰 재발급(`reissue`) 시도 | 탈퇴 계정 안내 후 로그인 화면으로 이동 |
| `403` | 워크스페이스 | `WORKSPACE_ACCESS_DENIED` | 멤버가 관리자 전용 작업(이름 변경, 삭제, 역할 변경, 내보내기, 초대 코드) 요청 | 권한 없음 안내, 관리자 전용 버튼 숨김 |
| `404` | 워크스페이스 | `WORKSPACE_NOT_FOUND` | 워크스페이스가 없거나, 삭제됐거나, 요청한 사용자가 멤버가 아님 | 워크스페이스 목록 새로고침 후 이동 |
| `404` | 멤버 | `WORKSPACE_MEMBER_NOT_FOUND` | 역할 변경·내보내기 대상이 이 워크스페이스의 멤버가 아님 | 멤버 목록 새로고침 |
| `404` | 멤버 | `INVALID_INVITE_CODE` | 형식이 틀리거나, 없거나, 재발급으로 무효가 됐거나, 삭제된 워크스페이스의 초대 코드 | 코드 재확인 안내 |
| `404` | 링크·통계 | `LINK_NOT_FOUND` | 링크가 없거나 삭제됨. 통계 API는 `details.linkIds`에 찾지 못한 링크 목록 포함 | 목록 새로고침 또는 안내 |
| `404` | 리다이렉트 | 본문 없음 (`Not Found`) | 리다이렉트(`GET /{slug}`) 시 슬러그 미존재·삭제됨·만료됨 | 404 안내 페이지 노출 |
| `409` | 워크스페이스 | `PERSONAL_WORKSPACE_UNDELETABLE` | 개인 워크스페이스 삭제 시도 | 삭제 버튼 숨김 |
| `409` | 워크스페이스 | `WORKSPACE_HAS_MEMBERS` | 다른 멤버가 남아 있는 워크스페이스 삭제 시도 | 멤버를 먼저 내보내도록 안내 |
| `409` | 멤버 | `PERSONAL_WORKSPACE_OWNER` | 개인 워크스페이스 주인을 강등하거나 내보내려 함 | 안내 |
| `409` | 멤버 | `PERSONAL_WORKSPACE_LEAVE` | 개인 워크스페이스 주인이 나가려 함 | 나가기 버튼 숨김 |
| `409` | 멤버 | `SOLE_MEMBER_CANNOT_LEAVE` | 혼자 남은 멤버가 나가려 함 | 워크스페이스 삭제 안내 |
| `409` | 멤버 | `LAST_ADMIN` | 마지막 관리자가 강등되거나 나가려 함 | 다른 멤버를 관리자로 지정하도록 안내 |
| `409` | 멤버 | `ALREADY_MEMBER` | 이미 참여 중인 워크스페이스의 초대 코드로 합류 시도 | 해당 워크스페이스로 이동 |
| `410` | 인증 | `{ "message": "가입 시간이 만료되었습니다. 다시 로그인해주세요." }` | 회원가입(`signup`) 시 만료(15분 경과)되었거나 이미 사용된 `signupToken` 전달 | 안내 후 로그인 화면으로 이동 |
| `500` | 인증 | `{ "message": "일시적인 오류로 가입을 진행할 수 없습니다. 잠시 후 다시 시도해주세요." }` | 로그인·회원가입 시 가입 대기 세션 저장소(Redis) 장애 | 잠시 후 재시도 안내 |
| `503` | 헬스체크 | `{ "status": "DOWN" }` | Readiness 점검(`GET /actuator/health/readiness`) 시 DB·Redis 연결 실패 | 트래픽 라우팅 제외 (인프라) |
| `504` | 인증 | `{ "message": "소셜 로그인 서비스가 응답하지 않습니다. 잠시 후 다시 시도해 주세요." }` | 소셜 provider가 제한 시간 안에 응답하지 않음 | 잠시 후 재시도 안내 |

---

## 10. 후속 논의 항목

- [ ] **에러 응답 형식 단일화 여부**: 현재 인증 도메인 예외(`AuthExceptionHandler`)는 `{ "message": "..." }` 형태만 반환하고, 그 밖의 예외는 `ApiErrorResponse`(`code`, `error.type`, `error.message`, `error.details`) 구조를 반환하여 프론트엔드가 두 형식을 모두 처리해야 함. 이를 `ApiErrorResponse` 하나로 통일할지 결정 필요.
- [ ] **탈퇴 회원(`403`) 메시지 내 내부 식별자(`userId`) 노출 제거 여부**: 현재 `403 Forbidden` 에러 메시지(`"탈퇴한 사용자입니다: {userId}"`)에 사용자 식별자가 포함됨. 클라이언트 응답 메시지에서 이를 제외할지 검토 필요.
- [ ] **내 정보 조회 API 추가 여부**: 로그인 및 가입 완료 응답이 토큰만 반환하므로, 프론트엔드 헤더 등에 사용자 닉네임·프로필 이미지를 표시하기 위한 내 정보 조회 API 신설 여부 결정 필요.
- [ ] **처리하지 못한 서버 오류의 응답 코드**: 핸들러가 처리하지 않는 예외(slug·초대 코드 생성 반복 실패 등)는 Spring 기본 `/error`로 넘어가는데, `/error`가 `permitAll` 대상이 아니라 클라이언트가 `500` 대신 `401 UNAUTHORIZED`를 받습니다(`AuthExceptionHandler` 주석 참고). 공통 `500` 핸들러를 둘지 결정 필요.
- [ ] **Refresh Token 보관 위치 (FE 저장소 vs `HttpOnly` 쿠키)**: 현재는 응답 Body로 내려주어 프론트엔드에서 보관하고 있으나, 보안 강화를 위해 `HttpOnly` 쿠키 방식으로 전환할지 논의 필요.
