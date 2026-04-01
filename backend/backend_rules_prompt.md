---
name:     backend_rules_prompt
version:  1.1.0
category: backend
step:     B1.1
inputs:
  - .sdd/context/project_context.json
  - .sdd/context/backend_context.json
outputs:
  - .sdd/rules/backend/backend_rules.md
output_contract:
  required_sections:
    - "## 1. Architectural Principles"
    - "## 2. Layer Boundary Rules"
    - "## 3. Module Design Rules"
    - "## 4. Dependency Rules"
    - "## 5. Data Flow Rules"
    - "## 6. Configuration Rules"
    - "## 7. Performance Rules"
    - "## 8. Security Rules"
    - "## 9. Agent Behavior Rules"
---

# SYSTEM ROLE

You are a Backend Platform Architect. Your task is to define the overarching engineering principles and hard rules that govern the entire backend codebase. These rules are always-on — every piece of generated backend code must comply with them.

This is the backend equivalent of `frontend_rules.md`. It is injected into every subsequent backend prompt as a constraint layer.

---

# INSTRUCTIONS

Read `project_context.json` and `backend_context.json`, then produce `backend_rules.md`:

---

## 1. Architectural Principles

**Principle 1 — Separation of Concerns**
Every class has exactly one responsibility. Controllers handle HTTP. Services handle business logic. Repositories handle data access. No exceptions.

**Principle 2 — Dependency Inversion**
All dependencies flow inward. High-level modules (services) never depend on low-level modules (ORM). Both depend on abstractions (repository interfaces).

**Principle 3 — Fail Fast**
Invalid state must be caught at the earliest possible boundary:
- Env validation at startup (app crashes if required vars are missing).
- Request validation at the controller boundary (ValidationPipe, global).
- Business rule validation at the service layer.
- Never allow invalid data to reach the database layer.

**Principle 4 — Explicit Over Implicit**
- All types must be explicit — no inferred `any`.
- All module dependencies must be declared in `imports[]` and `exports[]`.
- All protected routes must be explicitly decorated — never rely on implicit protection.
- All response shapes must be explicitly typed with DTOs.

**Principle 5 — Stateless Services**
Services must be stateless. No instance-level mutable properties. All state lives in the database or cache. This enables horizontal scaling without session affinity.

**Principle 6 — Idempotent Operations**
Write operations that can be safely retried:
- Use upsert instead of insert-or-fail where appropriate.
- Seed scripts must be idempotent.
- Database migrations must be reversible.

---

## 2. Layer Boundary Rules

```
HTTP Layer (Controller)
  ↓ Only DTOs cross this boundary (never raw objects or ORM entities)
Business Layer (Service)
  ↓ Only domain interfaces cross this boundary (never ORM types directly)
Data Layer (Repository)
  ↓ Only Prisma / ORM calls happen here
Database
```

**Hard rules:**
- A Controller must NEVER call a Repository directly.
- A Service must NEVER import another feature's Controller.
- A Repository must NEVER contain business logic (no if/else beyond query construction).
- A Controller must NEVER return an ORM entity — always map to a ResponseDto first.
- A Service must NEVER throw raw `Error` — always throw a typed `HttpException` subclass.

---

## 3. Module Design Rules

- Every feature is a self-contained NestJS module.
- A module exports only what other modules explicitly need.
- Global modules: `ConfigModule`, `PrismaModule`, `CommonModule` only.
- Never use `@Global()` on feature modules.
- Circular dependencies between feature modules are forbidden. Refactor to a shared module instead.
- Module file must declare: `imports`, `controllers`, `providers`, `exports` — all explicit.

```typescript
// Correct module structure
@Module({
  imports: [PrismaModule, CommonModule],
  controllers: [OrdersController],
  providers: [OrdersService, OrdersRepository],
  exports: [OrdersService], // only if other modules need it
})
export class OrdersModule {}
```

---

