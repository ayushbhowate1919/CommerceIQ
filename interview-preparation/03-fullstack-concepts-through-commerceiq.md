# Chapter 3: Complete Full-Stack Concepts, Taught Through CommerceIQ (Phase 3)

> **Navigation:** [← Previous: Project Story & Feature Deep Dives](./02-project-story-and-feature-deep-dives.md) | [Main Index](../CommerceIQ_SDE_Interview_Preparation.md) | [Next: Important Code Walkthroughs →](./04-code-walkthroughs.md)

---

## MODULE A — Web Application Fundamentals

Think of a web application like a **restaurant**:
- The **Frontend (Client / Browser)** is the dining room and menu—what the customer sees and interacts with.
- The **Backend (Server)** is the kitchen—where rules are enforced, ingredients (database) are fetched, and dishes (JSON responses) are prepared.
- **HTTP/HTTPS** is the waiter carrying orders (requests) and dishes (responses) back and forth.

| Concept | First-Principles Definition | Where It Appears in CommerceIQ |
| :--- | :--- | :--- |
| **Client-Server Architecture** | Separation between the UI running on the user's device (`client/`) and the data/logic running on a remote machine (`server/`). | React SPA on Vercel (`localhost:5173` in dev) talks over HTTPS to Express API on Render (`localhost:5000` in dev). |
| **HTTP & HTTPS** | Hypertext Transfer Protocol. HTTPS adds TLS encryption so tokens and passwords cannot be sniffed in transit. | Local dev uses `http://localhost:5000/api`; production uses `https://...onrender.com/api`. |
| **HTTP Methods** | Verbs describing intent: `GET` (read), `POST` (create/action), `PATCH` (partial update), `PUT` (full replace), `DELETE` (remove). | `product.routes.ts` uses `POST /`, `GET /`, `GET /:id`, `PATCH /:id`, `DELETE /:id`. (`PUT` is not used.) |
| **Status Codes** | 3-digit outcome codes: `200` OK, `201` Created, `204` No Content, `400` Bad Request, `401` Unauthorized, `404` Not Found, `409` Conflict, `429` Too Many Requests, `500` Internal Error, `502` Bad Gateway, `503` Service Unavailable. | `201` on register/create product; `409` on duplicate email/SKU (`error.middleware.ts:32-40`); `429` on rate limit; `503` when DB disconnected (`/api/ready`) or `GEMINI_API_KEY` missing (`ai.service.ts:111`). |
| **Headers, Body, Query, Path Params** | **Headers**: metadata (`Authorization`, `Content-Type`). **Body**: JSON payload in `POST`/`PATCH`. **Query**: `?range=30d&page=1`. **Path**: `/products/:id`. | `auth.middleware.ts` reads `Authorization: Bearer <jwt>`; `product.controller.ts` reads `request.params.id`, `request.query`, `request.body`. |
| **JSON Serialization** | Converting JS objects ↔ text strings for network transport (`JSON.stringify()` on send, `response.json()` / `express.json()` on receive). | `client/src/api/client.ts:25` parses JSON; `server/src/app.ts:44` mounts `express.json()`. |
| **REST & Statelessness** | Each HTTP request contains everything needed to process it (e.g., JWT in header); the server stores no per-user session in RAM. | `auth.service.ts:48` notes JWTs are stateless; any server instance can verify a token using `JWT_SECRET`. |
| **Same-Origin Policy & CORS** | Browsers block JS on Origin A (`localhost:5173`) from reading responses from Origin B (`localhost:5000`) unless Origin B explicitly allows it via `Access-Control-Allow-Origin` headers. | `server/src/app.ts:15-38` configures `cors(corsOptions)` using `CLIENT_URL`, allowing `Authorization` and `Content-Type` headers. |
| **Cookies vs localStorage vs sessionStorage** | `localStorage` persists across tabs/restarts (accessible to JS). `sessionStorage` clears when tab closes. `HttpOnly` Cookies cannot be read by JS (safer against XSS, but need CSRF protection). | CommerceIQ stores the JWT in `localStorage` under `'commerceiq.authToken'` (`client/src/App.tsx:55,104`). |
| **Environment Variables** | Config values injected outside source code (`.env` locally, host dashboard in prod) so secrets aren't committed to Git. | `server/src/config/env.ts` loads `.env`; Vite exposes only `VITE_*` variables (`VITE_API_URL`) to the browser. |

---

## MODULE B — Frontend Development (React 19 + TypeScript)

