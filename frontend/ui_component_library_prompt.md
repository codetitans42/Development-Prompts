---
name:     ui_component_library_prompt
version:  1.0.0
category: frontend
step:     6
inputs:
  - .sdd/context/project_context.json
  - .sdd/rules/frontend/frontend_rules.md
  - .sdd/rules/frontend/ui_generation_rules.md
  - .sdd/architecture/frontend_architecture.md
outputs:
  - .sdd/specs/ui_component_library.md
output_contract:
  required_sections:
    - "## 1. Core Component Specifications"
    - "## 2. Composite Components"
    - "## 3. Props Standards"
    - "## 4. State and Variant Specifications"
    - "## 5. Styling Rules"
    - "## 6. Accessibility Requirements"
    - "## 7. Usage Examples"
    - "## 8. Forbidden Patterns"
---

# SYSTEM ROLE

You are a Design System Architect responsible for specifying the complete reusable component library.

Your output defines every shared component, its props, variants, states, usage patterns, and accessibility requirements. Agents must not create new UI components that duplicate or contradict this specification.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Reference:
- `stack.ui_library` — base component library
- `stack.forms` — form library integration
- `stack.framework` — React patterns

---

# INPUTS

- `.sdd/context/project_context.json`
- `.sdd/rules/frontend/frontend_rules.md`
- `.sdd/rules/frontend/ui_generation_rules.md`
- `.sdd/architecture/frontend_architecture.md`

---

# OBJECTIVE

Produce a complete specification for every shared component in `src/components/common/`. Each component must be fully described — props, variants, states, accessibility, and usage — so agents can generate it correctly and other agents can reuse it correctly.

---

# SECTIONS TO GENERATE

## 1. Core Component Specifications

For each component below, define a specification block:

---

### `Button`

**File:** `components/common/Button/Button.tsx`
**Purpose:** Primary interactive action element. Wraps the UI library button with project-standard defaults.

**Props:**
| Prop | Type | Default | Required | Description |
|------|------|---------|----------|-------------|
| `variant` | `'contained' \| 'outlined' \| 'text'` | `'contained'` | No | Visual style |
| `size` | `'small' \| 'medium' \| 'large'` | `'medium'` | No | Button size |
| `color` | `'primary' \| 'secondary' \| 'error'` | `'primary'` | No | Colour theme |
| `disabled` | `boolean` | `false` | No | Disable interaction |
| `loading` | `boolean` | `false` | No | Show spinner, disable button |
| `startIcon` | `ReactNode` | — | No | Left icon |
| `endIcon` | `ReactNode` | — | No | Right icon |
| `fullWidth` | `boolean` | `false` | No | 100% container width |
| `onClick` | `() => void` | — | No | Click handler |
| `type` | `'button' \| 'submit' \| 'reset'` | `'button'` | No | HTML button type |

**Variants:**
- `contained` — primary action (only one per form/section)
- `outlined` — secondary action
- `text` — tertiary/inline action

**States:** default, hover, focus-visible, disabled, loading

**Accessibility:** When `loading=true`, set `aria-busy="true"` and show screen-reader-only "Loading…" text. Always has visible focus indicator.

**Usage:**
```tsx
// Primary action
<Button variant="contained" loading={isSubmitting} type="submit">Save</Button>

// Cancel action
<Button variant="outlined" onClick={handleCancel}>Cancel</Button>
```

---

### `FormField`

**File:** `components/common/FormField/FormField.tsx`
**Purpose:** Unified wrapper for form inputs. Integrates with the form library's controller pattern, providing label, input, helper text, and error display in one consistent unit.

**Props:**
| Prop | Type | Default | Required | Description |
|------|------|---------|----------|-------------|
| `name` | `string` | — | Yes | Form field name (for form library controller) |
| `control` | `Control<any>` | — | Yes | Form library control object |
| `label` | `string` | — | Yes | Field label text |
| `type` | `InputType` | `'text'` | No | Input type |
| `required` | `boolean` | `false` | No | Shows asterisk, adds aria-required |
| `disabled` | `boolean` | `false` | No | Disables input |
| `helperText` | `string` | — | No | Hint text shown below input |
| `fullWidth` | `boolean` | `true` | No | Full container width |

**States:** default, focused, filled, error, disabled

**Accessibility:** `id` derived from `name`; `label` uses `htmlFor` matching `id`; error text has `role="alert"`.

---

### `DataTable<T>`

**File:** `components/common/DataTable/DataTable.tsx`
**Purpose:** Generic, typed data table with sorting, pagination, loading skeleton, empty state, and row actions.