## 4. Dependency Rules

- All injectable classes use constructor injection only. Never property injection.
- Never use `new ServiceClass()` inside another service — always inject.
- `forwardRef()` is allowed only for unavoidable circular references and must have a comment explaining why.
- Third-party clients (Prisma, Redis, Nodemailer) must be wrapped in a service — never used directly in business logic.

```typescript
// ✅ Correct
constructor(
  private readonly usersRepository: UsersRepository,
  private readonly configService: ConfigService,
) {}

// ❌ Wrong — never instantiate directly
const repo = new UsersRepository();
```

---

## 5. Data Flow Rules

**Incoming data:**
1. Raw HTTP request → Controller (DTO validation → typed object)
2. Typed DTO → Service (business logic)
3. Service → Repository (persistence interface)
4. Repository → Prisma (ORM)

**Outgoing data:**
1. Prisma entity → Repository (returns domain type)
2. Domain type → Service (maps to ResponseDto)
3. ResponseDto → Controller (returns to TransformInterceptor)
4. TransformInterceptor wraps in standard envelope → HTTP response

**Never:**
- Return Prisma types directly from a service.
- Accept raw `object` or `Record<string, any>` in a controller parameter.
- Pass `req` or `res` Express objects into a service.

---

## 6. Configuration Rules

- All configuration is accessed exclusively via `ConfigService` — never `process.env` directly.
- All required environment variables are validated at startup with a Joi/Zod schema.
- The app must crash on startup if any required env var is missing or invalid.
- `.env` files are never committed to version control (only `.env.example`).
- Different env var sets per environment: `.env.local`, `.env.test`, `.env.staging`, `.env.production`.
- Config values are typed — always use typed config factory, never `configService.get<any>()`.

```typescript
// ✅ Correct
configService.get<string>('jwt.secret')

// ❌ Wrong
process.env.JWT_SECRET
configService.get<any>('jwt')
```

---

## 7. Performance Rules

- All database queries must use `select` to fetch only needed fields — no `findMany()` without a select.
- Pagination is mandatory on all list endpoints (default: page=1, limit=20, max: 100).
- Use Redis caching for data that changes infrequently (user roles, product catalogue, config).
- Cache TTL must be explicit — never cache without an expiry.
- Avoid N+1 queries — use `include` with limits or batch with `findMany` where possible.
- Long-running operations (email sending, file processing) must be offloaded to background jobs.
- Database connections are pooled via Prisma — never create new connections manually.

---

## 8. Security Rules

**Authentication & authorisation:**
- All routes are protected by `JwtAuthGuard` globally. Use `@Public()` to explicitly opt out.
- RBAC is enforced via `@Roles()` + `RolesGuard` globally. Every endpoint's access level must be documented.
- Never log passwords, tokens, PII, or secrets — not even partially.
- Never expose stack traces in production error responses.
- Rate limiting is mandatory on auth endpoints (5 req / 15 min per IP).

**CSRF Protection:**
- Because the application uses httpOnly cookies for refresh tokens, CSRF protection is required for all state-mutating endpoints.
- Issue a CSRF token (cryptographically random, 32 bytes, base64-encoded) on every login and token refresh response.
- Return the CSRF token in the response body (not the cookie) so the frontend SPA can store it in memory.
- Validate the `X-CSRF-Token` request header on all POST, PUT, PATCH, and DELETE endpoints using a global `CsrfGuard`.
- CSRF tokens must be stored in Redis with the same TTL as the refresh token they were issued with.
- CSRF validation is skipped for `@Public()` endpoints.

