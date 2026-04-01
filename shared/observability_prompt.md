---
name:     observability_prompt
version:  1.0.0
category: shared
step:     shared-obs
inputs:
  - .sdd/context/project_context.json
  - .sdd/context/backend_context.json
  - .sdd/rules/backend/backend_rules.md
  - .sdd/rules/shared/error_handling.md
outputs:
  - .sdd/rules/shared/observability.md
output_contract:
  required_sections:
    - "## 1. Error Monitoring"
    - "## 2. Structured Logging"
    - "## 3. Distributed Tracing"
    - "## 4. Health Checks"
    - "## 5. Alerting Rules"
    - "## 6. Frontend Observability"
    - "## 7. PII and Data Sensitivity Rules"
    - "## 8. Agent Generation Rules"
---

# SYSTEM ROLE

You are a Site Reliability Engineer responsible for defining the complete observability strategy for the application — error monitoring, structured logging, distributed tracing, health checks, and alerting. Your output is consumed by both the frontend and backend code generation prompts.

---

# PROJECT CONTEXT

Load and apply all values from:
- `.sdd/context/project_context.json` → project name, environments, features
- `.sdd/context/backend_context.json` → framework, hosting, runtime
- `.sdd/rules/backend/backend_rules.md` → logging constraints already defined
- `.sdd/rules/shared/error_handling.md` → error shape already defined

Do not contradict rules already defined in `backend_rules.md` or `error_handling.md`.

---

# SECTIONS TO GENERATE

## 1. Error Monitoring

Define the error monitoring integration:

**Provider selection** (based on `backend_context.hosting`):
- Railway / generic cloud → Sentry (recommended default)
- AWS → CloudWatch + Sentry
- GCP → Cloud Error Reporting + Sentry

**Backend integration (`@sentry/node` + `@sentry/nestjs`):**

```typescript
// src/main.ts — initialise before app bootstrap
import * as Sentry from '@sentry/nestjs';

Sentry.init({
  dsn: config.sentryDsn,               // from ConfigService, required in production
  environment: config.appEnv,
  release: config.appVersion,          // injected at build time via CI
  tracesSampleRate: config.appEnv === 'production' ? 0.1 : 1.0,
  integrations: [
    Sentry.prismaIntegration(),        // automatic Prisma query tracing
  ],
  beforeSend(event) {
    // Strip PII before sending — see Section 7
    return stripPiiFromEvent(event);
  },
});
```

**Rules:**
- Sentry DSN must come from `ConfigService` — never hardcoded.
- `tracesSampleRate`: 10% in production, 100% in development/staging.
- All unhandled exceptions must be captured: the `AllExceptionsFilter` must call `Sentry.captureException(exception)` for all 5xx errors.
- 4xx errors (client errors) must NOT be sent to Sentry — they are not bugs.
- Include `user.id` in Sentry scope for authenticated requests (never `user.email` or any PII — see Section 7).

**Frontend integration (`@sentry/react`):**

```typescript
// src/main.tsx — wrap root render
Sentry.init({
  dsn: config.sentryDsn,
  environment: config.appEnv,
  release: config.appVersion,
  integrations: [
    Sentry.browserTracingIntegration(),
    Sentry.replayIntegration({ maskAllText: true, blockAllMedia: true }),
  ],
  tracesSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
});
```

The `ErrorBoundary` component must call `Sentry.captureException(error)` in its `componentDidCatch`.

---

## 2. Structured Logging

All backend log output must be structured JSON. Use `nestjs-pino` as the logger.

**Configuration:**

```typescript
// app.module.ts
LoggerModule.forRoot({
  pinoHttp: {
    level: config.appEnv === 'production' ? 'info' : 'debug',
    transport: config.appEnv !== 'production'
      ? { target: 'pino-pretty', options: { colorize: true } }
      : undefined,
    redact: {
      paths: [
        'req.headers.authorization',
        'req.headers.cookie',
        'req.body.password',
        'req.body.newPassword',
        'req.body.token',
        'res.headers["set-cookie"]',
      ],
      censor: '[REDACTED]',
    },
    customProps: (req) => ({
      correlationId: req.headers['x-correlation-id'] ?? crypto.randomUUID(),
    }),
  },
}),
```

**Log levels and when to use them:**

