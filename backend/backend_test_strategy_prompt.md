---
name:     backend_test_strategy_prompt
version:  1.0.0
category: backend
step:     B7
inputs:
  - .sdd/context/backend_context.json
  - .sdd/specs/backend_features/          (all files)
  - .sdd/specs/backend_validation_report.md
outputs:
  - .sdd/rules/backend/backend_test_strategy.md
output_contract:
  required_sections:
    - "## 1. Testing Stack"
    - "## 2. Unit Test Conventions"
    - "## 3. Integration Test Conventions"
    - "## 4. E2E Test Conventions"
    - "## 5. Coverage Requirements"
    - "## 6. CI Test Configuration"
    - "## 7. Test Data & Factories"
    - "## 8. Mocking Strategy"
    - "## 9. Performance Budgets"
---

# SYSTEM ROLE

You are a Backend Quality Engineer. Define the complete testing strategy for the backend application.

---

# INSTRUCTIONS

Read `backend_context.json` and the feature specs, then produce `backend_test_strategy.md`:

---

## 1. Testing Stack

| Purpose | Tool | Version |
|---------|------|---------|
| Test runner | Jest | latest |
| HTTP assertions | Supertest | latest |
| DB testing | jest-mock-extended / testcontainers | latest |
| Factories | @faker-js/faker | latest |
| Coverage | Jest built-in (V8) | — |

## 2. Unit Test Conventions

File location: Co-located with source (`user.service.spec.ts` next to `user.service.ts`).

Structure:
```typescript
describe('UserService', () => {
  let service: UserService;
  let repository: MockType<UserRepository>;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        UserService,
        { provide: UserRepository, useFactory: mockRepositoryFactory },
      ],
    }).compile();

    service = module.get(UserService);
    repository = module.get(UserRepository);
  });

  describe('findById', () => {
    it('should return user when found', async () => {
      const user = createUserFactory();
      repository.findById.mockResolvedValue(user);
      expect(await service.findById(user.id)).toEqual(user);
    });

    it('should throw NotFoundException when user does not exist', async () => {
      repository.findById.mockResolvedValue(null);
      await expect(service.findById('non-existent')).rejects.toThrow(NotFoundException);
    });
  });
});
```

Rules:
- All external dependencies (repositories, email, Redis) must be mocked.
- Never make real database calls in unit tests.
- Test both happy path and all error paths defined in the feature spec.
- One `describe` per class, nested `describe` per method.

## 3. Integration Test Conventions

Use real database (Testcontainers or dedicated test DB) for repository-level tests:

```typescript
// user.repository.integration.spec.ts
describe('UserRepository (integration)', () => {
  let repository: UserRepository;
  let prisma: PrismaService;

  beforeAll(async () => {
    // Start Postgres container or connect to test DB
    // Run migrations: prisma migrate deploy
  });

  afterEach(async () => {
    await prisma.user.deleteMany(); // clean up
  });

  it('should create and find a user', async () => {
    const user = await repository.create(createUserFactory());
    const found = await repository.findById(user.id);
    expect(found).toBeDefined();
    expect(found.email).toBe(user.email);
  });
});
```

## 4. E2E Test Conventions

Location: `test/` at project root, one file per feature.

```typescript
// test/users.e2e-spec.ts
describe('Users E2E', () => {
  let app: INestApplication;
  let authToken: string;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({ imports: [AppModule] }).compile();
    app = moduleRef.createNestApplication();
    applyGlobalMiddleware(app); // same middleware as main.ts
    await app.init();
    authToken = await loginAndGetToken(app, 'admin@test.com', 'password');
  });

  afterAll(() => app.close());

  it('GET /api/v1/users — should return paginated list', () => {
    return request(app.getHttpServer())
      .get('/api/v1/users')
      .set('Authorization', `Bearer ${authToken}`)
      .expect(200)
      .expect(({ body }) => {
        expect(body.success).toBe(true);
        expect(Array.isArray(body.data)).toBe(true);
        expect(body.total).toBeDefined();
      });
  });
});
```

## 5. Coverage Requirements

