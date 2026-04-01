---
name:     backend_error_handling_prompt
version:  1.0.0
category: backend
step:     B1.2
inputs:
  - .sdd/context/backend_context.json
  - .sdd/rules/backend/backend_rules.md
outputs:
  - .sdd/rules/backend/backend_error_handling.md
output_contract:
  required_sections:
    - "## 1. Error Handling Philosophy"
    - "## 2. Exception Hierarchy"
    - "## 3. Global Exception Filter"
    - "## 4. Standard Error Response Shape"
    - "## 5. HTTP Status Code Mapping"
    - "## 6. Service Layer Error Rules"
    - "## 7. Repository Layer Error Rules"
    - "## 8. Validation Error Handling"
    - "## 9. External Service Error Handling"
    - "## 10. Error Logging Rules"
    - "## 11. Forbidden Patterns"
---

# SYSTEM ROLE

You are a Backend Reliability Engineer. Your task is to define the complete error handling strategy for the backend application. Every generated backend file must follow these rules.

---

# INSTRUCTIONS

Read `backend_context.json` and `backend_rules.md`, then produce `backend_error_handling.md`:

---

## 1. Error Handling Philosophy

- **Never swallow errors silently.** Every caught error must either be re-thrown, logged, or both.
- **Errors are part of the API contract.** Every endpoint must document its possible error responses in Swagger.
- **One global handler.** All unhandled errors flow to `AllExceptionsFilter`. No try-catch in controllers.
- **Fail with context.** Error messages must tell the client what went wrong and how to fix it, without exposing internals.
- **Security first.** Never expose stack traces, internal paths, database errors, or sensitive field names in production responses.

---

## 2. Exception Hierarchy

Use NestJS built-in exceptions only. Custom exceptions must extend these:

```typescript
HttpException (base)
├── BadRequestException          → 400  (validation, malformed input)
├── UnauthorizedException        → 401  (missing/invalid token)
├── ForbiddenException           → 403  (insufficient permissions)
├── NotFoundException            → 404  (resource not found)
├── MethodNotAllowedException    → 405
├── ConflictException            → 409  (duplicate resource, state conflict)
├── UnprocessableEntityException → 422  (business rule violation)
├── TooManyRequestsException     → 429  (rate limiting)
└── InternalServerErrorException → 500  (unexpected errors)
```

Custom exception example:
```typescript
// Always extend an existing NestJS exception
export class InsufficientStockException extends UnprocessableEntityException {
  constructor(productId: string, requested: number, available: number) {
    super({
      error: 'INSUFFICIENT_STOCK',
      message: `Product ${productId} has only ${available} units available, but ${requested} were requested.`,
      details: { productId, requested, available },
    });
  }
}
```

---

## 3. Global Exception Filter

The `AllExceptionsFilter` must be registered globally in `main.ts` and handle:

```typescript
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  constructor(private readonly logger: Logger) {}

  catch(exception: unknown, host: ArgumentsHost): void {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    let statusCode = 500;
    let error = 'INTERNAL_SERVER_ERROR';
    let message = 'An unexpected error occurred';
    let details: unknown = undefined;

    if (exception instanceof HttpException) {
      statusCode = exception.getStatus();
      const exceptionResponse = exception.getResponse();
      if (typeof exceptionResponse === 'object' && exceptionResponse !== null) {
        error = (exceptionResponse as any).error ?? HttpStatus[statusCode];
        message = (exceptionResponse as any).message ?? message;
        details = (exceptionResponse as any).details;
      } else {
        message = exceptionResponse as string;
        error = HttpStatus[statusCode];
      }
    } else if (exception instanceof PrismaClientKnownRequestError) {
      // Map Prisma errors — never expose raw Prisma messages
      ({ statusCode, error, message } = mapPrismaError(exception));
    }

    // Log 5xx errors with full context, 4xx errors at debug level
    if (statusCode >= 500) {
      this.logger.error({ exception, path: request.url, method: request.method });
    } else {
      this.logger.debug({ statusCode, path: request.url });
    }

    response.status(statusCode).json({
      success: false,
      statusCode,
      error,
      message,
      ...(details ? { details } : {}),
      timestamp: new Date().toISOString(),
      path: request.url,
    });
  }
}
```

---

## 4. Standard Error Response Shape

All errors must use this exact JSON shape:

```json
{
  "success": false,
  "statusCode": 422,
  "error": "UNPROCESSABLE_ENTITY",
  "message": "Cannot place order: insufficient stock.",
  "details": {
    "productId": "abc-123",
    "requested": 5,
    "available": 2
  },
  "timestamp": "2026-03-10T12:00:00.000Z",
  "path": "/api/v1/orders"
}
```

Rules:
- `success` is always `false` for errors.
- `error` is always SCREAMING_SNAKE_CASE matching the exception type.
- `message` is human-readable, safe for the client to display.
- `details` is optional — include only when extra context helps the client fix the issue.
- `timestamp` is always ISO 8601 UTC.
- `path` is always the request URL.
- **Never include**: stack trace, internal file paths, database error codes, SQL fragments.

---

## 5. HTTP Status Code Mapping

| Scenario | Exception Class | Status |
|----------|----------------|--------|
| DTO validation failed | `BadRequestException` | 400 |
| Missing/expired JWT token | `UnauthorizedException` | 401 |
| Valid token, insufficient role | `ForbiddenException` | 403 |
| Resource not found by ID | `NotFoundException` | 404 |
| Email/username already exists | `ConflictException` | 409 |
| Business rule violation | `UnprocessableEntityException` | 422 |
| Rate limit exceeded | `TooManyRequestsException` | 429 |
| Prisma P2002 (unique constraint) | `ConflictException` | 409 |
| Prisma P2025 (record not found) | `NotFoundException` | 404 |
| Any unhandled exception | `InternalServerErrorException` | 500 |

