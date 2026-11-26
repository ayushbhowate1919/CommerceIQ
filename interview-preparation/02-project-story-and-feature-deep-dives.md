# Chapter 2: Project Story & Major Feature Deep Dives (Phase 2)

> **Navigation:** [← Previous: Codebase Audit & Architecture](./01-codebase-audit-and-architecture.md) | [Main Index](../CommerceIQ_SDE_Interview_Preparation.md) | [Next: Full-Stack Concepts →](./03-fullstack-concepts-through-commerceiq.md)

---

## 1. Project Overview

### What CommerceIQ Is & What Problem It Solves
Small and medium-sized e-commerce merchants often juggle fragmented tools: one dashboard for sales, spreadsheets for inventory stockout calculations, manual reading of hundreds of customer reviews, and separate copywriting tools.

**CommerceIQ** unifies these into a single **multi-tenant commerce intelligence platform**. Its defining engineering principle is **grounded AI**:
- **MongoDB aggregation pipelines and deterministic TypeScript heuristics** own all factual metrics (revenue, order counts, stockout days).
- **Google Gemini (`@google/genai`)** only reasons over verified database outputs, enforces strict JSON schemas for structured insights, and executes a **whitelisted set of 8 read-only analytics tools**.

### Interview Pitch Scripts

> [!TIP]
> **45–60 Second Introduction (Spoken)**
> "CommerceIQ is a full-stack, multi-tenant commerce intelligence platform I built using React, TypeScript, Node.js, Express, and MongoDB, integrated with the Google Gemini API. It helps e-commerce merchants track revenue trends, predict inventory stockouts, analyze customer review sentiment, and query their store data in plain English. What makes it architecturally interesting is that the AI never invents numbers: MongoDB aggregation pipelines compute all metrics deterministically, and Gemini uses a controlled multi-turn tool-calling loop with 8 whitelisted backend tools and strict JSON schemas to explain insights and recommend actions—all strictly isolated per merchant via JWT authentication."

> [!NOTE]
> **2–3 Minute Detailed Explanation (Spoken)**
> "The problem I wanted to solve with CommerceIQ is that standard LLM wrappers hallucinate business numbers, while traditional dashboards require merchants to manually dig through charts to figure out what to do next.
>
> So I designed CommerceIQ with a strict separation of concerns across three layers. First, the **frontend** is a React 19 and TypeScript Single Page Application built with Vite, using React Router for protected navigation and Recharts for time-series revenue and category donut charts.
>
> Second, the **backend** is a layered Express and TypeScript REST API (`routes → controllers → services → models`) secured with `helmet`, CORS origin validation, `bcrypt` password hashing, stateless HS256 JWTs, and `express-rate-limit`—specifically throttling AI endpoints to 30 requests per 15 minutes per IP to prevent token abuse. Every database query scopes by `merchant: req.authenticatedUser._id`, ensuring multi-tenant isolation.
>
> Third, for **intelligence**, I built both deterministic and generative pipelines. On the deterministic side, MongoDB `$match → $unwind → $group → $lookup` pipelines compute period-over-period KPIs, and an inventory risk engine calculates Average Daily Sales and Estimated Days Until Stockout to classify SKUs into Critical, High, Medium, or Healthy tiers. On the AI side, I integrated `@google/genai` for four workflows: a Natural-Language Analytics Assistant using a 5-iteration function-calling loop over 8 validated tools, a Business Advisor that scores store health from 0 to 100 and caches reports in MongoDB, Review Sentiment Intelligence with prompt-injection delimiters, and a Product Description Studio using `responseSchema` for guaranteed JSON structure. Even if the Gemini API key is missing, the entire core commerce platform continues running cleanly in degraded mode."

---

## 2. End-to-End User Journey (Actual Implemented Flow)

1. **User opens the website (`/` or `/login`):**
   - `main.tsx` mounts `<App />`. `AuthProvider` (`client/src/App.tsx:82-124`) checks `localStorage.getItem('commerceiq.authToken')`. If no token exists, `isLoading` becomes `false`, `ProtectedRoute` redirects to `/login`, and `AuthPage` renders.
2. **User logs in (`AuthPage` in `App.tsx:155-224`):**
   - HTML5 form validation (`required`, `type="email"`, `minLength={8}`) runs first. On submit, `authenticate('/auth/login', body)` sends `POST /api/auth/login`.