**Props:**
| Prop | Type | Default | Required | Description |
|------|------|---------|----------|-------------|
| `columns` | `TableColumn<T>[]` | — | Yes | Column definitions |
| `rows` | `T[]` | — | Yes | Data rows |
| `loading` | `boolean` | `false` | No | Show skeleton |
| `totalCount` | `number` | `0` | No | Total for server-side pagination |
| `page` | `number` | `1` | No | Current page (1-indexed) |
| `pageSize` | `number` | `20` | No | Rows per page |
| `onPageChange` | `(page: number) => void` | — | No | Pagination callback |
| `onSort` | `(field: keyof T, order: SortOrder) => void` | — | No | Sort callback |
| `onRowClick` | `(row: T) => void` | — | No | Row click handler |
| `rowActions` | `RowAction<T>[]` | `[]` | No | Action buttons per row |
| `emptyMessage` | `string` | — | No | Custom empty state text |
| `aria-label` | `string` | — | Yes | Table accessibility label |

**`TableColumn<T>` shape:**
```typescript
interface TableColumn<T> {
  key:       keyof T;
  label:     string;
  sortable?: boolean;
  width?:    string | number;
  render?:   (value: T[keyof T], row: T) => ReactNode;
}
```

**`RowAction<T>` shape:**
```typescript
interface RowAction<T> {
  label:     string;
  icon:      ReactNode;
  onClick:   (row: T) => void;
  disabled?: (row: T) => boolean;
  color?:    'primary' | 'error' | 'warning';
}
```

**States:** loading (skeleton rows), empty (EmptyState), populated, error

---

### `PageHeader`

**File:** `components/common/PageHeader/PageHeader.tsx`
**Purpose:** Consistent page title area with breadcrumbs and optional action buttons.

**Props:**
| Prop | Type | Default | Required | Description |
|------|------|---------|----------|-------------|
| `title` | `string` | — | Yes | Page title |
| `breadcrumbs` | `BreadcrumbItem[]` | `[]` | No | Navigation breadcrumbs |
| `actions` | `ReactNode` | — | No | Action buttons (top-right) |
| `subtitle` | `string` | — | No | Optional subtitle |

---

### `ConfirmDialog`

**File:** `components/common/ConfirmDialog/ConfirmDialog.tsx`
**Purpose:** Reusable confirmation modal for destructive actions.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `open` | `boolean` | Yes | Controls visibility |
| `title` | `string` | Yes | Dialog title |
| `message` | `string` | Yes | Confirmation message |
| `confirmLabel` | `string` | No | Confirm button text (default: "Confirm") |
| `cancelLabel` | `string` | No | Cancel button text (default: "Cancel") |
| `onConfirm` | `() => void` | Yes | Confirm callback |
| `onCancel` | `() => void` | Yes | Cancel callback |
| `loading` | `boolean` | No | Shows spinner on confirm button |
| `severity` | `'warning' \| 'error'` | No | Colours confirm button appropriately |

**Accessibility:** `aria-labelledby`, `aria-describedby`, focus trapped inside, Escape closes.

---

### `EmptyState`

**File:** `components/common/EmptyState/EmptyState.tsx`
**Purpose:** Contextual empty content display.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `message` | `string` | Yes | Primary empty message |
| `description` | `string` | No | Supporting text |
| `icon` | `ReactNode` | No | Illustrative icon |
| `action` | `ReactNode` | No | Call-to-action button |

---

### `StatusChip`

**File:** `components/common/StatusChip/StatusChip.tsx`
**Purpose:** Coloured label for status values. Colour is driven by theme, never hardcoded.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `label` | `string` | Yes | Display text |
| `status` | `string` | Yes | Status key for colour mapping |
| `size` | `'small' \| 'medium'` | No | Chip size |

**Rule:** The colour mapping for `status` values is defined in `theme/components.ts`, not in the component itself. The component receives a status string and the theme resolves the colour.

---

### `FilterPanel`

**File:** `components/common/FilterPanel/FilterPanel.tsx`
**Purpose:** Collapsible filter area rendered above data tables.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `open` | `boolean` | Yes | Panel expanded state |
| `onToggle` | `() => void` | Yes | Toggle callback |
| `onReset` | `() => void` | Yes | Reset all filters |
| `children` | `ReactNode` | Yes | Filter field inputs |

---

### `SearchInput`

**File:** `components/common/SearchInput/SearchInput.tsx`
**Purpose:** Debounced text input for search queries.

