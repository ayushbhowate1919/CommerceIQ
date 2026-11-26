# Chapter 5: Project-Specific Interview Question Bank (Phase 5)

> **Navigation:** [← Previous: Code Walkthroughs](./04-code-walkthroughs.md) | [Main Index](../CommerceIQ_SDE_Interview_Preparation.md) | [Next: System Design & Deployment →](./06-system-design-and-deployment.md)

This bank contains **72 project-specific interview questions** across 8 categories, tagged by difficulty (`Essential`, `Intermediate`, `Advanced`), plus a **25-Question Rapid-Revision Sheet** at the end.

---

## Category 1: Project Introduction & Architecture (9 Questions)

**Q1 [Essential]: Give me a 60-second overview of CommerceIQ.**
- **Direct Answer:** CommerceIQ is a multi-tenant e-commerce intelligence platform built with React 19, TypeScript, Node.js, Express, MongoDB, and the Google Gemini API.
- **Project Link:** It unifies executive revenue analytics, deterministic inventory stockout prediction, customer review sentiment analysis, and a natural-language AI Commerce Analyst. Unlike generic LLM wrappers, MongoDB aggregations compute all metrics deterministically, and Gemini only reasons over grounded data via 8 whitelisted backend tools (`server/src/ai/tools/analytics-tools.ts`).

**Q2 [Essential]: What problem does CommerceIQ solve, and why did you add AI to it?**
- **Direct Answer:** Merchants often have raw data in dashboards but struggle to synthesize trends, spot stockout risks early, read hundreds of reviews, and answer ad-hoc questions.
- **Concept & Project Link:** Traditional analytics handle structured queries (`analytics.service.ts`), while LLMs excel at unstructured synthesis (summarizing 50 reviews in `analyzeProductReviewsService`), copywriting (`DescriptionGeneratorPage.tsx`), and translating natural language into tool calls (`processAnalyticsQueryService`).

**Q3 [Essential]: Walk me through the complete architecture of CommerceIQ.**
- **Direct Answer:** It is a decoupled client-server monorepo (`package.json` workspaces).
- **Project Link:** The `client/` SPA (React 19 + Vite + React Router + Recharts) sends HTTPS/JSON requests with a Bearer JWT via `fetch()` (`client/src/api/client.ts`). The `server/` Express API runs `helmet`, `cors`, `express.json`, `generalRateLimiter`, `requireAuthentication` (`auth.middleware.ts`), thin controllers, and services that query MongoDB (`models/*.ts`) or invoke `@google/genai` (`ai.service.ts`).

**Q4 [Essential]: How does the frontend communicate with the backend?**
- **Direct Answer:** Over RESTful HTTP/JSON using the browser's native `fetch()` API.
- **Project Link:** `VITE_API_URL` (default `http://localhost:5000/api`) is prepended to paths in `client/src/api/client.ts` (and `client/src/App.tsx`). Every authenticated call attaches `Authorization: Bearer <token>` from `localStorage`.

**Q5 [Essential]: Why did you separate the frontend and backend instead of using server-side rendering (SSR) or templates?**
- **Direct Answer:** Decoupling lets the React SPA deploy to a CDN (Vercel) and the Node API deploy independently (Render), while keeping the API reusable for future mobile apps or webhooks.
- **Trade-off:** Requires configuring CORS (`app.ts:30-38`) and SPA fallback rewrites (`client/vercel.json`).

**Q6 [Intermediate]: What happens when a user opens `/dashboard` and switches the date range from `30d` to `90d`?**
- **Direct Answer:** `DateRangeSelector` updates `range` state in `DashboardPage.tsx`, which triggers its `useEffect([range])` to fire 7 parallel `fetch()` requests via `Promise.all`.
- **Project Link:** The backend `parseDateWindow()` (`analytics.validator.ts:78-114`) computes a 90-day current window and a 90-day previous window, runs MongoDB aggregations, and returns JSON. React updates state and Recharts re-renders the `AreaChart` and `PieChart`.

**Q7 [Intermediate]: Why did you choose a `route → controller → service` architecture on the backend?**
- **Direct Answer:** Separation of concerns: routes map URLs and attach auth middleware, controllers handle HTTP `req`/`res` and validation, and services contain reusable business logic.
- **Project Link:** Both HTTP controllers (`analytics.controller.ts`) and AI tools (`analytics-tools.ts`) call the exact same `analytics.service.ts` functions without duplicating logic!

