# CommerceIQ — Complete Full-Stack Project Analysis & SDE Interview Preparation

Welcome to your comprehensive, codebase-grounded SDE interview preparation guide for **CommerceIQ — AI-Powered Commerce Intelligence Platform**. Every file path, route, schema, function name, and code snippet in this guide has been verified directly against the repository source code.

---

## Table of Contents

| Chapter | Scope | What You Will Master |
| :--- | :--- | :--- |
| **[Chapter 1: Codebase Audit & System Architecture](./interview-preparation/01-codebase-audit-and-architecture.md)** | Phase 1 | Repository structure, verified tech stack (React 19, TS 5.7, Vite 6, Express 4.21, Mongoose 8.9, `@google/genai`), Mermaid system & sequence diagrams, and honest feature inventory. |
| **[Chapter 2: Project Story & Feature Deep Dives](./interview-preparation/02-project-story-and-feature-deep-dives.md)** | Phase 2 | 45–60s & 2–3m interview pitches, end-to-end user journey, and 6 feature deep dives (Auth, Dashboard, Inventory Risk, Reviews, AI Analyst, Advisor & Description Studio). |
| **[Chapter 3: Full-Stack Concepts Through CommerceIQ](./interview-preparation/03-fullstack-concepts-through-commerceiq.md)** | Phase 3 (Modules A–G) | Web fundamentals, React + TS, Node.js + Express, MongoDB schemas & aggregations, Security, Gemini AI (and honest note on Ollama), and full-stack failure tracing. |
| **[Chapter 4: Important Code Walkthroughs](./interview-preparation/04-code-walkthroughs.md)** | Phase 4 | 12 curated source-code snippets with exact file paths, line numbers, line-by-line explanations, interview talking points, and follow-up Q&As. |
| **[Chapter 5: Project-Specific Interview Question Bank](./interview-preparation/05-interview-question-bank.md)** | Phase 5 | 72 categorized interview questions (Essential / Intermediate / Advanced) across 8 categories + a 25-Question Rapid-Revision Sheet. |
| **[Chapter 6: System Design & Production Deployment](./interview-preparation/06-system-design-and-deployment.md)** | Phases 6 & 7 | "How I Would Scale CommerceIQ" (Implemented vs Proposed) + Vercel/Render/MongoDB Atlas deployment & production debugging scenarios. |
| **[Chapter 7: Interview Strategy, Mock Interview & 5-Day Roadmap](./interview-preparation/07-interview-strategy-and-roadmap.md)** | Phases 8 & 9 | Spoken scripts, 7-file code navigation order, honest limitations, defending trade-offs, conversational mock interview, 5-day study plan, and glossary. |

---

## Quick Architecture Snapshot

```mermaid
flowchart LR
    Client["React 19 + TS SPA<br/>(Vercel / Vite)"] -- "HTTPS + Bearer JWT<br/>fetch() in client.ts & App.tsx" --> Express["Express 4.21 API<br/>(Render / Node.js)"]
    Express --> MW["helmet -> cors -> json<br/>-> rateLimit -> requireAuth"]
    MW --> Services["Controllers -> Validators<br/>-> Services"]
    Services -- "Scoped by merchantId" --> Mongo[("MongoDB Atlas<br/>6 Mongoose Models")]
    Services -- "8 Tools & JSON Schemas" --> Gemini["Google Gemini API<br/>(@google/genai)"]
```

---

## Final Interview Readiness Checklist

Before walking into your SDE interview, verify you can say **Yes** to every item below:

- [ ] **Pitch:** I can deliver the 60-second and 2–3 minute CommerceIQ explanations smoothly without reading notes.
- [ ] **Architecture:** I can trace a request from `client/src/pages/` → `api/client.ts` → `server/src/app.ts` → `auth.middleware.ts` → `controller` → `service` → `MongoDB / Gemini` → React state re-render.
- [ ] **Multi-Tenancy:** I can explain why `merchantId` is extracted from `request.authenticatedUser._id` (verified JWT) and never from `req.body`.
- [ ] **MongoDB:** I can explain the two-stage `$group` in `aggregatePeriodMetrics` (`analytics.service.ts`) and why `aggregate()` requires `new mongoose.Types.ObjectId(merchantId)`.
- [ ] **Inventory Math:** I can write out `ADS = unitsSold / lookbackDays` and `daysLeft = stock / ADS` and state the 4 risk tiers (`<=3d`, `<=7d`, `<=14d`, `15+d`).
- [ ] **AI Guardrails:** I can explain the 5-turn tool-calling loop (`processAnalyticsQueryService`), `responseSchema` JSON enforcement, prompt injection delimiters, and graceful degradation when `GEMINI_API_KEY` is missing.
- [ ] **Honest Trade-offs:** I can candidly discuss known limitations (duplicate `request()` in `App.tsx`, global `sku` index, in-memory rate limiter, no refresh tokens, no Ollama/local LLM) and how I would fix each.
- [ ] **Scalability:** I can explain how to scale CommerceIQ with Redis caching, distributed rate limiting, BullMQ background jobs, read replicas, and sharding.
