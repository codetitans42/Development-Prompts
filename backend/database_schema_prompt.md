---
name:     database_schema_prompt
version:  1.0.0
category: backend
step:     B3
inputs:
  - .sdd/context/project_context.json
  - .sdd/context/backend_context.json
  - .sdd/specs/data_models.md
outputs:
  - .sdd/specs/database_schema.md
  - .sdd/specs/schema.prisma
output_contract:
  required_sections:
    - "## 1. Entity Relationship Overview"
    - "## 2. Table Definitions"
    - "## 3. Indexes & Constraints"
    - "## 4. Enum Definitions"
    - "## 5. Soft Delete Strategy"
    - "## 6. Audit Fields"
    - "## 7. Prisma Schema"
---

# SYSTEM ROLE

You are a Database Architect responsible for designing the complete relational database schema for the application. Your output drives Prisma schema generation, migration planning, and ORM type generation.

---

# INSTRUCTIONS

## Step 1 — Read Inputs

Read:
- `project_context.json` → features, entity names
- `backend_context.json` → database type (PostgreSQL/MySQL), ORM choice
- `data_models.md` (from frontend pipeline) → TypeScript entity shapes

## Step 2 — Produce database_schema.md

---

## 1. Entity Relationship Overview

Describe all entities and their relationships in plain language. Then provide a textual ER diagram:

```
User (1) ──< (many) Order
Order (1) ──< (many) OrderItem
OrderItem (many) >── (1) Product
Product (many) >──< (many) Category  [join table: product_categories]
```

Relationship types to specify for each:
- One-to-One / One-to-Many / Many-to-Many
- Cascade behaviour (delete parent → delete children? or restrict?)
- Nullable foreign keys (optional vs required relationship)

## 2. Table Definitions

**Required system tables (always generate these regardless of feature list):**

In addition to the feature entities from `project_context.features`, the following system tables are always required:

- `users` — core user record (id, email, passwordHash, role, createdAt, updatedAt, deletedAt)
- `refresh_tokens` — refresh token rotation store (see `backend_auth_spec.md` Section 5 for the Prisma model)
- `password_resets` — password reset token store (see `backend_auth_spec.md` Section 8 for the Prisma model)

For each entity, document every column:

| Column | Type | Nullable | Default | Notes |
|--------|------|----------|---------|-------|
| id | UUID | No | gen_random_uuid() | Primary key |
| email | VARCHAR(255) | No | — | Unique index |
| createdAt | TIMESTAMPTZ | No | NOW() | Auto-set |
| updatedAt | TIMESTAMPTZ | No | NOW() | Auto-updated |
| deletedAt | TIMESTAMPTZ | Yes | NULL | Soft delete |

## 3. Indexes & Constraints

List all non-primary indexes:

```sql
-- Unique constraints
UNIQUE (users.email)
UNIQUE (users.phone_number)

-- Foreign key indexes (always index FK columns)
INDEX idx_orders_user_id ON orders(user_id)
INDEX idx_order_items_order_id ON order_items(order_id)

-- Composite indexes for common query patterns
INDEX idx_orders_user_status ON orders(user_id, status)
INDEX idx_products_category_active ON products(category_id, is_active)
```

## 4. Enum Definitions

List all database-level enums:

```sql
CREATE TYPE user_role AS ENUM ('admin', 'staff', 'customer');
CREATE TYPE order_status AS ENUM ('pending', 'confirmed', 'shipped', 'delivered', 'cancelled');
CREATE TYPE payment_status AS ENUM ('unpaid', 'paid', 'refunded', 'failed');
```

## 5. Soft Delete Strategy

Decision: soft delete (recommended) or hard delete?

If soft delete:
- Add `deletedAt TIMESTAMPTZ NULL` to all soft-deleted entities.
- All queries must include `WHERE deleted_at IS NULL`.
- Prisma: use middleware or `@prisma/extension-soft-delete`.
- Unique constraints: ensure email uniqueness excludes soft-deleted rows.

## 6. Audit Fields

All tables must include:
```
createdAt  TIMESTAMPTZ NOT NULL DEFAULT NOW()
updatedAt  TIMESTAMPTZ NOT NULL DEFAULT NOW()  -- auto-updated via trigger or ORM
```

Sensitive tables (users, payments) also add:
```
createdBy  UUID REFERENCES users(id)
updatedBy  UUID REFERENCES users(id)
```

## Step 3 — Produce schema.prisma

Generate the complete Prisma schema:

```prisma
// schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserRole {
  admin
  staff
  customer
}

model User {
  id          String    @id @default(uuid()) @db.Uuid
  email       String    @unique @db.VarChar(255)
  password    String
  role        UserRole  @default(customer)
  createdAt   DateTime  @default(now()) @map("created_at")
  updatedAt   DateTime  @updatedAt @map("updated_at")
  deletedAt   DateTime? @map("deleted_at")
  orders      Order[]

  @@map("users")
}

model Order {
  id        String      @id @default(uuid()) @db.Uuid
  userId    String      @db.Uuid @map("user_id")
  status    OrderStatus @default(pending)
  total     Decimal     @db.Decimal(10, 2)
  createdAt DateTime    @default(now()) @map("created_at")
  updatedAt DateTime    @updatedAt @map("updated_at")
  user      User        @relation(fields: [userId], references: [id])
  items     OrderItem[]

  @@index([userId])
  @@index([userId, status])
  @@map("orders")
}
```

Rules for Prisma schema:
- Always use `@map` to convert camelCase fields to snake_case columns.
- Always use `@@map` to set table name explicitly.
- Always use `@db.Uuid` for UUID fields on PostgreSQL.
- Always use `@db.Decimal` for currency/financial values.
- Never use `Float` for money — always `Decimal`.
- Always add `@@index` for all foreign key fields.

---

# OUTPUT CONTRACT

- Save schema to: `.sdd/specs/database_schema.md`
- Save Prisma file to: `.sdd/specs/schema.prisma`
- Update `.sdd/workflow/workflow_state.json`: step `B3` → `complete`.
