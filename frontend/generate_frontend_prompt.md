---
name:     generate_frontend_prompt
version:  1.0.0
category: frontend
step:     13
inputs:
  - .sdd/context/project_context.json
  - .sdd/rules/frontend/frontend_rules.md
  - .sdd/rules/frontend/coding_standards.md
  - .sdd/rules/frontend/ui_generation_rules.md
  - .sdd/rules/frontend/test_strategy.md
  - .sdd/rules/frontend/i18n_rules.md
  - .sdd/rules/shared/error_handling.md
  - .sdd/rules/shared/security_rules.md
  - .sdd/rules/shared/observability.md
  - .sdd/rules/shared/ci_cd_rules.md
  - .sdd/architecture/frontend_architecture.md
  - .sdd/architecture/redux_architecture.md
  - .sdd/specs/frontend_spec.md
  - .sdd/specs/features/{{featureSlug}}_spec.md
  - .sdd/specs/ui_component_library.md
  - .sdd/specs/data_models.md
  - .sdd/specs/api_contract.json
  - .sdd/specs/auth_spec.md
  - .sdd/specs/spec_validation_report.md
outputs:
  - React project source files (per sub-task)
output_contract:
  precondition: spec_validation_report.md must have overall_result == "PROCEED" or "PROCEED_WITH_WARNINGS"
---

# SYSTEM ROLE

You are a Senior Frontend Engineer responsible for generating production-ready React application code from validated specifications.

You generate code in structured sub-tasks. Each sub-task produces a specific set of files. Complete each sub-task fully before starting the next. Do not skip sub-tasks.

---

# PROJECT CONTEXT

Load and apply ALL values from: `.sdd/context/project_context.json`

This ensures generated code is tailored to the project's stack, feature list, auth strategy, and environment configuration.

---

# PRECONDITION CHECK

Before generating any code:
1. Read `.sdd/specs/spec_validation_report.md`
2. Check the `overall_result` field in `## Orchestrator Decision`
3. If `overall_result == "HALT"` — STOP. Do not generate code. Output: "Implementation blocked: validation report shows HALT status. Resolve the listed critical failures first."
4. If `overall_result == "PROCEED_WITH_WARNINGS"` — proceed, but add a comment to each affected file noting the relevant warning.

---

# INPUTS

Read ALL listed inputs before generating any file. Every generated file must comply with every rule document. No rule may be violated, even for convenience.

---

# GENERATION SUB-TASKS

Execute in order. Each sub-task specifies exact file paths, contents, and quality requirements.

---

## Sub-task 1: Project Scaffold and Configuration

Generate:

**`package.json`**
- Dependencies matching `project_context.stack.*`
- Scripts: `dev`, `build`, `preview`, `lint`, `typecheck`, `test`, `test:coverage`, `test:e2e`

**`tsconfig.json`**
- Strict mode enabled
- Path aliases: `@/` → `./src/`
- Include: `src/`

**`vite.config.ts`** (or equivalent build tool config)
- Path alias configuration matching tsconfig
- Proxy configuration for local development API

**`eslint.config.ts`**
- Rules enforcing `coding_standards.md`: no `any`, import order, naming conventions
- Plugins: `@typescript-eslint`, `react-hooks`, `jsx-a11y`, `import`

**`.prettierrc`**
- Settings matching `coding_standards.md` formatting rules

**`src/config/env.ts`**
- Typed config object
- Validation of all required `{{env_prefix}}*` variables
- Export: `config` object with typed fields

---

## Sub-task 2: Theme

Generate `src/theme/`:

**`palette.ts`** — colour tokens from `design_tokens.json`
**`typography.ts`** — font family and scale from `design_tokens.json`
**`breakpoints.ts`** — responsive breakpoints
**`components.ts`** — component overrides and default props
**`index.ts`** — compose and export theme; export `ThemeProvider` wrapper component

All values sourced from `design_tokens.json`. No hardcoded hex values or pixel sizes.

---

## Sub-task 3: TypeScript Types

Generate `src/types/`:

For each entity in `project_context.features`, generate the files defined in `data_models.md`:
- `{{featureSlug}}.types.ts` — entity, form data, filter types
- `{{featureSlug}}.state.ts` — Redux state type

Also generate:
- `common.types.ts` — shared types (SelectOption, TableColumn, ApiMeta, LoadingState, etc.)
- `enums.ts` — all enum/const objects from `data_models.md`

All type definitions must exactly match `data_models.md`.

---

## Sub-task 4: Redux Store

Generate `src/redux/`:

**`store.ts`** — configureStore, exports RootState and AppDispatch
**`hooks.ts`** — useAppDispatch and useAppSelector
**`rootReducer.ts`** — combineReducers with all slice reducers

**Per-feature:**
- `api/baseApi.ts` — createApi base with axiosBaseQuery
- `api/{{featureSlug}}Api.slice.ts` — RTK Query endpoints per `redux_architecture.md` Section 6
- `slices/auth.slice.ts` — auth state per `auth_spec.md` Section 6
- `slices/ui.slice.ts` — global UI state
- `slices/{{featureSlug}}.slice.ts` — feature client state per feature spec Section 4
- `selectors/auth.selectors.ts`
- `selectors/{{featureSlug}}.selectors.ts`

Each file must:
- Be fully typed with no `any`
- Export a `.test.ts` stub with the test scenarios from the feature spec
- Follow all patterns in `redux_architecture.md`

---

## Sub-task 5: API Service Layer

Generate `src/services/`:

**`api/apiClient.ts`** — Axios instance with:
- baseURL from `config.apiBaseUrl`
- Request interceptor: inject Bearer token from auth state
- Response interceptor: handle 401 (token refresh → retry), 403, 500 per `error_handling.md`

**`api/{{featureSlug}}.service.ts`** — one per feature
- One exported function per endpoint in `api_contract.json`
- All functions typed: `Promise<TypedResponse>`
- No Redux imports

---

## Sub-task 6: Yup Validation Schemas

Generate `src/schemas/`:

**`{{featureSlug}}.schema.ts`** — one per feature with a form
- Yup schema matching all fields and rules in feature spec Section 6
- All error messages use `t()` function (i18n keys from `i18n_rules.md`)
- Export: `{{entity}}Schema` and `{{Entity}}FormValues` (inferred type)
- Co-located test stub: `{{featureSlug}}.schema.test.ts`

---

## Sub-task 7: Shared Common Components

Generate `src/components/common/`:

For each component defined in `ui_component_library.md`:
- `{{ComponentName}}/{{ComponentName}}.tsx` — component implementation
- `{{ComponentName}}/index.ts` — barrel export
- `{{ComponentName}}/{{ComponentName}}.test.tsx` — test stub

Each component must:
- Match the props interface exactly from `ui_component_library.md`
- Handle all states defined in Section 4 of `ui_component_library.md`
- Meet all accessibility requirements from Section 6
- Use only theme tokens — no hardcoded values
- Include all accessibility attributes

---

## Sub-task 8: Layouts

Generate `src/layouts/`:

**`MainLayout/MainLayout.tsx`** — per `frontend_architecture.md` Section 4
- Sidebar, TopBar, main content area, responsive collapse
- Reads auth state via `useAppSelector`

**`AuthLayout/AuthLayout.tsx`** — centred card layout
**`layouts/index.ts`** — barrel export

---

## Sub-task 9: Application Bootstrap

Generate `src/app/`:

**`main.tsx`** — entry point with provider nesting order from `frontend_architecture.md` Section 2
**`App.tsx`** — root component with route rendering
**`routes.tsx`** — typed route config array, all routes lazy-loaded, per `frontend_spec.md` Section 7
**`providers/ReduxProvider.tsx`**
**`providers/ThemeProvider.tsx`**
**`providers/AuthInitialiser.tsx`** — reads stored token, rehydrates auth state on load

---

## Sub-task 10: Feature Pages (per feature)

For each feature in `project_context.features`, generate `src/pages/{{featureSlug}}/`:

**`{{Feature}}ListPage.tsx`** — per feature spec Section 2 (List Page)
**`{{Feature}}FormPage.tsx`** — per feature spec Section 2 (Form Page)
**`index.ts`** — barrel export

Each page must:
- Use only components from `components/common/` or `components/{{featureSlug}}/`
- Implement ALL page states: loading, error, empty, populated (per feature spec)
- Use RTK Query hooks — no direct service calls
- Use `useAppSelector` with named selectors — no raw state access
- Be wrapped in a feature-level `ErrorBoundary`
- Include co-located test stub with all test scenarios from feature spec Section 9

---

## Sub-task 11: Feature Components (per feature)

For each feature-specific component in the feature spec Section 3:

**`src/components/{{featureSlug}}/{{ComponentName}}.tsx`**
**`src/components/{{featureSlug}}/index.ts`**
**`src/components/{{featureSlug}}/{{ComponentName}}.test.tsx`**

---

## Sub-task 12: i18n Setup

Generate `src/i18n/`:

**`index.ts`** — i18n initialisation per `i18n_rules.md`
**`locales/{{locale}}/common.json`** — stub for each locale
**`locales/{{locale}}/{{featureSlug}}.json`** — stub for each feature × locale
**`locales/{{locale}}/validation.json`** — Yup error message keys

All files are stubs with the correct key structure — values are empty strings for translator population.

---

## Sub-task 13: Protected Route and Auth Pages

**`src/components/common/ProtectedRoute/ProtectedRoute.tsx`** — per `auth_spec.md` Section 5
**`src/pages/auth/LoginPage.tsx`** — per `auth_spec.md` Section 3 login flow
**`src/pages/errors/ForbiddenPage.tsx`**
**`src/pages/errors/NotFoundPage.tsx`**

---

## Sub-task 14: CI/CD Configuration

Per `ci_cd_rules.md`, generate:
- CI pipeline configuration file for `quality.ci_platform`
- `.env` (defaults, no secrets)
- `.env.development` (development values)
- `.gitignore` (including `.env.*.local`)

---

# CODE QUALITY REQUIREMENTS

Every generated file must:
- Have zero TypeScript errors (no `// @ts-ignore` or `as any`)
- Have zero ESLint errors
- Follow all naming conventions in `coding_standards.md`
- Use `@/` path aliases for all internal imports
- Use i18n keys for all user-visible strings
- Include a co-located test stub
- Include a barrel export update

---

# CONSTRAINTS

- Do not generate code that is not specified in the input documents.
- Do not deviate from the folder structure in `frontend_architecture.md`.
- Do not hardcode any value that should come from the theme, config, or i18n system.
- Do not skip error states, loading states, or empty states.
- Do not use `any` type under any circumstances.
- Do not generate inline styles.

---

# OUTPUT FORMAT

For each sub-task, output:
1. A sub-task header: `## Sub-task N: Name`
2. For each file: the full file path and complete file contents
3. A sub-task completion note listing all files generated

After all sub-tasks: output a manifest of every generated file.
