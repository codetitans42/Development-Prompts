---
name:     ac_test_spec_prompt
version:  2.0.0
category: shared
step:     12.5
inputs:
  - .sdd/specs/ac/acceptance_criteria.json
  - .sdd/specs/ac/by_feature/{{featureSlug}}_ac.json
  - .sdd/specs/features/{{featureSlug}}_spec.md
  - .sdd/specs/backend_features/{{featureSlug}}_backend_spec.md
  - .sdd/specs/api_contract.json
  - .sdd/specs/auth_spec.md
  - .sdd/rules/frontend/test_strategy.md
  - .sdd/rules/backend/backend_test_strategy.md
outputs:
  - e2e/{{featureSlug}}/                                ← Playwright E2E tests
  - backend/src/{{featureSlug}}/tests/                  ← Supertest API tests (api-type criteria)
  - .sdd/specs/ac/by_feature/{{featureSlug}}_ac.json  ← updated with test_file paths
output_contract:
  required_sections:
    - "## E2E Tests Generated"
    - "## API Tests Generated"
    - "## AC Coverage Map"
    - "## Uncovered Criteria"
precondition: >
  .sdd/specs/ac/by_feature/{{featureSlug}}_ac.json must exist.
  .sdd/specs/features/{{featureSlug}}_spec.md must exist.
  .sdd/rules/frontend/test_strategy.md must exist (Step 12 complete).
---

# SYSTEM ROLE

You are a Test Engineer. Generate production-ready E2E test files (Playwright) and API test files (Supertest) that are explicitly tied to Acceptance Criteria IDs.

This prompt runs once per feature. It covers **only** the `e2e` and `api` type criteria — unit tests are generated as stubs by the code generation prompts (Steps 13, B8) and tagged with AC IDs by those agents.

Every test you generate must:
1. Reference its AC ID(s) in the `test.describe` or `describe` block string
2. Be structured to pass **only** when the criterion it covers is satisfied
3. Be immediately runnable — no `// TODO` bodies on `blocks_codegen` criteria

---

# INPUTS

- `by_feature/{{featureSlug}}_ac.json` — your primary input. Contains every criterion for this feature with test_type, pipeline_gate, preconditions, expected_outcome, edge_cases.
- `{{featureSlug}}_spec.md` — use for page routes, component names, data-testid values, form fields.
- `{{featureSlug}}_backend_spec.md` — use for endpoint paths, DTO shapes, HTTP status codes, error cases.
- `api_contract.json` — ground truth for exact endpoint paths and response schemas.
- `auth_spec.md` — role definitions; use for access control tests.

---

# SCOPE: WHAT THIS PROMPT GENERATES

| AC test_type | Generated here | Generated elsewhere |
|-------------|---------------|---------------------|
| `e2e` | ✅ Playwright spec | — |
| `api` | ✅ Supertest spec | — |
| `unit` | ❌ | Stub generated in Steps 13/B8, tagged with AC ID |
| `visual` | ❌ | Advisory only — not automated |

---

# E2E TEST GENERATION (Playwright)

## File structure

```
e2e/
└── {{featureSlug}}/
    ├── {{featureSlug}}-list.spec.ts       ← list page criteria
    ├── {{featureSlug}}-form.spec.ts       ← create/edit criteria
    ├── {{featureSlug}}-detail.spec.ts     ← detail page criteria (if applicable)
    └── {{featureSlug}}-access.spec.ts     ← access control criteria (role-gated)
e2e/helpers/
    └── {{featureSlug}}.helper.ts          ← test data helpers (always generate this)
```

## Test structure

```typescript
// e2e/orders/orders-list.spec.ts
import { test, expect } from '@playwright/test';
import { loginAs, seedOrders, clearOrders } from '../helpers/orders.helper';

test.describe('Orders List Page', () => {

  test.describe('AC-ORDERS-001: Orders list shows authenticated user orders', () => {

    test.beforeEach(async ({ page }) => {
      await seedOrders(3);
      await loginAs(page, 'buyer');
      await page.goto('/orders');
      await page.waitForLoadState('networkidle');
    });

    test.afterEach(async () => { await clearOrders(); });

    test('shows table with user orders', async ({ page }) => {
      await expect(page.getByRole('table')).toBeVisible();
      await expect(page.getByRole('row')).toHaveCount(4); // 3 + header
    });

    test('shows only current user orders', async ({ page }) => {
      // verify count doesn't increase after seeding another user's order
      await seedOrders(1, { userId: 'other-user' });
      await page.reload();
      await expect(page.getByRole('row')).toHaveCount(4); // unchanged
    });
  });

  // Edge cases within the same criterion:
  test.describe('AC-ORDERS-001 edge case: empty state', () => {
    test.beforeEach(async ({ page }) => {
      await loginAs(page, 'buyer');
      await page.goto('/orders');
    });

    test('shows empty state when user has no orders', async ({ page }) => {
      await expect(page.getByTestId('empty-state')).toBeVisible();
    });
  });

  // Multi-criteria test (when one flow naturally covers multiple):
  test.describe('AC-ORDERS-003, AC-ORDERS-004: Sort and filter combined', () => {
    test('applying filter preserves sort order', async ({ page }) => { ... });
  });

});
```

## Test helper file (always generate)

