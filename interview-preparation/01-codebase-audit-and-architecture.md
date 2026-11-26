# Chapter 1: Comprehensive Codebase Audit & System Architecture (Phase 1)

> **Navigation:** [← Back to Main Index](../CommerceIQ_SDE_Interview_Preparation.md) | [Next: Project Story & Feature Deep Dives →](./02-project-story-and-feature-deep-dives.md)

---

## 1. Repository Structure

CommerceIQ is organized as an **npm workspaces monorepo** (`package.json` at the root declares `"workspaces": ["client", "server"]`). This keeps the React frontend (`client/`) and Express backend (`server/`) in a single repository with shared root scripts (`npm run dev`, `npm run build`, `npm test`, `npm run lint`, `npm run seed`), while allowing independent dependencies and deployment targets.

```text
CommerceIQ/
├── package.json                          # Monorepo root workspaces & concurrently scripts
├── .env.example                          # Root environment variable template
├── README.md                             # Project overview & architecture summary
├── docs/                                 # Specifications, deployment guides, testing docs
│   ├── CommerceIQ_Project_Specification.md
│   ├── deployment_guide.md               # Render + Vercel + MongoDB Atlas deployment guide
│   ├── deployment_audit.md
│   ├── manual_testing_guide.md
│   └── progress.md
├── client/                               # React 19 + TypeScript + Vite SPA
│   ├── package.json                      # Client dependencies (react, react-router-dom, recharts)
│   ├── vite.config.ts                    # Vite dev server (port 5173) & React plugin
│   ├── vercel.json                       # SPA fallback rewrite: /(.*) -> /index.html
│   ├── .env.example                      # Client env template (VITE_API_URL)
│   └── src/
│       ├── main.tsx                      # React DOM entry point (mounts <App />)
│       ├── App.tsx                       # AuthProvider, ProtectedRoute, Router, & Product CRUD pages
│       ├── styles.css                    # Global responsive theme, sidebar, cards, tables
│       ├── api/
│       │   ├── client.ts                 # Shared fetch() wrapper with JWT Bearer injection
│       │   ├── dashboardApi.ts           # Dashboard, Analytics, & Inventory API calls
│       │   ├── reviewApi.ts              # Reviews & Review Summary API calls
│       │   └── aiApi.ts                  # Gemini AI endpoints (health, analyst, advisor, copy, reviews)
│       ├── components/
│       │   ├── common/ErrorBoundary.tsx  # React Class ErrorBoundary for runtime UI crashes
│       │   ├── layout/SidebarLayout.tsx  # Persistent sidebar, mobile drawer, AI status topbar
│       │   └── dashboard/                # DateRangeSelector, KpiCards, RevenueTrendChart,
│       │                                 # CategoryBreakdownChart, TopProductsWidget, InventoryRiskWidget
│       ├── pages/
│       │   ├── DashboardPage.tsx         # Executive KPIs, charts, inventory risk, AI Advisor banner
│       │   ├── InventoryPage.tsx         # Full inventory risk table, lookback filter, reorder warnings
│       │   ├── ReviewsPage.tsx           # Star distribution, lowest rated products, AI sentiment analysis
│       │   ├── AiAssistantPage.tsx       # Natural-language chat with tool execution audit trail
│       │   ├── BusinessAdvisorPage.tsx   # Health Score (0-100), strengths, risks, action matrix
│       │   └── DescriptionGeneratorPage.tsx # AI product copy & SEO keyword generator
│       └── types/                        # TypeScript interfaces (ai.ts, dashboard.ts, review.ts)
└── server/                               # Node.js + Express + TypeScript REST API
    ├── package.json                      # Server deps (express, mongoose, @google/genai, bcrypt, jwt)
    ├── tsconfig.json                     # TypeScript compiler config -> dist/
    └── src/
        ├── server.ts                     # Entry point: connects MongoDB, binds HTTP port (0.0.0.0)
        ├── app.ts                        # Express app: helmet, cors, json, rate limiters, routes, errors
        ├── config/
        │   ├── env.ts                    # Loads .env via dotenv and exports typed environment object
        │   └── database.ts               # Mongoose connection lifecycle & readyState health check
        ├── middleware/
        │   ├── auth.middleware.ts        # requireAuthentication: verifies Bearer JWT & loads User
        │   ├── rate-limiter.middleware.ts # generalRateLimiter (300/15m) & aiRateLimiter (30/15m)
        │   └── error.middleware.ts       # notFoundHandler & errorHandler (with secret scrubbing)
        ├── models/                       # Mongoose schemas: User, Product, Order, Customer, Review, AIInsight
        ├── routes/                       # Express routers: auth, product, dashboard, analytics, inventory, review, ai
        ├── controllers/                  # Thin HTTP handlers: extract merchantId, validate, call service
        ├── services/                     # Business logic, MongoDB aggregations, & Gemini orchestration
        ├── validators/                   # Manual TypeScript input validators throwing ApiError(400)
        ├── ai/
        │   ├── client.ts                 # Singleton GoogleGenAI client & model config
        │   ├── prompts/                  # System instructions & prompt builders (with injection delimiters)
        │   ├── schemas/                  # @google/genai JSON responseSchemas for structured outputs
        │   └── tools/analytics-tools.ts  # 8 whitelisted tool declarations & executeAnalyticsTool dispatcher
        ├── utils/                        # ApiError class & sendSuccess response helper
        ├── seed/                         # seed.ts & seed-data.ts (50 products, 150 customers, 1500 orders, 500 reviews)
        └── tests/                        # Node native test runner suite (unit + milestone verification tests)
```