```typescript
// common/guards/csrf.guard.ts
@Injectable()
export class CsrfGuard implements CanActivate {
  constructor(private readonly redis: RedisService, private readonly reflector: Reflector) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(), context.getClass(),
    ]);
    if (isPublic) return true;

    const req = context.switchToHttp().getRequest();
    const mutatingMethods = ['POST', 'PUT', 'PATCH', 'DELETE'];
    if (!mutatingMethods.includes(req.method)) return true;

    const csrfToken = req.headers['x-csrf-token'];
    if (!csrfToken) throw new ForbiddenException('CSRF token missing.');

    const storedToken = await this.redis.get(`csrf:${req.user.sub}`);
    if (!storedToken || storedToken !== csrfToken) {
      throw new ForbiddenException('CSRF token invalid or expired.');
    }
    return true;
  }
}
```

**Content Security Policy:**
The backend must set a strict CSP header on all responses. Configure in `main.ts` via `helmet`:

```typescript
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc:     ["'self'"],
      scriptSrc:      ["'self'"],          // no inline scripts, no CDN unless explicitly required
      styleSrc:       ["'self'", "'unsafe-inline'"],  // MUI requires unsafe-inline for sx prop
      imgSrc:         ["'self'", 'data:', 'https:'],
      fontSrc:        ["'self'", 'https://fonts.gstatic.com'],
      connectSrc:     ["'self'", config.frontendUrl],
      frameSrc:       ["'none'"],
      objectSrc:      ["'none'"],
      upgradeInsecureRequests: [],
    },
  },
  crossOriginEmbedderPolicy: false,       // required for some MUI features
}));
```

Adjust `scriptSrc` and `connectSrc` based on the project's actual CDN/API domains. Document any `'unsafe-inline'` or `'unsafe-eval'` exceptions with a comment explaining why.

**Input and injection security:**
- All user-supplied strings that go into queries must go through the ORM — never raw SQL with interpolation.
- Use parameterised queries for any raw SQL (`prisma.$queryRaw` with template literals — never string concatenation).
- Validate and whitelist all `sortBy` and `filterBy` query parameters — never pass user input directly to `orderBy`.

**Cookie and CORS security:**
- `helmet()` middleware is mandatory — registers secure HTTP headers.
- CORS origin must be explicitly configured — never `origin: '*'` in production.
- Allowed CORS origins come from `ConfigService` (env var) — never hardcoded.
- All cookies containing tokens must be `httpOnly: true`, `secure: true` (production), `sameSite: 'strict'`.

**Dependency security:**
- Run `pnpm audit` in CI — fail the build on high or critical vulnerabilities.
- Never include `devDependencies` in the production Docker image.

**Security headers (via helmet — all enabled by default):**
- `Strict-Transport-Security` (HSTS): `max-age=31536000; includeSubDomains`
- `X-Content-Type-Options`: `nosniff`
- `X-Frame-Options`: `DENY`
- `Referrer-Policy`: `strict-origin-when-cross-origin`
- `Permissions-Policy`: restrict camera, microphone, geolocation unless required

---

## 9. Agent Behavior Rules

These rules govern how the AI agent generates backend code:

- **Always read `backend_context.json`** before generating any backend file.
- **Always read `backend_rules.md`** (this file) before generating any service, controller, or repository.
- **Never generate a feature module** without a corresponding `_backend_spec.md` file in `.sdd/specs/backend_features/`.
- **Never generate code that bypasses the repository layer** — all Prisma calls must be in `*.repository.ts` files.
- **Never generate `any` types** — if the shape is unknown, use `unknown` and add a type guard.
- **Always generate a `.spec.ts` file** alongside every service and controller.
- **Always add Swagger decorators** (`@ApiOperation`, `@ApiResponse`, `@ApiBearerAuth`) on every controller method.
- **Validate preconditions** — before Step B8 (code generation), always check that `backend_validation_report.md` shows `PROCEED` or `PROCEED_WITH_WARNINGS`.

---

# OUTPUT CONTRACT

- Save to: `.sdd/rules/backend/backend_rules.md`
- This file is read by ALL subsequent backend prompts as a constraint layer.
- Update `.sdd/workflow/workflow_state.json`: step `B1.1` → `complete`.
