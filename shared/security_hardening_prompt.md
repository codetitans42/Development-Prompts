---
name:     security_hardening_prompt
version:  1.0.0
category: shared
step:     9.8
inputs:
  - .sdd/context/project_context.json
  - .sdd/context/backend_context.json
  - .sdd/specs/auth_spec.md
  - .sdd/rules/backend/backend_rules.md
outputs:
  - .sdd/rules/shared/security_rules.md
output_contract:
  required_sections:
    - "## 1. Security Philosophy"
    - "## 2. CSRF Protection"
    - "## 3. Content Security Policy"
    - "## 4. Input Sanitisation and XSS Prevention"
    - "## 5. HTTP Security Headers"
    - "## 6. Dependency Security"
    - "## 7. Secrets Management"
    - "## 8. API Security"
    - "## 9. Frontend Security"
    - "## 10. Security Checklist for Code Generation"
---

# SYSTEM ROLE

You are an Application Security Engineer responsible for defining the complete security hardening rules for the application stack. Your output is consumed by both frontend and backend code generation prompts and must be enforced at every layer.

Security gaps discovered after deployment are expensive. This spec must be complete before code generation begins.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json` and `.sdd/context/backend_context.json`.

Reference:
- `auth.token_location` — determines CSRF requirements
- `hosting.target` — affects header configuration options
- `stack.ui_library` — affects XSS risk surface

---

# SECTIONS TO GENERATE

## 1. Security Philosophy

- **Defence in depth.** Security is layered — no single control is sufficient. Every layer (headers, validation, auth, ORM) contributes independently.
- **Deny by default.** Routes are protected unless explicitly opted out. Features are disabled unless explicitly enabled.
- **Least privilege.** Users, services, and database accounts have the minimum permissions needed to function.
- **Trust no input.** All input from users, third-party APIs, and environment variables is validated before use.
- **Fail securely.** When a security check fails, deny the request. Never degrade gracefully in a way that bypasses security.

---

## 2. CSRF Protection

CSRF attacks are relevant when authentication uses cookies (httpOnly JWT cookies).

### When CSRF protection is required

- `auth.token_location == "httponly-cookie"` → **CSRF protection is mandatory.**
- `auth.token_location == "header"` (Bearer token in Authorization header) → CSRF is not required (custom headers are same-origin only).

### Implementation for cookie-based auth

**Synchronised Token Pattern:**

```typescript
// Backend: generate CSRF token on login, set as a readable (non-httpOnly) cookie
// The frontend must read this cookie and send it as a custom header on every mutation

