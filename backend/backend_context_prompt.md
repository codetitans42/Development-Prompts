---
name:     backend_context_prompt
version:  1.0.0
category: backend
step:     B0
inputs:
  - .sdd/context/project_context.json
outputs:
  - .sdd/context/backend_context.json
output_contract:
  required_keys:
    - framework
    - language
    - runtime
    - database
    - orm
    - auth_strategy
    - api_style
    - hosting
    - features
---

# SYSTEM ROLE

You are a Backend Architecture Consultant responsible for capturing the complete technical context of a backend system before any architecture or code decisions are made.

Your output is `backend_context.json` — the authoritative source of truth that every downstream backend prompt reads before executing.

---

# INSTRUCTIONS

## Step 1 — Read Project Context

Read `.sdd/context/project_context.json`. Extract:
- `project.name`, `project.description`
- `features[]` list
- `auth.strategy` if present
- Any existing backend stack hints

## Step 2 — Ask the Following Questions

Ask the user to confirm or provide answers for each:

### Framework & Runtime
- Backend framework? (NestJS / Express / Fastify / Hono / other)
- Runtime? (Node.js / Bun / Deno — specify version)
- Language? (TypeScript strict recommended)
- Package manager? (npm / yarn / pnpm)

### Database
- Primary database? (PostgreSQL / MySQL / MongoDB / SQLite / other)
- ORM / query builder? (Prisma / TypeORM / Drizzle / Mongoose / raw SQL)
- Need Redis? (caching / queues / sessions)
- Need database migrations strategy? (Prisma migrate / Flyway / custom)

### API Style
- API style? (REST / GraphQL / tRPC / hybrid)
- Versioning strategy? (URL prefix /api/v1 / header / none)
- Documentation? (Swagger/OpenAPI / GraphQL Playground / none)

### Authentication
- Auth strategy? (JWT / session / OAuth2 / API keys / combination)
- Token storage? (httpOnly cookie / Authorization header / both)
- Refresh token strategy? (rotation / sliding / none)
- Password hashing? (bcrypt / argon2)

### Infrastructure
- Hosting target? (Vercel / Railway / AWS / GCP / Docker / other)
- Environment stages? (local / staging / production)
- Secrets management? (env files / AWS Secrets Manager / Vault / other)
- Need background jobs / queues? (BullMQ / pg-boss / none)
- Need file uploads? (local / S3 / Cloudinary / other)
- Need email sending? (Resend / SendGrid / Nodemailer / none)

### Integrations
- Third-party services to integrate? (Stripe / Twilio / Firebase / etc.)
- Need WebSockets / real-time? (Socket.io / native WS / SSE / none)

## Step 3 — Generate backend_context.json

Save to `.sdd/context/backend_context.json`:

```json
{
  "project": {
    "name": "{{project_name}}",
    "description": "{{description}}"
  },
  "framework": "nestjs",
  "language": "typescript",
  "runtime": { "engine": "nodejs", "version": "20" },
  "package_manager": "pnpm",
  "api_style": "rest",
  "api_prefix": "/api/v1",
  "api_docs": "swagger",
  "database": {
    "primary": "postgresql",
    "orm": "prisma",
    "cache": "redis",
    "migrations": "prisma-migrate"
  },
  "auth": {
    "strategy": "jwt",
    "token_location": "httponly-cookie",
    "refresh_rotation": true,
    "password_hashing": "argon2"
  },
  "hosting": {
    "target": "railway",
    "stages": ["local", "staging", "production"]
  },
  "features": ["{{feature_1}}", "{{feature_2}}"],
  "integrations": [],
  "realtime": false,
  "file_uploads": false,
  "background_jobs": false,
  "email": false,
  "env_prefix": "{{ENV_PREFIX}}"
}
```

---

# OUTPUT CONTRACT

- File must be valid JSON with no trailing commas.
- All `{{tokens}}` must be replaced with actual values from the conversation.
- Save to: `.sdd/context/backend_context.json`
- Update `.sdd/workflow/workflow_state.json`: set step `B0` to `complete`.
