# Chapter 4: Important Code Walkthroughs (Phase 4)

> **Navigation:** [← Previous: Full-Stack Concepts](./03-fullstack-concepts-through-commerceiq.md) | [Main Index](../CommerceIQ_SDE_Interview_Preparation.md) | [Next: Interview Question Bank →](./05-interview-question-bank.md)

Use these 12 curated walkthroughs when an interviewer asks you to open a file and explain how CommerceIQ works. *(Note: No secrets are included; `env.ts` only reads `process.env` keys.)*

---

## 1. Backend Server Startup
- **File path:** `server/src/server.ts` (Lines 1–13)
- **Function:** `startServer()`
- **Why it matters:** Bootstraps the database connection before opening the HTTP port so the API doesn't accept traffic before MongoDB is attempted.

```ts
import app from './app.js';
import { connectDatabase } from './config/database.js';
import { environment } from './config/env.js';

async function startServer() {
  await connectDatabase();

  app.listen(environment.port, '0.0.0.0', () => {
    console.log(`Server running on http://localhost:${environment.port}`);
  });
}

void startServer();
```
- **Line-by-line:** Imports the configured Express `app` (kept separate from `server.ts` so integration tests can import `app` without binding a port!). Awaits `connectDatabase()`, then binds `0.0.0.0` (required on cloud hosts like Render so external traffic can reach the container).
- **What to say:** *"I separated `app.ts` from `server.ts` so my test suite can test Express routes directly without starting a live TCP listener, and `server.ts` binds `0.0.0.0` for container/Render compatibility."*

---

## 2. Express App, Middleware Order & Health Checks
- **File path:** `server/src/app.ts` (Lines 30–71)
- **Why it matters:** Defines the exact middleware execution pipeline, CORS policy, health/readiness probes, route mounting, and global error handling.

```ts
export const corsOptions: cors.CorsOptions = {
  origin: (_requestOrigin, callback) => {
    callback(null, getAllowedOrigins());
  },
  methods: ['GET', 'POST', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true,
  optionsSuccessStatus: 204,
};

const app = express();

app.use(helmet());
app.use(cors(corsOptions));
app.use(express.json());
app.use(generalRateLimiter);
// ... /api/health and /api/ready ...
app.use('/api/ai', aiRateLimiter, aiRouter);
app.use(notFoundHandler);
app.use(errorHandler);
```
- **Line-by-line:** `helmet()` sets security headers; `cors()` validates `CLIENT_URL` origins; `express.json()` parses JSON bodies; `generalRateLimiter` caps IP traffic at 300 req/15m; `/api/ai` adds a stricter 30 req/15m `aiRateLimiter`; `notFoundHandler` catches unknown routes; `errorHandler` (4-arg middleware) catches all forwarded errors.
- **Follow-up:** *Why have both `/api/health` and `/api/ready`?* `/api/health` is a liveness check (is Node alive?); `/api/ready` checks `mongoose.connection.readyState === 1` and returns `503` if MongoDB is down, which Render uses to gate deployments.

---

## 3. Database Connection Lifecycle
- **File path:** `server/src/config/database.ts` (Lines 6–29)
- **Functions:** `getDatabaseStatus()`, `connectDatabase()`
- **Why it matters:** Idempotent Mongoose connection with a 15-second server selection timeout and graceful handling if `MONGODB_URI` is missing.

```ts
export function getDatabaseStatus(): DatabaseStatus {
  return mongoose.connection.readyState === 1 ? 'connected' : 'disconnected';
}

export async function connectDatabase(): Promise<boolean> {
  if (mongoose.connection.readyState === 1) {
    return true;
  }

  if (!environment.mongoUri) {
    console.warn('MongoDB connection skipped: MONGODB_URI is not configured.');
    return false;
  }

  try {
    await mongoose.connect(environment.mongoUri, { serverSelectionTimeoutMS: 15000 });
    console.log('MongoDB connected');
    return true;
  } catch (error) {
    // ... logs error and returns false
  }
}
```
- **Concepts:** `readyState === 1` means connected; Mongoose manages an internal connection pool automatically.

---

## 4. Authentication Service & Middleware
- **File path:** `server/src/services/auth.service.ts` (Lines 20–39) & `server/src/middleware/auth.middleware.ts` (Lines 9–20)
- **Functions:** `register()`, `login()`, `requireAuthentication()`
- **Why it matters:** Implements secure password hashing, JWT issuance, and per-request authentication.

```ts
// server/src/services/auth.service.ts
function createToken(user: UserDocument): string {
  return jwt.sign({ sub: user.id, role: user.role }, getJwtSecret(), { expiresIn: '1h' });
}

export async function login(input: LoginInput): Promise<AuthResult> {
  const user = await User.findOne({ email: input.email });
  if (!user || !(await bcrypt.compare(input.password, user.passwordHash))) {
    throw new ApiError(401, 'INVALID_CREDENTIALS', 'Email or password is incorrect.');
  }
  return { token: createToken(user), user: toPublicUser(user) };
}
```
```ts
// server/src/middleware/auth.middleware.ts
export async function requireAuthentication(request: Request, _response: Response, next: NextFunction): Promise<void> {
  try {
    const [scheme, token] = request.header('authorization')?.split(' ') ?? [];
    if (scheme !== 'Bearer' || !token || !environment.jwtSecret) throw new ApiError(401, 'UNAUTHORIZED', 'Authentication is required.');
    const payload = jwt.verify(token, environment.jwtSecret) as TokenPayload;
    if (!payload.sub) throw new ApiError(401, 'UNAUTHORIZED', 'Authentication is required.');
    request.authenticatedUser = await findAuthenticatedUser(payload.sub);
    next();
  } catch (error) {
    next(error instanceof ApiError ? error : new ApiError(401, 'UNAUTHORIZED', 'Authentication is required.'));
  }
}
```
- **What to say:** *"Login returns the same generic `INVALID_CREDENTIALS` message whether the email doesn't exist or the password is wrong, preventing user enumeration. `requireAuthentication` verifies the Bearer JWT and loads the fresh user document so deleted accounts are immediately rejected."*

---

## 5. Frontend API Client & Token Injection
- **File path:** `client/src/api/client.ts` (Lines 10–40)
- **Function:** `request<T>()`
- **Why it matters:** Centralizes `VITE_API_URL`, `Authorization` header injection, and uniform error extraction across Dashboard, Reviews, and AI pages.

```ts
const apiUrl = import.meta.env.VITE_API_URL ?? 'http://localhost:5000/api';

export async function request<T>(
  path: string,
  options: RequestInit = {},
  explicitToken?: string,
): Promise<{ data: T; pagination?: PaginationMetadata }> {
  const token = explicitToken ?? localStorage.getItem('commerceiq.authToken') ?? undefined;
  const response = await fetch(`${apiUrl}${path}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...options.headers,
    },
  });

  const payload = (await response.json()) as {
    success: boolean;
    data?: T;
    pagination?: PaginationMetadata;
    error?: { message: string; code: string };
  };

  if (!response.ok || !payload.success) {
    throw new Error(payload.error?.message ?? 'Request failed.');
  }

  return { data: payload.data as T, pagination: payload.pagination };
}
```
- **Line-by-line:** Uses TypeScript generics (`<T>`) so callers get typed responses. Automatically attaches `Bearer <token>` if present in `localStorage`. Normalizes HTTP errors (`!response.ok`) and API envelope errors (`!payload.success`) into standard JS `Error`s.

---

## 6. Important Frontend Component: DashboardPage
- **File path:** `client/src/pages/DashboardPage.tsx` (Lines 45–80)
- **Component:** `DashboardPage`
- **Why it matters:** Demonstrates parallel data fetching with `Promise.all`, `useEffect` cleanup to avoid race-condition state updates, and graceful fallback for optional AI data.

```tsx
  useEffect(() => {
    let isMounted = true;
    setLoading(true);
    setError('');

    Promise.all([
      fetchDashboardSummary(range),
      fetchRevenueTrend(range),
      fetchCategoryRevenue(range),
      fetchTopProducts(range, 5),
      fetchInventorySummary(),
      fetchInventoryRisks({ limit: 10 }),
      getLatestBusinessAdvisorApi().catch(() => null),
    ])
      .then(([sumData, trendData, catData, topProdData, invSumData, invRisksData, advisorRes]) => {
        if (!isMounted) return;
        setSummary(sumData);
        setRevenueTrend(trendData);
        setCategories(catData);
        setTopProducts(topProdData);
        setInventorySummary(invSumData);
        setInventoryRisks(invRisksData.data);
        if (advisorRes) setAdvisorInsight(advisorRes);
      })
      .catch((err) => {
        if (!isMounted) return;
        setError(err instanceof Error ? err.message : 'Failed to load dashboard data.');
      })
      .finally(() => {
        if (isMounted) setLoading(false);
      });

    return () => {
      isMounted = false;
    };
  }, [range]);
```
- **Follow-up:** *Why `.catch(() => null)` on `getLatestBusinessAdvisorApi()`?* So an AI insight failure never blocks the core deterministic dashboard from rendering.

---

## 7. Express Route & Controller (Products)
- **File path:** `server/src/routes/product.routes.ts` (Lines 11–21) & `server/src/controllers/product.controller.ts` (Lines 34–47)
- **Why it matters:** Shows thin-controller architecture, router-level auth, and query validation.

```ts
// product.routes.ts
const productRouter = Router();
productRouter.use(requireAuthentication);
productRouter.post('/', createProductHandler);
productRouter.get('/', getProductsHandler);
productRouter.get('/:id', getProductByIdHandler);
productRouter.patch('/:id', updateProductHandler);
productRouter.delete('/:id', deleteProductHandler);
```
```ts
// product.controller.ts
export async function getProductsHandler(request: Request, response: Response, next: NextFunction): Promise<void> {
  try {
    const merchantId = getMerchantId(request);
    const query = validateListProductsQuery(request.query as Record<string, unknown>);
    const result = await getProducts(merchantId, query);
    response.json({
      success: true,
      data: result.data,
      pagination: result.pagination,
    });
  } catch (error) {
    next(error);
  }
}
```

---

## 8. MongoDB Model / Schema (Order)
- **File path:** `server/src/models/order.model.ts` (Lines 3–30)
- **Why it matters:** Demonstrates embedded subdocuments (`orderItemSchema` with `_id: false`), `ObjectId` references (`merchant`, `customerId`, `productId`), array validation, and indexes for fast time-range queries.

```ts
const orderItemSchema = new Schema(
  {
    productId: { type: Schema.Types.ObjectId, ref: 'Product', required: true },
    quantity: { type: Number, required: true, min: 1 },
    unitPrice: { type: Number, required: true, min: 0 },
  },
  { _id: false },
);

const orderSchema = new Schema(
  {
    merchant: { type: Schema.Types.ObjectId, ref: 'User', required: true, index: true },
    orderNumber: { type: String, required: true, trim: true, unique: true },
    customerId: { type: Schema.Types.ObjectId, ref: 'Customer', required: true },
    items: { type: [orderItemSchema], required: true, validate: (items: unknown[]) => items.length > 0 },
    subtotal: { type: Number, required: true, min: 0 },
    discount: { type: Number, default: 0, min: 0 },
    totalAmount: { type: Number, required: true, min: 0 },
    status: { type: String, required: true, trim: true },
    paymentStatus: { type: String, required: true, trim: true },
    orderDate: { type: Date, required: true, index: true },
  },
  { timestamps: true },
);
```

---

## 9. Important Database Aggregation Query (Period Metrics)
- **File path:** `server/src/services/analytics.service.ts` (Lines 74–101)
- **Function:** `aggregatePeriodMetrics()`
- **Why it matters:** Solves the classic "fan-out double counting" bug when unwinding order line items.

```ts
  const pipeline = [
    {
      $match: {
        merchant: merchantObjectId,
        orderDate: { $gte: startDate, $lte: endDate },
        status: { $ne: 'cancelled' },
      },
    },
    { $unwind: '$items' },
    {
      $group: {
        _id: '$_id',
        totalAmount: { $first: '$totalAmount' },
        itemQuantity: { $sum: '$items.quantity' },
      },
    },
    {
      $group: {
        _id: null,
        revenue: { $sum: '$totalAmount' },
        orders: { $sum: 1 },
        unitsSold: { $sum: '$itemQuantity' },
      },
    },
  ];
```
- **What to say:** *"If you `$unwind` `items` and immediately sum `totalAmount`, an order with 3 items gets counted 3 times! So I group by order `$_id` first using `$first: '$totalAmount'` and `$sum: '$items.quantity'`, then do a second `$group` with `_id: null` to total the store metrics."*

---

## 10. Gemini Multi-Turn Tool-Calling Loop
- **File path:** `server/src/services/ai.service.ts` (Lines 529–590) & `server/src/ai/tools/analytics-tools.ts` (Lines 247–333)
- **Functions:** `processAnalyticsQueryService()`, `executeAnalyticsTool()`
- **Why it matters:** This is the architectural heart of CommerceIQ's grounded AI.

```ts
  let maxLoops = 5;

  try {
    while (maxLoops > 0) {
      maxLoops -= 1;

      const response = await ai.models.generateContent({
        model,
        contents,
        config: {
          systemInstruction,
          tools: [{ functionDeclarations: ALL_ANALYTICS_TOOL_DECLARATIONS }],
        },
      });

      const candidate = response.candidates?.[0];
      if (!candidate || !candidate.content) break;
      contents.push(candidate.content);

      const functionCalls = response.functionCalls;
      if (!functionCalls || functionCalls.length === 0) {
        return { answer: response.text?.trim() ?? 'Analysis complete.', toolsUsed, aiConfigured: true };
      }

      const responseParts: Array<Record<string, unknown>> = [];
      for (const call of functionCalls) {
        if (!call.name) continue;
        const result = await executeAnalyticsTool(merchantId, call.name, (call.args as Record<string, unknown>) ?? {});
        toolsUsed.push(result);
        responseParts.push({ functionResponse: { name: call.name, response: { output: result.output } } });
      }
      contents.push({ role: 'user', parts: responseParts });
    }
```
- **What to say:** *"`maxLoops = 5` prevents infinite tool-calling loops and runaway API bills. Every tool call passes through `executeAnalyticsTool`, which whitelists 8 tool names in a `switch` statement, validates arguments, and injects `merchantId` from the JWT—so the LLM can never access another merchant's data."*

---

## 11. Centralized Error Handling & Secret Scrubbing
- **File path:** `server/src/middleware/error.middleware.ts` (Lines 9–57)
- **Functions:** `sanitizeErrorMessage()`, `errorHandler()`
- **Why it matters:** Prevents leaking stack traces, API keys, or DB connection strings to clients or logs.

```ts
function sanitizeErrorMessage(message: string): string {
  let sanitized = message;
  if (environment.geminiApiKey) sanitized = sanitized.replaceAll(environment.geminiApiKey, '[REDACTED_GEMINI_KEY]');
  if (environment.jwtSecret) sanitized = sanitized.replaceAll(environment.jwtSecret, '[REDACTED_JWT_SECRET]');
  if (environment.mongoUri) sanitized = sanitized.replaceAll(environment.mongoUri, '[REDACTED_MONGO_URI]');
  sanitized = sanitized.replace(/Bearer\s+[A-Za-z0-9-_=]+\.[A-Za-z0-9-_=]+\.?[A-Za-z0-9-_.+/=]*/gi, 'Bearer [REDACTED_TOKEN]');
  sanitized = sanitized.replace(/"password"\s*:\s*"[^"]+"/gi, '"password":"[REDACTED]"');
  return sanitized;
}
```
- **Line-by-line:** Known `ApiError` instances return their exact `statusCode` and `code`; MongoDB duplicate key errors (`11000`) map cleanly to `409 Conflict` (`SKU_ALREADY_EXISTS` or `EMAIL_IN_USE`); unexpected errors are scrubbed of secrets before `console.error()` and return a safe generic `500` JSON response.

---

## 12. Deployment SPA Rewrite Configuration
- **File path:** `client/vercel.json` (Lines 1–9)
- **Why it matters:** Without this 9-line file, refreshing `/dashboard` or `/inventory` on Vercel would return a `404 Not Found` because Vercel looks for a physical `/dashboard/index.html` file instead of letting React Router handle the URL.

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```