**Q8 [Intermediate]: What was the most technically challenging part of CommerceIQ?**
- **Direct Answer:** Preventing LLM hallucinations and multi-tenant data leaks in the AI Commerce Analyst, plus avoiding line-item double counting in MongoDB order aggregations.
- **Project Link:** Solved AI safety via `executeAnalyticsTool()` (8 whitelisted tools + argument validation + JWT-derived `merchantId`) and solved double-counting via the two-stage `$group` in `aggregatePeriodMetrics` (`analytics.service.ts:87-99`).

**Q9 [Advanced]: How does CommerceIQ handle graceful degradation if the Gemini API key is missing?**
- **Direct Answer:** Core commerce features (Dashboard, Products, Inventory, Reviews) continue working at 100%, while AI endpoints check `isGeminiConfigured()` (`server/src/ai/client.ts:6-8`) and return cached DB results or structured `503 AI_UNCONFIGURED` / offline responses.
- **Follow-up:** *What does `SidebarLayout.tsx` show?* It calls `POST /api/ai/health-test` on mount and renders an amber `'AI Degraded (Key Missing)'` indicator.

---

## Category 2: React & Frontend (9 Questions)

**Q10 [Essential]: What is the difference between `state` and `props` in CommerceIQ?**
- **Direct Answer:** `state` is internal, mutable data owned by a component; `props` are read-only inputs passed from parent to child.
- **Project Link:** `DashboardPage.tsx` owns `range` and `summary` in `useState`, and passes `summary` and `loading` as props to `<KpiCards summary={summary} loading={loading} />`.

**Q11 [Essential]: How does `useEffect` work, and how do you avoid infinite loops or stale updates?**
- **Direct Answer:** `useEffect(fn, deps)` runs side effects after render and re-runs only when a value in `deps` changes.
- **Project Link:** In `DashboardPage.tsx:45-80`, `deps` is `[range]`. If we omitted `deps`, it would fetch on every render (infinite loop). It also uses `let isMounted = true` and a cleanup function `return () => { isMounted = false; }` so an older slow response doesn't overwrite a newer range's state.

**Q12 [Essential]: How does React Context (`AuthContext`) work in `App.tsx`?**
- **Direct Answer:** `AuthContext` (`App.tsx:47`) provides `user`, `isLoading`, `authenticate`, and `logout` to the entire component tree without prop-drilling.
- **Project Link:** `AuthProvider` wraps `value` in `useMemo(..., [user, isLoading])` (`App.tsx:98-121`) so consumers don't re-render unnecessarily when `AuthProvider` re-renders.

**Q13 [Essential]: How are protected routes implemented on the frontend?**
- **Direct Answer:** `ProtectedRoute` (`App.tsx:132-153`) reads `user` and `isLoading` from `useAuth()`. While `isLoading` is true (checking `/auth/me`), it shows a loading screen; if `user` is null, it renders `<Navigate to="/login" replace state={{ from: location.pathname }} />`.
- **Follow-up:** *Is frontend route protection enough for security?* No—anyone can call APIs with `curl`. Real security is enforced by `requireAuthentication` on the backend.

**Q14 [Intermediate]: Compare controlled vs uncontrolled forms in CommerceIQ.**
- **Direct Answer:** `DescriptionGeneratorPage.tsx` uses **controlled** inputs (`value={name}` + `onChange={(e) => setName(e.target.value)}`) so auto-filling from a selected product updates the form immediately. `AuthPage` and `ProductCreatePage` (`App.tsx`) use **uncontrolled** inputs read via `new FormData(event.currentTarget)` on submit, avoiding re-renders on every keystroke.

**Q15 [Intermediate]: How does `AiAssistantPage.tsx` auto-scroll to the newest message without triggering extra renders?**
- **Direct Answer:** It attaches `const chatBottomRef = useRef<HTMLDivElement>(null)` to a sentinel `<div>` at the bottom of the chat list and calls `chatBottomRef.current?.scrollIntoView({ behavior: 'smooth' })` inside `useEffect([messages, loading])` (`AiAssistantPage.tsx:70,78-80`). `useRef` persists across renders without causing re-renders when `.current` changes.

**Q16 [Intermediate]: Why does `ErrorBoundary.tsx` use a React Class component instead of a functional component?**
- **Direct Answer:** React's `getDerivedStateFromError` and `componentDidCatch` lifecycle methods are only available in Class components (even in React 19). `ProtectedRoute` wraps `SidebarLayout` in `<ErrorBoundary>` (`App.tsx:145`) so a runtime chart/rendering crash shows a retry card instead of a blank white screen.

