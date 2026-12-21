# 김현지

기능이 실제로 깨지는 지점을 데이터·트랜잭션·비동기 경계·테스트로 막고, 어떤 결정이든 막(왜 → 설계 → 구현 → 운영·검증)으로 남깁니다.

**포트폴리오** · [프로젝트 포트폴리오 보기 →](https://hyeonji-portfolio.pages.dev/from/github)  
**이메일** · [kh8080@naver.com](mailto:kh8080@naver.com)

## 이 저장소 읽는 법 — 4막

| 막 | 답하는 질문 | 어디에서 보나 |
|---|---|---|
| **1막. 왜 만들고 무엇을 풀었나** | 기획 배경 · 문제 정의 · 목표 지표 · 범위 | 각 프로젝트 README의 1막 |
| **2막. 어떻게 설계하고 결정했나** | 아키텍처 · 대안 비교 · 트레이드오프(포기한 것·바꿀 조건) | 각 프로젝트 README의 2막 |
| **3막. 어떻게 만들고 해결했나** | 구현 포인트 · 트러블슈팅(문제 → 원인 → 해결 → 결과) · 코드 근거 | 각 프로젝트 README의 3막 |
| **4막. 어떻게 운영하고 검증했나** | 배포 · 테스트 · 성과 수치 · 한계와 다음 단계 | 각 프로젝트 README의 4막 |

## 프로젝트 3개

| 프로젝트 | 한 줄 | 기간 · 팀 | 핵심 결과 | 문서 |
|---|---|---|---|---|
| **JEJURO**<br>개인 AI 맞춤 여행 | 여행 조건과 취향으로 AI가 제주 관광지 10곳을 추천하고 날짜별 일정·이동 경로까지 함께 계획 | 2026.09.21 – 10.09<br>약 3주 · 2인 팀<br>(서버 · 배포 담당) | 경로 버전 SHA-256 + 행 잠금으로 동시 저장 충돌 **409** · 8곳 이하 전수 비교(8! = 40,320) / 9곳 이상 **2-opt** · 길찾기 실패 시 **직선거리 × 1.3 ÷ 40km/h** 추정 · 보안 관련 테스트 **3클래스(컨트롤러 1 + 단위 2) · 15케이스** 통과 | [README](https://github.com/hamzzy-oao/projectbyhj/tree/main/JEJURO) |
| **VANITY**<br>나만의 화장대 | 보유 화장품과 피부 기록으로 성분을 확인하고 루틴을 관리 | 2026.10.13 – 10.20<br>약 1주 · 1인 | 4명 동시 저장 500 **0건**(1명 이상 성공 · 나머지 409) · `*SecurityTest.java` **24개** + CSRF 회귀 테스트 통과 · 컨트롤러 **19개** / HTTP 매핑 **65개** · 브라우저 OCR(신뢰도 50/80 + 4조건, 10-26 보완) | [README](https://github.com/hamzzy-oao/projectbyhj/tree/main/VANITY) |
| **JOBNOTE**<br>취업 준비 관리 | 채용 공고 수집부터 지원 현황·면접·이력서까지 한곳에서 관리 | 개발 2026.10.21 – 10.29<br>+ 운영 17일 · 1인 | 수집 0건 **조용한 실패 감지**(검색어 3개 이상 + 검색 결과 화면 인식 0회) · 운영 기록 공고 **3,256건** / 17일 **53회** 수집 성공률 **100%** · Service 커버리지 게이트 **분기 80% + 줄 85%**(분기 80.3%) · 예약 수집 DB 조건부 UPDATE 잠금 | [README](https://github.com/hamzzy-oao/projectbyhj/tree/main/JOBNOTE) |

> 코드 공개: VANITY·JOBNOTE는 **비공개 저장소 (면접·요청 시 열람 가능)**, JEJURO는 팀 저장소로 **코드 비공개 · 요청 시 설계/발표 자료 열람 가능**입니다.
> 데모 서버: JEJURO·VANITY·JOBNOTE 모두 **운영 종료 (시연 GIF · 상세 문서 참고)** 상태이며, 시연 GIF는 각 프로젝트 README에서 확인할 수 있습니다.

## 저장소 안내

- [`projectbyhj`](https://github.com/hamzzy-oao/projectbyhj#readme) — 공개 문서 저장소. 위 3개 프로젝트의 상세 README와 시연 GIF를 함께 제공합니다.
- 각 프로젝트 README는 같은 4막 구조라, 궁금한 막으로 바로 이동해 읽을 수 있습니다.
- 코드 관련 수치는 코드 스냅샷 직접 집계(JEJURO 2026-10-16 · VANITY 2026-12-15 · JOBNOTE 2026-11-09) 기준이며, 발표 자료와 다른 항목은 각 README의 4막에 기준을 적었습니다.

<details>
<summary>기술 스택</summary>

| 구분 | 기술 |
|---|---|
| Backend | Java 21 · Spring Boot · Spring Security · JPA · JWT · OAuth2 |
| Database | MySQL 8 · Flyway |
| Frontend | React · JavaScript |
| AI 연동 | FastAPI 추천 서버 연동 (REST · 타임아웃 · 502 처리) |
| DevOps | Docker · AWS EC2 · Nginx · GitHub Actions · GHCR |
| Test · Security | JUnit · Testcontainers · JaCoCo (CI 커버리지 게이트) · API 보안 테스트(401/403/404/200) |

</details>


<img src="https://hamzzy-jobs.pages.dev/px/gh/profile.gif" width="1" height="1" alt="">
