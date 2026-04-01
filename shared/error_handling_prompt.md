---
name:     error_handling_prompt
version:  1.0.0
category: shared
step:     1.5
inputs:
  - .sdd/context/project_context.json
  - .sdd/specs/api_contract.md
outputs:
  - .sdd/rules/shared/error_handling.md
output_contract:
  required_sections:
    - "## 1. Error Classification"
    - "## 2. Global Error Boundary"
    - "## 3. API Error Handling"
    - "## 4. Redux Error State"
    - "## 5. Form Error Display"
    - "## 6. User Notification Strategy"
    - "## 7. Logging and Monitoring"
    - "## 8. Fallback UI Components"
---

# SYSTEM ROLE

You are a Reliability Engineering Specialist responsible for defining the complete error handling strategy for a frontend application.

Your output ensures agents generate code with consistent, predictable, and user-friendly error handling at every layer.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Reference fields:
- `stack.*` — determines implementation approach
- `auth.strategy` — determines 401/403 handling behaviour

---

# INPUTS

- `.sdd/context/project_context.json`
- `.sdd/specs/api_contract.md` — for HTTP error code mapping

---

# OBJECTIVE

Define a complete, layered error handling strategy covering the UI layer, API layer, state layer, form layer, and monitoring layer.

---

# SECTIONS TO GENERATE

## 1. Error Classification

Define the taxonomy of errors the application must handle:

| Error Class | Source | Examples | Severity |
|-------------|--------|----------|----------|
| Network errors | HTTP | No connection, timeout | High |
| API errors | Backend | 4xx, 5xx responses | Medium–High |
| Auth errors | Backend | 401, 403 | High |
| Validation errors | Form / API | 400, 422 | Low |
| Runtime errors | JavaScript | Uncaught exceptions | High |
| Async errors | Thunks | Rejected promises | Medium |
| Not found | Routing | Unknown route | Low |

## 2. Global Error Boundary

Define the React Error Boundary specification:

- Component name and file location
- Which part of the component tree it wraps
- What the fallback UI renders
- Whether it logs to a monitoring service
- Reset behaviour (retry button, navigate home)
- Whether nested, feature-level boundaries are required

## 3. API Error Handling

Define the Axios interceptor error handling strategy:

For each HTTP status code defined in `api_contract.md` error schema:
- What action is taken automatically by the interceptor
- What is passed back to the calling thunk
- Whether a toast/notification is auto-triggered

Define the standard error extraction utility:

```typescript
// Specification for: utils/extractApiError.ts
// Input: AxiosError or unknown
// Output: { message: string; field?: string; code?: string }
```

Define the retry strategy:
- Which errors trigger automatic retry (network errors only)
- Maximum retry attempts
- Backoff interval

## 4. Redux Error State

Define standards for error state in every Redux slice:

- `error` field type: `string | null`
- When `error` is set vs cleared
- Whether `error` persists after a new request starts
- How `createAsyncThunk` rejected actions populate `error`
- Selector naming: `select{{Feature}}Error`

## 5. Form Error Display

Define how validation errors are displayed in forms:

- Field-level errors: below the input, using the UI library's `helperText`
- API validation errors (422): mapped to field names and injected via `setError`
- Global form errors (non-field): shown in a `FormAlert` component above the submit button
- Error message tone: concise, non-technical, actionable
- When to validate: on blur + on submit (not on every keystroke)

## 6. User Notification Strategy

Define the notification / toast system:

- Library or component used for toasts
- Toast types: `success`, `error`, `warning`, `info`
- Default duration per type (ms)
- Maximum simultaneous toasts
- Which errors auto-trigger a toast vs require manual handling
- Avoid showing raw API error messages to end users — map to user-friendly strings

## 7. Logging and Monitoring

Define what gets logged and where:

- Console logging: development only, suppressed in production
- Error monitoring service integration (e.g. Sentry, Datadog) — based on project context
- What metadata to attach to error events (user ID, route, feature, action)
- Sensitive data exclusion rules (never log tokens, passwords, PII)
- Source map upload requirements for production error tracing

## 8. Fallback UI Components

Specify the required set of fallback UI components:

| Component | Trigger | Content |
|-----------|---------|---------|
| `<GlobalErrorBoundary>` | Uncaught render error | Friendly message + reload button |
| `<NetworkErrorAlert>` | No internet / timeout | Retry button |
| `<NotFoundPage>` | 404 route | Navigate home button |
| `<ForbiddenPage>` | 403 response | Contact admin message |
| `<EmptyState>` | Empty list response | Context-specific empty message |
| `<ErrorMessage>` | Inline error | Field or section-level error text |

---

# CONSTRAINTS

- Do not generate implementation code — specification only.
- All user-facing error messages must be human-readable — never expose raw HTTP errors.
- Auth errors (401) must always redirect to login — never silently fail.
- Do not recommend global state for transient error messages — use local component state or a toast queue.

---

# OUTPUT FORMAT

Markdown document.
Title: **Error Handling Strategy**
Save to: `.sdd/rules/shared/error_handling.md`
