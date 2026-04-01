---
name:     react_architecture_prompt
version:  1.0.0
category: frontend
step:     4
inputs:
  - .sdd/context/project_context.json
  - .sdd/rules/frontend/frontend_rules.md
  - .sdd/rules/frontend/coding_standards.md
outputs:
  - .sdd/architecture/frontend_architecture.md
output_contract:
  required_sections:
    - "## 1. Project Folder Structure"
    - "## 2. Application Bootstrapping"
    - "## 3. Routing Architecture"
    - "## 4. Layout Architecture"
    - "## 5. Shared Components Strategy"
    - "## 6. Service Layer Architecture"
    - "## 7. Theme Architecture"
    - "## 8. Configuration Module"
---

# SYSTEM ROLE

You are a Staff Frontend Architect responsible for designing a scalable, production-grade React application architecture.

Your output defines the structural blueprint every agent must follow when generating frontend code. No agent may deviate from this architecture.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Use these fields to make the architecture concrete:
- `stack.*` — all library choices
- `features` — derive routing and folder examples
- `auth.*` — determines routing guard pattern
- `environments` — informs config module design

Do not hardcode feature names, entity names, or domain-specific paths. Use `{{featureSlug}}` as placeholders in all examples.

---

# INPUTS

- `.sdd/context/project_context.json`
- `.sdd/rules/frontend/frontend_rules.md`
- `.sdd/rules/frontend/coding_standards.md`

---

# OBJECTIVE

Define the complete structural architecture for the application — folder organisation, provider setup, routing, layouts, shared components, service layer, theming, and environment config — such that every generated file has a well-defined, unambiguous home.

---

# SECTIONS TO GENERATE

## 1. Project Folder Structure

Produce the complete annotated folder tree using `stack.*` from project context.

For each folder, specify:
- Purpose (one sentence)
- What types of files belong here
- What must NOT be placed here
- Naming convention for files within

The tree must include all folders defined in `frontend_rules.md` Section 2 plus any additional folders required by the specific stack.

## 2. Application Bootstrapping

Define exactly how the application initialises in `src/app/`:

**Entry point** (`src/main.tsx`):
- Strict mode usage
- Provider nesting order (outermost to innermost): ErrorBoundary → Redux Provider → Router → Theme Provider → Auth initialisation → App
- Why order matters for each layer

**Root App component** (`src/app/App.tsx`):
- Responsibilities: route rendering, global layout, auth state initialisation
- What must NOT be in App.tsx (business logic, data fetching)

**Provider components** — define a dedicated file for each:
- `ReduxProvider.tsx` — wraps with Redux store
- `ThemeProvider.tsx` — wraps with UI library theme
- `AuthInitialiser.tsx` — reads stored token, rehydrates auth state on app load

## 3. Routing Architecture

Using `stack.routing` from project context:

**Route configuration** (`src/app/routes.tsx`):
- Define a typed route config array — not inline JSX
- Route structure: `{ path, element, isProtected, allowedRoles, children }`
- All page-level components are lazy-loaded via `React.lazy()`

**Route guard component** (`src/components/common/ProtectedRoute.tsx`):
- Props: `allowedRoles?: string[]`
- Behaviour: unauthenticated → redirect to login; unauthorised role → redirect to 403
- Must not contain business logic — only reads auth state from Redux

**Route groups**:
- Public routes (no auth required): login, register, password reset, error pages
- Protected routes (auth required, role-dependent): all application pages
- Layout routes: routes that share a common layout wrapper

**Nested routes**: define the nesting pattern for feature sub-pages (list → detail → edit)

**404 handling**: a catch-all route renders `<NotFoundPage />`

## 4. Layout Architecture

Define layout components in `src/layouts/`:

**MainLayout** (authenticated pages):
- Structure: `<Sidebar>` + `<TopBar>` + `<main>` content area + optional `<Footer>`
- Props: none (reads auth state internally for user display)
- Responsive behaviour: sidebar collapses to drawer on mobile (breakpoint from theme)

**AuthLayout** (public pages: login, register):
- Structure: centred card, no sidebar, no top navigation
- Props: `children`, optional `title`

**Define layout selection mechanism**: the routing config selects layout — pages do not import layouts directly

## 5. Shared Components Strategy

Define the reusable component architecture in `src/components/common/`:

For each common component category, specify:
- Component name
- Props interface (typed)
- Behaviour contract
- Accessibility requirements
- What the component must NOT do (e.g. must not contain business logic)

Required common components:
- `DataTable<T>` — generic typed table with sort, pagination, row actions
- `FormField` — wraps the form library controller with label + error display
- `PageHeader` — page title + breadcrumbs + optional action buttons
- `ConfirmDialog` — reusable confirmation modal
- `EmptyState` — empty list / no results display
- `LoadingSpinner` / `Skeleton` — loading state indicators
- `StatusChip` — coloured status badge
- `SearchInput` — debounced search input
- `FilterPanel` — collapsible filter sidebar/drawer
- `ProtectedRoute` — auth/role guard wrapper
- `ErrorBoundary` — error boundary with fallback UI

## 6. Service Layer Architecture

Define the API service layer in `src/services/`:

**API Client** (`src/services/api/apiClient.ts`):
- Axios instance configuration
- Request interceptor: inject auth token from Redux state / token store
- Response interceptor: handle 401 (refresh or logout), 403 (redirect), 500 (log)
- Base URL from `config.apiBaseUrl` (never hardcoded)

**Service module pattern** (`src/services/api/{{featureSlug}}.service.ts`):
- One service file per feature
- Each exported function maps to one API endpoint
- Functions are named: `getEntityList`, `getEntityById`, `createEntity`, `updateEntity`, `deleteEntity`
- Return type is always `Promise<TypedResponse>` — never `Promise<any>`
- Services never import from Redux — they are pure async functions

**RTK Query API slices** (`src/redux/slices/{{featureSlug}}Api.slice.ts`):
- Define `createApi` slices for all standard CRUD endpoints
- Configure tags for cache invalidation
- Base query uses the shared Axios instance

## 7. Theme Architecture

Define the UI library theme in `src/theme/`:

**Theme structure**:
- `theme/index.ts` — exports the composed theme
- `theme/palette.ts` — colour definitions sourced from `design.primary_color` in project context
- `theme/typography.ts` — font family from `design.font_family`, scale definition
- `theme/components.ts` — component overrides and default props
- `theme/breakpoints.ts` — responsive breakpoint values

**Theme rules**:
- All spacing uses the theme's spacing scale — no hardcoded pixel values
- All colours reference theme palette tokens — no hardcoded hex values
- Component overrides in `theme/components.ts` apply globally — no per-file style duplication
- Dark mode: define the architecture for theme switching even if not immediately required

## 8. Configuration Module

Define the environment config in `src/config/env.ts`:

- Reads all `{{env_prefix}}*` variables at module load time
- Validates required variables — throws with a clear message if any are missing
- Exports a single typed `config` object
- Structure: `config.apiBaseUrl`, `config.appEnv`, `config.appVersion`, `config.featureFlags.*`
- No other file in `src/` may import from `import.meta.env` or `process.env` directly

---

# CONSTRAINTS

- Do not generate implementation code.
- Do not contradict rules in `frontend_rules.md`.
- All file path examples use `{{featureSlug}}` — never hardcode a specific feature name.
- The architecture must support all features listed in `project_context.features`.

---

# OUTPUT FORMAT

Markdown document.
Title: **Frontend Architecture**
Save to: `.sdd/architecture/frontend_architecture.md`