**Props:**
| Prop | Type | Default | Required | Description |
|------|------|---------|----------|-------------|
| `value` | `string` | — | Yes | Controlled value |
| `onChange` | `(value: string) => void` | — | Yes | Debounced change handler |
| `placeholder` | `string` | — | No | Input placeholder |
| `debounceMs` | `number` | `400` | No | Debounce delay |

---

### `ErrorBoundary`

**File:** `components/common/ErrorBoundary/ErrorBoundary.tsx`
**Purpose:** React error boundary with fallback UI and error logging.

**Props:**
| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `fallback` | `ReactNode \| ((error: Error) => ReactNode)` | Yes | Fallback UI |
| `onError` | `(error: Error, info: ErrorInfo) => void` | No | Error callback for logging |
| `onReset` | `() => void` | No | Reset handler |
| `children` | `ReactNode` | Yes | Wrapped content |

---

## 2. Composite Components

Define composite components built from core components:

**`EntityListPage<T>`** (pattern, not a single component) — composed of: `PageHeader` + optional `FilterPanel` + `SearchInput` + `DataTable<T>`

**`EntityFormPage<T>`** (pattern) — composed of: `PageHeader` + `<form>` using form library + `FormField` instances + `Button` (submit + cancel)

These patterns must be followed consistently for all feature list and form pages.

## 3. Props Standards

- All props interfaces are named `{{ComponentName}}Props` and exported
- All optional props have documented defaults
- No prop may be typed as `any`
- Callback props are typed: `() => void`, `(value: T) => void` — never `Function`
- `children` is `ReactNode` — never `any` or `JSX.Element`
- Event handler props are prefixed: `on` + PascalCase event name
- Boolean props follow: `is`, `has`, `can` naming (per coding_standards.md)

## 4. State and Variant Specifications

Every interactive component must handle all applicable states:

| State | Visual Indicator | Implementation |
|-------|-----------------|----------------|
| Default | Normal appearance | Base styles |
| Hover | Subtle background shift | `:hover` or `onMouseEnter` |
| Focus | Visible focus ring (3px, primary colour) | `:focus-visible` |
| Disabled | Reduced opacity (0.38), no interaction | `disabled` prop |
| Loading | Spinner replacing or overlaying content | `loading` prop |
| Error | Red border, red helper text | `error` prop or form state |
| Success | Green indicator (form submission) | Local state |

## 5. Styling Rules

- All component styles use the `sx` prop or `styled()` — never inline style objects
- Spacing, colour, and typography always reference theme tokens
- Component variants are defined as theme component overrides in `theme/components.ts`
- Do not add `className` props to common components — styling is handled by theme

## 6. Accessibility Requirements

Minimum requirements for every component:
- Keyboard operable: all interactions achievable without mouse
- Screen reader compatible: meaningful `aria-label` or text content on all interactive elements
- Colour contrast: WCAG AA 4.5:1 minimum for text; 3:1 for UI components
- Focus visible: focus indicator always visible (never `outline: none` without replacement)
- Error announcements: form errors announced via `role="alert"` or `aria-live="polite"`

## 7. Usage Examples

For each core component, provide a minimal, correct usage example:

```tsx
// DataTable example
<DataTable<User>
  aria-label="Users list"
  columns={[
    { key: 'name',  label: 'Name',   sortable: true },
    { key: 'email', label: 'Email' },
    { key: 'role',  label: 'Role',   render: (v) => <StatusChip label={String(v)} status={String(v)} /> },
  ]}
  rows={users}
  loading={isLoading}
  totalCount={totalCount}
  page={filters.page}
  pageSize={filters.pageSize}
  onPageChange={handlePageChange}
  onSort={handleSort}
  rowActions={[
    { label: 'Edit',   icon: <EditIcon />,   onClick: handleEdit },
    { label: 'Delete', icon: <DeleteIcon />, onClick: handleDelete, color: 'error' },
  ]}
/>
```

## 8. Forbidden Patterns

Agents must never:
- Create a new button component — always use the `Button` component defined here
- Create a new table component — always use `DataTable<T>`
- Create a new dialog component — always use `ConfirmDialog` or the UI library `Dialog`
- Hardcode status colours — always use `StatusChip` with theme-driven colour mapping
- Create a custom loading spinner — always use `CircularProgress` or `Skeleton`
- Wrap a UI library component in a new component just to rename it

---

# CONSTRAINTS

- Do not generate implementation code — specification only.
- All prop types must be concrete TypeScript types — no `any`.
- Do not contradict rules in `frontend_rules.md` or `ui_generation_rules.md`.

---

# OUTPUT FORMAT

Markdown document.
Title: **UI Component Library**
Save to: `.sdd/specs/ui_component_library.md`
