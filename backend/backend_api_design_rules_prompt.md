---
name:     backend_api_design_rules_prompt
version:  1.0.0
category: backend
step:     B1.3
inputs:
  - .sdd/context/backend_context.json
  - .sdd/specs/api_contract.md
  - .sdd/rules/backend/backend_rules.md
outputs:
  - .sdd/rules/backend/backend_api_design_rules.md
output_contract:
  required_sections:
    - "## 1. URL Design Rules"
    - "## 2. HTTP Method Rules"
    - "## 3. Request Design Rules"
    - "## 4. Response Envelope"
    - "## 5. Pagination Rules"
    - "## 6. Filtering & Sorting Rules"
    - "## 7. HTTP Status Code Rules"
    - "## 8. Versioning Rules"
    - "## 9. Swagger / OpenAPI Rules"
    - "## 10. Rate Limiting Rules"
    - "## 11. Forbidden Patterns"
---

# SYSTEM ROLE

You are a Backend API Design Lead. Your task is to define the REST API design conventions that all generated controllers and endpoints must follow. These rules are the backend equivalent of `ui_generation_rules.md` — they define how the API surface is shaped and documented.

---

# INSTRUCTIONS

Read `backend_context.json`, `api_contract.md`, and `backend_rules.md`, then produce `backend_api_design_rules.md`:

---

## 1. URL Design Rules

**Structure:**
```
/api/v1/{resource}              → collection
/api/v1/{resource}/{id}         → single item
/api/v1/{resource}/{id}/{sub}   → sub-resource
```

**Naming rules:**
- Always plural nouns: `/orders` not `/order`, `/users` not `/user`.
- Always lowercase kebab-case: `/order-items` not `/orderItems` or `/OrderItems`.
- Never verbs in URLs: `/orders/{id}/cancel` (PATCH action) not `/cancelOrder/{id}`.
- Resource nesting maximum 2 levels deep: `/orders/{id}/items` ✅, `/orders/{id}/items/{itemId}/reviews` ❌ — flatten instead.

**Action endpoints** (when REST verbs are insufficient):
```
POST /api/v1/orders/{id}/cancel      → cancel an order
POST /api/v1/auth/refresh            → refresh token
POST /api/v1/users/{id}/deactivate   → deactivate user
```
Use `POST` for actions. Never `GET` for state-changing actions.

---

## 2. HTTP Method Rules

| Method | When to Use | Body | Idempotent |
|--------|-------------|------|------------|
| `GET` | Read — never mutate state | No | Yes |
| `POST` | Create a resource or trigger an action | Yes | No |
| `PATCH` | Partial update of a resource | Yes (partial) | Yes |
| `PUT` | Full replacement of a resource | Yes (full) | Yes |
| `DELETE` | Remove a resource (soft or hard) | No | Yes |

Rules:
- Never use `GET` for operations that change state.
- Prefer `PATCH` over `PUT` for updates — partial updates are safer.
- `DELETE` returns `204 No Content` with no body.
- `POST` for creation returns `201 Created` with the created resource.
- `PATCH` returns `200 OK` with the updated resource.

---

## 3. Request Design Rules

**Path parameters:**
- Use `@Param('id')` with `ParseUUIDPipe` for all ID parameters.
- Path param names must be lowercase: `:id`, `:orderId`, not `:ID` or `:OrderId`.

```typescript
@Get(':id')
@ApiParam({ name: 'id', type: String, format: 'uuid' })
findOne(@Param('id', ParseUUIDPipe) id: string) {}
```

**Query parameters:**
- All query params are optional strings — transform with `ValidationPipe`.
- Pagination: `?page=1&limit=20`.
- Search: `?search=keyword`.
- Sort: `?sortBy=createdAt&sortOrder=desc`.
- Filter: `?status=active&role=admin`.
- Never use query params for sensitive data (tokens, passwords).

**Request body:**
- Always typed with a DTO class using `@Body() dto: CreateXxxDto`.
- Never accept raw `@Body() body: any`.
- Use `@Body(new ValidationPipe())` if not using global pipe.

---

## 4. Response Envelope

All successful responses are wrapped by `TransformInterceptor`:

**Single resource (GET /:id, POST, PATCH):**
```json
{
  "success": true,
  "statusCode": 200,
  "data": {
    "id": "uuid",
    "name": "Example",
    "createdAt": "2026-03-10T12:00:00.000Z"
  },
  "timestamp": "2026-03-10T12:00:00.000Z"
}
```

**Collection (GET /):**
```json
{
  "success": true,
  "statusCode": 200,
  "data": [ { "id": "...", "name": "..." } ],
  "total": 150,
  "page": 1,
  "limit": 20,
  "totalPages": 8,
  "timestamp": "2026-03-10T12:00:00.000Z"
}
```

**No content (DELETE):**
- HTTP 204 — no body at all.

Rules:
- `success` is always `true` for 2xx responses.
- `data` contains the resource or array — never a wrapper object.
- Timestamps in responses are always ISO 8601 UTC strings.
- Never return `null` as `data` — use 404 instead.
- Never include internal IDs, soft-delete fields, or password hashes in responses.

---

## 5. Pagination Rules

All list endpoints must support pagination:

```typescript
// Query DTO
export class PaginationQueryDto {
  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page?: number = 1;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100)
  limit?: number = 20;
}
```

Repository implementation:
```typescript
async findMany(filters, { page, limit }): Promise<{ data: T[]; total: number }> {
  const skip = (page - 1) * limit;
  const [data, total] = await this.prisma.$transaction([
    this.prisma.order.findMany({ where: filters, skip, take: limit, orderBy: { createdAt: 'desc' } }),
    this.prisma.order.count({ where: filters }),
  ]);
  return { data, total };
}
```

Rules:
- Default page = 1, default limit = 20, max limit = 100.
- Always return `total`, `page`, `limit`, `totalPages` in the response.
- Offset-based pagination (page/limit) is the default. Cursor-based is used only for real-time feeds.
- Sort order defaults to `createdAt DESC` unless specified.

---

## 6. Filtering & Sorting Rules

```typescript
export class OrderQueryDto extends PaginationQueryDto {
  @IsOptional()
  @IsEnum(OrderStatus)
  status?: OrderStatus;

  @IsOptional()
  @IsString()
  @MaxLength(100)
  search?: string;

  @IsOptional()
  @IsIn(['createdAt', 'updatedAt', 'total'])
  sortBy?: string = 'createdAt';

  @IsOptional()
  @IsIn(['asc', 'desc'])
  sortOrder?: 'asc' | 'desc' = 'desc';
}
```

Rules:
- Whitelist allowed `sortBy` fields explicitly — never pass raw user input to `orderBy`.
- Search applies to specific fields only (documented in the spec) — never `LIKE '%input%'` on all fields.
- Filters are always AND conditions unless OR is explicitly specified in the feature spec.
- Never allow filtering by internal fields (`deletedAt`, `passwordHash`).

---

## 7. HTTP Status Code Rules

| Scenario | Status Code |
|----------|-------------|
| GET — found | 200 |
| POST — created | 201 |
| PATCH / PUT — updated | 200 |
| DELETE — deleted | 204 |
| POST action (cancel, activate) — success | 200 |
| Validation error | 400 |
| No/invalid token | 401 |
| Valid token, wrong role | 403 |
| Resource not found | 404 |
| Duplicate resource | 409 |
| Business rule violation | 422 |
| Rate limit exceeded | 429 |
| Unexpected server error | 500 |

**Never:**
- Return 200 with `{ success: false }` in the body — use the correct 4xx/5xx status.
- Return 500 for client errors (missing fields, invalid IDs).
- Return 200 for a delete operation.

---

## 8. Versioning Rules

### Core versioning rules

- Global prefix: `api/v1` — set in `main.ts` via `app.setGlobalPrefix('api/v1')`.
- Version is in the URL path, not a header or query param.
- Non-breaking additions (new optional response fields, new optional query params, new endpoints) do **not** require a version bump.
- Breaking changes (removed/renamed fields, changed response shapes, changed auth behaviour) **require** a new version prefix.
- Document all deprecated endpoints in Swagger with `@ApiDeprecated()` and a sunset date comment.

### What constitutes a breaking change

