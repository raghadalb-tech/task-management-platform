<div align="center">

<img src="images/logo-transparent-1024.png" width="110" alt="Workspace logo">

# Workspace

### Task Management Platform

One place for tasks, projects, teams and conversations, with the right access for every person.

A work-management platform used by a company team. I owned its requirements, permission model, review and verification.

<p>
<img src="https://skillicons.dev/icons?i=python,fastapi,react,vite,mysql,docker,nginx,js,css,html,git,github&perline=12" alt="Tech stack icons">
</p>

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-realtime-B24A2D?style=for-the-badge)
![RTL](https://img.shields.io/badge/Arabic_RTL-ready-E08E63?style=for-the-badge)
![Dark mode](https://img.shields.io/badge/Light_%26_Dark-2E1A14?style=for-the-badge)

**324** API routes · **72** tables · **88** permission keys · **6,000+** automated tests · **2** languages · **2** themes

*Screenshots use invented demo data. Source code is private.*

</div>

---

![Kanban board](images/carousel-01.jpg)

## In one minute (for everyone)

Teams lose time when work lives in chats, spreadsheets and memory. People ask "who is doing this?", "is it approved?", "where is the file?", and managers cannot see the whole picture without asking around.

**Workspace puts all of that in one calm, fast place.**

| If you are... | You get... |
|---|---|
| **A team member** | A clear list of what is due today, a board you can drag work across, chat next to the task, reminders that actually help |
| **A supervisor** | Review and approve work, see your team's load, follow progress on a timeline, without chasing people |
| **A manager** | A live dashboard with open work, what finished this week, upcoming meetings and what is overdue |
| **An administrator** | Fine-grained control of who can see and do what, with a record of every change |

## What it solves

| Problem | How Workspace answers it |
|---|---|
| Work scattered across tools | Tasks, projects, calendar, meetings, files and chat connected to each other. Open anything from anywhere |
| "Who can see this?" | A layered permission model: roles, per-user overrides, project privacy (public, private, hidden) and row-level rules |
| No review step | Submit, approve or reject with reminders and a daily digest |
| Meetings with no output | Meetings with a whiteboard and mind map, autosave, participants and history |
| Accidental deletion | Soft delete everywhere, a recycle bin, restore and scheduled purge |
| Arabic teams stuck with LTR tools | Native right-to-left layout, Arabic typography, and an English version of the same screens |

![Dashboard](images/carousel-02.jpg)

## Features

| Area | Highlights |
|---|---|
| **Tasks** | Board, list and timeline views, checklists, comments, members, priorities, private tasks, review workflow, ratings |
| **Projects** | Stages, member roles, public / private / hidden visibility, join requests, archive, per-project permissions |
| **Teams** | Team hub, supervisors, templates, shared files and team chat |
| **Calendar** | People and team calendars, month / week / day, Gantt-style timeline |
| **Meetings** | Whiteboard (Excalidraw) and mind map with autosave, close and reopen, history |
| **Chat** | Direct, group, team, task, project and meeting chats over WebSocket with reactions, files, unread counts and typing |
| **Dashboard** | Personal "what now" card, today's schedule, KPIs with trends, team completion rate |
| **Reports** | Weekly auto-generated reports, work reports, Excel export |
| **Permissions** | Role matrix editor, per-user allow / deny, effective-permissions view |
| **Platform** | Notifications (in-app, e-mail, scheduled), activity log, global search, favourites, task templates, recycle bin |

| Task detail | Calendar |
|---|---|
| ![Task detail](images/carousel-04.jpg) | ![Calendar](images/carousel-05.jpg) |

| Chat | Sign in |
|---|---|
| ![Chat](images/carousel-03.jpg) | ![Sign in](images/carousel-06.jpg) |

## Design

A warm, calm visual identity built for long working days: cream and blush surfaces, a terracotta accent, deep brown used for text only. Dark mode is a warm charcoal, not a heavy brown.

- Fraunces for titles and big numbers, Inter for interface text, IBM Plex Sans Arabic for Arabic
- WCAG AA contrast, 44 px touch targets, visible focus rings, reduced-motion support
- Right-to-left layouts built with logical properties, not mirrored hacks
- One radius scale, one spacing grid, one icon set

| Light and dark | Dark mode |
|---|---|
| ![Dashboard dark](images/carousel-07.jpg) | ![Kanban dark](images/carousel-08.jpg) |

### Arabic (RTL)

| Dashboard | Kanban | Chat |
|---|---|---|
| ![Dashboard AR](images/carousel-10.jpg) | ![Kanban AR](images/carousel-11.jpg) | ![Chat AR](images/carousel-12.jpg) |

## Architecture

```mermaid
flowchart LR
  B["Browser<br/>React 18 SPA<br/>RTL, light and dark"] -->|REST + refresh cookie| N["nginx"]
  B <-->|WebSocket: chat, presence| N
  N --> A["FastAPI<br/>SQLAlchemy 2, Alembic"]
  A --> D[("MySQL 8")]
  A --> S["Scheduler<br/>12 background jobs"]
  A --> I["External identity service<br/>login, passwords, directory"]
  A --> M["SMTP and error tracking<br/>(scrubbed)"]
  A --> U[("Uploads volume")]
```

- **Layered backend:** routers (HTTP) → services (business rules) → models (ORM), with a separate security core.
- **No local passwords:** identity is delegated to an external service. Local profiles only hold role, team and department.
- **Delivery:** multi-stage Docker image (non-root, health check), SPA served by nginx.

## Security approach

- **Layered permissions:** role matrix → per-user overrides (deny wins) → department overlay → row-level policy → project ACL.
- **Destructive actions** are restricted to the highest role in the service layer, and an override cannot grant them.
- **Tokens hashed at rest**, constant-time comparison for integration keys.
- **Abuse protection:** login lockout, reset-flow limits, rate limits, proxy-aware client IP.
- **Uploads:** extension allow-lists, size caps, magic-byte checks, `nosniff`.
- **Hygiene:** production API docs gate that fails closed, security headers, log redaction, error-tracking scrubbing.
- A test fails when a new route has no explicit permission gate.

## Problems I diagnosed and solved

| Problem | What I did |
|---|---|
| **Slow pages** | Proved with query counts that the database was not the cause. The real cost was a new outbound connection per identity lookup. Designed a shared-client fix. In a local benchmark the slowest pages dropped from about 21 s to under 1 s (local benchmark, not production). |
| **A privilege-escalation class bug** | A combination of role and trainee flag could grant full rights. Introduced one effective-role function and applied it across 7 modules, with tests per module. |
| **Silent data loss in the whiteboard** | Found and fixed four autosave race conditions: flush before close, overwrite with an empty graph, dirty-flag reset, in-flight save at close. |
| **Fragile permissions** | Turned the permission model into a written contract with tests, so new features cannot ship without explicit gates. |
| **Unverified "done" claims** | Made every "done" require evidence: commit, exact test counts, reproduction steps. |

## Testing

Counts are static counts from the repository.

| | Files | Test functions / cases |
|---|---|---|
| Backend (pytest) | 333 | 2,898 |
| Frontend (vitest) | 551 | 3,300 |
| End-to-end (Playwright) | 2 | 2 |

Rules used throughout: every fix ships with a test that fails without it, migrations are guarded and replay-tested, there is a single migration head, and the full suite runs before every pull request.

## Scale of the system

| Metric | Value |
|---|---|
| API route declarations | 324 (322 HTTP, 2 WebSocket) |
| Database tables | 72 |
| Schema migrations | 104 (single head) |
| Permission keys | 88 across 23 modules, 4 roles |
| Background jobs | 12 |
| Frontend routes | 56 (40 lazy-loaded screens) |
| Code size | about 163k lines of Python, about 141k lines of JS / JSX / CSS |

Performance figures in this document come from local benchmarks.

## How I worked

I defined the requirements and the permission model, reviewed every change, and verified results with tests, audits, regression checks and manual testing on production-like data.

1. Read-only investigation first for any permission or data change, then a written design and sign-off.
2. One task at a time, isolated branches and databases, no direct access to production.
3. Every "done" is unverified until backed by commits, test counts or reproduction steps.
4. Independent review passes and a pre-push checklist: no secrets, no stray files, guarded migrations.

## Tools

<p>
<img src="https://skillicons.dev/icons?i=python,fastapi,mysql,docker,nginx,react,vite,js,css,html,pytest,vitest,playwright,git,github,sentry&perline=16" alt="Tools used">
</p>

FastAPI · SQLAlchemy 2 · Alembic · APScheduler · MySQL 8 · React 18 · Vite · WebSocket · Excalidraw · Docker · nginx · pytest · vitest · Playwright · Fraunces · Inter · IBM Plex Sans Arabic

---

<div dir="rtl">

## نبذة بالعربي

**Workspace** منصة لإدارة العمل: مهام ومشاريع وفرق واجتماعات ومحادثات في مكان واحد، مع صلاحيات دقيقة لكل شخص، وواجهة عربية كاملة (RTL) بوضعين فاتح وداكن.

صممتُ المتطلبات ونموذج الصلاحيات، وراجعتُ كل تغيير وتحققتُ منه بالاختبارات والمراجعات.

</div>

---

<sub>Names, data and screenshots are invented demo content.</sub>