---

## 2. Actual Technology Stack (Verified in Source Code)

| Technology | Version / Package | What It Is & Problem It Solves | Where Used in CommerceIQ |
| :--- | :--- | :--- | :--- |
| **React** | `^19.0.0` (`react`, `react-dom`) | Component-based UI library using a Virtual DOM to efficiently update the browser DOM when state changes. | All files in `client/src/pages/`, `client/src/components/`, `client/src/App.tsx`, `client/src/main.tsx`. |
| **TypeScript** | `~5.7.2` (client & server) | Statically typed superset of JavaScript that catches type mismatches at compile time and documents API contracts. | Used across all `.ts` and `.tsx` files in `client/src/` and `server/src/`. |
| **Vite** | `^6.0.5` (`vite`, `@vitejs/plugin-react`) | Fast frontend dev server (ES modules + HMR) and production bundler (Rollup). | `client/vite.config.ts`, `client/package.json`. |
| **React Router DOM** | `^7.1.1` | Client-side routing for Single Page Applications (SPAs), enabling URL navigation without full-page reloads. | `client/src/App.tsx` (`BrowserRouter`, `Routes`, `Route`, `Navigate`), `SidebarLayout.tsx` (`NavLink`). |
| **Recharts** | `^3.10.1` | Composable React charting library built on SVG. | `client/src/components/dashboard/RevenueTrendChart.tsx` (`AreaChart`), `CategoryBreakdownChart.tsx` (`PieChart`). |
| **Fetch API** | Built-in Browser API | Native browser HTTP client for async requests. **(Note: Axios is NOT installed or used; `fetch` is used directly.)** | `client/src/api/client.ts` (`request()`) and `client/src/App.tsx` (`request()`). |
| **Node.js + Express** | Express `^4.21.2` | Server-side JS runtime and minimalist web framework for routing, middleware pipelines, and JSON REST APIs. | `server/src/server.ts`, `server/src/app.ts`, `server/src/routes/*.ts`, `server/src/controllers/*.ts`. |
| **MongoDB + Mongoose** | Mongoose `^8.9.5` | Document-oriented NoSQL database and Object Data Modeling (ODM) library providing schemas, validation, and aggregation pipelines. | `server/src/config/database.ts`, `server/src/models/*.ts`, `server/src/services/*.ts`. |
| **bcrypt + jsonwebtoken** | `bcrypt ^5.1.1`, `jsonwebtoken ^9.0.2` | `bcrypt` hashes passwords with salting; `jsonwebtoken` signs/verifies stateless HS256 JWTs for authentication. | `server/src/services/auth.service.ts`, `server/src/middleware/auth.middleware.ts`. |
| **Google GenAI SDK** | `@google/genai ^2.18.0` | Official SDK for Google Gemini models supporting structured JSON schemas and multi-turn function calling. **(Note: Ollama / local LLM is NOT implemented in this codebase.)** | `server/src/ai/client.ts`, `server/src/services/ai.service.ts`, `server/src/ai/tools/analytics-tools.ts`. |
| **Helmet, CORS, Rate Limit** | `helmet ^8.3.0`, `cors ^2.8.5`, `express-rate-limit ^8.7.0` | HTTP security headers, cross-origin resource sharing control, and IP-based request throttling. | `server/src/app.ts`, `server/src/middleware/rate-limiter.middleware.ts`. |
| **Custom CSS** | Plain CSS (`styles.css`) + Inline styles | Responsive styling without Tailwind or Bootstrap. | `client/src/styles.css` and inline style objects in React pages. |
| **Node Test Runner (`tsx --test`)** | Built-in `node:test` + `tsx ^4.19.2` | Runs TypeScript unit and integration tests natively without Jest/Vitest. | `server/tests/*.test.ts`, `server/package.json`. |

---

## 3. Complete Application Architecture

### 3.1 High-Level System Architecture

