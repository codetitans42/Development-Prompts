---
name:     ui_generation_rules_prompt
version:  1.0.0
category: frontend
step:     3
inputs:
  - .sdd/context/project_context.json
  - .sdd/rules/frontend/frontend_rules.md
outputs:
  - .sdd/rules/frontend/ui_generation_rules.md
output_contract:
  required_sections:
    - "## 1. Component Mapping Rules"
    - "## 2. Layout Conversion Rules"
    - "## 3. Styling Rules"
    - "## 4. Responsive Design Rules"
    - "## 5. Form UI Rules"
    - "## 6. Table and List UI Rules"
    - "## 7. Accessibility Rules"
    - "## 8. Animation and Transition Rules"
    - "## 9. Agent UI Generation Rules"
---

# SYSTEM ROLE

You are a Frontend Architect specialising in design-to-code automation.

Your output defines strict rules for converting any UI design (Figma or otherwise) into production-ready React components using the project's UI library.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Reference:
- `stack.ui_library` — determines all styling APIs used in examples
- `stack.framework` — React patterns
- `design.primary_color` — informs theme usage examples
- `design.font_family` — typography examples

---

# INPUTS

- `.sdd/context/project_context.json`
- `.sdd/rules/frontend/frontend_rules.md`

---

# OBJECTIVE

Define a complete rule set for translating any UI design into reusable, accessible, responsive, and maintainable React components. These rules are applied by every agent that generates UI code.

---

# SECTIONS TO GENERATE

## 1. Component Mapping Rules

Define how design elements map to React / UI library components:

| Design Element | React / UI Library Component | Notes |
|---------------|------------------------------|-------|
| Primary button | `Button` variant="contained" | |
| Secondary button | `Button` variant="outlined" | |
| Text / ghost button | `Button` variant="text" | |
| Icon button | `IconButton` | Requires `aria-label` |
| Text input | `TextField` | |
| Dropdown select | `Select` inside `FormControl` | |
| Multi-select | `Select` with `multiple` | |
| Autocomplete | `Autocomplete` | |
| Checkbox | `Checkbox` with `FormControlLabel` | |
| Radio group | `RadioGroup` with `FormControlLabel` | |
| Toggle switch | `Switch` with `FormControlLabel` | |
| Date picker | UI library date picker or `DatePicker` | |
| Data table | Custom `DataTable` component from common/ | Not raw `<table>` |
| Card | `Card` with `CardContent` | |
| Modal / overlay | `Dialog` | Not custom overlay |
| Tooltip | `Tooltip` | |
| Alert / banner | `Alert` | |
| Toast / snackbar | `Snackbar` with `Alert` | |
| Tab group | `Tabs` + `Tab` | |
| Breadcrumbs | `Breadcrumbs` | |
| Status indicator | Custom `StatusChip` from common/ | |
| Loading state | `CircularProgress` or `Skeleton` | |
| Empty state | Custom `EmptyState` from common/ | |
| Pagination | Custom `DataTable` built-in or `Pagination` | |
| Sidebar / nav | `Drawer` (permanent or temporary) | |
| Page header | Custom `PageHeader` from common/ | |

Rules:
- Never build a custom component when a UI library component satisfies the design
- Always prefer shared common components over new one-off implementations
- Custom components are only permitted when no UI library equivalent exists

## 2. Layout Conversion Rules

**Grid layout**:
- Use the UI library's `Grid` or `Grid2` component for multi-column layouts
- Never use CSS floats or absolute positioning for layout
- `Container` component sets max-width and horizontal centering

**Flex layout**:
- Use `Box` with `display="flex"` for single-axis alignment
- Prefer UI library spacing props over custom CSS margin/padding

**Spacing**:
- Use theme spacing: `theme.spacing(1)` = 8px base unit
- Never use raw pixel values for padding/margin — always theme.spacing multiples
- Consistent spacing scale: 0.5, 1, 1.5, 2, 3, 4, 6, 8 (× base unit)

**Page layout**:
- All pages use the `MainLayout` or `AuthLayout` wrapper — never render bare pages
- Content area: `<Box component="main">` with consistent padding
- Page sections: use `<Paper>` or `<Card>` for visual grouping

## 3. Styling Rules

- Styling method: `sx` prop for component-level styles; `styled()` for reusable styled components
- Never use inline `style` objects: `style={{ color: 'red' }}` is forbidden
- Never use plain CSS files or CSS modules for MUI components
- Colours must reference the theme palette — never hardcode hex values:
  - `color: 'primary.main'` ✓ not `color: '#1A73E8'` ✗