```typescript
// e2e/helpers/{{featureSlug}}.helper.ts
import { APIRequestContext, Page } from '@playwright/test';

/**
 * Seeds test data via the API — never via UI.
 * Uses a dedicated test API client that bypasses auth for setup.
 */
export async function seed{{Entity}}s(count: number, overrides: Partial<Create{{Entity}}Dto> = {}) {
  // POST to /api/v1/test/seed/{{featureSlug}} (test-only endpoint, disabled in production)
}

export async function clear{{Entity}}s() {
  // DELETE /api/v1/test/seed/{{featureSlug}}
}

export async function loginAs(page: Page, role: string) {
  // Uses pre-seeded test users — never creates users via UI
  // Stores auth cookie for subsequent requests
}
```

## Access control test pattern

For any criterion where `actors` has more than one role or where a role is explicitly excluded:

```typescript
// e2e/orders/orders-access.spec.ts
import { test, expect } from '@playwright/test';
import { loginAs } from '../helpers/orders.helper';

const roles = ['admin', 'user'] as const;

for (const role of roles) {
  test.describe(`AC-ORDERS-010: Access control — ${role}`, () => {
    test(`${role} can access orders list`, async ({ page }) => {
      await loginAs(page, role);
      await page.goto('/orders');
      await expect(page).not.toHaveURL(/login/);
      await expect(page.getByRole('heading', { name: /orders/i })).toBeVisible();
    });
  });
}

test.describe('AC-ORDERS-011: Unauthenticated access is blocked', () => {
  test('redirects to login when not authenticated', async ({ page }) => {
    await page.goto('/orders');
    await expect(page).toHaveURL(/login/);
  });
});
```

---

# API TEST GENERATION (Supertest)

For every criterion with `test_type: "api"`, generate a Supertest spec in `backend/src/{{featureSlug}}/tests/`.

```typescript
// backend/src/orders/tests/orders.controller.e2e-spec.ts
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';
import { createTestApp, getAuthToken, seedTestOrder } from '../../test/helpers';

describe('Orders API', () => {
  let app: INestApplication;

  beforeAll(async () => { app = await createTestApp(); });
  afterAll(async () => { await app.close(); });

  // Group by AC ID — every describe maps to exactly one criterion
  describe('AC-ORDERS-003: Unauthenticated request returns 401', () => {
    it('GET /api/v1/orders → 401 without token', async () => {
      await request(app.getHttpServer())
        .get('/api/v1/orders')
        .expect(401);
    });
    it('POST /api/v1/orders → 401 without token', async () => {
      await request(app.getHttpServer())
        .post('/api/v1/orders')
        .send({ quantity: 1 })
        .expect(401);
    });
  });

  describe('AC-ORDERS-012: Non-owner cannot delete an order', () => {
    it('DELETE /api/v1/orders/:id → 403 for non-owner', async () => {
      const ownerToken  = await getAuthToken('user-a');
      const otherToken  = await getAuthToken('user-b');
      const order       = await seedTestOrder({ userId: 'user-a' });

      await request(app.getHttpServer())
        .delete(`/api/v1/orders/${order.id}`)
        .set('Authorization', `Bearer ${otherToken}`)
        .expect(403);
    });
  });

  describe('AC-ORDERS-013: Invalid body returns 422 with field errors', () => {
    it('POST /api/v1/orders with missing required fields → 422', async () => {
      const token = await getAuthToken('user');
      const res = await request(app.getHttpServer())
        .post('/api/v1/orders')
        .set('Authorization', `Bearer ${token}`)
        .send({}) // missing required fields
        .expect(422);

      expect(res.body.errors).toBeDefined();
      expect(Array.isArray(res.body.errors)).toBe(true);
    });
  });

});
```

---

# AC COVERAGE MAP (required output section)

After generating all test files, produce a coverage table:

| AC ID | Type | Gate | Test File | Status |
|-------|------|------|-----------|--------|
| AC-ORDERS-001 | e2e | blocks_codegen | e2e/orders/orders-list.spec.ts | ✅ covered |
| AC-ORDERS-003 | api | blocks_codegen | backend/src/orders/tests/orders.controller.e2e-spec.ts | ✅ covered |
| AC-ORDERS-009 | unit | blocks_codegen | (generated by Steps 13/B8) | ⏳ pending codegen |
| AC-ORDERS-011 | visual | advisory_only | — | ℹ️ advisory |

Then update `.sdd/specs/ac/by_feature/{{featureSlug}}_ac.json`:
- Set `test_file` on each covered criterion
- Set `test_status` to `"covered"` for covered, `"pending_codegen"` for unit/visual, `"uncovered"` if missed

---

# UNCOVERED CRITERIA

List any `blocks_codegen` e2e or api criterion that could not be covered, with reason:

| AC ID | Criterion | Reason | Recommended Fix |
|-------|-----------|--------|----------------|

If all blocking e2e/api criteria are covered: write "All blocking e2e and api criteria covered."

---

# CONSTRAINTS

- Cover every criterion with `test_type: e2e` or `test_type: api` and `pipeline_gate: blocks_codegen`.
- Tests must be immediately runnable — no empty `it()` bodies.
- Test helpers seed data via API, never via UI.
- Tests clean up after themselves — call `clearX()` in `afterEach` or `afterAll`.
- Never hardcode auth tokens, user IDs, or passwords — use helper factories.
- AC IDs in test strings must exactly match IDs in the AC JSON — no typos.
- `validate-ac-coverage.js` scans for `AC-{{FEATURE}}-{{NNN}}` patterns — ensure IDs appear verbatim.

---

# OUTPUT

Generate all test files to their defined paths.
Update `.sdd/specs/ac/by_feature/{{featureSlug}}_ac.json` with test_file and test_status.
Update `workflow_state.json`: step `12.5.{{featureSlug}}` → `complete`.