```mermaid
flowchart TB
    subgraph Browser["Browser (React 19 SPA - Vercel)"]
        UI["Pages & Components<br/>(Dashboard, Inventory, Reviews, AI Studio)"]
        AuthCtx["AuthContext (App.tsx)<br/>JWT in localStorage"]
        ApiClient["API Layer (client.ts / App.tsx)<br/>fetch() + Bearer Token"]
        UI --> AuthCtx
        UI --> ApiClient
    end

    subgraph Server["Express REST API (Node.js - Render)"]
        GlobalMW["Global Middleware (app.ts)<br/>helmet -> cors -> express.json -> generalRateLimiter"]
        AuthMW["requireAuthentication<br/>(auth.middleware.ts)"]
        Routers["Express Routers<br/>(/auth, /products, /dashboard, /analytics, /inventory, /reviews, /ai)"]
        Controllers["Controllers<br/>(Extract merchantId + Validate Input)"]
        Services["Services<br/>(Business Logic & Aggregations)"]
        AIMod["AI Layer (server/src/ai/)<br/>Prompts, JSON Schemas, 8 Analytics Tools"]
        ErrorMW["notFoundHandler -> errorHandler<br/>(Secret Redaction)"]

        GlobalMW --> Routers
        Routers --> AuthMW
        AuthMW --> Controllers
        Controllers --> Services
        Services --> AIMod
        Routers -.-> ErrorMW
    end

    subgraph External["External Persistence & AI"]
        Mongo[("MongoDB Atlas<br/>Users, Products, Orders,<br/>Customers, Reviews, AIInsights")]
        Gemini["Google Gemini API<br/>(@google/genai)<br/>gemini-3.6-flash"]
    end

    ApiClient -- "HTTPS / JSON<br/>Authorization: Bearer JWT" --> GlobalMW
    Services -- "Mongoose Queries &<br/>Aggregation Pipelines" --> Mongo
    AIMod -- "Deterministic Tool Queries" --> Services
    Services -- "generateContent()<br/>Schemas & Function Declarations" --> Gemini
```

### 3.2 Key Sequence Diagrams

#### Sequence 1: Authentication & Protected Page Load
```mermaid
sequenceDiagram
    actor User
    participant React as AuthPage / AuthProvider (App.tsx)
    participant API as Express (/api/auth/login)
    participant AuthSvc as auth.service.ts
    participant DB as MongoDB (User)

    User->>React: Submits email & password
    React->>API: POST /api/auth/login { email, password }
    API->>AuthSvc: validateLoginInput() -> login()
    AuthSvc->>DB: User.findOne({ email })
    DB-->>AuthSvc: UserDocument (with passwordHash)
    AuthSvc->>AuthSvc: bcrypt.compare(password, passwordHash)
    AuthSvc->>AuthSvc: jwt.sign({ sub: user.id, role }, JWT_SECRET, { expiresIn: '1h' })
    AuthSvc-->>API: { token, user: PublicUser }
    API-->>React: 200 OK { success: true, data: { token, user } }
    React->>React: localStorage.setItem('commerceiq.authToken', token)
    React->>React: setUser(user) -> Navigate('/dashboard')
```

#### Sequence 2: AI Commerce Analyst (Multi-Turn Tool Calling)
```mermaid
sequenceDiagram
    actor Merchant
    participant UI as AiAssistantPage.tsx
    participant API as POST /api/ai/analytics-query
    participant AISvc as processAnalyticsQueryService()
    participant Gemini as Google Gemini API
    participant Tools as executeAnalyticsTool()
    participant DB as MongoDB (Orders / Products)

    Merchant->>UI: Asks "Which products are at risk of stockout?"
    UI->>API: POST /api/ai/analytics-query { query } (with Bearer JWT)
    API->>AISvc: validateAnalyticsQueryInput() -> start loop (maxLoops = 5)
    AISvc->>Gemini: generateContent(contents, tools: 8 declarations)
    Gemini-->>AISvc: functionCall: get_inventory_risk({ lookbackDays: 30 })
    AISvc->>Tools: executeAnalyticsTool(merchantId, 'get_inventory_risk', args)
    Tools->>DB: getInventoryRisks(merchantId, validatedArgs)
    DB-->>Tools: Deterministic stockout risk JSON
    Tools-->>AISvc: ToolCallResult { toolName, args, output }
    AISvc->>Gemini: Send functionResponse back in contents[]
    Gemini-->>AISvc: Final grounded Markdown text answer
    AISvc-->>API: { answer, toolsUsed, aiConfigured: true }
    API-->>UI: 200 OK JSON
    UI->>UI: Render answer + expandable "Tools Executed" audit trail
```

---

## 4. Complete Feature Inventory

