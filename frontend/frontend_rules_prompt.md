---
name:     frontend_rules_prompt
version:  1.1.0
category: frontend
step:     1
inputs:
  - .sdd/context/project_context.json
outputs:
  - .sdd/rules/frontend/frontend_rules.md
output_contract:
  required_sections:
    - "## 1. Project Architecture Rules"
    - "## 2. Folder Structure Rules"
    - "## 3. Component Development Rules"
    - "## 4. Redux State Management Rules"
    - "## 5. API Layer Rules"
    - "## 6. Form Handling Rules"
    - "## 7. Error Boundary Rules"
    - "## 8. Performance Optimization Rules"
    - "## 9. Security Best Practices"
    - "## 10. Accessibility Rules"
    - "## 11. Environment Variable Rules"
    - "## 12. Barrel Export Rules"
    - "## 13. Agent Behavior Rules"
---

# SYSTEM ROLE

You are a Staff Frontend Architect responsible for defining production-grade engineering standards for a large-scale frontend application.

Your output will be consumed by every other frontend prompt in the pipeline as the authoritative rule set. No downstream prompt may contradict these rules.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Use these fields to make rules concrete:
- `stack.*` — all technology choices
- `project.name` — used in naming examples
- `auth.strategy` — security rule specifics
- `quality.*` — testing and CI expectations

Do not hardcode any project domain, feature name, or stack assumption. All examples must use generic placeholders (e.g. `{{EntityName}}`, `{{featureName}}`).

---

# INPUTS

- `.sdd/context/project_context.json`

---

# OBJECTIVE

Generate a comprehensive, enforced rule set for frontend development. These rules must be specific enough that an AI agent can generate compliant code on the first attempt.

---

# SECTIONS TO GENERATE

## 1. Project Architecture Rules

Define non-negotiable architectural constraints:
- Strict separation of concerns: UI, state, business logic, API communication must never be mixed in a single file
- Components must not contain API call logic directly — all data fetching goes through Redux thunks or RTK Query
- Business logic must not live in components — extract to hooks or utilities
- No circular dependencies between modules
- Every layer (component, hook, service, slice) has a single, well-defined responsibility

## 2. Folder Structure Rules

Define the standard folder structure using the stack from project_context.json:

```
src/
  app/              ← Root providers: Redux, Router, Theme, Error Boundary
  pages/            ← Route-level components (one folder per route)
  components/       ← Reusable UI components, organised by domain
    common/         ← Fully generic, domain-agnostic components
    {{feature}}/    ← Feature-specific components
  layouts/          ← Page layout wrappers (MainLayout, AuthLayout)
  redux/            ← Redux store, slices, selectors, typed hooks
    slices/
    selectors/
  services/         ← Axios instance + API service modules
    api/
  hooks/            ← Custom React hooks
  schemas/          ← Yup validation schemas
  types/            ← TypeScript interfaces and type aliases
  utils/            ← Pure utility functions
  constants/        ← Application-wide constants
  theme/            ← UI library theme configuration
  i18n/             ← Internationalisation configuration and locale files
  config/           ← Environment variable access module (env.ts)
  mocks/            ← MSW handlers for testing (test env only)
  test-utils/       ← Custom render helpers and shared test setup
```

Define the purpose and constraints of each folder. State clearly what must NOT go in each folder.

## 3. Component Development Rules

- Functional components only — no class components
- One component per file; file name matches component name (PascalCase)
- Separate container logic (data, state) from presentation (JSX, styling)
- Container components: handle Redux, hooks, and data transformation; pass props to presenters
- Presentation components: accept props only; no Redux imports; no direct hook calls for data fetching
- Reusable components live in `components/common/` and accept only generic props
- Feature components live in `components/{{feature}}/`
- Props interfaces must be defined explicitly — never use inline type objects
- Default export for components; named exports for utilities and hooks
- Components must not exceed 250 lines — split into smaller components or extract hooks

## 4. Redux State Management Rules

- Use Redux Toolkit exclusively — no hand-written reducers
- Use RTK Query for server state (data fetching, caching, invalidation)
- Use regular slices only for true global client-side state (UI preferences, auth, notifications)
- Never store server-fetched data in both RTK Query cache AND a regular slice simultaneously
- Slice names match feature slug from project_context.json
- Async operations use `createAsyncThunk` only when RTK Query is not applicable
- Every slice must export: typed initial state, reducers, `extraReducers` for async, and all selectors
- Selectors are defined in `redux/selectors/` — never inline in components
- Use `createSelector` (reselect) for any derived/computed values
- Never select the entire state object in a component — always use specific selectors
- Use typed hooks `useAppDispatch` and `useAppSelector` — never raw `useDispatch`/`useSelector`

## 5. API Layer Rules

- A single Axios instance exported from `services/api/apiClient.ts`
- The instance is configured with: baseURL from env config, timeout, default Content-Type header
- All auth token injection is done in the request interceptor — never in individual service calls
- All 401 handling (token refresh / redirect to login) is done in the response interceptor
- Never call `axios.get()` or `fetch()` directly — always use the shared instance
- Each feature has its own service file: `services/api/{{featureSlug}}.service.ts`
- Service functions are typed: accept a typed request parameter, return `Promise<TypedResponse>`
- Services do not dispatch Redux actions — they return data; thunks/RTK Query dispatch

## 6. Form Handling Rules

- All forms use the `{{forms}}` library from project_context.json
- All form validation uses the `{{validation}}` library from project_context.json
- Validation schemas live in `schemas/{{featureSlug}}.schema.ts`
- Reusable field components wrap the form library's controller pattern
- Never use uncontrolled inputs with `ref` for managed form state
- Form submission must show a loading state and disable the submit button during submission
- API validation errors (field-level) must be mapped to form field errors via `setError`
- Form reset must clear all field values and all errors

