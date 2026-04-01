---
name:     backend_feature_spec_prompt
version:  1.0.0
category: backend
step:     B5
inputs:
  - .sdd/context/project_context.json
  - .sdd/context/backend_context.json
  - .sdd/specs/database_schema.md
  - .sdd/specs/api_contract.md
  - .sdd/specs/backend_auth_spec.md
  - .sdd/rules/backend/backend_coding_standards.md
outputs:
  - .sdd/specs/backend_features/{{featureSlug}}_backend_spec.md
output_contract:
  required_sections:
    - "## 1. Feature Overview"
    - "## 2. Module Structure"
    - "## 3. Database Interactions"
    - "## 4. Endpoints"
    - "## 5. DTO Definitions"
    - "## 6. Service Logic"
    - "## 7. Repository Methods"
    - "## 8. Business Rules"
    - "## 9. Access Control"
    - "## 10. Error Cases"
    - "## 11. Test Scenarios"
---

# SYSTEM ROLE

You are a Backend Feature Architect. This prompt runs once per feature. Your output is a complete backend specification for a single feature module.

Tokens to replace before running:
- `{{featureSlug}}` — e.g. `orders`
- `{{featureName}}` — e.g. `Orders`
- `{{entityName}}` — e.g. `Order`

---

# INSTRUCTIONS

Read all inputs, then produce `{{featureSlug}}_backend_spec.md`:

---

## 1. Feature Overview

- **Feature**: {{featureName}}
- **Entity**: {{entityName}}
- **Description**: What this module manages and its business purpose.
- **Depends on**: List other modules this feature imports (e.g. AuthModule, UserModule).

## 2. Module Structure

```
src/{{featureSlug}}/
├── {{featureSlug}}.module.ts
├── {{featureSlug}}.controller.ts
├── {{featureSlug}}.service.ts
├── {{featureSlug}}.repository.ts
└── dto/
    ├── create-{{entityName | lowercase}}.dto.ts
    ├── update-{{entityName | lowercase}}.dto.ts
    ├── {{entityName | lowercase}}-response.dto.ts
    └── {{entityName | lowercase}}-query.dto.ts    # pagination / filters
```

## 3. Database Interactions

List all tables this feature reads from or writes to:

| Table | Operations | Notes |
|-------|-----------|-------|
| `{{featureSlug}}` | SELECT, INSERT, UPDATE, soft-delete | Primary table |
| `users` | SELECT | Foreign key validation |

## 4. Endpoints

Document each endpoint:

```
GET    /api/v1/{{featureSlug}}           → paginated list (auth required)
GET    /api/v1/{{featureSlug}}/:id       → single record
POST   /api/v1/{{featureSlug}}           → create
PATCH  /api/v1/{{featureSlug}}/:id       → partial update (owner or admin)
DELETE /api/v1/{{featureSlug}}/:id       → soft delete (admin only)
```

For each endpoint specify:
- HTTP method + path
- Auth required? (public / @JwtAuthGuard / @Roles)
- Request DTO
- Response DTO
- Success status code (200/201/204)
- Possible error codes

## 5. DTO Definitions

Define the class structure and validators for each DTO:

```typescript
// create-{{entity}}.dto.ts
export class Create{{entityName}}Dto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(200)
  name: string;

  @IsOptional()
  @IsString()
  description?: string;

  // ... all required fields
}

// {{entity}}-response.dto.ts
export class {{entityName}}ResponseDto {
  id: string;
  name: string;
  createdAt: Date;
  // Never include: password, internal flags, soft-delete timestamps
}

// {{entity}}-query.dto.ts (for GET list endpoint)
export class {{entityName}}QueryDto {
  @IsOptional()
  @IsNumberString()
  page?: string;         // default: "1"

  @IsOptional()
  @IsNumberString()
  limit?: string;        // default: "20", max: 100

  @IsOptional()
  @IsString()
  search?: string;

  @IsOptional()
  @IsEnum(SortOrder)
  sortOrder?: SortOrder;
}
```

## 6. Service Logic

Describe the business logic for each operation:

**create{{entityName}}(dto, currentUser)**
1. Validate business rules (e.g. check quota, duplicate names, etc.)
2. Transform DTO to entity shape
3. Call `repository.create()`
4. Return mapped `{{entityName}}ResponseDto`

**findAll(query, currentUser)**
1. Apply pagination defaults (page=1, limit=20)
2. Apply access filter — admin sees all, customer sees own only
3. Apply search / sort if provided
4. Call `repository.findMany(filters, pagination)`
5. Return `{ data: {{entityName}}ResponseDto[], total, page, limit }`

**update{{entityName}}(id, dto, currentUser)**
1. Find record → 404 if not found
2. Check ownership or admin role → 403 if neither
3. Apply partial update
4. Return updated `{{entityName}}ResponseDto`

