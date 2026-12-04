<a href="https://dev-folio-x.vercel.app">
  <img src="https://dev-folio-x.vercel.app/opengraph-image" alt="Muhammad Taqi Haider, Backend & Full-Stack Engineer" width="100%" />
</a>

<p align="center">
  <a href="https://dev-folio-x.vercel.app"><img src="https://img.shields.io/badge/Portfolio-dev--folio--x.vercel.app-E2A85A?style=flat-square&labelColor=161614" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/taqih1"><img src="https://img.shields.io/badge/LinkedIn-taqih1-E2A85A?style=flat-square&labelColor=161614&logo=linkedin&logoColor=ECEAE3" alt="LinkedIn" /></a>
  <a href="mailto:taqihaider591@gmail.com"><img src="https://img.shields.io/badge/Email-taqihaider591%40gmail.com-E2A85A?style=flat-square&labelColor=161614&logo=gmail&logoColor=ECEAE3" alt="Email" /></a>
  <a href="https://dev-folio-x.vercel.app/Software_Engineer_Muhammad_Taqi_Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-E2A85A?style=flat-square&labelColor=161614" alt="Resume" /></a>
</p>

### Hi, I'm Taqi.

I'm a backend & full-stack engineer in Karachi, currently a Software Engineer at **Techlogix**. I build the backend of business software: APIs, auth, background jobs, and the dashboards people use every day.

I started as a .NET intern in December 2024 and have since shipped production work in **.NET Core**, **NestJS** and now **Java Spring Boot**. I get a weird kind of satisfaction when a slow API becomes fast.