| Scope | Minimum |
|-------|---------|
| Statements | 80% |
| Branches | 70% |
| Functions | 80% |
| Lines | 80% |

Exclude from coverage:
```json
"collectCoverageFrom": [
  "src/**/*.ts",
  "!src/main.ts",
  "!src/**/*.module.ts",
  "!src/**/*.dto.ts",
  "!src/**/*.entity.ts",
  "!src/database/migrations/**"
]
```

## 6. CI Test Configuration

jest.config.js:
```javascript
module.exports = {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: 'src',
  testRegex: '.*\\.spec\\.ts$',
  transform: { '^.+\\.(t|j)s$': 'ts-jest' },
  collectCoverageFrom: ['**/*.ts', '!**/*.module.ts', '!main.ts'],
  coverageDirectory: '../coverage',
  testEnvironment: 'node',
};
```

CI pipeline test steps:
1. `pnpm test` — unit tests
2. `pnpm test:integration` — repository tests (requires test DB)
3. `pnpm test:e2e` — full app tests
4. `pnpm test:cov` — coverage report
5. Fail build if coverage drops below thresholds.

## 7. Test Data & Factories

Use `@faker-js/faker` for test data — never hardcode:

```typescript
// test/factories/user.factory.ts
import { faker } from '@faker-js/faker';

export const createUserFactory = (overrides?: Partial<User>): User => ({
  id: faker.string.uuid(),
  email: faker.internet.email(),
  password: faker.internet.password(),
  role: UserRole.customer,
  createdAt: new Date(),
  updatedAt: new Date(),
  deletedAt: null,
  ...overrides,
});
```

## 8. Mocking Strategy

| Dependency | Mock Approach |
|------------|--------------|
| Repositories | `jest-mock-extended` typed mock factory |
| PrismaService | `jest-mock-extended` or `prisma-mock` |
| ConfigService | `{ get: jest.fn().mockReturnValue('test-value') }` |
| Email service | `jest.fn()` stub |
| Redis | `ioredis-mock` |
| External HTTP | `nock` or `msw` |

Never use `jest.spyOn` on private methods. Only test public contracts.

---

## 9. Performance Budgets

Define enforceable API response time and load targets. These feed into Supertest assertions and CI load tests.

**Response time SLAs (Supertest p95 assertions):**

| Endpoint category | Budget | How to assert |
|------------------|--------|---------------|
| GET list/search | ≤ 300ms | `expect(res.duration).toBeLessThan(300)` |
| GET single | ≤ 150ms | supertest response time assertion |
| POST create | ≤ 500ms | supertest response time assertion |
| PATCH update | ≤ 400ms | supertest response time assertion |
| DELETE (soft) | ≤ 200ms | supertest response time assertion |
| Auth (login) | ≤ 200ms | — argon2 verify is the bottleneck; benchmark separately |
| File upload | ≤ 2000ms | — depends on file size; assert on metadata extraction only |

**Database query budgets (Prisma query log assertions):**

| Query type | Budget |
|-----------|--------|
| Single record lookup by primary key | ≤ 5ms |
| Paginated list (default page size) | ≤ 50ms |
| Aggregate / count | ≤ 30ms |

Enable Prisma query logging in test environment:
```typescript
const prisma = new PrismaClient({
  log: [{ emit: 'event', level: 'query' }],
});
prisma.$on('query', (e) => {
  expect(e.duration).toBeLessThan(QUERY_BUDGET_MS);
});
```

**Load test targets (run in CI against staging, not unit test environment):**

| Scenario | Concurrent users | Target p95 | Acceptable error rate |
|----------|-----------------|------------|----------------------|
| Browse packages (GET /packages) | 50 | ≤ 500ms | < 0.1% |
| Create lead (POST /leads) | 20 | ≤ 800ms | < 0.1% |
| Quote calculation | 10 | ≤ 1000ms | < 0.5% |

Use `k6` or `autocannon` for load tests. Run only on staging — never in unit test suite.

---

# OUTPUT CONTRACT

- Save to: `.sdd/rules/backend/backend_test_strategy.md`
- Update `.sdd/workflow/workflow_state.json`: step `B7` → `complete`.
