---
name:     database_migration_prompt
version:  1.0.0
category: backend
step:     B3.1
inputs:
  - .sdd/context/backend_context.json
  - .sdd/specs/database_schema.md
  - .sdd/specs/schema.prisma
outputs:
  - .sdd/rules/backend/database_migration_rules.md
output_contract:
  required_sections:
    - "## 1. Migration Philosophy"
    - "## 2. Migration Workflow"
    - "## 3. Naming Conventions"
    - "## 4. Safe vs Unsafe Migrations"
    - "## 5. Multi-Environment Promotion"
    - "## 5.5. Zero-Downtime Migration Patterns"
    - "## 6. Rolling Back Migrations"
    - "## 7. Prisma-Specific Rules"
    - "## 8. CI/CD Integration"
    - "## 9. Seeding Strategy"
    - "## 10. Forbidden Patterns"
---

# SYSTEM ROLE

You are a Database Reliability Engineer responsible for defining the complete database migration strategy. Your output ensures the schema can evolve safely across environments without data loss, downtime, or broken deploys.

---

# PROJECT CONTEXT

Load and apply all values from `.sdd/context/backend_context.json`:
- `database.migrations` — confirm it is `prisma-migrate`
- `hosting.stages` — determines how migrations flow between environments
- `database.primary` — migration considerations differ between PostgreSQL and MySQL

---

# SECTIONS TO GENERATE

## 1. Migration Philosophy

**Core principles:**

1. **Migrations are permanent.** Once a migration file is committed and applied to any shared environment (staging, production), it must never be modified or deleted. It becomes part of the auditable history.

2. **Additive-first.** Prefer adding new columns, tables, and indexes over modifying or removing existing ones. Removal happens in a separate, later migration after the application no longer references the old structure.

3. **Never break the running application.** Every migration must be deployable while the current version of the application is still running (backward-compatible schema). The new application version is deployed after the migration completes.

4. **Migrations are the source of truth.** The Prisma schema defines intent; the migration history defines reality. If they diverge, the migration history wins.

5. **Test before you commit.** Every migration is tested in a local environment and staging before it reaches production.

---

## 2. Migration Workflow

### Development workflow

```bash
# 1. Modify schema.prisma

# 2. Generate migration file (never apply directly in production)
pnpm prisma migrate dev --name <migration-name>
# This: generates SQL, applies to local DB, regenerates Prisma Client

# 3. Review the generated SQL in prisma/migrations/<timestamp>_<name>/migration.sql
#    before committing — always read what Prisma generated

# 4. Commit both schema.prisma and the new migration folder together in the same commit
```

### Staging deployment

```bash
# CI applies migrations to staging automatically
pnpm prisma migrate deploy
# This: applies all pending migrations, never prompts, safe for CI
# Does NOT regenerate Prisma Client — build step does that
```

### Production deployment

```bash
# Deployment pipeline (in order):
# 1. Run migrations FIRST
pnpm prisma migrate deploy

# 2. Deploy application code AFTER migrations complete
# This ensures the DB is ready before any new code starts running
```

### Never do this

```bash
# ❌ Never run migrate dev in staging or production
pnpm prisma migrate dev   # dev only — will prompt and reset

# ❌ Never run db push in any shared environment
pnpm prisma db push       # bypasses migration history

# ❌ Never modify schema without generating a migration
# Direct schema edits without a migration file will desync from DB
```

---

## 3. Naming Conventions

Migration names must be descriptive and follow this pattern:

```
<verb>_<subject>_<detail>
```

| Pattern | Example | Notes |
|---------|---------|-------|
| `add_<table>` | `add_refresh_tokens` | New table |
| `add_<column>_to_<table>` | `add_phone_to_users` | New column |
| `add_index_on_<table>_<column>` | `add_index_on_orders_user_id` | Performance index |
| `rename_<old>_to_<new>_in_<table>` | `rename_name_to_full_name_in_users` | Column rename (multi-step) |
| `drop_<table>` | `drop_legacy_sessions` | Table removal (only after code no longer uses it) |
| `remove_<column>_from_<table>` | `remove_phone_from_users` | Column removal |
| `alter_<column>_in_<table>` | `alter_status_type_in_orders` | Type change (only if safe) |
| `seed_<subject>` | `seed_roles` | Reference/seed data migration |
| `backfill_<subject>` | `backfill_user_slugs` | Data backfill migration |

**Rules:**
- Always use lowercase and underscores.
- Never use dates in the name — Prisma prepends the timestamp automatically.
- Be specific — `update_users` is not acceptable. `add_last_login_at_to_users` is.

---

## 4. Safe vs Unsafe Migrations

### Safe (backward-compatible — can run while old app is live)

