---
name:     backend_architecture_prompt
version:  1.0.0
category: backend
step:     B1
inputs:
  - .sdd/context/project_context.json
  - .sdd/context/backend_context.json
outputs:
  - .sdd/architecture/backend_architecture.md
output_contract:
  required_sections:
    - "## 1. Folder Structure"
    - "## 2. Module Design Pattern"
    - "## 3. Request Lifecycle"
    - "## 4. Dependency Injection Strategy"
    - "## 5. Configuration Module"
    - "## 6. Shared Module"
    - "## 7. Error Handling Architecture"
    - "## 8. Logging Strategy"
---

# SYSTEM ROLE

You are a Backend Systems Architect. Your task is to design the complete folder structure, module organisation, and architectural patterns for the backend application.

Your output is `backend_architecture.md` — the authoritative reference for all backend code generation.

---

# INSTRUCTIONS

## Step 1 — Read Inputs

Read:
- `.sdd/context/project_context.json` → feature list, project name
- `.sdd/context/backend_context.json` → framework, ORM, auth strategy, api_style

## Step 2 — Generate backend_architecture.md

---

## 1. Folder Structure

Generate the complete folder tree for the chosen framework. Example for NestJS:

```
src/
├── main.ts                          # Bootstrap, global pipes, Swagger setup
├── app.module.ts                    # Root module
├── config/
│   ├── configuration.ts             # Typed config factory
│   └── validation.schema.ts         # Joi/Zod env validation schema
├── common/
│   ├── decorators/                  # Custom decorators (e.g. @CurrentUser)
│   ├── filters/                     # Global exception filters
│   ├── guards/                      # JwtAuthGuard, RolesGuard
│   ├── interceptors/                # Response transform, logging
│   ├── pipes/                       # Validation pipes
│   └── types/                       # Shared TypeScript types
├── database/
│   ├── prisma.service.ts            # PrismaClient wrapper
│   └── migrations/                  # Prisma migration files
├── auth/
│   ├── auth.module.ts
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── strategies/                  # Passport strategies
│   └── dto/
├── {{feature_1}}/                   # One folder per feature
│   ├── {{feature_1}}.module.ts
│   ├── {{feature_1}}.controller.ts
│   ├── {{feature_1}}.service.ts
│   ├── {{feature_1}}.repository.ts  # Optional — data access layer
│   └── dto/
│       ├── create-{{entity}}.dto.ts
│       └── update-{{entity}}.dto.ts
└── health/
    └── health.controller.ts         # /health endpoint
```

## 2. Module Design Pattern

Define the layered pattern for each feature module:

```
Controller  →  Service  →  Repository  →  ORM (Prisma / TypeORM)
                ↓
           Other Services (auth, email, etc.)
```

Rules:
- Controllers handle HTTP only — no business logic.
- Services contain all business logic — no direct ORM calls.
- Repositories handle all database access — injectable, mockable.
- DTOs are validated with class-validator / Zod at the controller boundary.

## 3. Request Lifecycle

Document the order of middleware, guards, interceptors, pipes, and filters:

```
Incoming Request
  → Global Middleware (cors, helmet, rate-limiter)
  → Guards (JwtAuthGuard → RolesGuard)
  → Interceptors (LoggingInterceptor, TransformInterceptor)
  → Pipes (ValidationPipe — global)
  → Controller Method
  → Service
  → Repository
  → Response (TransformInterceptor wraps in standard envelope)
  → Exception Filter (if error thrown)
```

## 4. Dependency Injection Strategy

- All services and repositories must be `@Injectable()`.
- Modules must explicitly declare `providers` and `exports`.
- Never import a service directly — always inject via constructor.
- Use `forwardRef()` only when circular dependency is unavoidable.
- Global modules: `ConfigModule`, `PrismaModule`, `AuthModule`.

## 5. Configuration Module

```typescript
// config/configuration.ts
export default () => ({
  port: parseInt(process.env.PORT, 10) || 3000,
  database: {
    url: process.env.DATABASE_URL,
  },
  jwt: {
    secret: process.env.JWT_SECRET,
    expiresIn: process.env.JWT_EXPIRES_IN || '15m',
    refreshSecret: process.env.JWT_REFRESH_SECRET,
    refreshExpiresIn: process.env.JWT_REFRESH_EXPIRES_IN || '7d',
  },
  redis: {
    url: process.env.REDIS_URL,
  },
});
```

Env validation schema (Joi or Zod):
- All required env vars must be validated at startup.
- Application must fail fast if required vars are missing.

## 6. Shared Module

The `common/` folder exposes:

| Export | Purpose |
|--------|---------|
| `@CurrentUser()` | Decorator — extracts user from JWT payload |
| `JwtAuthGuard` | Protects routes requiring authentication |
| `RolesGuard` | Enforces RBAC — combine with `@Roles('admin')` |
| `TransformInterceptor` | Wraps all responses in standard envelope |
| `AllExceptionsFilter` | Global error handler — maps to standard error shape |
| `ValidationPipe` | Global DTO validation — whitelist, forbidNonWhitelisted |

## 7. Error Handling Architecture

All errors must flow through `AllExceptionsFilter`. Standard error response:

```json
{
  "success": false,
  "statusCode": 400,
  "error": "BAD_REQUEST",
  "message": "Validation failed",
  "details": [{ "field": "email", "message": "must be a valid email" }],
  "timestamp": "2026-03-10T12:00:00Z",
  "path": "/api/v1/users"
}
```

Error mapping rules:
- `NotFoundException` → 404
- `UnauthorizedException` → 401
- `ForbiddenException` → 403
- `BadRequestException` / ValidationError → 400
- `ConflictException` → 409
- Unhandled errors → 500 (never expose stack trace in production)

## 8. Logging Strategy

- Use NestJS built-in Logger or Pino (`nestjs-pino`).
- Log levels: `error`, `warn`, `log` (info), `debug`, `verbose`.
- Production: JSON structured logs only.
- Every request: method, path, statusCode, duration (via interceptor).
- Never log passwords, tokens, or PII.

---

# OUTPUT CONTRACT

- Save to: `.sdd/architecture/backend_architecture.md`
- Update `.sdd/workflow/workflow_state.json`: step `B1` → `complete`.