| Feature | Status | User-Facing Behavior | Frontend Files | Backend Files | Models |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Merchant Auth & Multi-Tenancy** | **Implemented** | Register, login, logout, session restore via `/auth/me`, protected routes, strict `merchant` isolation. | `App.tsx` (`AuthProvider`, `ProtectedRoute`, `AuthPage`) | `auth.routes.ts`, `auth.controller.ts`, `auth.service.ts`, `auth.validator.ts`, `auth.middleware.ts` | `User` |
| **2. Product Catalog CRUD** | **Implemented** | List/search/filter/paginate products, create product, view profit margin, edit product, delete product. | `App.tsx` (`ProductListPage`, `ProductCreatePage`, `ProductDetailPage`) | `product.routes.ts`, `product.controller.ts`, `product.service.ts`, `product.validator.ts` | `Product` |
| **3. Executive Analytics Dashboard** | **Implemented** | KPI cards (Revenue, Orders, AOV, Units Sold + % change), Revenue Trend AreaChart, Category Donut Chart, Top 5 Products, date presets (`7d`, `30d`, `90d`, `12m`). | `DashboardPage.tsx`, `KpiCards.tsx`, `RevenueTrendChart.tsx`, `CategoryBreakdownChart.tsx`, `TopProductsWidget.tsx`, `DateRangeSelector.tsx`, `dashboardApi.ts` | `dashboard.routes.ts`, `analytics.routes.ts`, `analytics.controller.ts`, `analytics.service.ts`, `analytics.validator.ts` | `Order`, `Product` |
| **4. Inventory Risk & Stockout Engine** | **Implemented** | Computes Average Daily Sales, Days Until Stockout, Risk Level (`critical`/`high`/`medium`/`healthy`), and Suggested Reorder Qty. | `InventoryPage.tsx`, `InventoryRiskWidget.tsx`, `dashboardApi.ts` | `inventory.routes.ts`, `inventory.controller.ts`, `inventory.service.ts`, `inventory.validator.ts` | `Product`, `Order` |
| **5. Customer Reviews & AI Sentiment** | **Implemented** | Storewide rating stats, 1–5 star distribution, lowest-rated products, paginated review feed, single-review AI sentiment (cached on Review doc), batch product review AI synthesis. | `ReviewsPage.tsx`, `reviewApi.ts`, `aiApi.ts` | `review.routes.ts`, `review.controller.ts`, `review.service.ts`, `ai.routes.ts`, `ai.service.ts` | `Review`, `Product`, `Customer` |
| **6. AI Commerce Analyst (Tool Calling)** | **Implemented** | Natural-language Q&A chat backed by 8 whitelisted deterministic tools + expandable tool audit trail. | `AiAssistantPage.tsx`, `aiApi.ts` | `ai.routes.ts`, `ai.controller.ts`, `ai.service.ts`, `analytics-tools.ts`, `analytics-assistant.prompt.ts` | `Order`, `Product` |
| **7. AI Business Advisor & Health Score** | **Implemented** | Generates 0–100 Health Score, Executive Summary, Strengths, Risks, and Prioritized Action Matrix; cached in `AIInsight`. | `BusinessAdvisorPage.tsx`, `DashboardPage.tsx` (banner), `aiApi.ts` | `ai.routes.ts`, `ai.controller.ts`, `ai.service.ts`, `business-advisor.prompt.ts`, `business-advisor.schema.ts` | `AIInsight`, `Order`, `Product`, `Review` |
| **8. AI Product Description Studio** | **Implemented** | Generates structured `title`, `shortDescription`, `longDescription`, `bulletPoints`, `seoKeywords` with tone & auto-fill from catalog. | `DescriptionGeneratorPage.tsx`, `aiApi.ts` | `ai.routes.ts`, `ai.controller.ts`, `ai.service.ts`, `description.prompt.ts`, `description.schema.ts` | `Product` (read via `/products`) |
| **9. Database Seeding Pipeline** | **Implemented** (Demo) | Seeds 1 demo merchant (`demo@commerceiq.com`), 50 products, 150 customers, 1,500 orders, 500 reviews. | N/A (CLI script) | `server/src/seed/seed.ts`, `server/src/seed/seed-data.ts` | All except `AIInsight` |
| **10. Production Demo Seed Script** | **Not Implemented** | `server/src/seed/seed-prod-demo.ts` exists as an empty 0-byte file. | — | `server/src/seed/seed-prod-demo.ts` | — |
| **11. Order / Customer CRUD UI** | **Not Implemented** | Orders and Customers are seeded and queried in analytics, but there are no `/orders` or `/customers` CRUD routes or UI pages. | — | — | `Order`, `Customer` |
| **12. Local LLM / Ollama Switching** | **Not Implemented** | Only Google Gemini (`@google/genai`) is implemented. No Ollama client or model-provider toggle exists in the codebase. | — | — | — |