3. **Backend authenticates (`auth.routes.ts` → `auth.controller.ts` → `auth.service.ts`):**
   - `validateLoginInput` normalizes email and checks password length ≥ 8.
   - `login()` queries `User.findOne({ email })`, verifies the password with `bcrypt.compare()`, and signs a 1-hour JWT (`{ sub: user.id, role: user.role }`).
4. **Frontend establishes session (`App.tsx:102-106`):**
   - Stores the JWT in `localStorage` under `'commerceiq.authToken'`, updates `user` state, and navigates to `/dashboard`.
5. **User lands on the Executive Dashboard (`DashboardPage.tsx`):**
   - `ProtectedRoute` wraps `SidebarLayout` (which calls `POST /api/ai/health-test` to show Gemini's live status in the topbar).
   - `DashboardPage` fires 7 parallel API calls via `Promise.all` (KPI summary, revenue trend, category breakdown, top products, inventory summary, inventory risks, and latest Business Advisor insight).
6. **User interacts with Commerce Intelligence:**
   - Switches date range (`7d`, `30d`, `90d`, `12m`), drills into `/inventory` to inspect stockout risks, visits `/reviews` to run Gemini sentiment analysis on a review, or opens `/ai/assistant` to ask *"Which products are at risk of running out of stock?"*
7. **Backend processes AI/DB request & returns JSON:**
   - `requireAuthentication` verifies the `Bearer <token>` header, attaches `request.authenticatedUser`, and the service executes scoped MongoDB queries or Gemini API calls.
8. **Frontend updates state & re-renders:**
   - React `useState` setters store the JSON response, triggering a re-render of charts, tables, or chat messages with the expandable tool-execution audit trail.

---

## 3. Major Feature Deep Dives

### Feature 1: Multi-Tenant Authentication & Protected Routing
- **A. What it does:** Lets merchants register and log in, persists sessions across page refreshes, and ensures every merchant only sees their own products, orders, reviews, and AI insights.
- **B. How it works internally:** Stateless JWT bearer authentication. The backend signs a token containing `sub` (user ID) and `role`. Every protected route runs `requireAuthentication`, which verifies the signature and loads the `UserDocument` onto `request.authenticatedUser`.
- **C. Frontend:** `AuthProvider` (`client/src/App.tsx:82-124`) uses `useEffect` on mount to validate any existing `localStorage` token via `GET /api/auth/me`. `ProtectedRoute` (`App.tsx:132-153`) blocks unauthenticated users with `<Navigate to="/login" replace />`.
- **D. Backend:** `auth.service.ts:20-45` hashes passwords with `bcrypt.hash(input.password, 12)` (12 salt rounds) and signs JWTs with `{ expiresIn: '1h' }`. `auth.middleware.ts:9-20` parses `Authorization: Bearer <token>` and calls `jwt.verify()`.
- **E. Database:** `User` model (`server/src/models/user.model.ts`) stores `name`, `email` (`unique: true`, `lowercase: true`), `passwordHash`, and `role` (`'merchant' | 'admin'`).
- **F. Interview Explanation:** "I used stateless HS256 JWTs with `bcrypt` (12 salt rounds). On every protected API call, `requireAuthentication` verifies the token and attaches `authenticatedUser` to the Express request, and every controller extracts `merchantId` from that verified user—never from the request body."
- **G. Follow-up Questions:**
  - *Q: Why 12 salt rounds?* A: Balances brute-force resistance (~250ms per hash) against login latency.
  - *Q: What happens on logout?* A: `auth.service.ts:47-49` is a no-op because JWTs are stateless; the client deletes the token from `localStorage`. (Improvement: add a token blocklist in Redis or short-lived access + refresh tokens.)

---

### Feature 2: Executive Analytics Dashboard
- **A. What it does:** Displays 4 KPIs (Total Revenue, Total Orders, AOV, Units Sold) with period-over-period % growth, an AreaChart for revenue over time, a Donut chart for category revenue share, and a Top 5 Products leaderboard across `7d`, `30d`, `90d`, or `12m`.
- **B. How it works internally:** `DashboardPage.tsx` triggers `Promise.all` across 6 analytics/inventory endpoints + 1 cached AI advisor endpoint whenever `range` changes.
- **C. Frontend:** `DashboardPage.tsx:45-80` uses an `isMounted` cleanup flag inside `useEffect` to prevent stale state updates if the user switches ranges quickly. Recharts (`AreaChart` in `RevenueTrendChart.tsx`, `PieChart` in `CategoryBreakdownChart.tsx`) renders responsive SVGs.
- **D. Backend:** `analytics.service.ts` runs MongoDB aggregation pipelines excluding `status: 'cancelled'` orders. `parseDateWindow()` (`analytics.validator.ts:78-114`) computes both the current window and an equal-duration `previousStart`–`previousEnd` window so `getDashboardSummary()` can calculate growth percentages.
- **E. Database:** Queries `Order` (`merchant`, `orderDate`, `status: { $ne: 'cancelled' }`) and joins `Product` via `$lookup` for category and product metadata.
- **F. Interview Explanation:** "Instead of fetching thousands of order documents into Node.js memory, I pushed all grouping and math into MongoDB aggregation pipelines (`$match`, `$unwind`, `$group`, `$lookup`), and ran current vs. previous period aggregations concurrently with `Promise.all`."
- **G. Follow-up Questions:**
  - *Q: Why `$unwind: '$items'` followed by two `$group` stages in `aggregatePeriodMetrics` (`analytics.service.ts:74-101`)?* A: Because `totalAmount` is an order-level field while `quantity` is inside each `items` element. Grouping by `$_id` (order ID) first with `$first: '$totalAmount'` prevents double-counting order revenue when an order has multiple line items!

---

### Feature 3: Inventory Risk & Stockout Intelligence
- **A. What it does:** Predicts how many days of stock remain for each product based on recent sales velocity, classifies risk (`critical`, `high`, `medium`, `healthy`), and calculates a suggested reorder quantity.
- **B. How it works internally:** Deterministic heuristic engine in `server/src/services/inventory.service.ts:54-111`.
- **C. Frontend:** `InventoryPage.tsx` provides filters (`lookbackDays`, `riskLevel`, `category`, `reorderOnly`, `search`) and pagination. `InventoryRiskWidget.tsx` surfaces the top 5 critical/high-risk items on the dashboard.
- **D. Backend:** `getSalesMapByMerchant()` aggregates `Order` quantities per `productId` over the lookback window. `calculateProductRisk()` computes:
  - `averageDailySales = round((quantitySold / lookbackDays) * 100) / 100`
  - `estimatedDaysUntilStockout = round((stock / averageDailySales) * 10) / 10`
  - Risk tiers: `stock === 0` or `days <= 3` → `critical`; `days <= 7` → `high`; `days <= 14` → `medium`; else `healthy` (if `averageDailySales === 0`, falls back to `stock <= reorderLevel ? 'high' : 'healthy'`).
  - `suggestedReorderQuantity = max(0, max(ceil(ADS * 30), reorderLevel * 2) - stock)`.
- **E. Database:** Reads `Order` (aggregate) and `Product` (`find({ merchant })`) in parallel.
- **F. Interview Explanation:** "Stockout prediction doesn't need an LLM—it's a deterministic velocity calculation. I aggregate units sold per product over a configurable lookback window (default 30 days), divide current stock by average daily sales, and classify risk into four actionable tiers."
- **G. Follow-up Questions:**
  - *Q: What's a limitation of the current pagination in `getInventoryRisks` (`inventory.service.ts:152-194`)?* A: It loads all products for the merchant into memory, computes risk, filters/sorts in JS, and slices the page. That's fast for 50–500 SKUs, but for 50,000 SKUs we'd want to store rolling velocity or use a MongoDB `$lookup` aggregation with `$skip`/`$limit`.

---

### Feature 4: Customer Review Sentiment Intelligence
- **A. What it does:** Displays storewide rating KPIs, 1–5 star distribution bars, lowest-rated products, a filterable review feed, per-review AI sentiment analysis, and batch product-level review synthesis.
- **B. How it works internally:** `review.service.ts` computes deterministic stats via 3 parallel MongoDB aggregations + 1 query. `ai.service.ts` handles single-review analysis (cached on `review.aiAnalysis`) and batch product review synthesis (up to `limit = 50` reviews).
- **C. Frontend:** `ReviewsPage.tsx` lets merchants click a star bar to filter by rating, click **"✨ AI Sentiment"** on any review card, or select a product and click **"⚡ Run AI Review Analysis"**.
- **D. Backend:** `analyzeSingleReviewService` (`ai.service.ts:166-248`) checks `review.aiAnalysis` first unless `forceRefresh` is `true`, then wraps the review text in `--- UNTRUSTED CUSTOMER REVIEW TEXT START/END ---` delimiters (`review-analysis.prompt.ts:31-33`) to defend against prompt injection, and enforces `singleReviewAnalysisSchema`.
- **E. Database:** `Review` model (`review.model.ts`) references `Product` and `Customer` via `ObjectId` and stores `aiAnalysis: Schema.Types.Mixed` directly on the document to avoid repeat Gemini API calls.
- **F. Interview Explanation:** "To save API costs and latency, single-review AI analysis is cached directly on the `Review` document in MongoDB. I also wrap customer-authored review text in explicit untrusted-data delimiters in the prompt so malicious review text can't hijack the system instruction."

---

### Feature 5: AI Commerce Analyst (Controlled Tool Calling)
- **A. What it does:** A chat interface where merchants ask questions in plain English (e.g., *"What were our top 5 products by revenue?"*) and get accurate, Markdown-formatted answers along with an expandable audit log of every backend tool executed.
- **B. How it works internally:** Multi-turn function-calling loop (`while (maxLoops > 0)`, max 5 iterations) in `processAnalyticsQueryService` (`server/src/services/ai.service.ts:505-607`).
- **C. Frontend:** `AiAssistantPage.tsx` maintains `messages` state, auto-scrolls with `useRef` (`chatBottomRef`), shows staged loading text, and renders an expandable `"🛠️ Tools Executed (N)"` panel showing `toolName`, `args`, and `output`.
- **D. Backend:** Passes `ALL_ANALYTICS_TOOL_DECLARATIONS` (8 tools in `analytics-tools.ts`) to `ai.models.generateContent()`. When Gemini returns `response.functionCalls`, `executeAnalyticsTool()` validates the tool name via a `switch` statement, validates arguments using `validateAnalyticsQuery` / `validateInventoryQuery`, executes the real service function scoped to `merchantId`, and appends `functionResponse` to `contents` for the next turn.
- **E. Database:** Indirectly queried through the 8 service functions (`Order`, `Product`), always scoped to `merchantId`.
- **F. Interview Explanation:** "Instead of letting an LLM generate raw MongoDB queries—which is a huge security risk—I exposed 8 whitelisted TypeScript functions as Gemini `FunctionDeclaration`s. The backend runs a bounded 5-turn loop: Gemini picks the tool and arguments, my dispatcher validates the arguments and injects the authenticated `merchantId`, executes the real MongoDB aggregation, and feeds the JSON back to Gemini to summarize."

---

### Feature 6: AI Business Advisor & Product Description Studio
- **A. What it does:**
  1. **Business Advisor:** Computes a 0–100 Store Health Score, Executive Summary, Strengths, Risks, and Prioritized Action Plan.
  2. **Description Studio:** Generates SEO-optimized product titles, hooks, long descriptions, bullet points, and keywords.
- **B. How it works internally:**
  - **Business Advisor (`ai.service.ts:346-483`):** Checks `AIInsight` cache first (`!forceRefresh`). Otherwise runs `Promise.all` across `getPeriodComparison`, `getTopProducts`, `getInventorySummary`, and `getMerchantReviewSummaryService` to build a `BusinessSnapshotData` object, sends it to Gemini with `businessAdvisorSchema`, and saves the result to `AIInsight`.
  - **Description Studio (`ai.service.ts:104-164`):** Validates product inputs (`validateGenerateDescriptionInput`), builds prompt (`buildProductDescriptionPrompt`), and enforces `productDescriptionSchema`.
- **C. Frontend:** `BusinessAdvisorPage.tsx` (plus summary banner on `DashboardPage.tsx`) and `DescriptionGeneratorPage.tsx` (includes catalog auto-fill dropdown and one-click clipboard copy).
- **D. Interview Explanation:** "For both features, I used Gemini's `responseMimeType: 'application/json'` paired with a strict `responseSchema` so the backend always receives predictable, type-safe JSON rather than fragile Markdown that I'd have to regex-parse."