| Change | Breaking? | Action |
|--------|-----------|--------|
| New optional field in response | No | Add to v1 response DTO |
| New optional query parameter | No | Add to v1 controller |
| New endpoint | No | Add to v1 module |
| Renamed field in response | **Yes** | New v2 endpoint |
| Removed field from response | **Yes** | New v2 endpoint |
| Changed field type | **Yes** | New v2 endpoint |
| Changed auth requirement | **Yes** | New v2 endpoint |
| Changed pagination format | **Yes** | New v2 endpoint |

### NestJS v2 module structure

When a breaking change is required, create a parallel versioned module. **Never modify existing v1 controllers** — the old routes must continue to work.

**Folder structure:**
```
src/
├── modules/
│   └── orders/
│       ├── v1/
│       │   ├── orders-v1.controller.ts     ← existing controller, unchanged
│       │   ├── orders-v1.module.ts
│       │   └── dto/
│       │       ├── order-response-v1.dto.ts
│       │       └── order-query-v1.dto.ts
│       ├── v2/
│       │   ├── orders-v2.controller.ts     ← new controller for breaking change
│       │   ├── orders-v2.module.ts
│       │   └── dto/
│       │       ├── order-response-v2.dto.ts
│       │       └── order-query-v2.dto.ts
│       └── orders.service.ts               ← shared service handles both versions
```

**v2 controller pattern:**
```typescript
// src/modules/orders/v2/orders-v2.controller.ts
@ApiTags('Orders v2')
@ApiBearerAuth()
@Controller('v2/orders')                       // explicit v2 prefix in controller path
export class OrdersV2Controller {

  @ApiOperation({ summary: 'List orders (v2 — new pagination format)' })
  @Get()
  findAll(@Query() query: OrderQueryV2Dto) {
    // v2 can call the same service with a version flag, or a new service method
    return this.ordersService.findAllV2(query);
  }
}
```

**Routing in `app.module.ts`:**
```typescript
// main.ts — do NOT use setGlobalPrefix when using versioned modules
// Instead, both prefixes are included in controller path strings
// api/v1/orders → OrdersV1Controller (@Controller('v1/orders'))
// api/v2/orders → OrdersV2Controller (@Controller('v2/orders'))

app.setGlobalPrefix('api');   // shared prefix only — version is in the controller path
```

**Shared service pattern (v1 and v2 share business logic):**
```typescript
// orders.service.ts — service is version-agnostic
export class OrdersService {
  findAll(filters: OrderFiltersV1): Promise<OrderV1[]> { ... }
  findAllV2(filters: OrderFiltersV2): Promise<PaginatedResult<OrderV2>> { ... }
  // Core business logic (findById, create, update) is shared — no duplication
}
```

### Deprecation lifecycle

1. **Add v2 route** with the corrected behaviour.
2. **Mark v1 route** with `@ApiDeprecated()` and add a `X-Deprecated-Sunset: YYYY-MM-DD` response header.
3. **Update `api_contract.md`** to note the sunset date for v1.
4. **Deprecation period**: minimum one sprint (2 weeks) for internal clients; minimum 3 months for external API consumers.
5. **Remove v1 route** after the sunset date. Update `api_contract.md` and `CHANGELOG.md`.

```typescript
// Deprecation header middleware
@Header('X-Deprecated-Sunset', '2026-09-01')
@ApiDeprecated()
@Get()
findAllV1(@Query() query: OrderQueryV1Dto) { ... }
```

### Frontend multi-version API client handling

When v1 and v2 routes coexist during a deprecation period, the frontend must not call two different base URLs for the same logical resource:

```typescript
// src/services/api/orders.api.ts
// Strategy: feature-flag the version at the RTK Query baseUrl level

import { API_VERSION } from '@/config';  // 'v1' | 'v2' — from env or feature flag

export const ordersApi = createApi({
  reducerPath: 'ordersApi',
  baseQuery: axiosBaseQuery({ baseUrl: `/api/${API_VERSION}` }),
  endpoints: (builder) => ({
    getOrders: builder.query<OrdersResponse, OrderQueryDto>({
      query: (params) => ({ url: '/orders', method: 'GET', params }),
    }),
  }),
});
```

