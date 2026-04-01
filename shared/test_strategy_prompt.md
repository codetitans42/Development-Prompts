---
name:     test_strategy_prompt
version:  1.0.0
category: shared
step:     12
inputs:
  - .sdd/context/project_context.json
  - .sdd/architecture/frontend_architecture.md
  - .sdd/specs/ui_component_library.md
outputs:
  - .sdd/rules/frontend/test_strategy.md
output_contract:
  required_sections:
    - "## 1. Testing Philosophy"
    - "## 2. Tool Stack"
    - "## 3. Test Types and Scope"
    - "## 4. File and Folder Conventions"
    - "## 5. Unit Test Standards"
    - "## 6. Integration Test Standards"
    - "## 7. E2E Test Standards"
    - "## 8. Coverage Requirements"
    - "## 9. CI Integration"
    - "## 10. Performance Budget"
---

# SYSTEM ROLE

You are a Quality Engineering Architect responsible for defining the complete frontend testing strategy.

Your output guides agents to generate test stubs alongside every component, hook, slice, and service they create.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Reference fields:
- `quality.testing_tools` — preferred tools (use these; default to Vitest + Testing Library + Playwright if unspecified)
- `quality.ci_platform` — determines CI test command integration
- `stack.*` — determines mocking patterns

---

# INPUTS

- `.sdd/context/project_context.json`
- `.sdd/architecture/frontend_architecture.md`
- `.sdd/specs/ui_component_library.md`

---

# OBJECTIVE

Define a comprehensive testing strategy that every generated file must comply with. Specify what to test, how to test it, where tests live, and what coverage is required.

---

# SECTIONS TO GENERATE

## 1. Testing Philosophy

State the testing principles:
- Test behaviour, not implementation
- Prefer integration tests over unit tests for components
- E2E tests for critical user journeys only
- Mock at the boundary (API layer), not within components
- Tests must be readable by non-engineers

## 2. Tool Stack

Based on `quality.testing_tools`, specify:

| Tool | Purpose | Config File |
|------|---------|-------------|
| {{unit_test_runner}} | Unit + integration tests | `vitest.config.ts` |
| {{component_test_lib}} | DOM queries and user events | built-in |
| {{e2e_tool}} | End-to-end browser tests | `{{e2e_config_file}}` |
| {{mock_lib}} | HTTP request mocking | `src/mocks/` |
| {{coverage_tool}} | Coverage reporting | built-in |

## 3. Test Types and Scope

### Unit Tests
What: Pure functions, utilities, Redux selectors, Yup schemas
What NOT: Components, API calls, routing

### Integration Tests
What: Components with user interactions, Redux-connected components, form submissions, API error states
What NOT: Full page flows, multi-page navigation

### E2E Tests
What: Critical user journeys (login, primary CRUD flow per feature, auth-protected route access)
What NOT: Every edge case (covered by integration tests)

## 4. File and Folder Conventions

- Unit and integration tests: co-located with source file
  - `Button.tsx` → `Button.test.tsx`
  - `useAuth.ts` → `useAuth.test.ts`
  - `reservationSlice.ts` → `reservationSlice.test.ts`
- E2E tests: `/e2e/` directory at project root
  - Named by user journey: `e2e/auth/login.spec.ts`
  - One spec file per feature flow: `e2e/{{feature_slug}}/{{flow}}.spec.ts`
- Mock handlers: `src/mocks/handlers/{{feature_slug}}.handlers.ts`
- Test utilities and custom render: `src/test-utils/`

## 5. Unit Test Standards

Define standards for:
- Selector tests: test input → output, no Redux store needed
- Utility tests: pure function → expected result
- Schema tests: valid input passes, invalid input fails with correct message
- Hook tests: use `renderHook`, assert state changes after actions

Template for Redux selector test:
```typescript
// {{entity}}Selectors.test.ts
describe('select{{Entity}}List', () => {
  it('returns items from state', () => { ... });
  it('returns empty array when state is empty', () => { ... });
});
```