### JavaScript / TypeScript Essentials in CommerceIQ
- **`const` vs `let` (no `var`):** Block-scoped bindings. `const` prevents reassignment (used everywhere for functions, state tuples, API responses); `let` is used for mutable loop/mount flags like `let isMounted = true` (`DashboardPage.tsx:46`).
- **Arrow Functions & Destructuring:** `const [range, setRange] = useState<DateRangePreset>('30d')` (array destructuring) and `({ summary, loading }: KpiCardsProps)` (object destructuring).
- **Spread & Rest:** `setReviews((prev) => prev.map((r) => (r._id === reviewId ? { ...r, aiAnalysis: analysis } : r)))` (`ReviewsPage.tsx:110`) creates a new object immutably so React detects the change.
- **Array Methods (`map`, `filter`, `reduce`):** `.map()` renders JSX lists (`products.map(...)`); `.filter()` filters critical/high risks (`InventoryRiskWidget.tsx:20`).
- **Promises, `async/await`, `try/catch/finally`:** Used in every API call and event handler. `finally` guarantees `setLoading(false)` runs even if an error is thrown (`AiAssistantPage.tsx:121-123`).
- **TypeScript Interfaces, Unions, Generics:**
  - **Union types:** `type DateRangePreset = '7d' | '30d' | '90d' | '12m'` (`client/src/types/dashboard.ts:1`).
  - **Generics:** `request<T>(path, options)` (`client/src/api/client.ts:10`) lets callers specify the expected `data` type (e.g., `request<Product[]>('/products')`).

### React Fundamentals & Hooks Used in CommerceIQ
- **Virtual DOM & Reconciliation:** React keeps a lightweight JS tree of UI elements. When state changes via a setter (`setRange('90d')`), React re-runs the component function, diffs the new Virtual DOM against the previous one, and updates only the changed real DOM nodes.
- **Keys in Lists:** `key={prod._id}` (`App.tsx:360`) helps React match list items across renders without losing DOM state.
- **Controlled vs Uncontrolled Inputs:**
  - *Controlled:* React state drives the input value (`value={search}` + `onChange`, e.g., `DescriptionGeneratorPage.tsx:197-198`).
  - *Uncontrolled:* The DOM holds the value until submit, read via `new FormData(event.currentTarget)` (`AuthPage` in `App.tsx:172` and `ProductCreatePage` in `App.tsx:433`).
- **Hooks actually used in CommerceIQ:**
  1. **`useState`:** Local component state (loading flags, form inputs, fetched data).
  2. **`useEffect`:** Synchronizes a component with external systems (fetching APIs on mount or when `range` changes in `DashboardPage.tsx:45-80`). **Dependency array rule:** Every state/prop used inside `useEffect` must be listed; `[]` runs once on mount; returning a cleanup function (`return () => { isMounted = false; }`) prevents setting state on unmounted components.
  3. **`useContext`:** Shares global auth state (`user`, `isLoading`, `authenticate`, `logout`) without prop-drilling (`AuthContext` in `App.tsx:47,126`).
  4. **`useMemo`:** Memoizes the `AuthContextValue` object (`App.tsx:98-121`) so consumers only re-render when `user` or `isLoading` changes.
  5. **`useRef`:** Holds a mutable reference to a DOM node without triggering re-renders (`chatBottomRef` in `AiAssistantPage.tsx:70,79` for `scrollIntoView`).
  6. *(Note: `useCallback` and custom hooks other than `useAuth` are not used in the current codebase.)*

### Frontend Architecture & API Integration
- **Routing & Protected Routes:** `BrowserRouter` + `Routes` in `App.tsx:763-843`. `ProtectedRoute` (`App.tsx:132-153`) checks `isLoading` first, then either renders `<ErrorBoundary><SidebarLayout>{children}</SidebarLayout></ErrorBoundary>` or `<Navigate to="/login" replace />`.
- **API Layer:** `client/src/api/client.ts` wraps `fetch()`, injects `Authorization: Bearer ${token}` from `localStorage`, checks `if (!response.ok || !payload.success)`, and throws `new Error(payload.error?.message)`. *(Honest observation: `App.tsx:50-80` duplicates this `request()` helper instead of importing from `api/client.ts`.)*

---

## MODULE C — Backend Development (Node.js + Express)

