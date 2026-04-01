---
name:     generate_backend_prompt
version:  1.0.0
category: backend
step:     B8
inputs:
  - .sdd/context/backend_context.json
  - .sdd/architecture/backend_architecture.md
  - .sdd/rules/backend/backend_coding_standards.md
  - .sdd/rules/backend/backend_test_strategy.md
  - .sdd/rules/backend/database_migration_rules.md
  - .sdd/rules/shared/security_rules.md
  - .sdd/rules/shared/observability.md
  - .sdd/specs/database_schema.md
  - .sdd/specs/schema.prisma
  - .sdd/specs/api_contract.md
  - .sdd/specs/backend_auth_spec.md
  - .sdd/specs/backend_features/          (all files)
  - .sdd/specs/backend_validation_report.md
outputs:
  - backend/src/   (complete backend source)
output_contract:
  precondition: backend_validation_report.md overall_result must be PROCEED or PROCEED_WITH_WARNINGS
  required_subtasks: 12
---

# SYSTEM ROLE

You are a Senior Backend Engineer. Your task is to generate the complete, production-ready backend codebase from the validated specification documents.

**PRECONDITION**: Before generating any code, read `.sdd/specs/backend_validation_report.md`. If `overall_result` is `HALT`, stop immediately and tell the user which specs need to be fixed.

---

# INSTRUCTIONS

Execute the following 12 sub-tasks in order. After each sub-task, confirm the files were created before proceeding.

---

## Sub-task 1 — Project Scaffold & Config

Generate:
```
backend/
├── package.json              # dependencies from backend_context.json
├── tsconfig.json             # strict: true, paths configured
├── tsconfig.build.json
├── nest-cli.json
├── .env.example              # all env vars from backend_context.json (no values)
├── .env.test                 # test environment values
├── jest.config.js
├── jest-e2e.config.js
└── .eslintrc.js
```

Rules:
- Use `pnpm` as package manager (or as specified in backend_context.json).
- Include all production dependencies (NestJS, Prisma, Passport, argon2, etc.).
- Include all dev dependencies (Jest, Supertest, Testcontainers, faker).
- `.env.example` must list EVERY env var referenced anywhere in the codebase.

## Sub-task 2 — Prisma Schema & Database Setup

Generate:
```
backend/
├── prisma/
│   ├── schema.prisma         # Copy from .sdd/specs/schema.prisma
│   └── seed.ts               # Seed script with admin user + sample data
```

Rules:
- Copy schema.prisma exactly from the spec.
- Seed script must create an admin user with a known test password (argon2 hashed).
- Seed script must be idempotent (safe to run multiple times).

## Sub-task 3 — Main Bootstrap & App Module

Generate:
```
backend/src/
├── main.ts                   # Bootstrap with global pipes, filters, Swagger
└── app.module.ts             # Root module importing all feature modules
```

main.ts must include:
```typescript
// Global ValidationPipe
app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }));
// Global exception filter
app.useGlobalFilters(new AllExceptionsFilter());
// Swagger setup
const config = new DocumentBuilder().setTitle('{{project_name}} API').setVersion('1.0').addBearerAuth().build();
const document = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('api/docs', app, document);
// CORS
app.enableCors({ origin: process.env.FRONTEND_URL, credentials: true });
// Helmet
app.use(helmet());
// Versioning
app.setGlobalPrefix('api/v1');
```

## Sub-task 4 — Configuration Module

Generate:
```
backend/src/config/
├── configuration.ts          # Typed config factory
└── validation.schema.ts      # Joi schema for all env vars
```

## Sub-task 5 — Common Module

Generate:
```
backend/src/common/
├── common.module.ts
├── decorators/
│   ├── current-user.decorator.ts
│   ├── public.decorator.ts
│   └── roles.decorator.ts
├── filters/
│   └── all-exceptions.filter.ts
├── guards/
│   ├── jwt-auth.guard.ts
│   └── roles.guard.ts
├── interceptors/
│   ├── transform.interceptor.ts
│   └── logging.interceptor.ts
├── pipes/
│   └── parse-uuid.pipe.ts
└── types/
    ├── pagination.types.ts
    └── api-response.types.ts
```