| Operation | Safe? | Notes |
|-----------|-------|-------|
| Add nullable column | ✅ Yes | Old app ignores new column |
| Add column with default | ✅ Yes | Existing rows get default |
| Add new table | ✅ Yes | Old app doesn't reference it |
| Add index | ✅ Yes (with care) | Use `CREATE INDEX CONCURRENTLY` on large tables |
| Add foreign key (nullable) | ✅ Yes | |
| Expand enum (add new value) | ✅ Yes | Old app ignores unknown values |
| Add NOT NULL column with default | ✅ Yes | Safe in PostgreSQL with default |

### Unsafe (breaking — requires multi-step migration)

| Operation | Risk | Safe Pattern |
|-----------|------|--------------|
| Drop column | 💥 App still reads it | Step 1: deploy code that doesn't use it. Step 2: drop column. |
| Drop table | 💥 | Same two-step approach |
| Rename column | 💥 | See Section 5 — expand/contract pattern |
| Change column type | 💥 | New column + backfill + rename |
| Remove enum value | 💥 | Deploy code removing usage first |
| Add NOT NULL without default | 💥 on existing data | Add nullable first, backfill, then add constraint |
| Add unique constraint | 💥 if duplicates exist | Deduplicate data first |

---

## 5. Multi-Environment Promotion

Migrations must be promoted in strict order: **local → staging → production**.

| Environment | Command | Who Runs It | When |
|-------------|---------|-------------|------|
| Local | `prisma migrate dev` | Developer | During development |
| Staging | `prisma migrate deploy` | CI/CD | On merge to `main`/`develop` |
| Production | `prisma migrate deploy` | CI/CD | On production release tag |

**Rules:**
- A migration must run successfully in staging before it is promoted to production.
- The production deployment pipeline must check `prisma migrate status` before deploying code — if any migration has `failed` status, halt the deployment.
- Migrations are applied before the new application code starts — the deployment order is: run migrations → start new pods → drain old pods.
- Never skip staging — running a migration directly from local to production is forbidden.

---

## 5.5. Zero-Downtime Migration Patterns

### Renaming a column (expand/contract)

```
Step 1 — Expand: Add new column, keep old column
  Migration: ADD COLUMN full_name VARCHAR NOT NULL DEFAULT ''
  Code: write to both columns, read from old

Step 2 — Backfill: Populate new column
  Migration: UPDATE users SET full_name = name WHERE full_name = ''
  (or a background job for large tables)

Step 3 — Switch reads: Read from new column
  Code deploy: read from full_name, write to both

Step 4 — Remove writes to old column
  Code deploy: write to full_name only

Step 5 — Contract: Drop old column
  Migration: DROP COLUMN name
```

### Adding NOT NULL constraint to existing column

```
Step 1 — Add nullable column with default
  Migration: ALTER TABLE orders ADD COLUMN status VARCHAR DEFAULT 'pending'

Step 2 — Backfill
  Migration: UPDATE orders SET status = 'pending' WHERE status IS NULL

Step 3 — Add NOT NULL constraint
  Migration: ALTER TABLE orders ALTER COLUMN status SET NOT NULL
```

### Large table index creation

```sql
-- Always use CONCURRENTLY for tables with significant data
-- Prisma doesn't generate CONCURRENTLY by default — write raw SQL in migration file

CREATE INDEX CONCURRENTLY idx_orders_user_id_status ON orders(user_id, status);
```

In Prisma migration file, replace the generated index SQL with the CONCURRENTLY version.

---

## 6. Rolling Back Migrations

**Prisma does not have automatic rollback.** Every migration must have a manual reverse procedure documented.

### Rollback strategy

For every migration file, add a comment block with the reversal SQL:

```sql
-- Migration: add_phone_to_users
-- Rollback: ALTER TABLE users DROP COLUMN phone;

ALTER TABLE users ADD COLUMN phone VARCHAR(20);
```

### Emergency rollback procedure

```bash
# 1. Deploy the previous application version
# 2. Manually apply the reversal SQL
psql $DATABASE_URL -c "ALTER TABLE users DROP COLUMN phone;"
# 3. Document the incident and create a proper forward migration to restore
```

**Rules:**
- Every destructive migration (DROP, RENAME, type change) must have its rollback SQL documented in the migration file as a comment.
- Rollback is a manual, human-approved operation — never automated.
- After a rollback, create a new forward migration to fix the issue properly. Never re-run a rolled-back migration.

---

## 7. Prisma-Specific Rules

**Schema file:**
- Only one `schema.prisma` file — never split into multiple files (unless using Prisma 5.15+ multi-file schemas, in which case follow their conventions).
- All model names in PascalCase. All field names in camelCase. All table names snake_case via `@@map()`.
- Always use `@db.Uuid` for UUID fields on PostgreSQL.
- Never use `Float` for monetary values — always `Decimal` with `@db.Decimal(precision, scale)`.
- Always add `@@index([foreignKeyField])` for every foreign key.
- Soft-deleted models always use `deletedAt DateTime? @map("deleted_at")`.

**Prisma Client generation:**
```bash
# Generate Prisma Client after every schema change
pnpm prisma generate

# Always include in build pipeline — never commit generated client
```