**Now**
- Building Oracle Banking Digital Experience (OBDX) features in Java Spring Boot for one of Pakistan's leading banks: 25 integration APIs so far, and push notifications with deep links for its mobile app.
- Getting [Ambaar](https://dev-folio-x.vercel.app/work/ambaar), my inventory and invoicing app for wholesalers, ready for its first clients.
- Keeping [TrackWise](https://track-wise2.vercel.app/), my final-year project, running for its beta users.

---

### Selected results

| What I did | Where · stack | Result |
|---|---|---|
| Cached third-party responses in Redis behind live monitoring screens | QBS Co. · .NET, Redis | **1.6s → under 600ms** · [case study](https://dev-folio-x.vercel.app/work/verseye) |
| Built an RBAC admin screen with bulk assignment, replacing a manual process | QBS Co. · .NET, Next.js | **278 permissions** managed in bulk |
| Restructured service logic under Clean Architecture, no breaking API changes | KoderLabs · .NET Core | **6–8 → 2–3** DB queries per request |
| Moved PDF generation to an event-driven pipeline | KoderLabs · Azure Functions, Queue Storage | **~1.6s → 400–500ms** per document |
| Polygon-based map search for real-estate listings | KoderLabs · PostGIS, Google Maps API | **2.1s → 600ms** spatial queries |

Every project has a short write-up (problem, what I did, result) on **[my portfolio](https://dev-folio-x.vercel.app)**.

---

### Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://dev-folio-x.vercel.app/work/ambaar">Ambaar</a></b><br />
      <sub>Inventory, invoicing and credit for wholesalers · own product</sub><br /><br />
      A multi-tenant SaaS in TypeScript: React, a Hono API on Cloudflare Workers, Postgres on Neon. Stock is an append-only ledger, money is integer paisa, and the whole UI works in English and right-to-left Urdu. Runs on free plans, with CI checks and automatic rollback on every deploy.<br /><br />
      <a href="https://ambaar.ambaar-api.workers.dev">Live demo</a> · <a href="https://dev-folio-x.vercel.app/work/ambaar">Case study</a> · <sub>code private</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Muhammad-Taqi-Dev/TrackWise">TrackWise</a></b><br />
      <sub>Personal finance app with ML · final-year project, team of 3</sub><br /><br />
      I led the backend and ML: a 56-endpoint NestJS + PostgreSQL API and a FastAPI inference service on Hugging Face. <b>88%</b> accuracy categorising transactions, <b>0.87</b> AUC-ROC on anomaly detection, Prophet forecasts.<br /><br />
      <a href="https://track-wise2.vercel.app/">Live</a> · <a href="https://dev-folio-x.vercel.app/work/trackwise">Case study</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Muhammad-Taqi-Dev/CourseFlow">CourseFlow</a></b><br />
      <sub>University timetable generator · Flask, SQLite</sub><br /><br />
      Finds clashes in a student's course selection, then resolves them two ways (Greedy and Backtracking) and shows the results side by side.<br /><br />
      <a href="https://dev-folio-x.vercel.app/work/courseflow">Case study</a>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Muhammad-Taqi-Dev/mini-compiler-python">Mini Compiler</a></b><br />
      <sub>Compiler for a small C-like language · Python</sub><br /><br />
      Written from scratch: lexer, recursive-descent parser, semantic checks and a stack-based IR emitter, with if/else and while loops compiled to labels and jumps.<br /><br />
      <a href="https://dev-folio-x.vercel.app/work/mini-compiler">Case study</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://dev-folio-x.vercel.app/work/landed">Landed</a></b><br />
      <sub>Job search tracker · Next.js 16, Supabase Postgres, PWA</sub><br /><br />
      A personal tool built around "what should I do today?": due follow-ups, upcoming interviews, and an apply-next queue, with optimistic saves and a drag-and-drop pipeline.<br /><br />
      <a href="https://dev-folio-x.vercel.app/work/landed">Case study</a> · <sub>private tool</sub>
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/Muhammad-Taqi-Dev/DevFolioX">DevFolioX</a></b><br />
      <sub>My portfolio · Next.js 15, TypeScript, Tailwind</sub><br /><br />
      Statically generated case studies with screen catalogues, their own metadata and share images, and a contact API with validation, escaping and rate limiting.<br /><br />
      <a href="https://dev-folio-x.vercel.app">Live</a> · <a href="https://github.com/Muhammad-Taqi-Dev/DevFolioX">Code</a>
    </td>
  </tr>
</table>

---

### Stack

| | |
|---|---|
| **Backend** | .NET Core / C# · NestJS / TypeScript · Java / Spring Boot · Hono · FastAPI · Flask |
| **Data** | PostgreSQL · PostGIS · Oracle · Redis · MySQL |
| **Infra** | Docker · Azure (Functions, Queue Storage, Blob) · Cloudflare Workers · AWS S3 · Jenkins · GitHub Actions |
| **Patterns** | REST · gRPC · microservices · CQRS · event-driven pipelines · JWT / OAuth2 / RBAC |
| **Frontend** | Next.js · React · Angular |

<details>
<summary><b>Experience</b></summary>
<br />

| When | Role | Company |
|---|---|---|
| Sep 2026 – now | Software Engineer | Techlogix |
| Nov 2025 – Oct 2026 | Associate Software Engineer (promoted from Trainee) | QBS Co. |
| Mar 2025 – Oct 2025 | Associate Software Engineer | KoderLabs |
| Dec 2024 – Mar 2025 | .NET Intern | QBS Co. |

Full details: [dev-folio-x.vercel.app/#experience](https://dev-folio-x.vercel.app/#experience)

</details>

<details>
<summary><b>Problem solving</b></summary>
<br />

240+ problems on [LeetCode](https://leetcode.com/u/taqi_haider1/) and 50+ on [HackerRank](https://www.hackerrank.com/profile/taqihaider591). Solutions grouped by pattern in [DSA---LeetCode](https://github.com/Muhammad-Taqi-Dev/DSA---LeetCode).

**Data structures:** arrays, linked lists, stacks, queues, trees, BSTs, hash tables, heaps, matrices
**Algorithms:** binary search, BFS/DFS, dynamic programming, greedy, backtracking, two pointers, sliding window, prefix sums, bit manipulation, graphs
**SQL:** LeetCode SQL 50 (complete): joins, aggregations, subqueries

</details>

---

<p align="center">
  <sub>BS Computer Science, NED University · CGPA 3.395 · graduated June 2026 while working full-time</sub><br />
  <sub>Want to talk about backend work? <a href="mailto:taqihaider591@gmail.com">taqihaider591@gmail.com</a></sub>
</p>