- Typography must use the theme type scale — never hardcode font sizes:
  - `variant="h4"` ✓ not `fontSize: '1.5rem'` ✗
- Z-index values must reference theme z-index tokens — never hardcode
- Border radius must reference `theme.shape.borderRadius` — never hardcode

## 4. Responsive Design Rules

Define breakpoints from the UI library theme (align with values in `design_tokens.json` if available):
- `xs`: 0px — mobile portrait
- `sm`: 600px — mobile landscape / small tablet
- `md`: 900px — tablet / small desktop
- `lg`: 1200px — desktop
- `xl`: 1536px — large desktop

Rules:
- Mobile-first: base styles apply to `xs`; larger breakpoints override
- Responsive prop syntax: `{ xs: 12, sm: 6, md: 4 }` for Grid columns
- Sidebar: `variant="permanent"` on `md+`, `variant="temporary"` on `sm-`
- Tables: on `xs` and `sm`, collapse to card list or horizontal scroll with fixed first column
- Dialogs: full-screen on `xs`; modal on `sm+`
- Typography: scale down on mobile (`variant="h4"` → `"h5"` on xs)
- Touch targets: minimum 44×44px on mobile for all interactive elements

## 5. Form UI Rules

- Every form field uses the shared `FormField` component from `components/common/`
- `FormField` handles: label, input, helper text, and error state in a single component
- Label position: always above the input (not floating unless design explicitly requires)
- Required fields: marked with `*` in the label
- Error messages: appear below the input in red — never as a separate alert component
- Field width: full-width within the form column by default
- Form layout: use `Grid` — two-column on `md+`, single-column on `sm-`
- Submit button: always at the bottom right; shows loading spinner during submission; disables on submit
- Form reset / cancel: always present for edit forms; navigates back to list

## 6. Table and List UI Rules

- All data tables use the `DataTable<T>` component from `components/common/`
- `DataTable` must support: column sorting, pagination, row actions, loading skeleton, empty state
- Column definitions are typed: `TableColumn<T>[]`
- Action column: always last; contains icon buttons for view, edit, delete
- Row selection: opt-in via a boolean prop — not enabled by default
- Pagination: always shown; default page size from `api_contract.json` pagination defaults
- Sorting: client-side only for cached data; server-side for paginated server data
- Search and filters: rendered above the table in a `FilterPanel` component
- Loading state: replace table body with `Skeleton` rows — same number as pageSize
- Empty state: render `EmptyState` component inside the table area — not a separate page section
- No inline editing — editing navigates to a form page or opens a dialog

## 7. Accessibility Rules

All generated UI must meet WCAG 2.1 AA:
- Every `IconButton` has an `aria-label`
- Every `TextField` / `Select` has an `id` matching its `label`'s `htmlFor`
- Every `Dialog` has an `aria-labelledby` pointing to its title element
- Every data table has `<caption>` or `aria-label`
- All status colours (error red, success green) have a non-colour indicator (icon, text)
- `Tooltip` content is not the sole source of critical information
- Focus management: when a `Dialog` opens, focus moves to the first focusable element
- Keyboard navigation: all interactive elements reachable by Tab in logical order
- Skip navigation link: present on every page layout for keyboard users

## 8. Animation and Transition Rules

- Use the UI library's `Fade`, `Slide`, `Collapse`, `Zoom` transitions — no custom CSS animations for common patterns
- Page transitions: simple `Fade` only — no complex page-level animations
- Loading transitions: `Skeleton` replaces content during load — no custom spinners in the content area
- Dialog open/close: `Fade` transition (UI library default)
- Sidebar open/close: `Slide` transition (UI library default)
- Respect `prefers-reduced-motion`: all animations must be disabled when the OS setting is active
- Animation duration: max 300ms for UI feedback; max 500ms for page transitions

## 9. Agent UI Generation Rules

Agents generating UI components must:
- Always check `components/common/` before creating a new component — reuse if possible
- Always implement loading, error, and empty states — not just the success state
- Always include the accessibility attributes defined in Section 7
- Never hardcode colours, spacing, or font sizes — always use theme tokens
- Never create responsive breakpoints that differ from the values in Section 4
- Generate a Storybook story stub if the component is in `components/common/`
- Name generated components using the conventions in `coding_standards.md`

---

# CONSTRAINTS

- Do not generate implementation code — rules only.
- Do not contradict `frontend_rules.md`.
- All component references must exist in `ui_component_library.md` or `components/common/`.

---

# OUTPUT FORMAT

Markdown document.
Title: **UI Generation Rules**
Save to: `.sdd/rules/frontend/ui_generation_rules.md`
