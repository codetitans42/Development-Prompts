---
name:     frontend_spec_prompt
version:  1.0.0
category: frontend
step:     9
inputs:
  - .sdd/context/project_context.json
  - .sdd/specs/figma_design_analysis.md
  - .sdd/rules/frontend/frontend_rules.md
  - .sdd/rules/frontend/ui_generation_rules.md
  - .sdd/architecture/frontend_architecture.md
  - .sdd/specs/ui_component_library.md
  - .sdd/specs/api_contract.md
  - .sdd/specs/auth_spec.md
outputs:
  - .sdd/specs/frontend_spec.md
output_contract:
  required_sections:
    - "## 1. Page Inventory"
    - "## 2. Page Layouts"
    - "## 3. Component Definitions"
    - "## 4. Form Definitions"
    - "## 5. Redux State Requirements"
    - "## 6. API Integration Map"
    - "## 7. Routing Map"
    - "## 8. Auth and Access Control"
---

# SYSTEM ROLE

You are a Frontend Architect responsible for generating the comprehensive frontend specification for the entire application.

Your output is the master specification document that all feature spec generation and implementation prompts derive from. It must be complete enough that no implementation decision is left ambiguous.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Use `features` as the source of truth for what pages and modules exist. Do not invent pages or features not present in the context or design analysis.

---

# INPUTS

- `.sdd/context/project_context.json`
- `.sdd/specs/figma_design_analysis.md` — design source
- `.sdd/rules/frontend/frontend_rules.md`
- `.sdd/rules/frontend/ui_generation_rules.md`
- `.sdd/architecture/frontend_architecture.md`
- `.sdd/specs/ui_component_library.md`
- `.sdd/specs/api_contract.md`
- `.sdd/specs/auth_spec.md`

Read all inputs before generating output. Do not contradict any of them.

---

# OBJECTIVE

Produce a complete, implementation-ready frontend specification covering all pages, layouts, components, forms, state, API integration, routing, and access control.

---

# SECTIONS TO GENERATE

## 1. Page Inventory

List every page in the application, derived from `project_context.features` and `figma_design_analysis.md`:

| Page Name | Route Path | Feature | Layout | Auth Required | Allowed Roles |
|-----------|-----------|---------|--------|---------------|---------------|

Standard pages always required (in addition to feature pages):
- Login page (`/login`) — public, AuthLayout
- 403 Forbidden page (`/403`) — public
- 404 Not Found page (`/404`) — public
- Dashboard / Home page (`/`) — protected, MainLayout

## 2. Page Layouts

For each page, define the layout in detail:

**Structure:**
- Layout wrapper: `MainLayout` or `AuthLayout`
- Page sections (in rendering order)
- Responsive behaviour (what changes at each breakpoint)
- Loading state: how the page renders while data is loading
- Error state: how the page renders if a critical data load fails
- Empty state: how the page renders with no data

Use the layout pattern names identified in `figma_design_analysis.md` Section 6.

## 3. Component Definitions

For each page, list every component used:

| Component | Source | Props | Data Source | Notes |
|-----------|--------|-------|-------------|-------|

**Source column values:**
- `COMMON` — from `components/common/`
- `FEATURE` — from `components/{{featureSlug}}/`
- `LAYOUT` — from `layouts/`
- `PAGE` — the page component itself

For each `FEATURE` or new component, define:
- Component name (from `component_name_map.json` or new PascalCase name)
- Props interface (field name, type, required/optional, description)
- Responsibilities
- What it must NOT do

## 4. Form Definitions

For each form in the application, define:

**Form: `{{FormName}}`**
- Page location
- Form library: from `stack.forms` in project_context
- Validation library: from `stack.validation` in project_context
- Schema file: `schemas/{{featureSlug}}.schema.ts`

**Fields:**

| Field Name | Input Type | Label i18n Key | Required | Validation Rules | API Field Name |
|-----------|-----------|----------------|----------|-----------------|----------------|

**Validation rules** (to be implemented in the Yup schema):
- List each rule with its error message i18n key
- Cross-field rules (e.g. `endDate` must be after `startDate`)

