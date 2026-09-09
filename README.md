<h1 align="center">Levi Gomes</h1>

<p align="center">
  <b>Full-stack developer</b> — I build software for Bible translation teams working in the field.
  <br>Software Engineering student, writing code that ships since 2022.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5.9">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Google_Cloud_Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Cloud Run">
</p>

---

### What I'm building

I work at **Shemá / YWAM** on three products that share one backend and one design language.

| | What it is | My part |
|---|---|---|
| **Resource Request Form** | A bilingual (PT/EN) form where field teams request funding for translation projects, plus the board's evaluation panel and a kanban that debits real money on approval | Front to back — the whole React app and the `resource_requests` module in the API |
| **Shema API** | The shared FastAPI platform behind every Tripod system: async SQLAlchemy, Alembic, JWT with app-scoped RBAC | Request/evaluation aggregates, an append-only money ledger, access control, notifications |
| **Project Management Ecosystem** | The internal console for tracking translation projects, teams and languages | Screens, i18n and the service boundary to the API |

They run on Cloud Run, ship through GitHub Actions, and are planned issue by issue in Linear.

---

### Stack

**Frontend**

<p>
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white" alt="React Router">
  <img src="https://img.shields.io/badge/i18next-26A69A?style=for-the-badge&logo=i18next&logoColor=white" alt="i18next">
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest">
</p>

**Backend**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white" alt="uv">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest">
</p>

**Infra & tooling**

<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="NGINX">
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Linear-5E6AD2?style=for-the-badge&logo=linear&logoColor=white" alt="Linear">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code">
</p>

---

### How I build

- **The field comes first.** Our users fill long forms on old phones with no signal. Everything works offline, at 360px, with no CDN — the network is a sync target, never a requirement to type.
- **Bilingual by field, not by page.** Every input shows Portuguese with its English echo underneath, and the whole UI flips on one toggle. Copy is ported verbatim from what the client approved — never retranslated.
- **One owner per rule.** Vocabularies, money formatting, role permissions and fund arithmetic each live in exactly one module, with sweep tests that fail the build if a second copy shows up anywhere in `src/`.
- **Derived numbers are never stored.** Budget totals, evaluation scores and fund balances are recomputed from their inputs — the ledger is append-only, and balances are queries over it.
- **The server enforces, the client reflects.** Every permission is checked in the service layer; the frontend mirrors that table so screens can hide what they can't do, and never so it can decide.
- **Honest surfaces.** No dead buttons, no fabricated data. If something isn't wired yet, the screen says so.

---

### A few numbers

<p>
  <img src="https://img.shields.io/badge/commits_across_the_three_repos-660%2B-3F3E20?style=flat-square" alt="660+ commits">
  <img src="https://img.shields.io/badge/frontend_tests-702-BE4A01?style=flat-square" alt="702 frontend tests">
  <img src="https://img.shields.io/badge/API_module_tests-364-BE4A01?style=flat-square" alt="364 API module tests">
  <img src="https://img.shields.io/badge/CI_gates_per_PR-6-777D45?style=flat-square" alt="6 CI gates">
  <img src="https://img.shields.io/badge/languages_shipped-PT_%2F_EN-89AAA3?style=flat-square" alt="PT / EN">
</p>

Most of my work lives in private organization repositories, so my contribution graph tells only part of the story.

---

### Reach me

<p>
  <a href="https://www.linkedin.com/in/levigomess"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:levigft@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/levigtri"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>