**Q17 [Intermediate]: How do you handle loading and error states in `ReviewsPage.tsx`?**
- **Direct Answer:** `ReviewsPage` separates `loadingSummary`, `loadingReviews`, `loadingAiProduct`, and `analyzingReviewIds: Record<string, boolean>` (`ReviewsPage.tsx:38-48`). Using a map keyed by `reviewId` lets a single review card show `"Analyzing…"` without locking the whole page.

**Q18 [Advanced]: What happens in React's reconciliation if you use array index as `key` vs `_id`?**
- **Direct Answer:** Using `key={prod._id}` (`App.tsx:360`) or `key={p.productId}` (`TopProductsWidget.tsx:50`) lets React track identity across filtering/pagination. Using array index (`key={idx}`) is only safe for static, non-reordered lists like `bulletPoints` in `DescriptionGeneratorPage.tsx:534`.

---

## Category 3: Node.js & Express (9 Questions)

**Q19 [Essential]: How does Node.js handle concurrent requests on a single thread?**
- **Direct Answer:** Through its event-driven, non-blocking I/O model and the Event Loop.
- **Project Link:** When `DashboardPage` fires 7 concurrent requests, Node.js initiates the MongoDB I/O for all 7 without blocking, handles other incoming requests, and resumes each `async/await` handler via microtask/callback queues as MongoDB responds.

**Q20 [Essential]: What is Express middleware, and why does its order in `app.ts` matter?**
- **Direct Answer:** Middleware functions have `(req, res, next)` access to the request/response cycle and execute sequentially.
- **Project Link:** In `server/src/app.ts:42-69`, `helmet()` and `cors()` run first, then `express.json()` parses `req.body` before routes read it, then `generalRateLimiter`, then routes, then `notFoundHandler`, and finally `errorHandler` (4 parameters) at the very end to catch any `next(error)`.

**Q21 [Essential]: How does async error handling work in Express 4?**
- **Direct Answer:** Express 4 does **not** automatically catch rejected promises from `async` route handlers. Every controller in `server/src/controllers/` wraps its body in `try { ... } catch (error) { next(error); }` so errors reach `errorHandler` (`error.middleware.ts:25`).

**Q22 [Essential]: What is the difference between `req.params`, `req.query`, and `req.body`?**
- **Project Link:** In `product.controller.ts`: `req.params.id` is the URL path parameter (`/products/:id`), `req.query` holds URL query strings (`?page=1&category=Electronics`), and `req.body` holds the parsed JSON payload on `POST`/`PATCH`.

**Q23 [Intermediate]: Why did you build custom validator functions (`server/src/validators/*.ts`) instead of using Zod or Joi?**
- **Direct Answer:** Zero extra runtime dependencies and full TypeScript control over error codes (`ApiError(400, 'VALIDATION_ERROR', ...)`).
- **Trade-off:** Manual validators are more verbose (`product.validator.ts` is 214 lines) and easy to miss edge cases in; in a larger team, Zod would reduce boilerplate and infer types automatically.

**Q24 [Intermediate]: How does `errorHandler` handle MongoDB duplicate key errors without leaking DB internals?**
- **Direct Answer:** In `error.middleware.ts:32-40`, it checks `error.code === 11000`, inspects `keyPattern`/`keyValue`, and returns `409 Conflict` with `SKU_ALREADY_EXISTS` or `EMAIL_IN_USE` instead of a raw Mongo error string.

**Q25 [Intermediate]: How does `rate-limiter.middleware.ts` protect the server, and why are tests skipped?**
- **Direct Answer:** `generalRateLimiter` allows 300 req/15m per IP globally, while `aiRateLimiter` restricts `/api/ai/*` to 30 req/15m per IP (`rate-limiter.middleware.ts:4-46`) to protect Gemini quota. It skips when `NODE_ENV === 'test'` unless `x-test-rate-limit: true` is sent so integration tests don't flake.

**Q26 [Advanced]: Why does `app.ts` define both `/api/health` and `/api/ready`?**
- **Direct Answer:** `/api/health` is a liveness probe (always 200 if Express is up). `/api/ready` (`app.ts:51-59`) checks `getDatabaseStatus() === 'connected'` and returns `503` if MongoDB is down, preventing a load balancer or Render from routing traffic to a disconnected instance.

**Q27 [Advanced]: What happens if `bcrypt.hash` is called with 20 salt rounds on every login?**
- **Direct Answer:** `bcrypt` is intentionally CPU-intensive. While `bcrypt` uses `libuv`'s thread pool (default 4 threads), high salt rounds or high concurrency would saturate the thread pool, queuing up other crypto/DNS/file I/O operations and spiking latency. CommerceIQ uses 12 rounds (`auth.service.ts:28`).

---

## Category 4: MongoDB & Database (9 Questions)