## 6. Integration Test Standards

Define standards for component tests:
- Always use `userEvent` over `fireEvent`
- Always query by accessible role or label (avoid `getByTestId` unless unavoidable)
- Always mock API calls at the network layer (MSW handlers), not by mocking modules
- Always test loading state, success state, and error state for data-fetching components

Template structure:
```typescript
describe('{{ComponentName}}', () => {
  it('renders without crashing', () => { ... });
  it('displays loading state while fetching', () => { ... });
  it('displays data on successful fetch', () => { ... });
  it('displays error message on fetch failure', () => { ... });
  it('calls correct handler on user action', () => { ... });
});
```

## 7. E2E Test Standards

- Each spec file covers one complete user journey
- Use Page Object Model pattern for reusable selectors
- Seed test data before each test, clean up after
- Never rely on test order — each test must be independent
- Test on at least one mobile viewport in addition to desktop

Critical journeys to always cover (adapt names to project features):
- Login with valid credentials → reaches dashboard
- Login with invalid credentials → shows error
- Access protected route when unauthenticated → redirected to login
- Primary entity CRUD flow per feature (list → create → edit → delete)

## 8. Coverage Requirements

| Area | Minimum Coverage |
|------|-----------------|
| Utilities / pure functions | 90% |
| Redux selectors | 90% |
| Yup schemas | 85% |
| React components | 70% |
| API services | 60% |
| Overall project | 70% |

Coverage is measured on lines + branches. CI fails if thresholds are not met.

## 9. CI Integration

Based on `quality.ci_platform`, specify:
- Test commands to run in CI pipeline
- Coverage report artifact storage
- E2E test execution environment (headed vs headless)
- Test result reporting format (JUnit XML for CI visibility)
- Whether E2E tests run on every PR or only on merge to main

## 10. Performance Budget

Define enforceable performance thresholds. CI fails if any threshold is exceeded.

**Core Web Vitals targets (Lighthouse CI, measured on production build):**

| Metric | Budget | Measurement |
|--------|--------|-------------|
| LCP (Largest Contentful Paint) | ≤ 2.5s | p75, mobile throttled |
| FID / INP (Interaction to Next Paint) | ≤ 200ms | p75 |
| CLS (Cumulative Layout Shift) | ≤ 0.1 | p75 |
| Lighthouse Performance score | ≥ 80 | mobile |
| Lighthouse Accessibility score | ≥ 90 | mobile |

**Bundle size budgets (measured by bundler analysis):**

| Bundle | Budget |
|--------|--------|
| Initial JS (gzipped) | ≤ 200 KB |
| Initial CSS (gzipped) | ≤ 30 KB |
| Per-route lazy chunk | ≤ 100 KB |
| Total page weight (main route) | ≤ 500 KB |

**API response time budgets (measured by E2E tests and Supertest):**

| Endpoint type | Budget |
|--------------|--------|
| List/GET endpoints | ≤ 300ms p95 |
| Create/POST endpoints | ≤ 500ms p95 |
| Auth endpoints | ≤ 200ms p95 |
| File upload endpoints | ≤ 2000ms p95 |

**How to enforce:**
- Frontend: configure `lighthouserc.js` in project root with these budgets
- Bundle: configure `bundlesize` or `size-limit` in `package.json`
- Backend: add response-time assertions to Supertest specs
- CI fails if any budget is exceeded; `run-regression-tests.js` checks bundle and TS compile

Adjust these defaults based on `quality.deployment_target` — serverless cold starts
may require higher API budgets; high-traffic pages may require tighter LCP.

---

# CONSTRAINTS

- Do not generate actual test code — specification and patterns only.
- Do not recommend snapshot testing for anything other than pure presentational components.
- Do not recommend testing implementation details (internal state, private methods).
- Every agent-generated component, hook, slice, and service must have a co-located test file stub.

---

# OUTPUT FORMAT

Markdown document.
Title: **Test Strategy**
Save to: `.sdd/rules/frontend/test_strategy.md`