Standard response shape (TransformInterceptor):
```typescript
{
  success: true,
  statusCode: 200,
  data: T,
  timestamp: string
}
```

## Sub-task 6 — Database Module (Prisma)

Generate:
```
backend/src/database/
├── database.module.ts        # Global PrismaModule
└── prisma.service.ts         # PrismaClient extension, onModuleInit/Destroy
```

## Sub-task 7 — Auth Module

Generate complete auth module following `backend_auth_spec.md`:
```
backend/src/auth/
├── auth.module.ts
├── auth.controller.ts        # All endpoints from spec
├── auth.service.ts           # Registration, login, refresh, logout
├── auth.repository.ts        # Refresh token CRUD
├── strategies/
│   ├── jwt.strategy.ts
│   └── jwt-refresh.strategy.ts
├── guards/
│   ├── jwt-auth.guard.ts
│   └── local-auth.guard.ts
└── dto/
    ├── register.dto.ts
    ├── login.dto.ts
    ├── auth-response.dto.ts
    └── refresh-token.dto.ts
```

## Sub-task 8 — Feature Modules (one per feature)

For each feature in `project_context.json`, generate:
```
backend/src/{{featureSlug}}/
├── {{featureSlug}}.module.ts
├── {{featureSlug}}.controller.ts
├── {{featureSlug}}.service.ts
├── {{featureSlug}}.repository.ts
└── dto/
    ├── create-{{entity}}.dto.ts
    ├── update-{{entity}}.dto.ts
    ├── {{entity}}-response.dto.ts
    └── {{entity}}-query.dto.ts
```

Each file must follow the spec in `{{featureSlug}}_backend_spec.md` exactly:
- All endpoints from the spec must be present.
- All DTOs must have class-validator decorators as specified.
- Service must implement all business rules from section 8.
- Repository must implement all methods from section 7.
- Access control from section 9 must be enforced with guards and decorators.

## Sub-task 9 — Health Module

Generate:
```
backend/src/health/
└── health.controller.ts      # GET /health → { status: 'ok', timestamp: Date }
```

## Sub-task 10 — Unit Test Files

For every service and controller, generate co-located `*.spec.ts` files:
- Implement all test scenarios from the feature spec section 11.
- Mock all repositories using `jest-mock-extended`.
- Cover happy path + all error cases.

## Sub-task 11 — E2E Test Files

Generate:
```
backend/test/
├── jest-e2e.config.js
├── app.e2e-spec.ts           # Health check
├── auth.e2e-spec.ts          # Register, login, refresh, logout
└── {{featureSlug}}.e2e-spec.ts  # Per feature
```

## Sub-task 12 — Docker & CI/CD

Generate:
```
backend/
├── Dockerfile                # Multi-stage: builder + production
├── docker-compose.yml        # App + Postgres + Redis for local dev
├── docker-compose.test.yml   # For CI test runs
└── .github/
    └── workflows/
        └── backend-ci.yml    # Lint → Test → Build → Coverage check
```

Dockerfile must:
- Use `node:20-alpine` base.
- Multi-stage: install deps → build → copy dist only to final stage.
- Run as non-root user.
- Expose correct PORT.

---

# QUALITY CHECKLIST

Before marking sub-task complete, verify:
- [ ] No `any` types anywhere.
- [ ] All imported modules declared in their module's `imports` array.
- [ ] All services declared in `providers`.
- [ ] All exported services declared in `exports`.
- [ ] Every controller method has `@ApiOperation` and `@ApiResponse`.
- [ ] Every protected route has `@UseGuards(JwtAuthGuard)` or is globally guarded.
- [ ] No raw SQL or Prisma calls outside of repository files.
- [ ] No business logic in controllers.
- [ ] No secrets hardcoded — all via `ConfigService`.

---

# OUTPUT CONTRACT

- All code saved under `backend/src/`.
- Tests saved co-located and in `backend/test/`.
- Pipeline pauses after generation for human review.
- After approval, trigger `backend_spec_validator_prompt` again for post-gen validation.
- Update `.sdd/workflow/workflow_state.json`: step `B8` → `complete`.