**Q28 [Essential]: Why did you choose MongoDB over PostgreSQL for CommerceIQ?**
- **Direct Answer:** Flexible document structure fits embedded order line items (`Order.items`), semi-structured AI outputs (`Review.aiAnalysis`, `AIInsight.supportingMetrics`), and rapid schema iteration with Mongoose.
- **Trade-off:** Relational databases excel at multi-table ACID transactions and strict foreign-key constraints; in MongoDB, we enforce `merchant` ownership in application code.

**Q29 [Essential]: Explain the difference between embedding and referencing using CommerceIQ models.**
- **Project Link:** `Order` **embeds** `items: [orderItemSchema]` (`order.model.ts:17`) because line items belong strictly to one order and must snapshot `unitPrice` at purchase time. `Review` **references** `productId` and `customerId` via `ObjectId` (`review.model.ts:8-9`) and uses `.populate()` (`review.service.ts:84-85`) because products and customers are shared entities.

**Q30 [Essential]: What is an `ObjectId`, and why do services convert `merchantId` strings with `new mongoose.Types.ObjectId(merchantId)`?**
- **Direct Answer:** `ObjectId` is MongoDB's 12-byte unique identifier. While `Model.find()` auto-casts string IDs to `ObjectId` using the schema, **`Model.aggregate()` does NOT auto-cast strings**. So `analytics.service.ts:124` explicitly wraps `merchantId` in `new mongoose.Types.ObjectId(merchantId)` for `$match` stages.

**Q31 [Essential]: How does `getDashboardSummary` avoid double-counting order revenue when unwinding `items`?**
- **Direct Answer:** In `aggregatePeriodMetrics` (`analytics.service.ts:74-101`), after `$unwind: '$items'`, it first `$group`s by `$_id` (order ID) using `$first: '$totalAmount'` and `$sum: '$items.quantity'`, then does a second `$group` with `_id: null` to sum `revenue` and `orders`.

**Q32 [Intermediate]: What indexes exist in CommerceIQ, and how do they speed up queries?**
- **Project Link:** `Product` indexes `merchant`, `sku` (unique), `category`, `stock`, `createdAt: -1`. `Order` indexes `merchant`, `orderNumber` (unique), `orderDate`, `createdAt: -1`. `AIInsight` has a compound index `{ merchant: 1, createdAt: -1 }` (`ai-insight.model.ts:17`) which directly serves `findOne({ merchant, type }).sort({ createdAt: -1 })` without an in-memory sort.

**Q33 [Intermediate]: What is `.lean()` in Mongoose, and where is it used?**
- **Direct Answer:** `.lean()` tells Mongoose to return plain JavaScript objects instead of full Mongoose `Document` instances (skipping hydration, getters, and `.save()` methods), reducing memory and CPU overhead.
- **Project Link:** Used in `review.service.ts:86,179,245` for read-only review listings and product lookups.

**Q34 [Intermediate]: How does `Order` vs `Product` stock stay consistent right now?**
- **Honest Answer:** Currently, there is no live checkout/order-creation endpoint—orders are populated by `seed.ts`. If we added live order creation, we would need **atomic conditional updates** (`Product.findOneAndUpdate({ _id, stock: { $gte: qty } }, { $inc: { stock: -qty } })`) or **MongoDB multi-document transactions** (`mongoose.startSession()`) to prevent overselling.

**Q35 [Advanced]: Identify a multi-tenancy bug in `product.model.ts` indexing.**
- **Direct Answer:** Line 21 defines `productSchema.index({ sku: 1 }, { unique: true })` globally instead of `{ merchant: 1, sku: 1 }` (`{ unique: true }`). Two different merchants cannot create products with the same SKU. Same issue exists on `Order.orderNumber`.

**Q36 [Advanced]: Why does `getInventoryRisks` paginate in JavaScript instead of MongoDB?**
- **Direct Answer:** Because `riskLevel` and `estimatedDaysUntilStockout` are computed dynamically in `calculateProductRisk()` (`inventory.service.ts:54-111`) by combining `Product.stock` with `Order` velocity. It's fast for small catalogs, but for large catalogs we should move the calculation into a MongoDB `$lookup` + `$addFields` aggregation pipeline with `$skip`/`$limit`.

---

## Category 5: Authentication & Security (9 Questions)

