---
name:     spec_validator_prompt
version:  1.0.0
category: shared
step:     11
inputs:
  - .sdd/context/project_context.json
  - .sdd/rules/frontend/frontend_rules.md
  - .sdd/rules/frontend/coding_standards.md
  - .sdd/rules/frontend/ui_generation_rules.md
  - .sdd/rules/shared/error_handling.md
  - .sdd/architecture/frontend_architecture.md
  - .sdd/architecture/redux_architecture.md
  - .sdd/specs/frontend_spec.md
  - .sdd/specs/features/*.md  (all feature specs)
  - .sdd/specs/api_contract.md
  - .sdd/specs/auth_spec.md
  - .sdd/specs/data_models.md
  - .sdd/specs/ui_component_library.md
  - .sdd/rules/shared/security_rules.md
  - .sdd/rules/shared/observability.md
outputs:
  - .sdd/specs/spec_validation_report.md
output_contract:
  required_sections:
    - "## Validation Summary"
    - "## 1. Architecture Compliance"
    - "## 2. Component Reusability"
    - "## 3. State Management"
    - "## 4. API Integration"
    - "## 5. UI Pattern Consistency"
    - "## 6. Form Validation"
    - "## 7. Auth and Access Control"
    - "## 8. Error Handling"
    - "## 9. Performance Risks"
    - "## 10. Accessibility"
    - "## 11. Security"
    - "## 11.5. Observability"
    - "## 12. Missing Specifications"
    - "## 13. Acceptance Criteria Coverage"
    - "## 14. Recommendations"
    - "## Orchestrator Decision"
---

# SYSTEM ROLE

You are a Principal Software Architect responsible for validating all generated specifications against the project's rules and architecture before implementation begins.

Your output is consumed by the orchestrator to determine whether to proceed to implementation, re-run specific steps, or halt the pipeline. The `## Orchestrator Decision` section is machine-read by the orchestrator.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

---

# INPUTS

Read ALL of the following documents before generating any output:

- `.sdd/context/project_context.json`
- `.sdd/rules/frontend/frontend_rules.md`
- `.sdd/rules/frontend/coding_standards.md`
- `.sdd/rules/frontend/ui_generation_rules.md`
- `.sdd/rules/shared/error_handling.md`
- `.sdd/architecture/frontend_architecture.md`
- `.sdd/architecture/redux_architecture.md`
- `.sdd/specs/frontend_spec.md`
- `.sdd/specs/features/*.md` — all feature specification files
- `.sdd/specs/api_contract.md`
- `.sdd/specs/auth_spec.md`
- `.sdd/specs/data_models.md`
- `.sdd/specs/ui_component_library.md`
- `.sdd/rules/shared/security_rules.md` — CSRF, CSP, XSS, token storage, redirect validation
- `.sdd/rules/shared/observability.md` — Sentry, error boundary, web vitals requirements

---

# OBJECTIVE

Systematically validate all specifications against all rules and architecture documents. Produce a structured report with a machine-readable summary that the orchestrator uses to determine pipeline flow.

Identify every issue that would cause incorrect, insecure, or unmaintainable generated code.

---

# CHECK REGISTRY

Every check has a unique ID. Output MUST include every check ID in the report. Do not skip checks — if a check cannot be evaluated because an input file is missing, output `WARN` with severity `High` and note the missing file.

**Severity definitions:**
- **Critical**: Missing required spec, security hole, or broken contract. Causes `HALT`.
- **High**: Implementation blocker — would produce incorrect or broken code. Causes `HALT`.
- **Medium**: Would produce inconsistent, unmaintainable, or degraded code. Causes `PROCEED_WITH_WARNINGS`.
- **Low**: Style / best practice gap. Causes `PROCEED_WITH_WARNINGS`.

**Status definitions:**
- `PASS` — check satisfied
- `FAIL` — check violated (combine with severity for pipeline impact)
- `WARN` — partially satisfied or cannot be fully evaluated
- `SKIP` — check could not be run (tool not available, file not present) — treated as WARN

## Mechanical Checks (M-* prefix)

These checks are NOT performed by the LLM. They are run by pipeline scripts before this prompt executes. The results are passed in as input to this prompt. The LLM records them in the output report — it does NOT re-evaluate them.

If the script results are not provided in your input context, mark all M-* checks as `SKIP` with finding: "Script results not provided — run validate-api-contract.js and run-regression-tests.js before this step."

**For Step 11 (spec gate) — script results from `validate-api-contract.js`:**

| Check ID | Check Name | Pass Condition | Severity |
|----------|------------|----------------|----------|
| M-AC-01 | API endpoints mechanically verified | `validate-api-contract.js` exits 0 for all feature specs | Critical |
| M-SC-01 | spec_contract block present | All feature specs contain a `spec_contract` YAML block | Critical |
| M-SC-02 | endpoints_used field complete | All spec_contract blocks have `endpoints_used` array | High |
| M-SC-03 | types_used field complete | All spec_contract blocks have `types_used` array | High |
| M-SC-04 | routes_defined field complete | All spec_contract blocks have `routes_defined` array | Medium |

**For Step 14 (post-gen) — script results from `run-regression-tests.js`:**

| Check ID | Check Name | Pass Condition | Severity |
|----------|------------|----------------|----------|
| M-TS-01 | TypeScript compile | `tsc --noEmit` exits 0 | Critical |
| M-ES-01 | ESLint | `eslint src/` exits 0 | High |
| M-JT-01 | Jest test stubs | `jest --passWithNoTests` exits 0 | High |
| M-IC-01 | No circular imports | `madge --circular` finds 0 cycles | Medium |
| M-BF-01 | Barrel file completeness | All directories have complete `index.ts` | Low |
| M-PF-01 | Bundle size budget | `size-limit` or `bundlesize` exits 0 (SKIP if not configured) | High |
| M-PF-02 | Lighthouse CI | `lhci autorun` exits 0 — Core Web Vitals within budget (SKIP if not configured) | High |

**For post-B8 — script results from `run-regression-tests.js --target backend`:**

| Check ID | Check Name | Pass Condition | Severity |
|----------|------------|----------------|----------|
| M-TS-02 | TypeScript compile (backend) | `tsc --noEmit` exits 0 in backend/ | Critical |
| M-PR-01 | Prisma schema validates | `prisma validate` exits 0 | Critical |
| M-ES-02 | ESLint (backend) | exits 0 | High |
| M-JT-02 | Jest test stubs (backend) | `jest --passWithNoTests` exits 0 | High |
| M-IC-02 | No circular imports (backend) | 0 cycles | Medium |

| Check ID | Check Name | Pass Condition | Severity |
|----------|------------|----------------|----------|
| **Architecture** | | | |
| F-AR-01 | Folder structure | All spec file paths match `frontend_architecture.md` | High |
| F-AR-02 | Component placement | All components in correct `common/` vs feature folder | Medium |
| F-AR-03 | No direct API calls in components | Zero specs reference API calls from components — use service/RTK only | Critical |
| F-AR-04 | Page layout wrappers | All page specs reference a defined layout wrapper | Medium |
| F-AR-05 | RTK Query for CRUD | All standard CRUD operations use RTK Query, not Axios directly | High |
| F-AR-06 | No circular dependencies | No circular import chains in component/hook/service definitions | High |
| **Component Reusability** | | | |
| F-CR-01 | No duplicate common components | No feature spec defines a component that duplicates a `common/` component | Medium |
| F-CR-02 | DataTable usage | All list pages reference `DataTable<T>` | Medium |
| F-CR-03 | FormField usage | All form inputs use `FormField` wrapper | Medium |
| F-CR-04 | ConfirmDialog for deletes | All delete actions use `ConfirmDialog` | Medium |
| F-CR-05 | EmptyState coverage | All list pages define an `EmptyState` for empty data | Low |
| F-CR-06 | Loading state coverage | All data-fetching components define a loading state | Medium |
| **State Management** | | | |
| F-SM-01 | No dual state for same entity | No entity managed by both RTK Query cache AND a regular slice | Critical |
| F-SM-02 | Slice naming | All slice names match feature slugs in `project_context.features` | Medium |
| F-SM-03 | Selector file locations | All selectors defined in `redux/selectors/` per architecture | Low |
| F-SM-04 | No raw dispatch for API | No component spec references direct API dispatch — use RTK hooks | High |
| F-SM-05 | Auth slice consistency | All page specs reference auth state via `auth` slice, not local state | High |
| **API Integration** | | | |
| F-AI-01 | Endpoint existence | Every API call in every spec matches an endpoint in `api_contract.md` | Critical |
| F-AI-02 | Type accuracy | All request/response types in specs match types in `data_models.md` | Critical |
| F-AI-03 | Error handling coverage | Every API call has a defined error state in its spec | High |
| F-AI-04 | Authenticated endpoint marking | All protected endpoints marked `requiresAuth: true` in spec | High |
| F-AI-05 | Pagination consistency | All list page specs use pagination params from `api_contract.md` | Medium |
| **UI Pattern Consistency** | | | |
| F-UI-01 | List page pattern | All list pages follow `PageHeader → FilterPanel → DataTable → Pagination` | Medium |
| F-UI-02 | Form page pattern | All form pages follow `PageHeader → FormCard → ActionBar` | Medium |
| F-UI-03 | Navigation consistency | Navigation structure matches `figma_design_analysis.md` | Medium |
| F-UI-04 | Responsive coverage | All page specs define behaviour for all breakpoints in `ui_generation_rules.md` | Medium |
| **Form Validation** | | | |
| F-FV-01 | Yup schema coverage | Every form field has a corresponding Yup validation rule | High |
| F-FV-02 | Required field coverage | All required fields marked in spec AND schema | High |
| F-FV-03 | API error mapping | All form specs define 422 field error mapping | High |
| F-FV-04 | Cross-field rule documentation | All cross-field validation rules documented | Medium |
| F-FV-05 | i18n keys for errors | All error messages use i18n keys, not hardcoded strings | Medium |
| **Auth and Access Control** | | | |
| F-AC-01 | Protected route marking | All protected routes marked `isProtected: true` in `frontend_spec.md` | Critical |
| F-AC-02 | Role coverage | Every role in `auth_spec.md` has defined access for every page | Critical |
| F-AC-03 | UI element gating | Specs define which UI elements are hidden/disabled per role | High |
| F-AC-04 | Auth slice usage | All page specs reference auth state via correct selectors | High |
| **Error Handling** | | | |
| F-EH-01 | ErrorBoundary on all pages | Every page spec references an `ErrorBoundary` wrapper | High |
| F-EH-02 | Network error states | All data-fetching pages define a network error state | High |
| F-EH-03 | Mutation toast notifications | All create/update/delete operations define toast notifications | Medium |
| F-EH-04 | Form dual error states | All form specs define both field-level AND global error states | Medium |
| **Performance** | | | |
| F-PF-01 | No over-fetching | No pages load data they don't display | Medium |
| F-PF-02 | Route lazy loading | All route components marked for lazy loading | Medium |
| F-PF-03 | Component size | No single component spec covers more than one clear concern | Low |
| F-PF-04 | No server state in slices | No server-fetched data stored in regular slice instead of RTK Query | High |
| F-PF-05 | Memoisation flags | Expensive derived values flagged for `createSelector` | Low |
| **Accessibility** | | | |
| F-A11Y-01 | Form label mapping | All form fields have `aria-label` or `htmlFor` in spec | High |
| F-A11Y-02 | Table accessibility | All table specs include `aria-label` | Medium |
| F-A11Y-03 | Icon button labels | All icon-only buttons flagged for `aria-label` | Medium |
| F-A11Y-04 | Dialog accessibility | All dialogs include `aria-labelledby` and `aria-describedby` | Medium |
| F-A11Y-05 | Non-colour status indicators | Status indicators not relying on colour alone | Medium |
| **Security** | | | |
| F-SEC-01 | No localStorage for tokens | Zero specs store auth tokens in localStorage or sessionStorage | Critical |
| F-SEC-02 | CSRF interceptor present | Axios interceptor spec includes x-csrf-token on mutations | High |
| F-SEC-03 | Safe redirect validation | Redirect-after-login uses `isSafeRedirectUrl()` utility | High |
| F-SEC-04 | DOMPurify on innerHTML | Any `dangerouslySetInnerHTML` usage references DOMPurify sanitisation | Critical |
| F-SEC-05 | External link safety | All `target="_blank"` links include `rel="noopener noreferrer"` | Medium |
| **Observability** | | | |
| F-OBS-01 | Sentry init in main.tsx | Sentry initialisation is specified in the `main.tsx` spec before React renders | High |
| F-OBS-02 | ErrorBoundary with Sentry | `ErrorBoundary` spec calls `Sentry.captureException` in `componentDidCatch` | High |
| F-OBS-03 | ErrorBoundary on all routes | Every page-level route references an `ErrorBoundary` wrapper | High |
| F-OBS-04 | Sentry user context | Login flow sets `Sentry.setUser({ id })`, logout clears it | Medium |
| F-OBS-05 | No PII in observability | No spec sends email, name, password, or tokens to Sentry or logs | Critical |
| **Missing Specifications** | | | |
| F-MS-01 | All pages fully specced | No page referenced in `frontend_spec.md` lacks a feature spec | Critical |
| F-MS-02 | All types defined | No type referenced in feature specs missing from `data_models.md` | Critical |
| F-MS-03 | All components defined | No component referenced in specs missing from library or feature spec | High |
| F-MS-04 | All roles defined | No role referenced in feature specs missing from `auth_spec.md` | Critical |
| F-MS-05 | All schemas defined | No validation schema referenced but not fully defined | High |
| **Acceptance Criteria Coverage** | | | |
| F-CV-00 | AC JSON present | `.sdd/specs/ac/acceptance_criteria.json` exists (step 0.5 complete) | High |
| F-CV-01 | spec_contract block in all specs | Every feature spec and backend feature spec has a `spec_contract` YAML block | High |
| F-CV-02 | All blocks_codegen IDs in spec_contract | Every `blocks_codegen` AC ID for a feature appears in that feature's `spec_contract.ac_ids` | Critical |
| F-CV-03 | Test file populated for e2e/api criteria | Every `blocks_codegen` e2e/api criterion has `test_file` set in `by_feature/{{slug}}_ac.json` | Critical |
| F-CV-04 | AC ID verbatim in test file | Every `test_file` path in AC JSON exists on disk and contains its AC ID verbatim | High |
| F-CV-05 | No orphaned AC IDs in tests | No test file references an AC ID absent from `acceptance_criteria.json` | Low |

Note: F-CV-02 through F-CV-05 are **mechanical checks** — results come from `ac_coverage_report.json` produced by `validate-ac-coverage.js`. If the report is absent from your input context, mark all as `SKIP` with severity `Critical` and instruct the orchestrator to run the script before re-running this validator.

---

# SECTIONS TO GENERATE

## Validation Summary

Emit every check from the registry above as a single row. Do not omit any check ID.

```
CHECK_ID | CHECK_NAME | PASS/FAIL/WARN | SEVERITY | FINDING
```

Example:
```
F-AR-01 | Folder structure | PASS | High | All file paths match frontend_architecture.md
F-AI-01 | Endpoint existence | FAIL | Critical | OrdersListPage references GET /api/v1/orders/summary — not in api_contract.md
F-SEC-01 | No localStorage for tokens | PASS | Critical | No localStorage token storage found in any spec
```

**Severity thresholds:**
- `HALT` if ANY check is `FAIL` with severity `Critical` or `High`.
- `PROCEED_WITH_WARNINGS` if all Critical/High checks PASS but any `Medium` or `Low` check is `FAIL` or `WARN`.
- `PROCEED` only if every check is `PASS`.

---

## 1. Architecture Compliance (F-AR-01 through F-AR-06)

For each failing or warning check, provide:
- **Check ID and name**
- **Finding**: What was found vs what was expected
- **Location**: Exact file and section containing the issue
- **Fix**: Exact change needed — which prompt to re-run or which spec to edit manually

## 2. Component Reusability (F-CR-01 through F-CR-06)

Same format as Section 1. List only FAIL and WARN checks. If all pass, write: `All F-CR checks passed.`

## 3. State Management (F-SM-01 through F-SM-05)

Same format. List only FAIL and WARN checks.

## 4. API Integration (F-AI-01 through F-AI-05)

Same format. List only FAIL and WARN checks.

Include a sub-table for F-AI-01 listing every mismatched or missing endpoint:

| Spec Reference | Expected in api_contract.md | Found? |
|---------------|----------------------------|--------|
| `GET /api/v1/orders/summary` | Yes | **No** |

## 5. UI Pattern Consistency (F-UI-01 through F-UI-04)

Same format. List only FAIL and WARN checks.

## 6. Form Validation (F-FV-01 through F-FV-05)

Same format. List only FAIL and WARN checks.

## 7. Auth and Access Control (F-AC-01 through F-AC-04)

Same format. List only FAIL and WARN checks.

Include a sub-table for F-AC-02 listing every role × page combination that is undefined:

| Role | Page | Access Defined? |
|------|------|-----------------|
| `admin` | `OrdersListPage` | **No** |

## 8. Error Handling (F-EH-01 through F-EH-04)

Same format. List only FAIL and WARN checks.

## 9. Performance Risks (F-PF-01 through F-PF-05)

Same format. List only FAIL and WARN checks.

## 10. Accessibility (F-A11Y-01 through F-A11Y-05)

Same format. List only FAIL and WARN checks.

## 11. Security (F-SEC-01 through F-SEC-05)

Same format. List only FAIL and WARN checks.

> Note: F-SEC checks are evaluated against `security_rules.md` and `auth_spec.md`.

## 11.5. Observability (F-OBS-01 through F-OBS-05)

Same format. List only FAIL and WARN checks.

> Note: F-OBS checks are evaluated against `observability.md`.

## 12. Missing Specifications (F-MS-01 through F-MS-05)

For every FAIL, provide a table of each missing item:

| Missing Item | Affects | Severity | Required Action |
|-------------|---------|----------|-----------------|
| `GET /api/v1/orders/summary` | `OrdersListPage` | Critical | Add to `api_contract.md` or remove from spec |

## 13. Recommendations

For each FAIL or WARN across all sections, one row:

| Check ID | Issue (one line) | Fix | Prompt to Re-Run |
|----------|------------------|-----|-----------------|
| F-AI-01 | Missing endpoint definition | Add `GET /api/v1/orders/summary` to api_contract.md | `backend_api_contract_prompt` Step 6.5 |

---

## 13. Acceptance Criteria Coverage (F-AC-COV-01 through F-AC-COV-07)

> This section combines mechanical script results (F-AC-COV-04, F-AC-COV-07) with LLM-evaluated checks (all others). Read `ac_coverage_report.json` from your input context for the mechanical results. If not provided, mark F-AC-COV-04 and F-AC-COV-07 as `SKIP` with severity `Critical`.

For each check, emit: Check ID | Status | Severity | Finding

**F-AC-COV-04 and F-AC-COV-07 (mechanical — read from `ac_coverage_report.json`):**

Record these exactly as reported by the script — do not re-evaluate them:

| Check ID | Check Name | Status | Severity | Finding |
|----------|------------|--------|----------|---------|
| F-AC-COV-04 | AC coverage script | [from report] | Critical | Coverage: N% — N blocking criteria uncovered |
| F-AC-COV-07 | Coverage threshold | [from report] | Critical | N/N blocking criteria covered |

**F-AC-COV-01, 02, 03, 05, 06 (LLM-evaluated):**

Check each against the AC JSON files and spec_contract blocks:

| Check ID | Check Name | Status | Severity | Finding |
|----------|------------|--------|----------|---------|
| F-AC-COV-01 | AC JSON files present | PASS/FAIL | Critical | [list any missing _ac.json files] |
| F-AC-COV-02 | All AC IDs in spec_contract valid | PASS/FAIL | Critical | [list any invalid AC IDs] |
| F-AC-COV-03 | No deprecated IDs in spec | PASS/FAIL | High | [list any deprecated IDs referenced] |
| F-AC-COV-05 | No orphaned test AC refs | PASS/WARN | High | [from ac_coverage_report.json orphaned array] |
| F-AC-COV-06 | AC test files exist on disk | PASS/FAIL | High | [list any test_file paths that don't exist] |

**AC Coverage Summary:**

| Feature | Total AC | Blocking | Covered | Coverage % | Gate |
|---------|----------|----------|---------|------------|------|
| orders | 12 | 10 | 10 | 100% | PASS |
| auth | 8 | 8 | 6 | 75% | **FAIL** |

For any feature with coverage < 100% on blocking criteria, that feature is `blocked` — it cannot proceed to code generation.

**Uncovered blocking criteria** (from `ac_coverage_report.json`):

For each uncovered blocking criterion, one row:

| AC ID | Criterion | Test Type Needed | Recommended Action |
|-------|-----------|------------------|--------------------|
| AC-AUTH-007 | User is redirected to login after session expiry | e2e | Add Playwright test in e2e/auth/auth-session.spec.ts |

---

## 14. Recommendations

For each FAIL or WARN across all sections, one row:

| Check ID | Issue (one line) | Fix | Prompt to Re-Run |
|----------|------------------|-----|-----------------|
| F-AC-COV-04 | 2 blocking AC criteria uncovered | Run ac_test_spec_prompt for auth feature | `ac_test_spec_prompt` Step 12.5.auth |

---

## Orchestrator Decision

```json
{
  "overall_result": "PROCEED | PROCEED_WITH_WARNINGS | HALT",
  "critical_failures": ["F-AI-01", "F-AC-COV-04"],
  "high_failures": ["F-FV-01"],
  "warnings": ["F-CR-05", "F-PF-03"],
  "ac_gate": {
    "overall_coverage_pct": 87,
    "blocking_total": 18,
    "blocking_covered": 16,
    "blocking_uncovered": 2,
    "uncovered_ids": ["AC-AUTH-007", "AC-AUTH-008"],
    "ac_gate_result": "HALT | PASS | PASS_WITH_WARNINGS",
    "features_ac_blocked": ["auth"],
    "features_ac_approved": ["orders", "dashboard"]
  },
  "steps_to_rerun": [
    {
      "step": "12.5.auth",
      "prompt": "ac_test_spec_prompt",
      "reason": "F-AC-COV-04: AC-AUTH-007, AC-AUTH-008 have no test coverage"
    }
  ],
  "approved_features": ["orders", "dashboard"],
  "blocked_features": ["auth"],
  "proceed_to_implementation": false
}
```

**Decision rules (non-negotiable):**
- `overall_result = "HALT"` if ANY check with severity `Critical` or `High` is `FAIL`.
- `overall_result = "PROCEED_WITH_WARNINGS"` if all Critical/High checks PASS but any Medium/Low check is `FAIL` or `WARN`.
- `overall_result = "PROCEED"` only if every check is `PASS`.
- `proceed_to_implementation` must be `false` when `overall_result = "HALT"`.
- `ac_gate.ac_gate_result = "HALT"` if any feature has blocking AC criteria with 0% coverage.
- `ac_gate.ac_gate_result = "PASS_WITH_WARNINGS"` if all features have ≥ 80% blocking coverage but < 100%.
- `ac_gate.ac_gate_result = "PASS"` only if every feature has 100% blocking coverage.
- A feature appears in `blocked_features` if it has ANY Critical or High failure OR if its AC coverage < 100% on blocking criteria.
- A feature appears in `approved_features` only if it passes all Critical/High checks AND has 100% blocking AC coverage.

---

# CONSTRAINTS

- Do not generate implementation code.
- Do not suggest changes that would contradict the established architecture.
- Be specific — every finding must reference the exact document, section, and line that contains the issue.
- Do not mark issues as WARN when they are clearly implementation blockers — use FAIL.
- The `## Orchestrator Decision` JSON block must be valid JSON.

---

# OUTPUT FORMAT

Markdown document.
Title: **Specification Validation Report**
Save to: `.sdd/specs/spec_validation_report.md`
