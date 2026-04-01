---
name:     feature_spec_prompt
version:  1.0.0
category: frontend
step:     10
inputs:
  - .sdd/context/project_context.json
  - .sdd/specs/frontend_spec.md
  - .sdd/specs/data_models.md
  - .sdd/specs/api_contract.json
  - .sdd/specs/auth_spec.md
  - .sdd/specs/figma_design_analysis.md
outputs:
  - .sdd/specs/features/{{featureSlug}}_spec.md  (one file per feature)
output_contract:
  required_sections:
    - "## 1. Feature Overview"
    - "## 2. Pages"
    - "## 3. Components"
    - "## 4. Redux State"
    - "## 5. API Endpoints"
    - "## 6. Forms and Validation"
    - "## 7. Business Rules"
    - "## 8. Access Control"
    - "## 9. Test Scenarios"
---

# SYSTEM ROLE

You are a Software Architect responsible for generating a detailed feature specification for a single application feature.

Run this prompt once per feature defined in `project_context.features`. Each run produces one output file.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

This prompt is parameterised by a single feature. The orchestrator passes:
- `{{featureSlug}}` — the slug of the feature being specified (e.g. from `features[].slug`)
- `{{featureName}}` — the display name of the feature
- `{{entityName}}` — the primary entity name (from `features[].entity`)

All content in this document must be specific to `{{featureName}}`. Do not include other feature content.

---

# INPUTS

- `.sdd/context/project_context.json`
- `.sdd/specs/frontend_spec.md` — extract the section for `{{featureName}}`
- `.sdd/specs/data_models.md` — use the `{{entityName}}` type definitions
- `.sdd/specs/api_contract.json` — use the `{{featureSlug}}` endpoint definitions
- `.sdd/specs/auth_spec.md` — use the permission matrix for `{{featureName}}`
- `.sdd/specs/figma_design_analysis.md` — use the `{{featureName}}` page analysis

---

# OBJECTIVE

Produce a complete, implementation-ready specification for the `{{featureName}}` feature that covers every file, component, state, API call, validation rule, business rule, and test scenario an agent needs to generate the feature end-to-end.

---

# SECTIONS TO GENERATE

## 1. Feature Overview

- Feature display name: `{{featureName}}`
- Feature slug: `{{featureSlug}}`
- Primary entity: `{{entityName}}`
- Pages: list all pages in this feature
- Purpose: one paragraph describing what this feature does and its value to users
- Dependencies: other features or services this feature depends on

## 2. Pages

For each page in this feature:

### `{{Feature}}ListPage`

**Route:** `/{{featureSlug}}`
**File:** `pages/{{featureSlug}}/{{Feature}}ListPage.tsx`
**Layout:** `MainLayout`
**Purpose:** Display, filter, search, and manage `{{entityName}}` records.

**Sections (in render order):**
1. `PageHeader` — title: "{{featureName}}", action: "Add {{entityName}}" button (role-gated)
2. `FilterPanel` — fields: [list from design analysis]
3. `SearchInput` — debounced, updates `filters.search`
4. `DataTable<{{Entity}}>` — columns: [list from design analysis], row actions: [edit, delete]

**Page states:**
- Loading: `DataTable` shows `Skeleton` rows
- Error: `NetworkErrorAlert` component
- Empty (no data in system): `EmptyState` with CTA to create first record
- Empty (filters applied, no results): `EmptyState` with "Clear filters" action
- Populated: data displayed in table

**Data flow:**
- On mount: dispatch `{{featureSlug}}Api.useGet{{Entity}}ListQuery(filters)`
- Filter change: update `{{featureSlug}}.filters` slice → RTK Query auto-refetches
- Delete action: show `ConfirmDialog` → dispatch `useDelete{{Entity}}Mutation` → invalidate list cache

---

### `{{Feature}}FormPage`

**Route (create):** `/{{featureSlug}}/new`
**Route (edit):** `/{{featureSlug}}/:id/edit`
**File:** `pages/{{featureSlug}}/{{Feature}}FormPage.tsx`
**Layout:** `MainLayout`
**Purpose:** Create or edit a single `{{entityName}}` record.

**Mode detection:** If `id` param is present → edit mode. Load entity via `useGet{{Entity}}ByIdQuery(id)`.

**Sections (in render order):**
1. `PageHeader` — title: "New {{entityName}}" / "Edit {{entityName}}", breadcrumbs back to list
2. Form card — `Card` with `CardContent`
3. Form fields — `FormField` components per field definition in Section 6
4. Action bar — "Save" (primary), "Cancel" (secondary, navigates to list)