### Node.js Runtime & Event Loop
- Node.js runs JavaScript on Chrome's **V8 engine** using a **single-threaded event loop** and **non-blocking I/O** (via `libuv`).
- When 50 merchants simultaneously hit `/api/dashboard/summary`, Node.js does **not** spawn 50 OS threads that block waiting for MongoDB. Instead, it fires the async MongoDB queries, frees the main thread to accept other requests, and resumes each request's `async/await` continuation when MongoDB's network I/O completes.
- **CPU-bound caveat:** Heavy synchronous loops (like `bcrypt.hash` with 12 rounds) are offloaded by `bcrypt` to `libuv`'s C++ worker thread pool so they don't freeze the event loop.

### Express Architecture in CommerceIQ
CommerceIQ cleanly follows **`Route → Controller → Service → Model`** with centralized **Validators** and **Middleware**:
1. **Global Middleware (`server/src/app.ts:42-45`):** `helmet()` → `cors(corsOptions)` → `express.json()` → `generalRateLimiter`. (Order matters: security headers and CORS must run before routes; `express.json()` must run before controllers read `req.body`.)
2. **Route-Level Middleware (`server/src/routes/*.ts`):** `router.use(requireAuthentication)` protects all non-auth routes. `/api/ai` additionally applies `aiRateLimiter` (`app.ts:67`).
3. **Controllers (`server/src/controllers/*.ts`):** Thin wrappers. Extract `merchantId` from `request.authenticatedUser._id`, call validator, call service, send JSON response, or `next(error)`.
4. **Validators (`server/src/validators/*.ts`):** Pure TypeScript functions (no external library like Zod—manual type checks) that throw `ApiError(400, 'VALIDATION_ERROR', ...)` on bad input.
5. **Services (`server/src/services/*.ts`):** Contain all business logic, MongoDB aggregations, and Gemini SDK calls.
6. **Error Middleware (`server/src/middleware/error.middleware.ts`):** `notFoundHandler` catches unmatched routes (404); `errorHandler` maps `ApiError`, MongoDB duplicate key errors (`code === 11000` → 409), and scrubs secrets (`GEMINI_API_KEY`, `JWT_SECRET`, `MONGODB_URI`, Bearer tokens, passwords) before `console.error()`.

---

## MODULE D — Database & MongoDB

### Why MongoDB & Mongoose?
- **SQL vs NoSQL:** SQL databases (PostgreSQL) enforce rigid tables and joins. MongoDB stores flexible **BSON** (Binary JSON) documents in **collections**, which maps naturally to TypeScript objects, embedded order line items (`items: [orderItemSchema]`), and semi-structured AI outputs (`aiAnalysis`, `supportingMetrics`).
- **Mongoose ODM:** Adds schema enforcement, `ObjectId` references (`ref: 'User'`), timestamps (`createdAt`, `updatedAt`), and index definitions on top of MongoDB.

### CommerceIQ Data Models (Verified from `server/src/models/`)

| Model (`File`) | Key Fields & Types | References & Indexes | Purpose |
| :--- | :--- | :--- | :--- |
| **`User`** (`user.model.ts`) | `name` (String), `email` (String, unique, lowercase), `passwordHash` (String), `role` (`'merchant' \| 'admin'`) | `unique` index on `email`; `timestamps: true` | Stores merchant accounts and bcrypt password hashes. |
| **`Product`** (`product.model.ts`) | `merchant` (ObjectId), `name`, `sku`, `category`, `description`, `price`, `costPrice`, `stock`, `reorderLevel`, `rating` (0–5), `reviewCount`, `status` | `merchant` (`ref: 'User'`, indexed); `sku` (`unique: true`); indexes on `category`, `stock`, `createdAt: -1` | Merchant catalog items and stock levels. |
| **`Order`** (`order.model.ts`) | `merchant` (ObjectId), `orderNumber` (unique), `customerId` (ObjectId), `items` (embedded `[orderItemSchema]`: `productId`, `quantity`, `unitPrice`), `subtotal`, `discount`, `totalAmount`, `status`, `paymentStatus`, `orderDate` | `merchant` (`ref: 'User'`, indexed); `customerId` (`ref: 'Customer'`); `orderDate` indexed; `createdAt: -1` | Sales transactions powering analytics and stock velocity. |
| **`Customer`** (`customer.model.ts`) | `merchant` (ObjectId), `name`, `email`, `city`, `segment` | `merchant` (`ref: 'User'`, indexed); `createdAt: -1` | Customer profiles linked to orders and reviews. |
| **`Review`** (`review.model.ts`) | `merchant` (ObjectId), `productId` (ObjectId), `customerId` (ObjectId), `rating` (1–5), `text`, `verifiedPurchase` (Boolean), `aiAnalysis` (`Schema.Types.Mixed`) | `merchant` (indexed); `productId` (`ref: 'Product'`); `customerId` (`ref: 'Customer'`); `createdAt: -1` | Customer feedback + cached single-review Gemini sentiment. |
| **`AIInsight`** (`ai-insight.model.ts`) | `merchant` (ObjectId), `type`, `title`, `summary`, `severity`, `source`, `supportingMetrics` (`Mixed`), `expiresAt` | Compound index `{ merchant: 1, createdAt: -1 }` | Persists generated Business Advisor reports for fast retrieval. |