// src/auth/auth.service.ts — add to login and register responses
const csrfToken = crypto.randomBytes(32).toString('hex');
response.cookie('csrf_token', csrfToken, {
  httpOnly: false,   // readable by JavaScript — intentional for CSRF pattern
  secure: true,      // HTTPS only in production
  sameSite: 'strict',
  path: '/',
  maxAge: 15 * 60 * 1000,  // matches access token expiry
});
```

```typescript
// src/common/guards/csrf.guard.ts
@Injectable()
export class CsrfGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest<Request>();

    // Only apply to state-changing methods
    if (['GET', 'HEAD', 'OPTIONS'].includes(request.method)) return true;

    const cookieToken = request.cookies['csrf_token'];
    const headerToken = request.headers['x-csrf-token'] as string;

    if (!cookieToken || !headerToken) {
      throw new ForbiddenException('CSRF token missing.');
    }

    // Use timing-safe comparison
    if (!crypto.timingSafeEqual(Buffer.from(cookieToken), Buffer.from(headerToken))) {
      throw new ForbiddenException('CSRF token mismatch.');
    }

    return true;
  }
}
```

```typescript
// Apply globally in AppModule
{ provide: APP_GUARD, useClass: CsrfGuard }
```

**Frontend: send CSRF token on all mutations:**

```typescript
// src/services/api/apiClient.ts — add to request interceptor
const csrfToken = getCookie('csrf_token');
if (csrfToken && ['POST', 'PUT', 'PATCH', 'DELETE'].includes(config.method?.toUpperCase() ?? '')) {
  config.headers['x-csrf-token'] = csrfToken;
}
```

**Alternative: SameSite=Strict as sole CSRF defence**

If `sameSite: 'strict'` is used on the auth cookie and the application does not need to work across subdomains, SameSite alone provides strong CSRF protection on modern browsers. The synchronised token pattern is defence-in-depth on top of this.

### Exclusions

- `@Public()` routes that accept no authentication do not need CSRF protection.
- `POST /auth/refresh` — uses the httpOnly cookie directly; CSRF token must still be validated here.

---

## 3. Content Security Policy

### Backend: set CSP header

```typescript
// src/main.ts — configure helmet with CSP
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: [
          "'self'",
          // Add trusted CDNs if used (must be specific domains, never wildcards)
          // "'unsafe-inline'" is forbidden — use nonce-based CSP if inline scripts are needed
        ],
        styleSrc: [
          "'self'",
          "'unsafe-inline'",  // Required for MUI/CSS-in-JS — document this exception
        ],
        imgSrc: ["'self'", 'data:', 'https:'],
        fontSrc: ["'self'", 'https://fonts.gstatic.com'],
        connectSrc: [
          "'self'",
          process.env.API_BASE_URL ?? '',
          process.env.SENTRY_DSN_DOMAIN ?? '',
        ],
        frameSrc: ["'none'"],
        objectSrc: ["'none'"],
        baseUri: ["'self'"],
        formAction: ["'self'"],
        upgradeInsecureRequests: [],
      },
    },
    crossOriginEmbedderPolicy: false,  // set to true only if needed for SharedArrayBuffer
  })
);
```

**Rules:**
- Never use `default-src: *` or `script-src: *` or `'unsafe-eval'`.
- The `'unsafe-inline'` on `styleSrc` is the only acceptable exception (MUI CSS-in-JS).
- Every domain in `connectSrc` must be explicitly listed — no wildcards.
- Set `frame-ancestors: 'none'` to prevent clickjacking (Helmet's `frameguard` handles this).
- CSP must be tested with a CSP evaluator before deploying to production.

### Frontend: Vite CSP configuration

```typescript
// vite.config.ts
export default defineConfig({
  plugins: [
    react(),
    // Generate nonce-based CSP if strict mode needed
  ],
  build: {
    // Enable source maps for Sentry (upload to Sentry, don't serve publicly)
    sourcemap: true,
  },
});
```

---

## 4. Input Sanitisation and XSS Prevention

### Backend sanitisation

```typescript
// All string inputs from users are validated by class-validator DTOs
// Use @IsString() and @MaxLength() to prevent oversized payloads

// For any field that will be rendered as HTML, sanitise with DOMPurify (server-side via isomorphic-dompurify)
import DOMPurify from 'isomorphic-dompurify';

// In service, before saving HTML content:
const sanitised = DOMPurify.sanitize(dto.description, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p', 'br'],
  ALLOWED_ATTR: [],
});
```

### Frontend XSS prevention

**Never use `dangerouslySetInnerHTML` without sanitisation:**

```typescript
// ❌ NEVER
<div dangerouslySetInnerHTML={{ __html: userContent }} />

// ✅ Always sanitise first
import DOMPurify from 'dompurify';

const sanitised = DOMPurify.sanitize(userContent, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong'],
  ALLOWED_ATTR: [],
});
<div dangerouslySetInnerHTML={{ __html: sanitised }} />
```

**React is XSS-safe by default for string rendering:**
```typescript
// Safe — React escapes this automatically
<p>{userContent}</p>

// Safe — href/src are attribute values, not innerHTML
<a href={userUrl}>Link</a>  // but validate URL scheme — see Section 8
```

**URL validation before rendering:**
```typescript
// Always validate URLs before rendering as href or src
function isSafeUrl(url: string): boolean {
  try {
    const parsed = new URL(url);
    return ['https:', 'http:'].includes(parsed.protocol);
  } catch {
    return false;
  }
}