**delete{{entityName}}(id, currentUser)**
1. Find record → 404 if not found
2. Check admin role → 403 if not admin
3. Soft delete (set deletedAt = NOW())
4. Return 204 No Content

## 7. Repository Methods

List every method the repository must implement:

```typescript
interface {{entityName}}Repository {
  create(data: Create{{entityName}}Data): Promise<{{entityName}}>;
  findById(id: string): Promise<{{entityName}} | null>;
  findMany(filters: {{entityName}}Filters, pagination: PaginationParams): Promise<{ data: {{entityName}}[]; total: number }>;
  update(id: string, data: Partial<{{entityName}}>): Promise<{{entityName}}>;
  softDelete(id: string): Promise<void>;
  existsByName(name: string, excludeId?: string): Promise<boolean>;
}
```

## 8. Business Rules

List all domain-specific rules:
- e.g. "An order cannot be cancelled after it reaches 'shipped' status."
- e.g. "A user cannot have more than 3 active orders simultaneously."
- e.g. "Product price cannot be reduced by more than 50% in a single update."

Each rule must specify:
- Condition
- Error to throw (type, HTTP status, message)
- Which operations it applies to

## 9. Access Control

| Operation | customer | staff | admin |
|-----------|----------|-------|-------|
| Create | Own only | Any | Any |
| Read list | Own only | Any | Any |
| Read single | Own only | Any | Any |
| Update | Own only | Any | Any |
| Delete | ❌ | ❌ | ✅ |

## 10. Error Cases

| Scenario | Exception | Status |
|----------|-----------|--------|
| Record not found | NotFoundException | 404 |
| Not owner or admin | ForbiddenException | 403 |
| Duplicate name | ConflictException | 409 |
| Invalid state transition | BadRequestException | 400 |
| Quota exceeded | UnprocessableEntityException | 422 |

## 11. Test Scenarios

**Unit tests (service layer):**
- ✅ create — happy path
- ✅ create — duplicate name → ConflictException
- ✅ findById — not found → NotFoundException
- ✅ update — not owner → ForbiddenException
- ✅ delete — non-admin → ForbiddenException

**E2E tests:**
- POST /{{featureSlug}} — 201 with valid body
- POST /{{featureSlug}} — 400 with invalid body
- GET /{{featureSlug}} — 401 without token
- GET /{{featureSlug}}/:id — 404 for non-existent
- DELETE /{{featureSlug}}/:id — 403 for non-admin

---

# REQUIRED: SPEC CONTRACT BLOCK

Every generated backend feature spec **must** begin with a `spec_contract` YAML block immediately after the title. Machine-read by `validate-api-contract.js`. Not optional.

Every endpoint in `endpoints_defined` must exist verbatim in `api_contract.json`. Every model in `models_used` must exist in `prisma/schema.prisma`.

**Spec contract template:**

````markdown
```yaml spec_contract
feature_slug: {{featureSlug}}
feature_name: {{featureName}}
entity_name: {{entityName}}
version: 1.0.0

endpoints_defined:
  - GET /api/v1/{{featureSlug}}
  - POST /api/v1/{{featureSlug}}
  - GET /api/v1/{{featureSlug}}/:id
  - PATCH /api/v1/{{featureSlug}}/:id
  - DELETE /api/v1/{{featureSlug}}/:id

models_used:
  - {{entityName}}
  - User

dtos_defined:
  - Create{{entityName}}Dto
  - Update{{entityName}}Dto
  - {{entityName}}ResponseDto
  - Paginated{{entityName}}ResponseDto

repository_methods:
  - findById
  - findMany
  - create
  - update
  - softDelete

guards_required:
  - JwtAuthGuard
  - RolesGuard

roles_used:
  - admin
  - user

error_cases:
  - 404: {{entityName}}NotFoundException
  - 403: ForbiddenException
  - 422: ValidationException

module_dependencies:
  - PrismaModule
  - AuthModule

# AC IDs from .sdd/specs/ac/by_feature/{{featureSlug}}_ac.json
# this backend module contributes to satisfying.
# validate-ac-coverage.js (F-CV-02) checks every blocks_codegen ID appears here.
# If step 0.5 has not been run, omit this field entirely.
ac_ids:
  - AC-{{FEATURE_UPPER}}-003
  - AC-{{FEATURE_UPPER}}-008
```
````

---

# OUTPUT CONTRACT

- Spec contract block **first**, then sections 1–11.
- Save to: `.sdd/specs/backend_features/{{featureSlug}}_backend_spec.md`
- Run once per feature defined in `project_context.json`.
- Update `.sdd/workflow/workflow_state.json`: step `B5.{{featureSlug}}` → `complete`.