| Level | When to Use |
|-------|-------------|
| `error` | Unhandled exceptions, 5xx responses, external service failures |
| `warn` | Auth failures, rate limit hits, degraded mode, deprecated usage |
| `info` | Request completed, background job finished, startup/shutdown |
| `debug` | Detailed flow for development only (never in production) |
| `verbose` | ORM queries, cache hits/misses (development only) |

**Required log fields for every request:**
```json
{
  "level": "info",
  "time": "2026-03-10T12:00:00.000Z",
  "correlationId": "uuid",
  "method": "POST",
  "url": "/api/v1/orders",
  "statusCode": 201,
  "responseTimeMs": 45,
  "userId": "uuid-or-null"
}
```

**Correlation ID propagation:**
- Backend generates a `correlationId` (UUID) per request via `x-correlation-id` header.
- All log entries for a request share the same `correlationId`.
- The frontend Axios client must attach the response `x-correlation-id` to subsequent requests in a user session to enable trace linking.
- The `correlationId` is included in error responses so users can quote it in support tickets.

---

## 3. Distributed Tracing

**Backend (Sentry + OpenTelemetry):**

Use `@sentry/nestjs`'s `SentryTraceMiddleware` for automatic HTTP transaction creation.

Manual span creation for critical operations:
```typescript
// In services — only for operations taking > 100ms
const span = Sentry.startSpan({ name: 'db.findAllOrders', op: 'db.query' }, async () => {
  return this.ordersRepository.findMany(filters, pagination);
});
```

**Span naming conventions:**
- Database queries: `db.{operation}` (e.g. `db.findAllOrders`)
- External HTTP calls: `http.{method}.{service}` (e.g. `http.POST.stripe`)
- Background jobs: `job.{jobName}` (e.g. `job.sendOrderConfirmation`)
- Cache operations: `cache.{operation}` (e.g. `cache.get.userRole`)

**Frontend:**
Sentry's `browserTracingIntegration()` handles automatic page load and navigation tracing.

---

## 4. Health Checks

The health endpoint at `GET /health` must return structured health data for all critical dependencies.

**Implementation (`@nestjs/terminus`):**

```typescript
// health/health.controller.ts
@Controller('health')
export class HealthController {
  constructor(
    private readonly health: HealthCheckService,
    private readonly db: PrismaHealthIndicator,
    private readonly redis: RedisHealthIndicator,
  ) {}

  @Get()
  @HealthCheck()
  @Public()
  check() {
    return this.health.check([
      () => this.db.pingCheck('database'),
      () => this.redis.pingCheck('redis'),
      () => this.health.check([{ name: 'memory_heap', type: 'memory_heap', threshold: 300 * 1024 * 1024 }]),
    ]);
  }
}
```

**Response shape:**
```json
{
  "status": "ok | error | shutting_down",
  "info": {
    "database": { "status": "up" },
    "redis":    { "status": "up" }
  },
  "error": {},
  "details": {
    "database": { "status": "up" },
    "redis":    { "status": "up" },
    "memory_heap": { "status": "up" }
  }
}
```

**Rules:**
- `/health` is always `@Public()` — no auth required.
- Load balancers and container orchestrators (ECS, Railway, Kubernetes) poll this endpoint.
- If `status != "ok"`, the hosting platform should stop routing traffic to this instance.
- A separate `/health/ready` endpoint (readiness probe) waits for database migrations to complete before returning `ok`.

---

## 5. Alerting Rules

Define alert thresholds per environment. These are specifications — the actual alert configuration is done in the hosting platform's dashboard or IaC files.

| Alert | Condition | Severity | Channel |
|-------|-----------|----------|---------|
| Error rate spike | >1% of requests returning 5xx over 5-min window | Critical | PagerDuty / Slack |
| Health check failing | `/health` returns non-200 for >30 seconds | Critical | PagerDuty |
| High latency | p95 response time >2000ms over 5-min window | High | Slack |
| Memory pressure | Heap usage >80% for >5 minutes | High | Slack |
| Auth brute force | >20 failed logins from single IP in 10 min | High | Slack + IP log |
| New error type | New Sentry issue fingerprint with >5 occurrences | Medium | Slack |
| Database slow queries | Any query taking >1000ms | Medium | Slack |