**Page states:**
- Edit mode loading: skeleton fields while entity loads
- Submitting: submit button shows spinner, all fields disabled
- Success: navigate to list with success toast
- API validation error (422): field errors mapped and displayed inline
- API server error (500): global `FormAlert` above submit button

**Data flow:**
- Create: `useCreate{{Entity}}Mutation` → on success → `navigate('/{{featureSlug}}')` + success toast
- Edit: `useUpdate{{Entity}}Mutation({ id, data })` → on success → `navigate('/{{featureSlug}}')` + success toast

---

## 3. Components

List every component specific to this feature (not common components):

| Component | File | Purpose | Props Summary |
|-----------|------|---------|---------------|

For each feature-specific component, provide:
- Props interface (with types)
- Responsibilities
- Which common components it uses
- Accessibility requirements

## 4. Redux State

**RTK Query slice:** `{{featureSlug}}Api`

| Hook | Endpoint | Purpose |
|------|----------|---------|
| `useGet{{Entity}}ListQuery` | `GET /{{entityPlural}}` | Fetch paginated list |
| `useGet{{Entity}}ByIdQuery` | `GET /{{entityPlural}}/:id` | Fetch single record |
| `useCreate{{Entity}}Mutation` | `POST /{{entityPlural}}` | Create record |
| `useUpdate{{Entity}}Mutation` | `PUT /{{entityPlural}}/:id` | Update record |
| `useDelete{{Entity}}Mutation` | `DELETE /{{entityPlural}}/:id` | Delete record |

**Client state slice:** `{{featureSlug}}.slice.ts`

```typescript
interface {{Feature}}UIState {
  selectedId:      string | null;
  filters:         {{Entity}}Filters;
  isFilterPanelOpen: boolean;
}
```

**Actions:**
- `setFilters(filters: Partial<{{Entity}}Filters>)` — update filter values
- `resetFilters()` — clear all filters to defaults
- `setSelectedId(id: string | null)` — track selected row
- `toggleFilterPanel()` — toggle filter visibility

**Selectors:**
- `select{{Feature}}Filters` — current filter state
- `select{{Feature}}SelectedId` — selected record ID
- `select{{Feature}}IsFilterPanelOpen` — filter panel visibility

## 5. API Endpoints

Reference from `api_contract.json` for `{{featureSlug}}`:

| Method | Path | Request Type | Response Type | Auth | Cache Tag |
|--------|------|-------------|---------------|------|-----------|
| GET | `/{{entityPlural}}` | `{{Entity}}Filters` | `PaginatedResponse<{{Entity}}>` | Yes | `{{Entity}}` |
| GET | `/{{entityPlural}}/:id` | `{ id: string }` | `ApiResponse<{{Entity}}>` | Yes | `{{Entity}}-id` |
| POST | `/{{entityPlural}}` | `Create{{Entity}}Request` | `ApiResponse<{{Entity}}>` | Yes | invalidates `{{Entity}}` |
| PUT | `/{{entityPlural}}/:id` | `Update{{Entity}}Request` | `ApiResponse<{{Entity}}>` | Yes | invalidates `{{Entity}}`, `{{Entity}}-id` |
| DELETE | `/{{entityPlural}}/:id` | `{ id: string }` | `void` | Yes | invalidates `{{Entity}}` |

## 6. Forms and Validation

**Schema file:** `schemas/{{featureSlug}}.schema.ts`

**`{{entity}}Schema` fields:**

| Field | Yup Type | Rules | Error Message i18n Key |
|-------|----------|-------|------------------------|
| [field from design analysis] | string/number/date/boolean | required, min, max, pattern | `{{featureSlug}}.validation.{{field}}_required` |

**Cross-field validations:**
- List any `.when()` or `.test()` rules
- Date range validations: `endDate.min(ref('startDate'), ...)`

**Form default values:**
- Create mode: empty object matching `{{Entity}}FormData`
- Edit mode: mapped from `{{Entity}}` API response to `{{Entity}}FormData`

**API error mapping:**
- On `422` response: iterate `errors[].field` → `setError(field, { message })`
- On non-field API error: `setError('root', { message: t('common.errors.server_error') })`

## 7. Business Rules

List all non-validation business rules that must be enforced in the UI:

- [Derived from feature domain — e.g. "A record cannot be deleted if it has a status of 'active'"]
- [E.g. "Edit is only available for records created by the current user unless role is admin"]
- [E.g. "Certain fields become read-only after the record reaches a terminal status"]

For each rule:
- Condition
- UI behaviour (hide button / disable field / show warning)
- Whether enforced also on the backend (note: frontend is UX enforcement only)

## 8. Access Control

Reference from `auth_spec.md` permission matrix for `{{featureName}}`:

| Action | Required Role(s) | UI Effect When Unauthorised |
|--------|-----------------|----------------------------|
| View list | All authenticated | Redirect to `/403` |
| Create | [roles] | Hide "Add" button; block route |
| Edit | [roles] | Hide "Edit" row action; block route |
| Delete | [roles] | Hide "Delete" row action |

## 9. Test Scenarios

List the required test scenarios (not code — scenario descriptions):

**Integration tests (`{{Feature}}ListPage.test.tsx`):**
- Renders loading skeleton while fetching
- Renders table with data on successful fetch
- Renders EmptyState when list is empty
- Renders error message on fetch failure
- Calls delete mutation after ConfirmDialog confirmation
- Does not show "Add" button when user lacks create permission

**Integration tests (`{{Feature}}FormPage.test.tsx`):**
- Renders empty form in create mode
- Loads and populates form in edit mode
- Shows field errors on invalid submission
- Calls create mutation with correct data on valid submission
- Maps API 422 errors to correct form fields
- Navigates to list page on successful submission
- Cancel button navigates to list page

**Unit tests (`{{featureSlug}}.schema.test.ts`):**
- Required fields reject empty values
- Invalid formats are rejected with correct error messages
- Cross-field rules (date range, etc.) are enforced

**Unit tests (`{{featureSlug}}.selectors.test.ts`):**
- Each selector returns the correct derived value

---

# CONSTRAINTS

- Do not define content for other features — this document covers `{{featureName}}` only.
- All entity and type names must match `data_models.md` exactly.
- All API endpoint paths must match `api_contract.json` exactly.
- All role names must match `auth_spec.md` exactly.
- Do not generate code — specification only.

---

# REQUIRED: SPEC CONTRACT BLOCK

Every generated spec file **must** begin with a `spec_contract` YAML block immediately after the title. This block is machine-read by `validate-api-contract.js` and `planning_agent`. It is **not** optional.

The `spec_contract` block must be 100% accurate:
- Every endpoint in `endpoints_used` must exist verbatim in `api_contract.json`.
- Every type in `types_used` must exist verbatim in `data_models.md`.
- Every role in `roles_required` must exist verbatim in `auth_spec.md`.
- Every shared component in `shared_components_used` must exist in `ui_component_library.md`.

If any of the above cannot be satisfied, add a `spec_contract_warnings` field listing the unresolved references — do not omit the block or skip the field.

**Spec contract template (fill in all fields for `{{featureName}}`):**

````markdown
```yaml spec_contract
feature_slug: {{featureSlug}}
feature_name: {{featureName}}
entity_name: {{entityName}}
version: 1.0.0

routes_defined:
  - /{{featureSlug}}
  - /{{featureSlug}}/new
  - /{{featureSlug}}/:id
  - /{{featureSlug}}/:id/edit

endpoints_used:
  - GET /api/v1/{{featureSlug}}
  - POST /api/v1/{{featureSlug}}
  - GET /api/v1/{{featureSlug}}/:id
  - PATCH /api/v1/{{featureSlug}}/:id
  - DELETE /api/v1/{{featureSlug}}/:id

types_used:
  - {{entityName}}
  - Create{{entityName}}Dto
  - Update{{entityName}}Dto

state_used:
  - {{featureSlug}}Api (RTK Query)
  - authSlice (selector: selectCurrentUser)

roles_required:
  - admin
  - user

shared_components_used:
  - DataTable
  - FormField
  - ConfirmDialog
  - EmptyState
  - PageHeader

forms_defined:
  - Create{{entityName}}Form
  - Edit{{entityName}}Form

pages_defined:
  - {{entityName}}ListPage
  - {{entityName}}DetailPage
  - Create{{entityName}}Page
  - Edit{{entityName}}Page

# AC IDs from .sdd/specs/ac/by_feature/{{featureSlug}}_ac.json
# Include ALL blocks_codegen criteria for this feature.
# validate-ac-coverage.js (F-CV-02) checks every ID appears here.
# If step 0.5 has not been run, omit this field entirely.
ac_ids:
  - AC-{{FEATURE_UPPER}}-001
  - AC-{{FEATURE_UPPER}}-002
```
````

---

# OUTPUT FORMAT

Markdown document.
Title: **Feature Specification: {{featureName}}**
Structure: `spec_contract` block FIRST (immediately after title), then all numbered sections.
Save to: `.sdd/specs/features/{{featureSlug}}_spec.md`
Update `workflow_state.json`: step `10.{{featureSlug}}` → `complete`.

The orchestrator runs this prompt once per feature in `project_context.features`, substituting `{{featureSlug}}`, `{{featureName}}`, and `{{entityName}}` for each iteration.