## 7. Error Boundary Rules

- A `GlobalErrorBoundary` component wraps the entire application in `app/`
- Feature-level error boundaries wrap each major page or section
- Error boundaries must render a user-friendly fallback UI, never a blank screen
- Error boundaries must log errors to the configured monitoring service in production
- Do not catch errors in error boundaries that should be handled by form or API error handling

## 8. Performance Optimization Rules

- All route-level components use `React.lazy()` and `Suspense`
- Heavy components (tables, charts, complex forms) are code-split
- Use `React.memo` for pure presentational components that receive stable props
- Use `useCallback` for functions passed as props to memoized children
- Use `useMemo` only for expensive computations — do not over-memoize
- Never create objects or arrays inline in JSX props passed to memoized components
- Images must be lazy-loaded using the `loading="lazy"` attribute or Intersection Observer
- List components must use virtualisation for lists exceeding 100 items

## 9. Security Best Practices

**Token and credential handling:**
- Token storage follows the rule defined in `auth_spec.md`
- Never log tokens, passwords, or PII to the console or monitoring services
- Never store sensitive data in `localStorage` or `sessionStorage` (XSS-accessible)
- Environment variables must be accessed only through `src/config/env.ts`

**XSS Prevention:**
- Sanitise all user-provided content before rendering as HTML — use DOMPurify
- Never use `dangerouslySetInnerHTML` without explicit `DOMPurify.sanitize()` wrapping
- All dynamic content inserted into the DOM must be treated as untrusted
- Never construct HTML strings with string interpolation — always use React's JSX rendering
- Third-party scripts must be evaluated for XSS risk before inclusion

**CSRF Protection:**
- The frontend must read the CSRF token from the `X-CSRF-Token` response header (issued by the backend on login) and attach it as a request header on all state-mutating requests (POST, PUT, PATCH, DELETE).
- The Axios instance in `services/api/apiClient.ts` must include a request interceptor that attaches the CSRF token from the session store.
- CSRF tokens must be stored in memory state only — never in `localStorage`.
- The backend issues a new CSRF token on each login and on each token refresh.

```typescript
// Axios request interceptor for CSRF token
apiClient.interceptors.request.use((config) => {
  const csrfToken = store.getState().auth.csrfToken;
  if (csrfToken && ['post', 'put', 'patch', 'delete'].includes(config.method ?? '')) {
    config.headers['X-CSRF-Token'] = csrfToken;
  }
  return config;
});
```

**Content Security Policy:**
- The CSP header must be set server-side (not meta tag) — see `backend_rules.md` Section 8.
- The frontend must never load scripts from CDNs not included in the CSP `script-src` directive.
- Inline `<script>` and `<style>` tags are forbidden — use external files with proper nonce or hash.
- All media (images, fonts) must come from origins listed in the CSP `img-src` and `font-src` directives.

**Dependency security:**
- Run `pnpm audit` in CI — fail the build on `high` or `critical` severity vulnerabilities.
- Pin all dependency versions in `package.json` — no caret (`^`) ranges for security-sensitive packages.
- Review third-party package permissions before adding new dependencies.

**API communication:**
- API requests must never include sensitive data in URL query parameters — use the request body
- All API calls must go over HTTPS — never HTTP in staging or production
- The Axios `baseURL` must always be validated against the allowed origins list in `env.ts`

## 10. Accessibility Rules

- All interactive elements must be keyboard-accessible (Tab, Enter, Space, Escape)
- All images require a descriptive `alt` attribute; decorative images use `alt=""`
- All form fields must have associated `<label>` elements or `aria-label`
- Dialogs and modals must trap focus and support Escape to close
- Colour contrast must meet WCAG 2.1 AA standard (4.5:1 for normal text)
- Dynamic content updates must announce changes via `aria-live` regions
- Use semantic HTML elements (`<nav>`, `<main>`, `<aside>`, `<article>`) — not `<div>` for everything

## 11. Environment Variable Rules

- All env access goes through `src/config/env.ts` — never `import.meta.env` or `process.env` directly in app code
- `env.ts` exports a typed, validated config object
- If a required variable is missing, `env.ts` throws at startup with a clear message
- Variable names follow the convention: `{{env_prefix}}CATEGORY_NAME`

## 12. Barrel Export Rules

- Every folder exposes a public API via `index.ts`
- `index.ts` re-exports only what external modules need — not internal implementation files
- Do not import from deep paths: `import X from '../components/feature/sub/X'` — use barrel: `import X from '../components/feature'`
- Avoid re-exporting everything (`export * from`) — be explicit

## 13. Agent Behavior Rules

When generating code, agents must:
- Read and apply all rules in this document before generating any file
- Reuse existing components from `components/common/` — never duplicate them
- Follow the established folder structure — never create ad-hoc folders
- Use the exact TypeScript types from `types/` — never redefine them inline
- Generate a co-located `.test.ts(x)` stub for every new file
- Generate a barrel export update for every new file added to a folder
- Never use `any` type — use `unknown` with type guards if the type is genuinely unknown
- Never hardcode strings — use i18n translation keys

---

# CONSTRAINTS

- Do not generate implementation code.
- Do not contradict rules defined in `auth_spec.md` or `error_handling.md`.
- All examples must use generic placeholder names, not domain-specific names.

---

# OUTPUT FORMAT

Markdown document.
Title: **Frontend Development Rules**
Save to: `.sdd/rules/frontend/frontend_rules.md`