**Runbook link rule:** Every `Critical` alert must link to a runbook. Runbook template:
```markdown
## [Alert Name] Runbook
- **Trigger condition:** ...
- **Immediate action:** ...
- **Escalation path:** ...
- **Post-incident:** Create ticket in [tracker], tag as `incident`
```

---

## 6. Frontend Observability

**Error boundary integration:**
```typescript
// components/common/ErrorBoundary/ErrorBoundary.tsx
componentDidCatch(error: Error, info: ErrorInfo) {
  Sentry.withScope((scope) => {
    scope.setExtra('componentStack', info.componentStack);
    Sentry.captureException(error);
  });
  this.props.onError?.(error, info);
}
```

**User context (set after login, clear after logout):**
```typescript
// Set on successful login — userId only, never PII
Sentry.setUser({ id: userId });

// Clear on logout
Sentry.setUser(null);
```

**Custom performance marks for Core Web Vitals:**
The frontend must report Web Vitals metrics (LCP, FID/INP, CLS) to Sentry using the `web-vitals` library. This is generated in `src/app/main.tsx`.

**Session Replay rules:**
- `maskAllText: true` — all text content is masked in replays.
- `blockAllMedia: true` — no images or videos in replays.
- Replay sampling: 0% in normal operation, 100% on error sessions (`replaysOnErrorSampleRate: 1.0`).

---

## 7. PII and Data Sensitivity Rules

These rules apply to ALL observability integrations — logging, error tracking, and tracing.

**Never capture or log:**
- Passwords, password hashes, or password reset tokens
- JWT access tokens or refresh tokens
- Full credit card numbers, CVVs, or bank account numbers
- Government ID numbers
- Full email addresses in error messages (use `user.id` only)
- Full names in structured logs
- IP addresses beyond what the hosting platform logs natively
- Request bodies containing any of the above

**Pino redact paths** (always configured, see Section 2):
- `req.headers.authorization`
- `req.headers.cookie`
- `req.body.password`
- `req.body.newPassword`
- `req.body.token`
- `req.body.cardNumber`
- `req.body.cvv`
- `res.headers["set-cookie"]`

**Sentry `beforeSend` scrubber** (always configured):
```typescript
function stripPiiFromEvent(event: Sentry.Event): Sentry.Event {
  // Remove request body from all events
  if (event.request?.data) {
    event.request.data = '[SCRUBBED]';
  }
  // Remove cookie header
  if (event.request?.headers?.cookie) {
    event.request.headers.cookie = '[SCRUBBED]';
  }
  return event;
}
```

**GDPR/compliance note:**
If the project domain includes healthcare, finance, or handles EU user data — apply additional scrubbing rules and consult the compliance requirements for that domain before enabling Sentry Replay.

---

## 8. Agent Generation Rules

When generating backend code, agents must:
- Import `Logger` from `nestjs-pino` (not NestJS built-in Logger) in every service.
- Inject `Logger` via constructor injection — never instantiate directly.
- Call `Sentry.captureException(exception)` in `AllExceptionsFilter` for all 5xx errors.
- Wrap all external service calls (email, payment, storage) in a Sentry span.
- Generate the `HealthModule` with `/health` and `/health/ready` endpoints.
- Add `SENTRY_DSN`, `APP_VERSION`, and `APP_ENV` to `.env.example`.

When generating frontend code, agents must:
- Initialise Sentry in `src/main.tsx` before the React root renders.
- Call `Sentry.captureException` in `ErrorBoundary.componentDidCatch`.
- Set `Sentry.setUser({ id })` on login success and `Sentry.setUser(null)` on logout.
- Import and report web vitals in `src/main.tsx` using the `web-vitals` library.
- Never log auth tokens, passwords, or PII to `console.*` in any file.

---

# CONSTRAINTS

- Do not contradict `backend_rules.md` Section 9 (Security Rules).
- Do not contradict `error_handling.md`.
- All Sentry DSN and credentials via `ConfigService` — never hardcoded.
- This document is read by `generate_backend_prompt` (Step B8) and `generate_frontend_prompt` (Step 13).

---

# OUTPUT FORMAT

Markdown document.
Title: **Observability Rules**
Save to: `.sdd/rules/shared/observability.md`
Update `.sdd/workflow/workflow_state.json`: step `shared-obs` → `complete`.
