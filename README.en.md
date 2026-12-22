<img src="docs/readme/banner_en.png" width="100%" alt="NewsTalk — stock analysis through news and disclosures. 20 tables and 45 APIs, evidence sentence per stock, automated checks on every PR">

<div align="center">

![Java](https://img.shields.io/badge/Java_21-007396?logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?logo=springboot&logoColor=white) ![MyBatis](https://img.shields.io/badge/MyBatis-B03A2E) ![MariaDB](https://img.shields.io/badge/MariaDB_11.8-003545?logo=mariadb&logoColor=white) ![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)

[한국어](README.md) | **English**

</div>

> [!IMPORTANT]
> A team project from a training course. It does not recommend buying or selling; it only shows the facts reported in articles and the sentences they come from.

## At a glance

<table>
<tr><th width="130" align="left">Intent</th><td>There are too many articles, and a stock tag alone does not tell you why that stock is linked — fix that</td></tr>
<tr><th align="left">Period · Team</th><td>Oct 28 – Nov 18, 2026 (3 weeks) · team of 4 · Hankyung.com IT Education Center, AI &amp; Java (Spring) Full-Stack course</td></tr>
<tr><th align="left">Stack</th><td>Java · Spring Boot · MyBatis · MariaDB · Spring Security (JWT) · Docker · Flyway</td></tr>
<tr><th align="left">My role</th><td><b>Backend · GitHub management · DB design · screen APIs · screen layout — also took part in AI collection</b></td></tr>
<tr><th align="left">Key results</th><td>Screen APIs (articles · stocks · members · board) and login (JWT), so the service <b>works from home to article and stock pages</b><br>Running the DB (Docker), changing tables (Flyway) and checking before merge (GitHub Actions) set as <b>team rules</b>, so all four developed the same way</td></tr>
</table>

<p align="center">
<a href="#1-why-we-built-it">Why we built it</a> ·
<a href="#2-what-it-does">What it does</a> ·
<a href="#3-how-we-built-it">How we built it</a> ·
<a href="#4-results-and-limits">Results and limits</a> ·
<a href="#5-review">Review</a> ·
<a href="#how-to-run">How to run</a>
</p>

## 1. Why we built it

Individual investors face a flood of articles and find it hard to tell which ones concern their stocks, and whether what is said is true. So we built a web service that summarizes news and disclosures with AI and shows the related stocks together with the source sentence, on one screen.

| Problem | Today | NewsTalk |
|---|---|---|
| **Volume** — too much to read | Over 1,000 articles a day, with the same story repeated | A 3-line AI summary per article; the same story grouped into one |
| **Reason** — why this stock? | News pages show only stock tags, no reason for the link | One line per related stock on why it is linked |
| **Trust** — cannot check the summary | If the AI summary is wrong, there is no way to compare it with the source | Shows the exact sentence from the article and links to the original |

## 2. What it does

Open one article and you see the summary, related stocks, the reason for each link and the source sentence behind it, on one screen.

<img src="docs/readme/detail_en.png" width="100%" alt="Article detail screen. 1 is the 3-line AI summary, 2 is the one-line link reason for each stock, 3 is the source sentence from the article">

<p align="center"><sub>Article detail — the numbers mark where each of the three problems above (volume · reason · trust) is solved.</sub></p>

| Screen | What it shows |
|---|---|
| Home | My watchlist · market map · trending stocks |
| Article detail | AI summary · linked stocks · link reason · source sentence · link to the original |
| Stock | Price · today's AI summary · good and bad news · chart · discussion |
| News · Disclosures | List · unified search |
| Members | Sign-up · login · watchlist · stock discussion board |

## 3. How we built it

The screens (React), the server (Spring Boot) and the AI collector (Python) work around a single database. My part is marked below.

```mermaid
flowchart LR
    U[User<br/>web browser] -->|HTTPS| F[Frontend<br/>React · screen layout]
    F -->|REST · SSE| B[Backend<br/>Spring Boot]
    B -->|quotes| K[Korea Investment & Securities<br/>Open API]
    B -->|MyBatis · SQL| D[(MariaDB<br/>20 tables · Flyway)]
    N[Press · disclosures<br/>RSS · DART] -->|collected every 5 min| A[AI collector<br/>Python]
    A -->|summary · stock extraction| O[OpenAI API<br/>LLM]
    A -->|stores results| D
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef shared fill:#FFFFFF,stroke:#C8322B,stroke-width:2px,stroke-dasharray:5 3,color:#2B3038
    classDef ext fill:#F6F7F9,stroke:#9AA0A8,stroke-width:1px,stroke-dasharray:3 3,color:#2B3038
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class B,D mine
    class F,A shared
    class K,N,O ext
    class U plain
```

<p align="center"><sub>Thick red border = my part · dashed red = shared with teammates · dashed gray = external services</sub></p>

**What I did**

- **DB design** — Added the evidence-sentence and relevance columns to the article–stock link table proposed by the AI part. A wrong stock link can mislead an investment decision, so ambiguous aliases are used for search only.
- **Screen APIs · login** — Chose MyBatis over JPA because much of the SQL counts and ranks articles, and JWT over sessions because the screens (React) and the server are separate.
- **Team rules** — Set from the start: the DB runs through Docker Compose, tables change through Flyway, and a PR is merged after checking its GitHub Actions test results.

<img src="docs/readme/db_link_en.png" width="100%" alt="Main columns of the article-stock link table. Article, stock, sentiment and link reason are as proposed by the AI part; relevance and the source sentence used as evidence are the two columns I added. The evidence column appears as the source sentence on the stock card of the article detail screen">

<p align="center"><sub>DB design — the evidence column I added appears on screen as the source sentence for each stock.</sub></p>

<img src="docs/readme/same_db_en.png" width="100%" alt="Installing the DB by hand on each PC makes version, charset, time zone and tables drift per person. So as a team rule: git pull, docker compose up -d, Flyway applies only pending versions when the server starts, and everyone has the same DB">

<p align="center"><sub>Team rules — all four start and change the DB in the same order.</sub></p>

<table>
<tr><th width="90" align="left">Situation</th><td>In class, classmates struggled because settings or versions differed even with the same code. In a team project too, installing the DB on each PC makes the version, charset, time zone and tables differ per person.</td></tr>
<tr><th align="left">Action</th><td>So we set team rules from the start. The DB starts with one Docker Compose line, and table changes are managed as numbered Flyway files (V1 – V18). A merged file is never edited; a new number is added instead.</td></tr>
<tr><th align="left">Result</th><td><b>All four had the same DB structure</b>, and the other parts ran the server without installing Java or MariaDB. I learned that the more people build a system together, the more the way of working itself has to be agreed on.</td></tr>
</table>

## 4. Results and limits

<img src="docs/readme/screens_en.png" width="100%" alt="Left: home screen with watchlist, market map and trending stocks. Right: stock page with price, AI summary and good and bad news">

| Item | Result |
|---|---|
| Service | Home → article detail → stock page, **working on real news and disclosures** |
| Backend | **45** screen APIs · **20** tables (Flyway V1 – V18) |
| Team rules | One way to run the DB, change tables and check PRs — **the same DB structure for all four** |
| Collection · analysis (team) | 24,877 news items and disclosures collected, 13,376 of them analyzed by AI (Nov 3 – as of Nov 19) |

> [!WARNING]
> **Limits** — The collector still runs on a personal PC, and only part of the AI's stock links were checked by people. The next steps are moving the collector to the cloud and widening human review.

## 5. Review

In the first feedback round, an industry mentor pointed to cost and decision criteria, and I learned that **every choice has to be weighed with evidence**. After that I recorded the reason and the alternatives considered for each decision more carefully, and wrote the limits and next steps into the final report and presentation.

**If I did it again**, I would agree on cost and decision criteria with the team before building features.

## How to run

```bash
git clone https://github.com/MoriochoRadio/newstalk.git
cd newstalk
cp .env.example .env                                   # fill in the DB account, passwords and JWT_SECRET
docker compose up -d --build                           # DB + backend → http://localhost:8080/swagger-ui.html
docker compose --profile full up -d --build frontend   # screens → http://localhost:5173
```

<sub>Docker Desktop is all you need (checked in this order in December 2026). The collected analysis data (9,114 items up to Nov 10) loads when the backend starts. The collector is not started, so the home screen says there is no news today; on the News · Disclosures screen, choose "전체 기간 보기" (all periods) to see the items. Evidence sentences are sentences from the original articles and are not included in this public repo's data, so they do not appear when you run it. Real-time quotes need your own Korea Investment &amp; Securities key (<a href="docs/setup.md">setup.md</a>).</sub>

## More

| Document | Contents |
|---|---|
| [In presentation order](docs/presentation.en.md) | The full previous README (problem · solution · demo · technology · results · references) |
| [API spec](docs/api.md) · [Table design](docs/db/schema.md) | Requests · responses · error codes, 20 tables (Korean) |
| [Decision log](docs/decisions.md) | Date · decision · reason · alternatives considered (Korean) |
| [Setup](docs/setup.md) · [Docker guide](docs/docker-guide.md) | Installation · troubleshooting (Korean) |
| [Presentation deck · final report](deliverables/) | Team deliverables |
| [Original team repo](https://github.com/hk-finance-team2/stock-news-matching) | This repo carries over the main history of the team repo |

## Team

| Name | Role | Work |
|---|---|---|
| Seunghyun Ji | Team lead · AI | Meetings, requirements integration, AI pipeline stages 1–8 (collection, summaries, stock linking, same-story grouping, overall summary), summary AI server |
| **Taekyoung Kim** | **Backend 1 · GitHub** | **DB design and screen APIs, login / watchlist / board, real-time quotes, CI and Docker, screen layout, AI collection (participated), deliverables** |
| Hohyeon Lim | Backend 2 | Stock aliases, themes and groups (shared), frontend API wiring (stock search, price chart, mention counts, top-7 trending, board) |
| Seojun Park | Frontend | Dashboard UI (V1–V7): layout and sidebar, sentiment filter, dark/light theme, detail-screen UX |

<sub>Hankyung.com IT Education Center · AI &amp; Java (Spring) Full-Stack course, finance team project, Team 2</sub>