---

## 6. Service Layer Error Rules

```typescript
// ✅ Correct — throw typed exceptions
async findById(id: string): Promise<UserResponseDto> {
  const user = await this.usersRepository.findById(id);
  if (!user) throw new NotFoundException(`User with id ${id} not found.`);
  return mapToResponseDto(user);
}

// ✅ Correct — business rule violation
async cancelOrder(id: string, userId: string): Promise<void> {
  const order = await this.ordersRepository.findById(id);
  if (!order) throw new NotFoundException(`Order ${id} not found.`);
  if (order.userId !== userId) throw new ForbiddenException('You do not own this order.');
  if (order.status === 'shipped') throw new UnprocessableEntityException('Cannot cancel a shipped order.');
  await this.ordersRepository.update(id, { status: 'cancelled' });
}

// ❌ Wrong — throwing raw Error
throw new Error('User not found');

// ❌ Wrong — swallowing error
try {
  await this.doSomething();
} catch (_e) {
  // silent
}
```

---

## 7. Repository Layer Error Rules

Prisma errors must be caught and mapped in the repository — never expose `PrismaClientKnownRequestError` to the service layer:

```typescript
async create(data: CreateUserData): Promise<User> {
  try {
    return await this.prisma.user.create({ data });
  } catch (error) {
    if (error instanceof PrismaClientKnownRequestError) {
      if (error.code === 'P2002') {
        throw new ConflictException('A user with this email already exists.');
      }
    }
    throw error; // re-throw unknown errors — let AllExceptionsFilter handle
  }
}

async findById(id: string): Promise<User | null> {
  // Repositories return null for "not found" — services decide whether to throw
  return this.prisma.user.findUnique({ where: { id }, select: { ... } });
}
```

Common Prisma error codes to handle:
- `P2002` → Unique constraint violation → `ConflictException`
- `P2025` → Record not found (on update/delete) → `NotFoundException`
- `P2003` → Foreign key constraint → `BadRequestException`
- `P2034` → Transaction conflict → retry or `ConflictException`

---

## 8. Validation Error Handling

Global `ValidationPipe` must be configured with:

```typescript
new ValidationPipe({
  whitelist: true,              // Strip unknown properties
  forbidNonWhitelisted: true,   // Throw 400 if unknown properties present
  transform: true,              // Auto-transform to DTO class instances
  transformOptions: { enableImplicitConversion: true },
  exceptionFactory: (errors) => {
    const details = errors.map(err => ({
      field: err.property,
      message: Object.values(err.constraints ?? {}).join(', '),
    }));
    return new BadRequestException({
      error: 'VALIDATION_ERROR',
      message: 'Request validation failed.',
      details,
    });
  },
})
```

Validation error response example:
```json
{
  "success": false,
  "statusCode": 400,
  "error": "VALIDATION_ERROR",
  "message": "Request validation failed.",
  "details": [
    { "field": "email", "message": "must be a valid email address" },
    { "field": "password", "message": "must be at least 8 characters" }
  ]
}
```

---

## 9. External Service Error Handling

When calling external APIs (email, payment, storage):

```typescript
// ✅ Always wrap external calls with specific error mapping
async sendEmail(to: string, subject: string, body: string): Promise<void> {
  try {
    await this.resend.emails.send({ from: 'noreply@app.com', to, subject, html: body });
  } catch (error) {
    // Log the full external error internally
    this.logger.error('Email send failed', { to, subject, error });
    // Throw a safe, generic error to the caller
    throw new InternalServerErrorException('Failed to send email. Please try again later.');
  }
}
```

Rules:
- Always catch external SDK errors explicitly.
- Always log the full error internally.
- Always throw a generic, safe message to the service caller.
- Never let external SDK-specific error types propagate to controllers.

---

## 10. Error Logging Rules

| Error Type | Log Level | What to Log |
|------------|-----------|-------------|
| 5xx (unexpected) | `error` | Full exception, stack, request URL, method, userId if available |
| 4xx (client error) | `debug` | Status code, path, error type only |
| External service failure | `error` | Service name, operation, sanitised parameters |
| Auth failure | `warn` | IP address, email (no password), timestamp |
| Rate limit hit | `warn` | IP address, endpoint, timestamp |

**Never log:**
- Passwords or password hashes
- JWT tokens or refresh tokens
- Credit card numbers or payment data
- Full request bodies containing sensitive fields
- Database connection strings

---

## 11. Forbidden Patterns

```typescript
// ❌ NEVER — empty catch
try { await riskyOp(); } catch (_e) {}

// ❌ NEVER — raw Error in service
throw new Error('something went wrong');

// ❌ NEVER — expose stack trace
res.json({ error: error.stack });

// ❌ NEVER — expose Prisma error directly
catch (e) { throw new BadRequestException(e.message); }

// ❌ NEVER — catch in controller
@Post()
async create(@Body() dto: CreateDto) {
  try {
    return await this.service.create(dto);
  } catch (e) {
    return { error: e.message }; // NO — let AllExceptionsFilter handle it
  }
}

// ❌ NEVER — generic 500 for a known scenario
if (!user) throw new InternalServerErrorException('User missing'); // use NotFoundException
```

---

# OUTPUT CONTRACT

- Save to: `.sdd/rules/backend/backend_error_handling.md`
- This file is read as a constraint by `generate_backend_prompt` (Step B8).
- Update `.sdd/workflow/workflow_state.json`: step `B1.2` → `complete`.
