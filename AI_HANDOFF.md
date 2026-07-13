# AI Project State & Handoff Document

> [!IMPORTANT]
> **Dear AI Assistant:** If you are reading this, you are either joining this project for the first time, continuing a previous session, or stepping in due to a token limit reset. 
> 
> **Your prime directive:** Read this file completely to understand the project state, tech stack, and history before taking any actions.

## 1. Project Overview
- **Name:** Enterprise AI QA Copilot
- **Goal:** A production-ready application that records manual QA sessions, analyzes them using AI, and generates intelligent QA artifacts.
- **Current Phase:** Initial Setup & Documentation. No implementation code has been written yet.

## 2. Tech Stack & Environment
### Currently Installed / Configured
- **Documentation Framework:** Created in `docs/`, `prompts/`, and `diagrams/`
- **Version Control:** Git initialized with `main` and `develop` branches.
- **CI/CD:** Basic GitHub Actions placeholder in `.github/workflows/ci.yml`

### To Be Installed (Future)
- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **Backend:** Node.js, Express, TypeScript
- **Database:** SQLite, Prisma
- **Validation & Logging:** Zod, Pino
- **Testing:** Playwright, Vitest
- **AI Integration:** Claude Desktop, MCP, Microsoft Copilot (Note: Ollama is explicitly NOT allowed per master prompt)

### Environment Restore Commands
*Currently, no packages are installed. In the future, this section will contain commands like `npm ci` or `docker compose up`.*

## 3. Progress Tracker & Timeline
| Date | Task | Status | Branch/PR |
| :--- | :--- | :--- | :--- |
| YYYY-MM-DD | Initializing Documentation Framework | Completed | `main` |
| YYYY-MM-DD | Establishing Project Management (Git, GitHub Actions) | Completed | `main` |
| TBD | Initial Frontend/Backend Setup | Not Started | `develop` |

## 4. AI Contribution Log
*Track which model did what, allowing seamless traceability.*

| Date | AI Model | Action / Contribution |
| :--- | :--- | :--- |
| YYYY-MM-DD | Gemini 3.1 Pro (High) | Generated documentation framework and initialized AI_HANDOFF, Git, and CI/CD pipelines. |

## 5. Parallel Bug Tracker
*Track active bugs and issues here so they can be addressed side-by-side with feature development.*

| Bug ID | Description | Impact | Status | Fix Assigned To (AI/Human) |
| :--- | :--- | :--- | :--- | :--- |
| N/A | No bugs currently open | N/A | N/A | N/A |

## 6. Access & Permissions
- All development is currently local.
- No cloud credentials or tokens are currently active or required.

---
> [!TIP]
> **Next Steps for AI:** Check the `docs/03_Project_Roadmap.md` and the `task.md` artifact (if available) to see what feature to build next.
