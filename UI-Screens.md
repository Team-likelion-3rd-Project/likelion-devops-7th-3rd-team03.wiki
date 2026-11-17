# UI Screens

| 화면 | 경로 | 컴포넌트 | 권한 |
|------|------|----------|------|
| 홈 | `/` | `Home` | 멤버 |
| 링크 목록 | `/dashboard` | `Dashboard` | 멤버 |
| 링크 통계 | `/links/{id}/stats` | `LinkStats` | 멤버 |
| 분석 | `/stats` | `StatsDashboard` | 멤버 |
| 멤버 | `/members` | `Members` | 멤버 (관리 기능은 관리자) |
| 설정 | `/settings` | `Settings` | 관리자 |

## 1. 홈 — `/` (`Home`)
![홈](images/screens/home.jpg)

워크스페이스의 운영 현황과 할 일을 한 화면에서 봅니다.

- **운영 현황**: 활성 링크·클릭·방문자 요약, 클릭 추이(1·7·14·30일), 인기 링크, 유입 경로·디바이스·접속 국가 분포
- **새 링크**: 원본 URL·제목·만료일을 입력하면 단축 URL 발급
- **확인 필요**: 만료 임박·방문자 급증 링크

## 2. 링크 목록 — `/dashboard` (`Dashboard`)
![링크 목록](images/screens/links.jpg)

워크스페이스의 링크를 최신순으로 보고 관리합니다. 팀원이 만든 링크도 함께 보입니다.

- 단축 URL, 원본 URL, 제목, 만든 사람, 상태(활성·만료), 만료일, 생성일
- 통계 보기, 수정(원본 URL·제목·만료일), 삭제

## 3. 링크 통계 — `/links/{id}/stats` (`LinkStats`)
![링크 통계](images/screens/link-stats.jpg)

링크 하나의 성과를 봅니다.

- 오늘 클릭·방문자(실시간), 어제 클릭·방문자(전일 대비), 총 클릭
- 일별 클릭·방문자 추이(7·14·30일)
- 유입 경로·디바이스·접속 국가 분포

## 4. 분석 — `/stats` (`StatsDashboard`)
![분석](images/screens/analytics.jpg)

링크와 기간을 골라 자세히 보고, 다른 링크와 비교합니다.

- 조회 조건: 링크, 비교할 링크, 시작일·종료일 (최대 90일)
- 기간 요약(총 클릭, 일별 방문자 합계, 일평균 클릭, 최고 클릭일, 활동일 수)
- 일별 클릭·방문자 추이, 운영체제·브라우저·시간대별 클릭

## 5. 멤버 — `/members` (`Members`)
![멤버](images/screens/members.jpg)

팀원과 역할을 보고 초대합니다. (이메일은 예시 값으로 가림)

- 멤버 목록: 이름, 이메일, 역할, 참여일
- 관리자: 초대 코드 확인·복사, 역할 변경, 내보내기

## 6. 설정 — `/settings` (`Settings`)
![설정](images/screens/settings.jpg)

워크스페이스 기본 정보를 관리합니다. 관리자만 바꿀 수 있습니다.

- 이름 변경
- 워크스페이스 삭제 (개인 워크스페이스는 불가, 다른 멤버가 남아 있으면 불가, 삭제하면 링크도 모두 비활성화)

<!-- page-nav:start (자동 생성: 순서는 _Sidebar 기준) -->

---

<table><tr>
<td width="260" align="left"><sub>⬅ 이전</sub><br><a href="User-Flows"><b>User Flows</b></a></td>
<td width="260" align="center"><sub>바로가기</sub><br><a href="#"><b>⬆ 맨 위로</b></a> · <a href="Home"><b>🏠 Home</b></a></td>
<td width="260" align="right"><sub>다음 ➡</sub><br><a href="System-Architecture"><b>System Architecture</b></a></td>
</tr></table>

<!-- page-nav:end -->