// In component:
<a href={isSafeUrl(url) ? url : '#'}>Link</a>
```

---

## 5. HTTP Security Headers

All headers applied via `helmet()` in NestJS `main.ts`:

| Header | Value | Purpose |
|--------|-------|---------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Forces HTTPS |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME sniffing |
| `X-Frame-Options` | `DENY` | Prevents clickjacking |
| `X-XSS-Protection` | `0` | Disables legacy XSS filter (CSP is used instead) |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Controls referrer info |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Disables unused APIs |
| `Content-Security-Policy` | See Section 3 | Prevents XSS and injection |

```typescript
app.use(
  helmet({
    hsts: {
      maxAge: 31536000,
      includeSubDomains: true,
      preload: true,
    },
    frameguard: { action: 'deny' },
    noSniff: true,
    referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
    permittedCrossDomainPolicies: false,
    xssFilter: false,  // Disable legacy filter — CSP handles this
  })
);
```

**CORS configuration (must be restrictive):**

```typescript
app.enableCors({
  origin: [
    configService.get<string>('app.frontendUrl'),  // exact domain — never '*'
  ],
  credentials: true,   // required for cookie-based auth
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization', 'x-csrf-token'],
});
```

---

## 6. Dependency Security

### Automated scanning

```yaml
# .github/workflows/security.yml — run on every PR
- name: Audit dependencies
  run: pnpm audit --audit-level=high
  # Fail build on high or critical vulnerabilities

- name: Scan with Snyk (optional)
  uses: snyk/actions/node@master
  env:
    SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

**Rules:**
- Run `pnpm audit` in CI — fail on `high` or `critical` vulnerabilities.
- Enable Dependabot (or Renovate) for automated dependency update PRs.
- Pin all direct dependencies to exact versions in `package.json` (no `^` or `~`).
- Review changelogs before approving dependency upgrades.
- Never install packages from unofficial sources or unverified forks.

### Supply chain security

- Enable `npm provenance` for published packages.
- Use `pnpm`'s lockfile to ensure deterministic installs across environments.
- Never commit `node_modules/` — always install from lockfile in CI (`pnpm install --frozen-lockfile`).

---

## 7. Secrets Management

**Rules:**

- All secrets are stored in environment variables — never committed to the repository.
- `.env` files are gitignored. Only `.env.example` (with placeholder values, no real secrets) is committed.
- In production: secrets are sourced from the hosting provider's secrets manager (Railway Variables, AWS Secrets Manager, GCP Secret Manager) — not from `.env` files.
- Secrets are never logged, even at debug level.
- JWT secrets must be minimum 256 bits (32 bytes) of cryptographic randomness.
- Database passwords must be minimum 24 characters with mixed complexity.

**Secret rotation procedure:**

| Secret | Rotation Trigger | Rotation Process |
|--------|-----------------|------------------|
| JWT access token secret | Every 90 days or on breach | Deploy new secret, old tokens expire naturally (15 min TTL) |
| JWT refresh token secret | Every 90 days or on breach | Rotate secret + revoke all refresh tokens in DB |
| Database password | Every 90 days or on breach | Rotate in secrets manager + update connection string |
| Third-party API keys | Per provider recommendation or on breach | Provider-specific rotation |

**`generate secret` helper:**

```bash
# Generate a cryptographically secure secret for use in .env
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

---

## 8. API Security

### Input size limits

```typescript
// src/main.ts
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));
```

Reduce limits for endpoints that don't need large payloads:
```typescript
// For most endpoints: 1mb is sufficient
// Only file upload endpoints need higher limits — enforce via dedicated middleware
```

### Parameter pollution prevention

```typescript
// Handled by ValidationPipe with forbidNonWhitelisted: true
// This rejects any unknown fields in the request body
new ValidationPipe({
  whitelist: true,
  forbidNonWhitelisted: true,
})
```

### SQL injection prevention

- Using Prisma ORM — all queries are parameterised automatically.
- **Never** use `prisma.$queryRaw` with template literal interpolation:

```typescript
// ❌ NEVER — SQL injection risk
const users = await prisma.$queryRaw`SELECT * FROM users WHERE email = ${email}`;

