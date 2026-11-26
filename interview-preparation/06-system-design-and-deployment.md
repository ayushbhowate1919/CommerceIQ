# Chapter 6: System Design, Scalability & Production Deployment (Phases 6 & 7)

> **Navigation:** [← Previous: Interview Question Bank](./05-interview-question-bank.md) | [Main Index](../CommerceIQ_SDE_Interview_Preparation.md) | [Next: Interview Strategy & Roadmap →](./07-interview-strategy-and-roadmap.md)

---

## PART A: System Design & Scalability — "How I Would Scale CommerceIQ" (Phase 6)

> [!IMPORTANT]
> Every subsection below clearly distinguishes between what is **Implemented** today vs. what is a **Proposed Improvement** for a production-grade SaaS.

### Current Baseline Architecture
- **Implemented:** Modular Monolith (`server/src/app.ts`) running on a single Node.js instance (Render Free Tier), connected to MongoDB Atlas (M0), serving a static React SPA on Vercel, with synchronous REST calls to Google Gemini.

### Progression to Production-Grade SaaS

#### Stage 1: Quick Wins (100 → 1,000 Merchants)
1. **Database Indexing & Compound Tenant Keys:**
   - *Implemented:* Single-field indexes on `merchant`, `orderDate`, `category`, `stock`, and compound `{ merchant: 1, createdAt: -1 }` on `AIInsight`.
   - *Proposed Improvement:* Add compound indexes `{ merchant: 1, orderDate: -1, status: 1 }` on `Order` (to cover `aggregatePeriodMetrics` without scanning cancelled orders) and change `Product.sku` to `{ merchant: 1, sku: 1 }` unique.
2. **Redis Caching & Distributed Rate Limiting:**
   - *Implemented:* `express-rate-limit` uses in-memory RAM (`rate-limiter.middleware.ts`); `AIInsight` and `Review.aiAnalysis` cache AI outputs in MongoDB.
   - *Proposed Improvement:* Add **Redis** to (a) cache expensive dashboard aggregations (`dashboard:summary:<merchantId>:<range>`, TTL 5 min, invalidated on new orders) and (b) back `express-rate-limit` with `rate-limit-redis` so limits work across multiple Node instances.
3. **Timeouts & Retries for Gemini API:**
   - *Implemented:* `ai.service.ts` wraps `generateContent` in `try/catch` and throws `502 AI_SERVICE_ERROR`.
   - *Proposed Improvement:* Add `AbortController` timeouts (e.g., 15s), exponential backoff retries for transient `429`/`503` errors, and a **Circuit Breaker** (e.g., `opossum`) that trips open if Gemini fails repeatedly, immediately serving cached insights instead of hanging threads/connections.

#### Stage 2: Horizontal Scaling & Async Processing (1,000 → 50,000 Merchants)
4. **Stateless Backend + Load Balancing:**
   - *Implemented:* Express is already **stateless** (HS256 JWTs, no in-memory user sessions).
   - *Proposed Improvement:* Place an Application Load Balancer (AWS ALB / Nginx) in front of multiple Dockerized Node.js containers (`docker-compose` / Kubernetes / ECS) using `/api/ready` for health checks.
5. **Message Queues & Background Jobs (BullMQ + Redis):**
   - *Implemented:* Batch review analysis (`analyzeProductReviewsService`) and Business Advisor run synchronously during the HTTP request.
   - *Proposed Improvement:* Offload heavy AI batch jobs and nightly inventory-velocity precomputations to **BullMQ** worker queues. The API returns `202 Accepted` with a `jobId`, and the frontend polls or receives a WebSocket/SSE notification when done—preventing HTTP request timeouts (Render/Cloudflare often time out at 30–100s).

#### Stage 3: Data & Service Scaling (50,000+ Merchants)
6. **MongoDB Replication & Sharding:**
   - *Proposed Improvement:* Use MongoDB Replica Sets so heavy analytics aggregations read from **Read Replicas** (`readPreference: 'secondaryPreferred'`), isolating transactional writes from dashboard reads. At massive scale, **shard** `Order` and `Review` collections by `{ merchant: 1, orderDate: 1 }` (hashed or ranged) so each merchant's data lives together.
