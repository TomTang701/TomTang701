<div align="center">

![Tom Tang — Software Engineer · Backend & Applied AI](assets/profile-banner.svg)

**Georgia Tech OMSCS · M.S. Computer Science, expected May 2027**  
San Francisco Bay Area, CA · Open to software engineering opportunities

[LinkedIn](https://www.linkedin.com/in/tom-tang-408350343/) · [Public repositories](https://github.com/TomTang701?tab=repositories)

</div>

## About me

I build reliable backend services, applied AI workflows, and full-stack applications. I care about API design, data integrity, explainable AI, and testing software under realistic failure conditions.

## Technical toolkit

| Area | Technologies & practices |
| :--- | :--- |
| **Backend** | Python · FastAPI · REST APIs · Java · SQLAlchemy |
| **Data & systems** | PostgreSQL · SQL · Redis · Kafka · database design |
| **Applied AI** | LLM integration · AI agents · RAG · evaluation · Ollama |
| **Frontend** | TypeScript · React · HTML/CSS |
| **Engineering** | Docker · Git · GitHub Actions · pytest · automated testing |

## Featured projects

### 01 · [Team Job Workflow](https://github.com/TomTang701/team-job-workflow)

**Full-stack · Backend · Authorization**

A role-aware, sanitized-demo team application tracker with a React Kanban interface, a FastAPI REST backend, and PostgreSQL persistence.

- Workspace membership isolation, owner/member authorization, JWT authentication, and activity audit records.
- Search, filtering, pagination, collaborative tasks, and comments.
- Docker Compose, Alembic migrations, API/browser smoke tests, and GitHub Actions CI.

`Python` `FastAPI` `PostgreSQL` `React` `TypeScript` `Docker`

### 02 · [Resume Growth Coach](https://github.com/TomTang701/resume-growth-coach)

**Applied AI · Backend · Evaluation**

A local-first AI backend that compares resumes with job descriptions, identifies evidence gaps, and ranks portfolio project ideas.

- Deterministic, explainable skill matching and evidence-aware scoring before optional LLM generation.
- Ollama integration with an offline fallback; FastAPI, SQLAlchemy, and PostgreSQL persistence.
- Verification gates distinguish documented portfolio evidence from unverified claims.

`Python` `FastAPI` `PostgreSQL` `Ollama` `pytest`

### 03 · [Codex Windows Status Pet](https://github.com/TomTang701/codex-windows-status-pet)

**Developer tools · Desktop application · Release engineering**

An unofficial local-first Windows 11 companion for Codex activity and rate limits.

- JSON-RPC integration, background workers, desktop overlay, notification-area controls, and configurable UI.
- Bundled standalone Windows distribution, checksum-verified releases, and release validation.

`Python` `Tkinter` `JSON-RPC` `PyInstaller` `CI/CD`

### 04 · [PDF Auto Input](https://github.com/TomTang701/PDF-Auto-Input)

**Desktop application · Data integrity · Windows automation**

A local-first Windows utility that extracts text columns from PDFs, supports multi-page review, and safely types rows into desktop applications.

- Character-coordinate extraction, editable smart selections, precision magnifier, cross-page PDF search, clipped-edge advisory, exact source-row navigation, and read-only data review.
- Guarded keyboard entry with custom sequences and interrupted-row progress markers.
- English / Simplified Chinese responsive desktop workspace, four persistent visual themes, bilingual offline guide, and checksum-verified standalone updates. Windows CI covers physical mouse/keyboard input, window-size regressions, and bilingual prior-version update/restart.

`Python` `Tkinter` `PDFium` `Win32 API` `PyInstaller` · [v0.9.3 Windows release](https://github.com/TomTang701/PDF-Auto-Input/releases/tag/v0.9.3)

## Project previews

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/TomTang701/resume-growth-coach#user-interface-walkthrough"><img width="340" src="https://raw.githubusercontent.com/TomTang701/resume-growth-coach/main/docs/images/02-analysis-results.png" alt="Resume Growth Coach: sanitized analysis results"></a>
      <br><strong>Resume Growth Coach</strong><br><sub>Explainable AI analysis · sanitized demo</sub>
    </td>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/TomTang701/codex-windows-status-pet#current-v110-ui-screenshots"><img width="230" src="https://raw.githubusercontent.com/TomTang701/codex-windows-status-pet/main/docs/assets/readme/en/settings.png" alt="Codex Windows Status Pet settings screen"></a>
      <br><strong>Codex Windows Status Pet</strong><br><sub>Windows desktop interface · settings</sub>
    </td>
  </tr>
</table>

For a closer look at engineering quality, [Team Job Workflow's verification process](https://github.com/TomTang701/team-job-workflow#verification) records test, build, Docker, and exact-commit CI evidence. [Resume Growth Coach](https://github.com/TomTang701/resume-growth-coach#resume-evidence-gate) checks this evidence before drafting resume bullets.

## Additional engineering work

- [iPhone Mirroring for Windows](https://github.com/TomTang701/Iphone_Mirroring) — Windows distribution and packaging work based on RPiPlay, including portable GStreamer dependencies and audio/video synchronization fixes.

## Education

- **Georgia Institute of Technology** — M.S. Computer Science (OMSCS), Artificial Intelligence specialization · Expected May 2027
- **California State University, East Bay** — B.S. Computer Science · December 2024

---

<div align="center">

<sub>Building systems that are reliable, understandable, and useful.</sub>

</div>