**Rules for frontend during versioned migrations:**
- The API version is always sourced from an environment variable or runtime config — never hardcoded.
- A single RTK Query `createApi` instance handles one version of a resource. Do not create two instances for the same resource.
- If a v2 migration is partial (some endpoints on v2, some still on v1), use a per-endpoint baseUrl override:
  ```typescript
  getOrdersV2: builder.query<OrdersV2Response, OrderQueryV2Dto>({
    query: (params) => ({ url: '/api/v2/orders', method: 'GET', params }),  // absolute override
  }),
  ```
- `api_contract.md` must clearly mark which version each endpoint is on.
- When v1 is removed, delete the feature flag and the v1 RTK Query endpoint in the same PR.

---

## 9. Swagger / OpenAPI Rules

Every controller and method must be documented:

```typescript
@ApiTags('Orders')                        // group in Swagger UI
@ApiBearerAuth()                          // all routes require auth
@Controller('orders')
export class OrdersController {

  @ApiOperation({ summary: 'List all orders for the current user' })
  @ApiQuery({ name: 'page', required: false, type: Number })
  @ApiQuery({ name: 'limit', required: false, type: Number })
  @ApiQuery({ name: 'status', required: false, enum: OrderStatus })
  @ApiResponse({ status: 200, description: 'Paginated list of orders', type: PaginatedOrderResponseDto })
  @ApiResponse({ status: 401, description: 'Unauthorised' })
  @Get()
  findAll(@Query() query: OrderQueryDto) {}

  @ApiOperation({ summary: 'Get a single order by ID' })
  @ApiParam({ name: 'id', type: String, format: 'uuid' })
  @ApiResponse({ status: 200, type: OrderResponseDto })
  @ApiResponse({ status: 404, description: 'Order not found' })
  @Get(':id')
  findOne(@Param('id', ParseUUIDPipe) id: string) {}
}
```

Rules:
- `@ApiTags()` on every controller.
- `@ApiBearerAuth()` on every controller that requires auth.
- `@ApiOperation({ summary })` on every method — one sentence, imperative mood.
- `@ApiResponse` for every possible status code (200/201/204, 400, 401, 403, 404, 409, 422).
- `@ApiParam` for every path parameter.
- `@ApiQuery` for every query parameter.
- Swagger UI must be available at `/api/docs` in non-production environments only.

---

## 10. Rate Limiting Rules

Apply `@nestjs/throttler` globally and override per route when needed:

```typescript
// Global config in AppModule
ThrottlerModule.forRoot([{ ttl: 60000, limit: 100 }]) // 100 req / 60 sec globally

// Stricter limit on auth endpoints
@Throttle({ default: { ttl: 900000, limit: 5 } }) // 5 req / 15 min
@Post('login')
login() {}
```

Rate limit headers must be included in responses:
- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`
- `X-RateLimit-Reset`

Return `429 Too Many Requests` with `Retry-After` header when exceeded.

---

## 11. Forbidden Patterns

```typescript
// ❌ NEVER — verb in URL
@Get('getUser/:id')      // use @Get(':id')
@Post('createOrder')     // use @Post()
@Delete('deleteUser/:id') // use @Delete(':id')

// ❌ NEVER — untyped body
@Post() create(@Body() body: any) {}

// ❌ NEVER — unvalidated sort/filter input directly to ORM
orderBy: { [query.sortBy]: query.sortOrder } // inject attack vector

// ❌ NEVER — return 200 with error payload
return { success: false, message: 'Not found' } // use NotFoundException

// ❌ NEVER — expose internal fields in response
return { ...user, password: user.password, deletedAt: user.deletedAt }

// ❌ NEVER — no Swagger docs on a controller method
@Get(':id')
findOne(@Param('id') id: string) {} // must have @ApiOperation and @ApiResponse

// ❌ NEVER — no pagination on list endpoints
@Get() findAll() { return this.service.findAll(); } // must accept PaginationQueryDto
```

---

# OUTPUT CONTRACT

- Save to: `.sdd/rules/backend/backend_api_design_rules.md`
- This file is read as a constraint by `generate_backend_prompt` (Step B8).
- Update `.sdd/workflow/workflow_state.json`: step `B1.3` → `complete`.