7. **Monolith vs Microservices:**
   - *Implemented:* Modular monolith (`routes → controllers → services`).
   - *Proposed Improvement:* Keep the monolith until team size or scaling bottlenecks force a split—specifically, the **AI Service** (high latency, external API quotas) and **Analytics Worker** are the first candidates to extract into separate services, while keeping Auth and Product CRUD in the core API.
8. **Observability, CI/CD & Containers:**
   - *Proposed Improvement:* Structured JSON logging (`pino` + correlation IDs), Prometheus/Grafana metrics (p95 latency, Gemini token usage), GitHub Actions CI running `npm run lint && npm run build && npm test`, and multi-stage `Dockerfile`s for reproducible builds.

---

## PART B: Deployment & Production Debugging (Phase 7)

### Actual Deployment Architecture (Verified from `docs/deployment_guide.md`, `client/vercel.json`, `package.json`)

```text
User Browser
   │
   ├──► Vercel Hobby (CDN + Static Hosting for client/dist/)
   │       • Build: tsc --noEmit && vite build
   │       • SPA Rewrite: client/vercel.json (/(.*) -> /index.html)
   │       • Env: VITE_API_URL=https://<render-service>.onrender.com/api
   │
   └──► Render Web Service (Node.js API from server/dist/server.js)
           • Build: npm install --include=dev && npm run build --workspace server
           • Start: npm run start --workspace server
           • Health Check: /api/ready (returns 200 if MongoDB connected, else 503)
           • Env: NODE_ENV, PORT, MONGODB_URI, JWT_SECRET, GEMINI_API_KEY, CLIENT_URL
           │
           ├──► MongoDB Atlas (M0 Cluster, 0.0.0.0/0 IP allowlist for Render)
           └──► Google Gemini API (@google/genai)
```

### Development vs Production Differences
| Aspect | Development | Production |
| :--- | :--- | :--- |
| **Frontend** | Vite dev server (`npm run dev`, port `5173`, HMR) | Static HTML/JS/CSS bundle (`client/dist/`) on Vercel CDN |
| **Backend** | `tsx watch src/server.ts` (runs TS directly, port `5000`) | `tsc` compiles to `server/dist/`, runs `node dist/server.js` |
| **API Base URL** | `http://localhost:5000/api` | `https://<app>.onrender.com/api` (baked into Vite bundle at build time!) |
| **CORS** | `CLIENT_URL=http://localhost:5173` | `CLIENT_URL=https://<app>.vercel.app` |
| **Seeding** | `npm run seed` allowed | Blocked unless `ALLOW_PRODUCTION_SEED=true` (`seed.ts:19-21`) |

### Production Troubleshooting Scenarios
1. **All API calls hit `http://localhost:5000/api` in production:**
   - *Cause:* `VITE_API_URL` was not set in Vercel's Environment Variables before the build, so Vite fell back to `'http://localhost:5000/api'` (`client.ts:8`). *Fix:* Set `VITE_API_URL` (including `/api`) in Vercel and **redeploy** (Vite inlines `VITE_*` at build time, not runtime).
2. **CORS Error in Browser Console after deploying Vercel:**
   - *Cause:* `CLIENT_URL` on Render is still `http://localhost:5173` or has a typo. *Fix:* Update `CLIENT_URL` on Render to the exact `https://...vercel.app` URL (`app.ts:15-28` strips trailing slashes automatically).
3. **Render Deploy Fails / Times Out on Health Check:**
   - *Cause:* `/api/ready` returns `503` because MongoDB Atlas IP Access List doesn't allow Render's dynamic outbound IPs (`0.0.0.0/0`), or `MONGODB_URI` is invalid.
4. **Render Free Tier "Cold Start" Delay (30–50s on first request):**
   - *Cause:* Render Free Web Services spin down after 15 minutes of inactivity. First request wakes the container and reconnects MongoDB.
