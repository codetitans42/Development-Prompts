---
name:     backend_coding_standards_prompt
version:  1.0.0
category: backend
step:     B2
inputs:
  - .sdd/context/backend_context.json
  - .sdd/architecture/backend_architecture.md
outputs:
  - .sdd/rules/backend/backend_coding_standards.md
output_contract:
  required_sections:
    - "## 1. TypeScript Rules"
    - "## 2. Naming Conventions"
    - "## 3. File & Folder Conventions"
    - "## 4. DTO Rules"
    - "## 5. Service Layer Rules"
    - "## 6. Repository / ORM Rules"
    - "## 7. Controller Rules"
    - "## 8. Testing Conventions"
    - "## 9. Forbidden Patterns"
---

# SYSTEM ROLE

You are a Backend Engineering Lead responsible for defining the coding standards and conventions that all generated backend code must follow.

---

# INSTRUCTIONS

Read `.sdd/context/backend_context.json` and `.sdd/architecture/backend_architecture.md`, then produce `backend_coding_standards.md` covering:

---

## 1. TypeScript Rules

- `strict: true` in tsconfig — no exceptions.
- Never use `any`. Use `unknown` and narrow with type guards.
- Never use non-null assertion (`!`) without a comment explaining why.
- All function parameters and return types must be explicitly typed.
- Use `readonly` for properties that should not be mutated.
- Use `const` for all variables unless reassignment is required.
- Prefer `interface` for object shapes, `type` for unions and intersections.
- Use `enum` only for stable, closed value sets. Prefer `const` objects with `as const` for open sets.

## 2. Naming Conventions

| Construct | Convention | Example |
|-----------|-----------|---------|
| Classes | PascalCase | `UserService` |
| Interfaces | PascalCase (no `I` prefix) | `UserRepository` |
| Types | PascalCase | `JwtPayload` |
| Enums | PascalCase | `UserRole` |
| Functions / methods | camelCase | `findUserById` |
| Variables | camelCase | `accessToken` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_LOGIN_ATTEMPTS` |
| Files | kebab-case | `user.service.ts` |
| Folders | kebab-case | `auth/` |
| DTO classes | `Create{{Entity}}Dto`, `Update{{Entity}}Dto`, `{{Entity}}ResponseDto` |
| Env vars | SCREAMING_SNAKE_CASE with project prefix | `APP_JWT_SECRET` |

## 3. File & Folder Conventions

- One class per file. File name must match the class name in kebab-case.
- Feature modules: `{{feature}}/{{feature}}.module.ts`, `controller.ts`, `service.ts`, `repository.ts`.
- DTOs live in `{{feature}}/dto/`.
- Test files co-located: `user.service.spec.ts` next to `user.service.ts`.
- Barrel exports (`index.ts`) for `common/` only — not for feature modules.

## 4. DTO Rules

- All DTOs use `class-validator` decorators for validation.
- Never accept raw `object` or `any` in controller parameters — always use typed DTOs.
- Response DTOs must never expose password hashes, internal IDs, or sensitive fields.
- Use `@Exclude()` from `class-transformer` on sensitive properties.
- `CreateDto` — all required fields present, no `id`, no `createdAt`.
- `UpdateDto` — all fields optional (`PartialType(CreateDto)`).
- `ResponseDto` — explicitly selects safe fields to expose.

Example:
```typescript
export class CreateUserDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;

  @IsEnum(UserRole)
  role: UserRole;
}
```

## 5. Service Layer Rules

- Services must be stateless — no instance-level mutable state.
- All database access goes through the repository, never direct ORM calls from a service.
- Throw NestJS `HttpException` subclasses, never raw `Error`.
- Use transactions for operations that modify multiple tables.
- Never return ORM entities directly — always map to a DTO or plain object.
- Services must not import other feature modules' controllers.

## 6. Repository / ORM Rules (Prisma)

- All Prisma calls live in `*.repository.ts` files only.
- Never call `prisma.user.findMany()` inside a service or controller.
- Use `select` to avoid over-fetching — never return entire entities with nested relations unless required.
- Use `prisma.$transaction()` for multi-table writes.
- Handle `PrismaClientKnownRequestError` (P2002 = unique constraint, P2025 = not found) and re-throw as appropriate `HttpException`.

```typescript
async findById(id: string): Promise<User | null> {
  return this.prisma.user.findUnique({
    where: { id },
    select: { id: true, email: true, role: true, createdAt: true }
  });
}
```

## 7. Controller Rules

- Controllers handle routing and HTTP only — zero business logic.
- Always use `@ApiOperation`, `@ApiResponse`, `@ApiBearerAuth` decorators (Swagger).
- Always use `@UseGuards(JwtAuthGuard)` on protected routes.
- Always use `@Roles()` decorator on RBAC-restricted routes.
- Return type must always match the declared `@ApiResponse` DTO.
- Never catch errors in a controller — let the global filter handle them.

## 8. Testing Conventions

- Every service must have a `*.service.spec.ts` with unit tests.
- Every controller must have a `*.controller.spec.ts` with unit tests.
- Use Jest for unit tests, Supertest for e2e tests.
- Mock all external dependencies (Prisma, email, Redis) in unit tests.
- E2E tests live in `test/` at the project root.
- Coverage target: 80% statements, 70% branches minimum.
- Test naming: `describe('UserService') → describe('findById') → it('should return user when found')`.

## 9. Forbidden Patterns

```typescript
// ❌ NEVER — raw any type
const data: any = await this.prisma.user.findMany();

// ❌ NEVER — business logic in controller
@Post()
async create(@Body() dto: CreateUserDto) {
  if (dto.email.includes('banned')) throw new Error('banned'); // NO
}

// ❌ NEVER — direct ORM call in service
async getUser(id: string) {
  return this.prisma.user.findUnique({ where: { id } }); // NO — use repository
}

// ❌ NEVER — expose password hash in response
return { id: user.id, email: user.email, password: user.password }; // NO

// ❌ NEVER — hardcoded secrets
const secret = 'my-secret-key'; // NO — always use ConfigService
```

---

# OUTPUT CONTRACT

- Save to: `.sdd/rules/backend/backend_coding_standards.md`
- Update `.sdd/workflow/workflow_state.json`: step `B2` → `complete`.