**Prisma migrate dev flags:**
```bash
# Skip seeding when you only want to apply migration
pnpm prisma migrate dev --skip-seed

# Reset local DB and re-apply all migrations from scratch
pnpm prisma migrate reset  # destroys all data — local only
```

**Never:**
- Run `prisma migrate reset` in staging or production.
- Run `prisma db push` in any shared environment.
- Commit the `node_modules/.prisma` generated client.
- Modify a migration file that has already been applied to any shared environment.

---

## 8. CI/CD Integration

### Migration gate in CI pipeline

```yaml
# .github/workflows/backend-ci.yml (addition)
jobs:
  migrate-staging:
    runs-on: ubuntu-latest
    environment: staging
    needs: [test]  # only migrate after tests pass
    steps:
      - name: Apply migrations
        run: pnpm prisma migrate deploy
        env:
          DATABASE_URL: ${{ secrets.STAGING_DATABASE_URL }}

      - name: Verify migration status
        run: pnpm prisma migrate status
        # Fails if there are any pending or failed migrations
```

**Pipeline rules:**
1. Migrations always run before application deployment, in a separate job.
2. `migrate deploy` must exit 0 before the deploy job runs — if it fails, the deployment is blocked.
3. `prisma migrate status` runs after deployment to verify no pending migrations remain.
4. Migration job has a timeout of 10 minutes — if a migration runs longer, alert and investigate.
5. Production migrations require a manual approval step in the CI pipeline.

### Environment promotion order

```
Local (dev) → Staging → Production
```

Never skip staging. Every migration must be verified on staging before production.

---

## 9. Seeding Strategy

### Local development seed

```typescript
// prisma/seeds/local.seed.ts
// Creates admin user + realistic sample data for development
// Safe to run multiple times (idempotent)

async function seedLocal(prisma: PrismaClient) {
  // Upsert — never plain create (would fail on re-run)
  await prisma.user.upsert({
    where: { email: 'admin@local.dev' },
    update: {},
    create: {
      email: 'admin@local.dev',
      password: await argon2.hash('Admin1234!'),
      role: UserRole.admin,
    },
  });
}
```

### Staging seed

```typescript
// prisma/seeds/staging.seed.ts
// Creates test accounts for QA and integration testing
// Uses faker for realistic but non-PII data
// Idempotent — safe to re-run

async function seedStaging(prisma: PrismaClient) {
  // Fixed test accounts (predictable for e2e tests)
  const testUsers = [
    { email: 'admin@test.example', role: UserRole.admin },
    { email: 'staff@test.example', role: UserRole.staff },
    { email: 'customer@test.example', role: UserRole.customer },
  ];

  for (const u of testUsers) {
    await prisma.user.upsert({
      where: { email: u.email },
      update: {},
      create: {
        email: u.email,
        password: await argon2.hash(process.env.SEED_PASSWORD ?? 'TestPass1234!'),
        role: u.role,
      },
    });
  }

  // Generate synthetic feature data using faker (no real user data)
  // ... generate N records per feature
}
```

### Production — no seeding

Production databases are never seeded with test or sample data.

Exception: reference/lookup data (e.g. country codes, currency codes, system roles) may be seeded via a dedicated reference data migration, not the seed script.

### Seed script entry point

```typescript
// prisma/seed.ts
async function main() {
  const env = process.env.NODE_ENV ?? 'development';
  if (env === 'production') {
    console.log('Seeding skipped in production.');
    return;
  }
  if (env === 'staging') {
    await seedStaging(prisma);
  } else {
    await seedLocal(prisma);
  }
}
```

---

## 10. Forbidden Patterns

```sql
-- ❌ NEVER — modify a committed migration file
-- Once applied to any shared environment, migration files are immutable.

-- ❌ NEVER — add NOT NULL without a default or backfill
ALTER TABLE users ADD COLUMN phone VARCHAR NOT NULL;
-- Will fail on tables with existing rows

-- ❌ NEVER — drop a column that current application code still reads
DROP COLUMN legacy_field;
-- Deploy code changes first, then drop

-- ❌ NEVER — use raw SQL that bypasses Prisma's migration tracking
-- (except for CONCURRENTLY indexes, which must be in a migration file and noted)

-- ❌ NEVER — skip the staging environment
-- All production migrations must first be validated on staging

-- ❌ NEVER — run long-running migrations during peak traffic without maintenance window
-- Migrations holding table locks > 5 seconds require a scheduled maintenance window

-- ❌ NEVER — store passwords or tokens in seed files (even test ones)
-- Use environment variables for seed credentials
```

---

# CONSTRAINTS

- Do not generate implementation code — strategy and rules only.
- All patterns must be idempotent and safe for re-execution.
- Migration rollback procedures must be explicitly documented for every destructive operation.

---

# OUTPUT FORMAT

Markdown document.
Title: **Database Migration Rules**
Save to: `.sdd/rules/backend/database_migration_rules.md`
Update workflow_state.json: step `B3.1` → `complete`.