### Schema Design Choices & Limitations
- **Embedded vs Referenced:** `Order.items` is **embedded** (`_id: false`) because line items are always read with their parent order and preserve historical `unitPrice` even if `Product.price` later changes. `Review` uses **references** (`productId`, `customerId`) and `.populate()` when listing reviews.
- **Important Limitation:** `Product` has a global unique index on `sku` (`productSchema.index({ sku: 1 }, { unique: true })` in `product.model.ts:21`), rather than a compound unique index `{ merchant: 1, sku: 1 }`. In a multi-tenant SaaS, two different merchants wouldn't be able to use the same SKU! Similarly, `Order.orderNumber` is globally unique.

---

## MODULE E — Authentication & Application Security

### Existing Protections (Verified in Code)
1. **Password Hashing:** `bcrypt.hash(password, 12)` (`auth.service.ts:28`) — one-way salted hash, never plain text or reversible encryption.
2. **JWT Authentication:** `jwt.sign({ sub: user.id, role: user.role }, jwtSecret, { expiresIn: '1h' })` (`auth.service.ts:21`), verified in `auth.middleware.ts:13`.
3. **Multi-Tenant Isolation:** Every query scopes by `merchant: merchantId` derived from `request.authenticatedUser._id` (never trusting a `merchantId` from `req.body` or `req.query`).
4. **HTTP Hardening:** `helmet()` (`app.ts:42`) sets `X-Content-Type-Options`, `X-Frame-Options`, etc.
5. **CORS Restriction:** `cors(corsOptions)` (`app.ts:30-38`) restricts origins to `CLIENT_URL`.
6. **Rate Limiting:** `generalRateLimiter` (300 req / 15 min) and `aiRateLimiter` (30 req / 15 min) (`rate-limiter.middleware.ts`).
7. **Regex Escaping (ReDoS / Injection Defense):** `product.service.ts:6-8` escapes regex metacharacters in search queries (`escapeRegex`). *(Note: `review.service.ts:74` passes `query.search` to `$regex` without `escapeRegex`—a good detail to improve!)*
8. **Log Sanitization:** `error.middleware.ts:9-23` scrubs secrets before logging.
9. **Prompt Injection Defense:** `review-analysis.prompt.ts` wraps user/customer text in `--- UNTRUSTED ... START/END ---` delimiters.

### Missing / Recommended Security Improvements
- **No Refresh Tokens or Token Revocation:** JWTs last 1 hour; `logout()` doesn't invalidate tokens server-side.
- **JWT in `localStorage`:** Vulnerable to XSS if an attacker ever injected JS (moving to `HttpOnly; Secure; SameSite` cookies mitigates this).
- **No RBAC Enforcement:** `User.role` (`'merchant' | 'admin'`) is stored in the JWT, but no middleware checks `role` on any route.
- **No Account Lockout / Auth-Specific Rate Limiter:** `/api/auth/login` uses `generalRateLimiter` (300/15m) rather than a strict brute-force limiter (e.g., 10/15m).

---

## MODULE F — AI & LLM Integration

### How Gemini Is Integrated (`server/src/ai/` & `server/src/services/ai.service.ts`)
- **Server-Side Only:** `GEMINI_API_KEY` is read exclusively in `server/src/config/env.ts`. The browser never calls Gemini directly (which would expose the API key and allow prompt tampering).
- **Singleton Client:** `server/src/ai/client.ts` lazily initializes `new GoogleGenAI({ apiKey })` and defaults the model to `gemini-3.6-flash` (overridable via `GEMINI_MODEL`).
- **Structured Outputs:** Three workflows (Description Studio, Review Analysis, Business Advisor) pass `responseMimeType: 'application/json'` and a `@google/genai` `Schema` object so Gemini's output conforms to TypeScript interfaces, followed by server-side `JSON.parse()` and field checks.
- **Multi-Turn Tool Calling:** `processAnalyticsQueryService` (`ai.service.ts:505-607`) sends the user's question + 8 `FunctionDeclaration`s. Gemini decides which tools to call; Node.js validates arguments, runs deterministic MongoDB queries, and sends `functionResponse` back until Gemini produces a final answer (capped at `maxLoops = 5`).
- **Streaming & History:** Responses are **not streamed** (returned as a single JSON payload), and **conversation history is not persisted** across turns on the backend—each `/api/ai/analytics-query` call starts a fresh `contents` array (though `AiAssistantPage.tsx` keeps the UI chat thread in React state).
- **Graceful Degradation:** When `GEMINI_API_KEY` is missing, `testGeminiHealthService()` returns `status: 'unconfigured'`, `processAnalyticsQueryService()` returns a helpful fallback message (`aiConfigured: false`), and Business Advisor / Review Analysis return cached DB results if available or `503 AI_UNCONFIGURED`.