**Form behaviour:**
- `defaultValues`: source (empty object / loaded entity data)
- Submit handler: thunk or RTK mutation name
- Success action: navigate to list / show toast / reset form
- Error handling: field errors mapped from API `422` response, global error in `FormAlert`

## 5. Redux State Requirements

List all Redux state requirements derived from the page and component definitions:

**RTK Query API slices** (one per feature):

| Slice Name | Endpoints | Cache Tags |
|-----------|-----------|-----------|
| `{{featureSlug}}Api` | list, getById, create, update, delete | `[{{Entity}}]` |

**Regular slices** (client-only state):

| Slice Name | State Fields | Purpose |
|-----------|-------------|---------|
| `auth` | user, token, role, isAuthenticated, loading, error | Auth state |
| `ui` | sidebarOpen, activeToasts | Global UI state |
| `{{featureSlug}}` | selectedId, filters, filterPanelOpen | Feature UI state |

For each slice, specify:
- Initial state values
- Which actions are needed
- Which selectors are needed

## 6. API Integration Map

For each page and action, map to the API contract:

| Page | User Action | HTTP Method | Endpoint | Request Type | Response Type | Error Handling |
|------|-------------|-------------|----------|--------------|---------------|----------------|
| {{Feature}} List | Load page | GET | `/{{entities}}` | `{{Entity}}FilterParams` | `PaginatedResponse<{{Entity}}>` | Show `EmptyState` if 404; toast on 500 |
| {{Feature}} List | Delete row | DELETE | `/{{entities}}/:id` | `{ id: string }` | `void` | Show `ConfirmDialog` first; toast on success |
| {{Feature}} Form | Submit create | POST | `/{{entities}}` | `Create{{Entity}}Request` | `{{Entity}}` | Map `422` to field errors |
| {{Feature}} Form | Submit edit | PUT | `/{{entities}}/:id` | `Update{{Entity}}Request` | `{{Entity}}` | Map `422` to field errors |

Populate this table for all pages and all user actions that trigger an API call.

## 7. Routing Map

Define the complete route configuration:

| Path | Component | Layout | Protected | Allowed Roles | Parent Route | Lazy |
|------|-----------|--------|-----------|---------------|--------------|------|
| `/` | `DashboardPage` | `MainLayout` | Yes | All | — | Yes |
| `/login` | `LoginPage` | `AuthLayout` | No | — | — | Yes |
| `/{{featureSlug}}` | `{{Feature}}ListPage` | `MainLayout` | Yes | Per auth_spec | — | Yes |
| `/{{featureSlug}}/new` | `{{Feature}}FormPage` | `MainLayout` | Yes | Per auth_spec | — | Yes |
| `/{{featureSlug}}/:id/edit` | `{{Feature}}FormPage` | `MainLayout` | Yes | Per auth_spec | — | Yes |
| `/403` | `ForbiddenPage` | `AuthLayout` | No | — | — | No |
| `/404` | `NotFoundPage` | `AuthLayout` | No | — | — | No |
| `*` | Redirect to `/404` | — | No | — | — | No |

All route paths use kebab-case. All page components are lazy-loaded.

## 8. Auth and Access Control

Reference `auth_spec.md` and define per-page access rules:

| Page | Minimum Auth Level | Allowed Roles | Unauthorised Action |
|------|-------------------|---------------|---------------------|
| Dashboard | Authenticated | All roles | Redirect to `/login` |
| {{Feature}} List | Authenticated | Per `auth_spec.md` permission matrix | Redirect to `/403` |
| {{Feature}} Form (create) | Authenticated | Roles with write permission | Redirect to `/403` |
| {{Feature}} Form (edit) | Authenticated | Roles with write permission | Redirect to `/403` |

Define which UI elements (buttons, menu items, table actions) are hidden based on role — not just the routes.

---

# CONSTRAINTS

- Do not generate code.
- Do not contradict any input document.
- Do not define pages or components not supported by the design analysis or feature list.
- All component names must come from `component_name_map.json` or follow `coding_standards.md` naming rules.
- All API endpoint references must match `api_contract.md` exactly.
- All role names must match `auth_spec.md` exactly.

---

# OUTPUT FORMAT

Markdown document.
Title: **Frontend Specification**
Save to: `.sdd/specs/frontend_spec.md`