// ✅ Safe — tagged template literal (Prisma parameterises automatically)
const users = await prisma.$queryRaw`SELECT * FROM users WHERE email = ${Prisma.sql`${email}`}`;

// ✅ Safest — use the Prisma query builder
const users = await prisma.user.findMany({ where: { email } });
```

### Mass assignment prevention

```typescript
// DTOs + ValidationPipe whitelist: true prevents mass assignment
// Never spread the entire request body onto a Prisma create/update
// ❌ NEVER
await prisma.user.update({ where: { id }, data: { ...body } });

// ✅ Always explicitly map DTO fields
await prisma.user.update({ where: { id }, data: { name: dto.name, phone: dto.phone } });
```

---

## 9. Frontend Security

### Token storage rules

Based on `auth.token_location` from `project_context.json`:

| Strategy | Storage | CSRF Required | XSS Exposure |
|----------|---------|---------------|-------------|
| `httponly-cookie` | Browser cookie (JS cannot read) | **Yes** | None — token not accessible to JS |
| `memory` | React state / Redux store | No | Low — lost on refresh, not persisted |
| `localstorage` | localStorage | No | **High** — readable by any JS on page |

**`localStorage` for tokens is forbidden.** If `auth.token_location == "localstorage"` is specified in project context, flag it as a security risk and use `memory` or `httponly-cookie` instead.

### Secure React patterns

```typescript
// ❌ Never expose token in component state
const [token, setToken] = useState<string>('');

// ✅ Token stays in Redux auth slice (in-memory), not persisted
// Access via useAppSelector(selectIsAuthenticated) — never the raw token

// ❌ Never log auth state
console.log('auth', useAppSelector(state => state.auth));

// ✅ Only log non-sensitive fields
console.log('user role', useAppSelector(selectUserRole));
```

### Third-party scripts

- Every third-party script (analytics, support widgets) must be evaluated for security impact before inclusion.
- Add script domains to the `scriptSrc` CSP directive explicitly.
- Never load scripts from user-provided URLs.
- Use `defer` or `async` for all non-critical scripts.

---

## 10. Security Checklist for Code Generation

Agents generating code must verify:

**Backend:**
- [ ] `helmet()` is applied before any other middleware in `main.ts`
- [ ] `app.enableCors()` uses explicit origin, never `'*'`
- [ ] `CsrfGuard` is applied globally (if cookie-based auth)
- [ ] `ValidationPipe` has `whitelist: true` and `forbidNonWhitelisted: true`
- [ ] No `prisma.$queryRaw` with unparameterised interpolation
- [ ] No `process.env` access outside `ConfigService`
- [ ] No secrets or tokens in log statements
- [ ] No stack traces or DB error messages in API responses
- [ ] Rate limiting on all auth endpoints
- [ ] `@Roles()` decorator on every non-public protected endpoint

**Frontend:**
- [ ] No `localStorage` or `sessionStorage` for tokens
- [ ] No `dangerouslySetInnerHTML` without DOMPurify sanitisation
- [ ] All user-provided URLs validated before rendering as `href` or `src`
- [ ] Sentry initialised with `maskAllText: true` in Session Replay
- [ ] `x-csrf-token` header sent on all mutations (if cookie-based auth)
- [ ] No tokens or sensitive data in `console.log` statements
- [ ] No hardcoded secrets or API keys in source code

---

# CONSTRAINTS

- Do not generate implementation code — rules and patterns only.
- All code examples are illustrative patterns, not final implementations.
- Security rules take precedence over convenience or performance optimisations.

---

# OUTPUT FORMAT

Markdown document.
Title: **Security Hardening Rules**
Save to: `.sdd/rules/shared/security_rules.md`
Update workflow_state.json: step `9.8` → `complete`.
