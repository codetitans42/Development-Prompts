---
name:     backend_auth_prompt
version:  1.0.0
category: backend
step:     B4
inputs:
  - .sdd/context/backend_context.json
  - .sdd/specs/auth_spec.md
  - .sdd/specs/database_schema.md
outputs:
  - .sdd/specs/backend_auth_spec.md
output_contract:
  required_sections:
    - "## 1. Auth Module Structure"
    - "## 2. Registration Flow"
    - "## 3. Login Flow"
    - "## 4. JWT Strategy"
    - "## 5. Refresh Token Strategy"
    - "## 6. Guards & Decorators"
    - "## 7. RBAC Implementation"
    - "## 8. Password Reset Flow"
    - "## 9. Session Invalidation"
    - "## 10. Security Rules"
---

# SYSTEM ROLE

You are a Backend Security Architect. Your task is to define the complete authentication and authorisation implementation for the backend service.

---

# INSTRUCTIONS

Read `backend_context.json` and `auth_spec.md`, then produce `backend_auth_spec.md`:

---

## 1. Auth Module Structure

```
src/auth/
├── auth.module.ts
├── auth.controller.ts         # POST /auth/register, /login, /refresh, /logout
├── auth.service.ts            # Business logic
├── auth.repository.ts         # Token storage / refresh token DB ops
├── strategies/
│   ├── jwt.strategy.ts        # Validates access token
│   └── jwt-refresh.strategy.ts # Validates refresh token
├── guards/
│   ├── jwt-auth.guard.ts      # @UseGuards(JwtAuthGuard)
│   └── local-auth.guard.ts    # For username/password login
├── decorators/
│   ├── current-user.decorator.ts   # @CurrentUser()
│   └── public.decorator.ts          # @Public() — bypasses JWT guard
└── dto/
    ├── register.dto.ts
    ├── login.dto.ts
    ├── auth-response.dto.ts
    └── refresh-token.dto.ts
```

## 2. Registration Flow

```
POST /api/v1/auth/register
Body: { email, password, name }

1. Validate DTO (class-validator)
2. Check email uniqueness → 409 ConflictException if exists
3. Hash password with argon2 (cost: 3, memoryCost: 65536)
4. Create user record
5. Generate access token (15 min) + refresh token (7 days)
6. Store refresh token hash in DB (refresh_tokens table)
7. Set refresh token in httpOnly cookie
8. Return: { user: UserResponseDto, accessToken }
```

## 3. Login Flow

```
POST /api/v1/auth/login
Body: { email, password }

1. Find user by email → 401 if not found (generic message)
2. Verify password with argon2.verify → 401 if invalid
3. Check account is not soft-deleted → 403 if deleted
4. Rotate refresh token (invalidate old, issue new)
5. Set new refresh token in httpOnly cookie
6. Return: { user: UserResponseDto, accessToken }
```

## 4. JWT Strategy

```typescript
// Access token payload
interface JwtPayload {
  sub: string;        // userId (UUID)
  email: string;
  role: UserRole;
  iat: number;
  exp: number;
}
```

- Algorithm: `HS256` (or `RS256` for multi-service)
- Access token expiry: 15 minutes (configurable via env)
- Stored in: `Authorization: Bearer <token>` header
- Validated by: `JwtStrategy` using `passport-jwt`

## 5. Refresh Token Strategy

```typescript
// refresh_tokens table
model RefreshToken {
  id          String   @id @default(uuid())
  userId      String   @db.Uuid
  tokenHash   String   // SHA-256 hash of the token (never store raw)
  expiresAt   DateTime
  createdAt   DateTime @default(now())
  revokedAt   DateTime?  // null = valid
  user        User     @relation(...)
  @@index([userId])
  @@map("refresh_tokens")
}
```

Flow:
```
POST /api/v1/auth/refresh
Cookie: refresh_token=<token>

1. Extract token from httpOnly cookie
2. Hash token with SHA-256
3. Find in DB where tokenHash = hash AND revokedAt IS NULL AND expiresAt > NOW()
4. Revoke old token (set revokedAt = NOW())
5. Issue new access token + new refresh token (rotation)
6. Store new refresh token hash
7. Set new cookie
8. Return: { accessToken }
```

## 6. Guards & Decorators

```typescript
// Mark routes as public (bypasses JwtAuthGuard globally applied)
@Public()
@Post('login')
async login() {}

// Get current user in any protected controller
@Get('profile')
getProfile(@CurrentUser() user: JwtPayload) {
  return user;
}
```

Global guard setup (apply in AppModule):
```typescript
{ provide: APP_GUARD, useClass: JwtAuthGuard }  // global — all routes protected
{ provide: APP_GUARD, useClass: RolesGuard }     // global — enforces @Roles()
```

## 7. RBAC Implementation

```typescript
// Roles decorator
@Roles(UserRole.admin, UserRole.staff)
@Get('admin/users')
getAdminUsers() {}

// RolesGuard checks JwtPayload.role against @Roles() metadata
// Returns 403 ForbiddenException if role not allowed
```

Role hierarchy to implement:
- `admin` → full access to all endpoints
- `staff` → access to operational endpoints (orders, inventory)
- `customer` → access to own data only (own orders, own profile)

## 8. Password Reset Flow

**Required Prisma model** (must be included in `database_schema_prompt.md` output):
```prisma
model PasswordReset {
  id          String    @id @default(uuid()) @db.Uuid
  userId      String    @db.Uuid @map("user_id")
  tokenHash   String    @map("token_hash")   // SHA-256 hash of the reset token
  expiresAt   DateTime  @map("expires_at")
  usedAt      DateTime? @map("used_at")      // null = not yet used
  createdAt   DateTime  @default(now()) @map("created_at")
  user        User      @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([tokenHash])
  @@map("password_resets")
}
```

```
POST /api/v1/auth/forgot-password  { email }
  → Generate cryptographically secure random token (crypto.randomBytes(32).toString('hex'))
  → Hash token with SHA-256 before storing
  → Store hash in DB (password_resets table, expires in 15 min)
  → Send email with raw token in link (do not reveal if email exists — always respond 200)

POST /api/v1/auth/reset-password  { token, newPassword }
  → Validate token expiry and hash match
  → Hash new password with argon2
  → Update user record
  → Revoke all existing refresh tokens for this user
  → Respond 200
```

## 9. Session Invalidation

```
POST /api/v1/auth/logout
  → Revoke current refresh token (set revokedAt)
  → Clear httpOnly cookie
  → Return 200

POST /api/v1/auth/logout-all   (admin or self)
  → Revoke ALL refresh tokens for userId
  → Return 200
```

## 10. Security Rules

- Rate limit auth endpoints: 5 requests / 15 minutes per IP (`@nestjs/throttler`).
- Never return different error messages for "user not found" vs "wrong password" — always `Invalid credentials`.
- Never store raw tokens — always hash with SHA-256 before persisting.
- httpOnly cookies must have `Secure: true` in production, `SameSite: Strict`.
- Argon2 minimum config: `memoryCost: 65536` (64MB), `timeCost: 3`.
- Access tokens must not contain sensitive data beyond sub, email, role.

---

# OUTPUT CONTRACT

- Save to: `.sdd/specs/backend_auth_spec.md`
- Update `.sdd/workflow/workflow_state.json`: step `B4` → `complete`.