**Q37 [Essential]: Explain the difference between authentication and authorization in CommerceIQ.**
- **Direct Answer:** **Authentication** verifies *who* you are (`requireAuthentication` verifies the JWT). **Authorization** verifies *what* you can access (scoping every DB query with `merchant: merchantId` so Merchant A cannot read/modify Merchant B's data).

**Q38 [Essential]: Why do you hash passwords with `bcrypt` instead of encrypting them or using SHA-256?**
- **Direct Answer:** Encryption is reversible (if the key leaks, all passwords leak). SHA-256 is too fast (GPUs can brute-force billions of hashes/sec). `bcrypt` is a slow, salted, one-way hash (`auth.service.ts:28` uses 12 rounds), and the salt prevents rainbow-table attacks.

**Q39 [Essential]: What is inside CommerceIQ's JWT, and how is it verified?**
- **Direct Answer:** Header (`HS256`), Payload (`{ sub: user.id, role: user.role, iat, exp }` with `1h` expiry, `auth.service.ts:21`), and HMAC-SHA256 Signature signed with `JWT_SECRET`. `auth.middleware.ts:13` verifies the signature and expiry with `jwt.verify()`.

**Q40 [Essential]: What is CORS, and how is it configured in CommerceIQ?**
- **Direct Answer:** Cross-Origin Resource Sharing is a browser security mechanism enforcing the Same-Origin Policy. In `server/src/app.ts:15-38`, `getAllowedOrigins()` parses `CLIENT_URL` (supporting comma-separated origins and normalizing trailing slashes) and allows `GET, POST, PATCH, DELETE, OPTIONS` with `Authorization` and `Content-Type` headers.

**Q41 [Intermediate]: How does CommerceIQ prevent Cross-Tenant Data Leakage (IDOR)?**
- **Direct Answer:** Controllers never trust a `merchantId` from `req.body` or `req.params`. They extract `merchantId` exclusively from `request.authenticatedUser._id` (set by `requireAuthentication`), and every query includes `merchant: merchantId` (e.g., `Product.findOne({ _id: id, merchant: merchantId })` in `product.service.ts:76`).

**Q42 [Intermediate]: What is XSS, and how does `localStorage` JWT storage relate to it?**
- **Direct Answer:** Cross-Site Scripting (XSS) occurs when malicious JS executes in the user's browser. Because `client/src/App.tsx:55` stores the JWT in `localStorage`, an XSS payload could read `localStorage.getItem('commerceiq.authToken')`. Mitigation: React auto-escapes JSX, `helmet()` adds headers, and a future improvement is moving JWTs to `HttpOnly` cookies.

**Q43 [Intermediate]: How does CommerceIQ prevent NoSQL injection and ReDoS in search inputs?**
- **Direct Answer:** Validators check `typeof === 'string'` before passing values to Mongoose (preventing `$gt`/`$ne` object injection). In `product.service.ts:6-8`, `escapeRegex()` escapes regex metacharacters before building `new RegExp(...)`. *(Honest note: `review.service.ts:74` should also use `escapeRegex()`.)*

**Q44 [Intermediate]: How does `error.middleware.ts` protect secrets?**
- **Direct Answer:** `sanitizeErrorMessage()` (`error.middleware.ts:9-23`) replaces any occurrence of `GEMINI_API_KEY`, `JWT_SECRET`, `MONGODB_URI`, `Bearer <token>`, or `"password":"..."` with `[REDACTED]` before `console.error()` logs the message.

**Q45 [Advanced]: What happens if a user's account is deleted while their 1-hour JWT is still valid?**
- **Direct Answer:** `requireAuthentication` (`auth.middleware.ts:15`) calls `findAuthenticatedUser(payload.sub)` which queries `User.findById(userId)`. If the user was deleted, it throws `401 UNAUTHORIZED` immediately rather than blindly trusting the JWT. *(Trade-off: adds 1 DB lookup per request.)*

---

## Category 6: Gemini, LLM & AI (9 Questions)

**Q46 [Essential]: Why do you call the Gemini API from the backend instead of the React frontend?**
- **Direct Answer:** Calling from the browser would expose `GEMINI_API_KEY` in network requests/bundle, allow users to bypass rate limits, and let users alter system prompts or tool schemas.

**Q47 [Essential]: Explain how the AI Commerce Analyst's tool-calling loop works.**
- **Direct Answer:** `processAnalyticsQueryService` (`ai.service.ts:505-607`) sends the prompt + 8 `FunctionDeclaration`s to Gemini. If Gemini returns `functionCalls`, `executeAnalyticsTool()` validates the tool name and args, runs the scoped MongoDB service, and feeds `functionResponse` back to Gemini—up to `maxLoops = 5` iterations—until Gemini returns a final grounded text answer.

**Q48 [Essential]: How do you prevent Gemini from hallucinating revenue or inventory numbers?**
- **Direct Answer:** Three layers: (1) System instructions explicitly forbid inventing numbers (`analytics-assistant.prompt.ts:16`); (2) Gemini has no direct DB access and must call one of the 8 deterministic tools; (3) The UI shows the exact `toolsUsed` audit trail so merchants can verify the raw JSON output.

**Q49 [Essential]: How do you guarantee Gemini returns valid JSON for Product Descriptions, Reviews, and Business Advisor?**
- **Direct Answer:** By passing `responseMimeType: 'application/json'` and a strict `responseSchema` (`server/src/ai/schemas/*.ts`) to `ai.models.generateContent()`, followed by `JSON.parse()` and defensive field validation in `ai.service.ts`.

**Q50 [Intermediate]: How does CommerceIQ defend against Prompt Injection in customer reviews?**
- **Direct Answer:** In `review-analysis.prompt.ts:24,31-33`, the system instruction tells Gemini to treat review text strictly as data and ignore embedded commands, and wraps the review inside `--- UNTRUSTED CUSTOMER REVIEW TEXT START ---` / `END` delimiters.

**Q51 [Intermediate]: How do you control AI API costs and latency in CommerceIQ?**
- **Direct Answer:** (1) `aiRateLimiter` caps requests at 30/15m per IP; (2) Single-review sentiment is cached in `Review.aiAnalysis`; (3) Business Advisor reports are cached in `AIInsight`; (4) Batch review analysis caps at `limit = 50`; (5) `gemini-3.6-flash` is used for low latency and cost.

**Q52 [Intermediate]: Does CommerceIQ support switching to a local LLM like Ollama?**
- **Direct Answer:** **No, not currently.** Only `@google/genai` is implemented (`server/src/ai/client.ts`).
- **Follow-up:** *How would you add Ollama support cleanly?* Extract an `LlmProvider` interface (with `generateStructuredJson()` and `generateWithTools()`), implement `GeminiProvider` and `OllamaProvider` (calling `http://localhost:11434/api/chat`), and select via an `AI_PROVIDER` env var.

**Q53 [Advanced]: What happens if Gemini returns an unknown tool name or invalid arguments?**
- **Direct Answer:** `executeAnalyticsTool()` (`analytics-tools.ts:247-333`) catches validation errors and unknown tool names in a `switch` `default` branch, returning `{ success: false, error: ... }` as the `functionResponse` so Gemini can self-correct or explain the limitation instead of crashing the server.

**Q54 [Advanced]: What are the trade-offs of `maxLoops = 5` and non-streaming responses?**
- **Direct Answer:** `maxLoops = 5` caps worst-case latency and token spend, though a complex multi-step question might hit the cap and return partial text. Non-streaming (`generateContent` vs `generateContentStream`) is simpler to implement in REST JSON, but means the user waits 2–5 seconds before seeing any text.

---

## Category 7: Debugging & Practical Scenarios (9 Questions)

**Q55 [Essential]: The frontend shows `Failed to fetch` on login. How do you debug it?**
- **Steps:** (1) Open Browser DevTools → Network tab to check if it's a CORS preflight failure, wrong `VITE_API_URL` (missing `/api`), or server down (`ERR_CONNECTION_REFUSED`). (2) Verify backend is running on port 5000 (`GET /api/health`). (3) Check `CLIENT_URL` in server `.env` matches the frontend origin (`http://localhost:5173`).

**Q56 [Essential]: The backend is running, but login fails with 401 or 500. What do you inspect?**
- **Steps:** Check the response `error.code`: `INVALID_CREDENTIALS` (401) means wrong email/password or DB not seeded (`npm run seed`); `AUTH_CONFIGURATION_ERROR` (500) means `JWT_SECRET` is missing in `.env` (`auth.service.ts:12`); `VALIDATION_ERROR` (400) means email format or password < 8 chars.

**Q57 [Essential]: MongoDB is disconnected. How does CommerceIQ behave?**
- **Project Link:** `connectDatabase()` (`database.ts:10-29`) logs the error and returns `false` without crashing Node. `/api/health` returns `{ status: 'ok', database: 'disconnected' }`, `/api/ready` returns `503 degraded`, and DB-dependent routes fail and return `500 INTERNAL_SERVER_ERROR`.

**Q58 [Essential]: An API endpoint returns `500 INTERNAL_SERVER_ERROR`. How do you locate the root cause?**
- **Steps:** Check the server terminal logs—`errorHandler` (`error.middleware.ts:42-48`) logs the sanitized `error.message`. Reproduce with `curl` or check `server/src/controllers/` → `services/` for unhandled `TypeError`s or Mongoose errors.

**Q59 [Intermediate]: Gemini returns a `503` or `429` error. What does the user see and what do you check?**
- **Project Link:** `ai.service.ts` catches SDK errors and throws `ApiError(502, 'AI_SERVICE_ERROR', ...)` (or `503 AI_UNCONFIGURED` if key is missing). Check `GEMINI_API_KEY` validity, Google AI Studio quota/rate limits, and `aiRateLimiter` (`429 TOO_MANY_REQUESTS`).

**Q60 [Intermediate]: A protected page is accessible without logging in. How do you investigate?**
- **Steps:** (1) Frontend: check `ProtectedRoute` in `App.tsx:132-153` and whether `localStorage` has a stale `commerceiq.authToken` or `AuthProvider` failed to clear `user`. (2) Backend: check that the Express router mounts `router.use(requireAuthentication)` before route handlers (`app.ts` / `routes/*.ts`).

**Q61 [Intermediate]: A React component keeps re-rendering infinitely. How do you debug it?**
- **Steps:** Look for a `useEffect` that updates a state variable included in its own dependency array, or a `useEffect` missing its dependency array altogether while calling `setState`. Also check if an inline object/function passed to `AuthContext.Provider` isn't wrapped in `useMemo` (`App.tsx:98`).

**Q62 [Intermediate]: Refreshing `/inventory` on Vercel returns a `404 Not Found`. Why?**
- **Direct Answer:** Vercel looks for `/inventory/index.html` on disk unless SPA rewrites are configured. Verify `client/vercel.json` has `"source": "/(.*)", "destination": "/index.html"` and that `vercel.json` is inside the `client/` root directory.

**Q63 [Advanced]: Two concurrent requests update the same product's stock. How would you handle race conditions?**
- **Direct Answer:** Currently `updateProduct` (`product.service.ts:85-89`) uses `$set: input` (last-write-wins). For stock decrements, we should use atomic `$inc` with a guard (`stock: { $gte: qty }`) or optimistic concurrency control using Mongoose's `__v` version key (`optimisticConcurrency: true`).

---

## Category 8: Design Decisions & Trade-offs (9 Questions)

**Q64 [Essential]: Why the MERN stack + TypeScript instead of Python/Django or Next.js?**
- **Direct Answer:** Unified TypeScript across frontend and backend lets us share mental models and type contracts (`DashboardSummary`, `BusinessAdvisorResult`), Node's async I/O handles concurrent dashboard + Gemini API calls cleanly, and Express keeps the architecture transparent for learning and interviews.

**Q65 [Essential]: What are the biggest limitations of CommerceIQ right now?**
- **Honest Answer:** (1) No Order/Customer creation UI—orders come from `seed.ts`; (2) `Product.sku` and `Order.orderNumber` have global unique indexes instead of per-merchant compound indexes; (3) No refresh tokens or server-side JWT revocation; (4) `getInventoryRisks` paginates in JS memory; (5) Duplicate `request()` helper in `App.tsx` and `api/client.ts`.

**Q66 [Intermediate]: Why use `fetch()` instead of Axios on the frontend?**
- **Direct Answer:** `fetch()` is built into modern browsers (zero bundle overhead) and wrapping it in `client/src/api/client.ts` gave us everything we needed (base URL, Bearer token injection, JSON parsing, error normalization). Axios would be worth adding if we needed request/response interceptors for automatic token refresh or upload progress.

**Q67 [Intermediate]: Why store `aiAnalysis` directly on the `Review` document instead of a separate collection?**
- **Direct Answer:** 1:1 relationship with a review—reading the review feed (`Review.find()`) immediately includes cached AI sentiment without a `$lookup` join. Trade-off: if we wanted multiple historical AI versions per review, a separate collection (like `AIInsight`) would be better.

**Q68 [Intermediate]: Why use `express-rate-limit` with its default in-memory store, and when does it break?**
- **Direct Answer:** Zero setup for a single Render instance. It breaks when scaling horizontally to 2+ backend instances because each instance has its own RAM counter (a user could get 30 × N requests). Fix: plug in `rate-limit-redis`.

**Q69 [Intermediate]: What would you change if you rebuilt CommerceIQ from scratch?**
- **Direct Answer:** (1) Consolidate `App.tsx` product pages and `request()` into `pages/` and `api/client.ts`; (2) Use Zod for shared validation schemas; (3) Use compound `{ merchant: 1, sku: 1 }` unique indexes; (4) Add `HttpOnly` cookie auth with refresh tokens; (5) Stream AI Commerce Analyst responses via Server-Sent Events (SSE).

**Q70 [Advanced]: How would you handle a merchant with 100,000 products in `InventoryPage`?**
- **Direct Answer:** Move `calculateProductRisk` out of per-request JS loops: precompute daily sales velocity via a scheduled background job or MongoDB `$merge` materialized view, index `riskLevel` and `estimatedDaysUntilStockout`, and paginate directly in MongoDB.

**Q71 [Advanced]: How would you add multi-turn persistent chat history to the AI Commerce Analyst?**
- **Direct Answer:** Create a `ChatSession` Mongoose model storing `{ merchant, messages: [{ role, parts, toolsUsed }] }`, pass the last N turns as `contents` to `ai.models.generateContent()`, and trim/summarize older turns to stay within Gemini's context window.

**Q72 [Advanced]: How would you test AI features deterministically in CI without burning Gemini API quota?**
- **Direct Answer:** Wrap `getGeminiClient()` behind an interface/dependency injection so unit/integration tests can inject a fake/stubbed Gemini response for `processAnalyticsQueryService`, verifying the tool-calling loop, `executeAnalyticsTool` validation, and `AIInsight` caching without network calls.

---

## Rapid-Revision Sheet (Top 25 Questions)

1. **What is CommerceIQ?** Multi-tenant MERN + TypeScript + Gemini commerce intelligence platform with grounded AI.
2. **Core AI rule?** MongoDB owns facts/math; Gemini only reasons over deterministic outputs and 8 whitelisted tools.
3. **Tech stack?** React 19, TS 5.7, Vite 6, React Router 7, Recharts 3, Express 4.21, Mongoose 8.9, `@google/genai`, bcrypt, JWT.
4. **How is multi-tenancy enforced?** `merchantId` comes from `req.authenticatedUser._id` (JWT), never `req.body`; every query filters by `merchant`.
5. **Auth flow?** `bcrypt` (12 rounds) + HS256 JWT (`1h` expiry) in `localStorage` → `Authorization: Bearer <token>`.
6. **Why separate `app.ts` and `server.ts`?** Tests import `app` without binding a live TCP port.
7. **Middleware order in `app.ts`?** `helmet` → `cors` → `express.json` → `generalRateLimiter` → routes (`aiRateLimiter` on `/api/ai`) → `notFoundHandler` → `errorHandler`.
8. **Liveness vs Readiness?** `/api/health` (always 200) vs `/api/ready` (503 if `mongoose.connection.readyState !== 1`).
9. **How does `aggregatePeriodMetrics` avoid double-counting?** Two `$group` stages: first by order `$_id` (`$first: '$totalAmount'`), then `_id: null`.
10. **Why `new mongoose.Types.ObjectId(merchantId)` in aggregations?** `aggregate()` does not auto-cast string IDs like `find()` does.
11. **Stockout formula?** `ADS = unitsSold / lookbackDays`; `daysLeft = stock / ADS`; `<=3d` Critical, `<=7d` High, `<=14d` Medium.
12. **How does AI tool calling work?** 5-turn `while` loop in `processAnalyticsQueryService` → `executeAnalyticsTool` `switch` + validator → DB → `functionResponse`.
13. **How is structured JSON guaranteed from Gemini?** `responseMimeType: 'application/json'` + `responseSchema` + server-side validation.
14. **Prompt injection defense?** Untrusted review text wrapped in `--- UNTRUSTED ... START/END ---` delimiters (`review-analysis.prompt.ts`).
15. **AI cost controls?** `aiRateLimiter` (30/15m), caching on `Review.aiAnalysis` and `AIInsight`, `limit = 50` on batch reviews.
16. **Graceful degradation?** `isGeminiConfigured()` check; core analytics work 100% without `GEMINI_API_KEY`.
17. **Is Ollama implemented?** No—only `@google/genai` is implemented.
18. **Why `ErrorBoundary` as a Class component?** `getDerivedStateFromError` / `componentDidCatch` require Class components.
19. **Why `isMounted` in `DashboardPage` `useEffect`?** Prevents setting state on unmounted component or stale race conditions.
20. **How are secrets protected in logs?** `sanitizeErrorMessage()` in `error.middleware.ts` redacts keys, URIs, Bearer tokens, and passwords.
21. **Why `client/vercel.json`?** Rewrites all routes to `/index.html` so React Router handles page refreshes.
22. **Duplicate `request()` note?** `App.tsx` has a local `request()` alongside `api/client.ts` (known cleanup item).
23. **SKU uniqueness limitation?** Global unique index on `Product.sku` instead of compound `{ merchant, sku }`.
24. **Rate limiter scaling limitation?** In-memory store; needs Redis store for multiple backend instances.
25. **How to run tests/seed?** `npm test` (`tsx --test`) and `npm run seed` from root.