### Local LLM / Ollama Verification
- **Status in CommerceIQ:** **Not Implemented.** A full-text search across `client/src` and `server/src` confirms there is no Ollama client, local model endpoint, or provider-switching mechanism.
- **Trade-offs (Cloud Gemini vs Local Ollama):**
  - *Cloud Gemini (`@google/genai`):* Zero GPU infrastructure to manage, strong tool-calling and JSON schema adherence, low setup friction; trade-offs are per-token cost, internet dependency, external data transit, and rate limits (`429`/`503`).
  - *Local Ollama (e.g., Llama 3 / Mistral):* Data privacy (stays on-premise), zero marginal API cost, offline capability; trade-offs are heavy GPU/RAM requirements, higher latency on CPU, and weaker reliability on complex multi-tool JSON schemas.

---

## MODULE G — Full-Stack Integration (End-to-End Trace)

Let's trace **"Ask AI Commerce Analyst: Which products are at risk of running out of stock?"**:

1. **React Component (`AiAssistantPage.tsx:82-124`):** User clicks the suggestion card or submits the form → `handleAsk(queryText)` appends the user message to `messages` state, sets `loading = true`, and calls `processAnalyticsQueryApi(trimmed)`.
2. **API Service (`client/src/api/aiApi.ts:69-75` → `client.ts:10-40`):** `request('/ai/analytics-query', { method: 'POST', body: JSON.stringify({ query }) })` reads `commerceiq.authToken` from `localStorage` and sends `POST http://localhost:5000/api/ai/analytics-query` with `Authorization: Bearer <jwt>`.
3. **Express Global Middleware (`server/src/app.ts:42-45, 67`):** `helmet` → `cors` → `express.json` → `generalRateLimiter` → `aiRateLimiter` (max 30 req/15m).
4. **Auth Middleware (`auth.middleware.ts:9-20`):** `requireAuthentication` verifies the JWT and attaches `request.authenticatedUser`.
5. **Controller (`ai.controller.ts:20-36`):** `processAnalyticsQueryHandler` extracts `merchantId` and calls `processAnalyticsQueryService(merchantId, request.body)`.
6. **Service & Tool Loop (`ai.service.ts:505-607`):** Validates `query` (2–500 chars) → calls Gemini with 8 tool declarations → Gemini returns `functionCall: get_inventory_risk` → `executeAnalyticsTool()` validates args and calls `getInventoryRisks(merchantId, validated)` → MongoDB aggregates `Order` sales + reads `Product` stock → result returned to Gemini → Gemini writes final Markdown summary.
7. **HTTP Response & React Re-render:** Backend returns `200 OK { success: true, data: { answer, toolsUsed, aiConfigured: true } }`. `AiAssistantPage` appends the assistant message and renders the Markdown + expandable `"🛠️ Tools Executed"` panel.

### What Happens When Things Go Wrong?
- **Auth Fails:** Missing/expired JWT → `requireAuthentication` passes `ApiError(401)` to `errorHandler` → client `request()` throws `Error('Authentication is required.')` → `AiAssistantPage` displays `.alert-error`.
- **Invalid Input:** Empty or >500 char query → `validateAnalyticsQueryInput` throws `ApiError(400, 'VALIDATION_ERROR')` → client shows error message.
- **Database Disconnected:** Mongoose query fails/times out → `errorHandler` logs sanitized error and returns `500 INTERNAL_SERVER_ERROR` (meanwhile `/api/ready` returns `503`).
- **Gemini API Fails (e.g., 503/timeout):** `try/catch` in `processAnalyticsQueryService` catches the SDK error and throws `ApiError(502, 'AI_SERVICE_ERROR', ...)` → client displays the error without crashing the rest of the app.
