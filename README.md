<img src="docs/readme/banner.png" width="100%" alt="뉴스톡 — 뉴스·공시로 보는 종목 분석 서비스. 테이블 20개 · API 45개, 종목마다 근거 문장, PR마다 자동 검사">

<div align="center">

![Java](https://img.shields.io/badge/Java_21-007396?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?logo=springboot&logoColor=white) ![MyBatis](https://img.shields.io/badge/MyBatis-B03A2E) ![MariaDB](https://img.shields.io/badge/MariaDB_11.8-003545?logo=mariadb&logoColor=white) ![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)

**한국어** | [English](README.en.md)

</div>

> [!IMPORTANT]
> 교육 과정의 팀 프로젝트입니다. 매수 · 매도를 권하지 않고, 기사에 실린 사실과 근거 문장만 보여 줍니다.

## 한눈에 보기

<table>
<tr><th width="110" align="left">기획 의도</th><td>기사는 너무 많고, 종목 태그만으로는 왜 그 종목인지 알 수 없다는 불편을 풀자</td></tr>
<tr><th align="left">기간 · 인원</th><td>2026.10.28 ~ 11.18 (3주) · 4인 팀 · 한경닷컴 IT교육센터 AI와 자바(Spring) 풀스택 과정</td></tr>
<tr><th align="left">기술 스택</th><td>Java · Spring Boot · MyBatis · MariaDB · Spring Security(JWT) · Docker · Flyway</td></tr>
<tr><th align="left">내 역할</th><td><b>백엔드 담당 · GitHub 관리 · DB 설계 · 화면용 API · 화면 구성 — AI 수집에도 참여</b></td></tr>
<tr><th align="left">주요 결과</th><td>화면용 API(기사 · 종목 · 회원 · 게시판)와 로그인(JWT)으로 <b>홈에서 기사 · 종목 화면까지 동작</b><br>DB 실행(Docker) · 테이블 변경(Flyway) · 합치기 전 자동 검사(GitHub Actions)를 <b>팀 규칙으로</b> 정해 4명이 같은 방식으로 개발</td></tr>
</table>

<p align="center">
<a href="#1-왜-만들었나">왜 만들었나</a> ·
<a href="#2-무엇을-하나">무엇을 하나</a> ·
<a href="#3-어떻게-만들었나">어떻게 만들었나</a> ·
<a href="#4-결과와-한계">결과와 한계</a> ·
<a href="#5-리뷰">리뷰</a> ·
<a href="#실행-방법">실행 방법</a>
</p>

## 1. 왜 만들었나

개인 투자자는 쏟아지는 기사 속에서 무엇이 내 종목과 관련되는지, 그 말이 맞는지 확인하기 어렵습니다. 그래서 뉴스와 공시를 AI로 요약하고, 관련 종목을 근거 문장과 함께 한 화면에 보여 주는 웹 서비스를 만들었습니다.

| 문제 | 지금은 | 뉴스톡은 |
|---|---|---|
| **양** — 다 읽을 수 없음 | 하루 1,000건 넘는 기사에 같은 소식도 반복됨 | 기사마다 AI 3줄 요약, 같은 소식은 한 묶음으로 |
| **이유** — 왜 이 종목인지 모름 | 뉴스 화면엔 종목 태그뿐, 연결 이유가 없음 | 관련 종목마다 왜 연결됐는지 한 줄로 |
| **신뢰** — 요약을 확인할 수 없음 | AI 요약이 틀려도 원문과 맞대어 볼 수 없음 | 기사 원문 문장을 그대로 보여 주고 원문 링크로 연결 |

## 2. 무엇을 하나

기사 한 건을 열면 요약, 관련 종목, 연결 이유, 근거가 된 원문 문장이 한 화면에 나옵니다.

<img src="docs/readme/detail.png" width="100%" alt="기사 상세 화면. 1번은 AI 3줄 요약, 2번은 종목마다 붙는 연결 이유 한 줄, 3번은 근거가 된 기사 원문 문장">

<p align="center"><sub>기사 상세 화면 — 번호는 위 표의 세 가지 문제(양 · 이유 · 신뢰)를 푸는 자리입니다.</sub></p>

| 화면 | 보여 주는 것 |
|---|---|
| 홈 | 내 관심 종목 · 시장 지도 · 화제 종목 |
| 기사 상세 | AI 요약 · 연결된 종목 · 연결 이유 · 근거가 된 문장 · 원문 링크 |
| 종목 | 현재가 · 오늘 AI 요약 · 좋은 소식과 나쁜 소식 · 차트 · 토론 |
| 뉴스 · 공시 | 목록 · 통합 검색 |
| 회원 | 가입 · 로그인 · 관심 종목 · 종목 토론 게시판 |

## 3. 어떻게 만들었나

화면(React), 서버(Spring Boot), AI 수집기(Python)가 DB 하나를 사이에 두고 움직입니다. 그중 내가 맡은 부분은 아래와 같습니다.

```mermaid
flowchart LR
    U[사용자<br/>웹 브라우저] -->|HTTPS| F[Frontend<br/>React · 화면 구성]
    F -->|REST · SSE| B[Backend<br/>Spring Boot]
    B -->|시세| K[한국투자증권<br/>Open API]
    B -->|MyBatis · SQL| D[(MariaDB<br/>테이블 20개 · Flyway)]
    N[언론사 · 공시<br/>RSS · DART] -->|5분마다 수집| A[AI 수집기<br/>Python]
    A -->|요약 · 종목 추출| O[OpenAI API<br/>LLM]
    A -->|분석 결과 저장| D
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef shared fill:#FFFFFF,stroke:#C8322B,stroke-width:2px,stroke-dasharray:5 3,color:#2B3038
    classDef ext fill:#F6F7F9,stroke:#9AA0A8,stroke-width:1px,stroke-dasharray:3 3,color:#2B3038
    class B,D mine
    class F,A shared
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class K,N,O ext
    class U plain
```

<p align="center"><sub>빨간 굵은 테두리 = 내가 맡은 부분 · 빨간 점선 = 팀원과 함께 한 부분 · 회색 점선 = 외부 서비스</sub></p>

**내가 한 일**

- **DB 설계** — AI 파트가 제안한 기사-종목 연결 테이블에 근거 문장 · 관련도 칸을 더했습니다. 엉뚱한 종목 연결은 투자 판단을 흐리기 때문에, 헷갈리는 별칭은 검색에만 쓰게 했습니다.
- **화면용 API · 로그인** — 기사를 세고 순위를 매기는 SQL이 많아 JPA 대신 MyBatis를 골랐고, 화면(React)과 서버가 나뉜 구조라 세션 대신 JWT를 썼습니다.
- **팀 규칙** — DB는 Docker Compose로 띄우고, 테이블 변경은 Flyway로 하고, PR은 GitHub Actions 테스트 결과를 보고 합치도록 처음부터 정했습니다.

<img src="docs/readme/db_link.png" width="100%" alt="기사-종목 연결 테이블 article_stock의 주요 칸. 기사, 종목, 좋은 소식과 나쁜 소식, 연결 이유 네 칸은 AI 파트가 제안한 그대로이고, 관련도와 근거가 된 원문 문장 두 칸은 내가 더했다. 근거 문장 칸은 기사 상세 화면의 종목 카드에 원문 문장으로 나온다">

<p align="center"><sub>DB 설계 — 내가 더한 근거 문장 칸이 화면에서 종목마다 원문 문장으로 나옵니다.</sub></p>

<img src="docs/readme/same_db.png" width="100%" alt="PC마다 DB를 손으로 설치하면 버전, 문자셋, 시간대, 테이블이 사람마다 달라진다. 그래서 팀 규칙으로 git pull, docker compose up -d, 서버 시작 때 Flyway가 아직 적용하지 않은 번호만 실행, 모두 같은 DB의 순서를 정했다">

<p align="center"><sub>팀 규칙 — 4명 모두 같은 순서로 DB를 띄우고 바꿉니다.</sub></p>

<table>
<tr><th width="70" align="left">상황</th><td>수업에서 똑같은 코드를 받아도 설정이나 버전이 달라 애를 먹던 동기들이 있었습니다. 팀 프로젝트에서도 PC마다 DB를 깔면 버전 · 문자셋 · 시간대 · 테이블이 사람마다 달라집니다.</td></tr>
<tr><th align="left">한 일</th><td>그래서 처음부터 팀 규칙을 정했습니다. DB는 Docker Compose 한 줄로 띄우고, 테이블 변경은 Flyway 번호 파일(V1 ~ V18)로 관리합니다. 이미 합친 파일은 고치지 않고 새 번호를 더합니다.</td></tr>
<tr><th align="left">결과</th><td><b>4명의 DB 구조가 같아졌고</b>, 다른 파트는 Java와 MariaDB를 깔지 않고도 서버를 실행했습니다. 여럿이 함께 만드는 시스템일수록 작업 방식까지 맞춰 두어야 한다는 것을 배웠습니다.</td></tr>
</table>

## 4. 결과와 한계

<img src="docs/readme/screens.png" width="100%" alt="왼쪽은 관심 종목, 시장 지도, 화제 종목이 보이는 홈 화면, 오른쪽은 현재가와 AI 요약, 좋은 소식과 나쁜 소식이 보이는 종목 화면">

| 항목 | 결과 |
|---|---|
| 서비스 | 홈 → 기사 상세 → 종목 화면까지 **실제 뉴스 · 공시로 동작** |
| 백엔드 | 화면용 API **45개** · 테이블 **20개** (Flyway V1 ~ V18) |
| 팀 규칙 | DB 실행 · 테이블 변경 · PR 자동 검사를 한 가지 방식으로 — **4명 모두 같은 DB 구조** |
| 수집 · 분석 (팀) | 뉴스 · 공시 24,877건 수집, 그중 13,376건 AI 분석 (11.03 ~ 11.19 기준) |

> [!WARNING]
> **한계** — 수집기는 아직 개인 PC에서 돌고, AI가 연결한 종목은 일부만 사람이 확인했습니다. 다음 단계는 수집기를 클라우드로 옮기고 사람 검수를 넓히는 것입니다.

## 5. 리뷰

1차 피드백에서 실무 멘토님이 비용과 판단 기준을 짚어 주셔서, **모든 선택은 근거를 갖고 따져야 함**을 배웠습니다. 그 뒤로는 결정마다 이유와 검토한 대안을 더 꼼꼼히 남겼고, 한계와 다음 단계도 결과보고서와 발표 자료에 정리했습니다.

**다시 한다면** 기능을 만들기 전에 비용과 판단 기준부터 팀과 정하고 시작하겠습니다.

## 실행 방법

```bash
git clone https://github.com/MoriochoRadio/newstalk.git
cd newstalk
cp .env.example .env                                   # DB 계정 · 비밀번호 · JWT_SECRET 값 채우기
docker compose up -d --build                           # DB + 백엔드 → http://localhost:8080/swagger-ui.html
docker compose --profile full up -d --build frontend   # 화면 → http://localhost:5173
```

<sub>Docker Desktop만 있으면 됩니다 (2026년 12월에 이 순서로 확인). 모아 둔 분석 데이터(11월 10일까지 9,114건)가 백엔드를 켤 때 함께 들어갑니다. 수집기는 켜지 않으므로 홈에는 오늘 뉴스가 없다고 나오고, 뉴스 · 공시 화면에서 "전체 기간 보기"를 누르면 볼 수 있습니다. 기사 원문 문장인 근거 문장은 공개 레포의 데이터에 넣지 않아 실행 화면에는 나오지 않습니다. 실시간 시세는 각자 한국투자증권 키가 있어야 켜집니다 (<a href="docs/setup.md">setup.md</a>).</sub>

## 더 보기

| 문서 | 내용 |
|---|---|
| [발표 구성 그대로](docs/발표_구성.md) | 이전 README 전체 (문제 인식 · 해결 방안 · 시연 · 핵심 기술 · 결과 · 참고자료) |
| [API 명세](docs/api.md) · [테이블 설계](docs/db/schema.md) | 요청 · 응답 · 오류 코드, 테이블 20개 |
| [결정 기록](docs/decisions.md) | 날짜 · 결정 · 이유 · 검토한 대안 |
| [실행 · 개발 환경](docs/setup.md) · [Docker 안내](docs/docker-guide.md) | 설치 · 문제 해결 |
| [발표 PPT · 결과보고서](deliverables/) | 팀 산출물 |
| [원래 팀 레포](https://github.com/hk-finance-team2/stock-news-matching) | 이 레포는 팀 레포의 main 이력을 그대로 가져온 것입니다 |

## 팀

| 이름 | 역할 | 맡은 일 |
|---|---|---|
| 지승현 | 팀장 · AI | 회의 진행, 요구사항 통합, AI 파이프라인 1 ~ 8단계(수집 · 요약 · 종목 연결 · 같은 소식 묶기 · 종합 요약), 종합 요약 AI 서버 |
| **김태경** | **백엔드1 · GitHub** | **DB 설계 · 화면용 API, 로그인 · 관심 종목 · 게시판, 실시간 시세, CI · Docker, 화면 구성, AI 수집 참여, 산출물** |
| 임호현 | 백엔드2 | 종목 별칭 · 테마 · 그룹 정리(공동), 프론트 API 연동(종목 검색 · 시세 차트 · 언급량 · 이슈 TOP 7 · 게시판) |
| 박서준 | 프론트엔드 | 대시보드 UI(V1 ~ V7): 레이아웃 · 사이드바, 감성 필터, 다크/라이트 테마, 상세 화면 UX |

<sub>㈜한경닷컴 IT교육센터 · AI와 자바(Spring) 풀스택 과정 금융 팀 프로젝트 2팀</sub>
