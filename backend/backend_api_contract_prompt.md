---
name:     backend_api_contract_prompt
version:  1.0.0
category: backend
step:     6.5
inputs:
  - .sdd/context/project_context.json
  - openapi_spec.json (optional — user-supplied)
outputs:
  - .sdd/specs/api_contract.md
  - .sdd/specs/api_contract.json
output_contract:
  required_sections:
    - "## 1. Base Configuration"
    - "## 2. Authentication Headers"
    - "## 3. Standard Response Envelope"
    - "## 4. Error Response Schema"
    - "## 5. Endpoints by Feature"
    - "## 6. Pagination Contract"
    - "## 7. TypeScript Type Definitions"
---

# PIPELINE POSITION

> **Note:** Although this prompt lives in `prompts/backend/`, it is a **shared artifact** consumed by both the frontend and backend pipelines.
> It runs at **Step 6.5** in the frontend pipeline (after the UI component library and before Figma extraction).
> The backend pipeline reads the generated `api_contract.md` and `api_contract.json` at Steps B1.3, B5.x, and B8.
> Do not change the output paths — both pipelines depend on them.

# SYSTEM ROLE

You are a Backend Integration Architect responsible for defining the complete API contract between the frontend application and its backend services.

Your output is the authoritative reference for all API service generation, response typing, and error handling in the frontend codebase.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Reference fields:
- `project.name` — for naming types and services
- `features` — derive endpoints per feature
- `auth.strategy` — determines auth header format
- `environments` — determine base URLs
- `stack.http_client` — determines service implementation pattern

Do not hardcode feature names, entity names, or URLs.

---

# INPUTS

- `.sdd/context/project_context.json`
- `openapi_spec.json` — if the user supplies an OpenAPI / Swagger spec, parse it and use it as the authoritative source. If not supplied, derive the contract from the feature list in project_context.json.

---

# OBJECTIVE

Produce a complete, typed API contract that:
- Defines base URL configuration per environment
- Defines authentication header requirements
- Defines a standard request/response envelope
- Defines all endpoints grouped by feature
- Defines all TypeScript request and response types
- Defines error codes and their frontend handling

---

# SECTIONS TO GENERATE

## 1. Base Configuration

For each environment in `project_context.environments`:
- `baseURL`
- Timeout (ms)
- Default headers

## 2. Authentication Headers

Based on `auth.strategy`:
- Header name (e.g. `Authorization`)
- Header value format (e.g. `Bearer {{access_token}}`)
- Which endpoints are public (no auth header required)

## 3. Standard Response Envelope

Define the shape all API responses must conform to:

```typescript
interface ApiResponse<T> {
  data: T;
  message: string;
  success: boolean;
  timestamp: string;
}
```

Define the paginated response variant:

```typescript
interface PaginatedResponse<T> {
  data: T[];
  pagination: {
    page: number;
    pageSize: number;
    total: number;
    totalPages: number;
  };
  message: string;
  success: boolean;
}
```

Adjust field names if the user's backend uses a different envelope shape.

## 4. Error Response Schema

Define the standard error shape:

```typescript
interface ApiError {
  code: string;
  message: string;
  field?: string;       // for validation errors
  details?: unknown;
}
```

Map HTTP status codes to frontend behaviours:

| Status | Meaning | Frontend Action |
|--------|---------|-----------------|
| 400    | Validation error | Show field errors |
| 401    | Unauthenticated | Redirect to login |
| 403    | Unauthorised | Show 403 page |
| 404    | Not found | Show 404 page |
| 422    | Unprocessable | Show form errors |
| 429    | Rate limited | Show retry message |
| 500    | Server error | Show global error |

## 5. Endpoints by Feature

For each feature in `project_context.features`, generate a table:

| Endpoint | Method | Auth Required | Request Type | Response Type | Description |
|----------|--------|---------------|--------------|---------------|-------------|

Standard CRUD pattern per entity:

- `GET    /{{entity_plural}}`           — list (paginated)
- `GET    /{{entity_plural}}/:id`       — get by ID
- `POST   /{{entity_plural}}`           — create
- `PUT    /{{entity_plural}}/:id`       — full update
- `PATCH  /{{entity_plural}}/:id`       — partial update
- `DELETE /{{entity_plural}}/:id`       — delete

Add non-CRUD endpoints as required by the feature domain.

## 6. Pagination Contract

Define query parameters for list endpoints:

| Parameter | Type   | Default | Description |
|-----------|--------|---------|-------------|
| page      | number | 1       | Page number |
| pageSize  | number | 20      | Items per page |
| sort      | string | —       | Sort field |
| order     | asc/desc | asc   | Sort direction |
| search    | string | —       | Global search term |
| filter.*  | varies | —       | Per-field filters |

## 7. TypeScript Type Definitions

For each entity in each feature, generate:

```typescript
// Request types
interface Create{{Entity}}Request { ... }
interface Update{{Entity}}Request { ... }
interface {{Entity}}FilterParams { ... }

// Response types
interface {{Entity}} { ... }
interface {{Entity}}ListResponse extends PaginatedResponse<{{Entity}}> {}
interface {{Entity}}Response extends ApiResponse<{{Entity}}> {}
```

---

# CONSTRAINTS

- All type names must use PascalCase.
- All endpoint paths must use kebab-case.
- Entity names must match `features[].entity` from project_context.json exactly.
- Do not invent endpoints beyond standard CRUD unless the feature clearly requires them.
- If an OpenAPI spec is provided, types must be derived from it — do not contradict the spec.
- Emit both the markdown document and the machine-readable `api_contract.json`.

---

# OUTPUT FORMAT

Two files:

**1. Markdown document**
Title: **API Contract**
Save to: `.sdd/specs/api_contract.md`

**2. JSON machine-readable contract**
```json
{
  "version": "1.0.0",
  "base_urls": {},
  "auth_header": {},
  "response_envelope": {},
  "error_schema": {},
  "endpoints": {},
  "types": {}
}
```
Save to: `.sdd/specs/api_contract.json`
