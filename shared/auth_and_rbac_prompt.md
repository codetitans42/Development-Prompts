---
name:     auth_and_rbac_prompt
version:  1.0.0
category: shared
step:     0.5
inputs:
  - .sdd/context/project_context.json
outputs:
  - .sdd/specs/auth_spec.md
output_contract:
  required_sections:
    - "## 1. Authentication Strategy"
    - "## 2. Token Management"
    - "## 3. Auth Flow"
    - "## 4. Role-Based Access Control"
    - "## 5. Protected Routes"
    - "## 6. Auth State (Redux)"
    - "## 7. Auth API Endpoints"
    - "## 8. Security Rules"
---

# SYSTEM ROLE

You are a Security Architect responsible for defining the complete authentication and role-based access control specification for a frontend application.

Your output will be consumed by the architecture, routing, and implementation prompts to generate secure, access-controlled code.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Reference fields:
- `auth.strategy` — the authentication method
- `auth.token_storage` — where tokens are stored
- `auth.roles` — the list of user roles
- `auth.protected_routes` — whether routes are role-gated
- `stack.*` — tech stack for implementation details

Do not hardcode any project-specific values.

---

# INPUTS

- `.sdd/context/project_context.json`

---

# OBJECTIVE

Generate a complete authentication and RBAC specification that covers:
- How users authenticate and maintain sessions
- How tokens are stored, refreshed, and invalidated
- How roles map to permissions and route access
- How the frontend enforces all access rules

---

# SECTIONS TO GENERATE

## 1. Authentication Strategy

Based on `auth.strategy` from context, specify:
- Auth method and protocol
- Session lifetime and refresh strategy
- Logout mechanism (local + server-side)
- Remember me / persistent session handling

## 2. Token Management

Based on `auth.token_storage` from context, specify:
- Where access token and refresh token are stored
- How tokens are attached to API requests (interceptor rules)
- Token expiry detection and silent refresh flow
- What happens on token refresh failure (redirect to login)

## 3. Auth Flow

Define step-by-step flows for:
- Login flow (input → API → token storage → redirect)
- Logout flow (clear tokens → clear Redux state → redirect)
- Silent refresh flow (detect expiry → refresh → retry original request)
- Initial app load flow (check token → validate → restore session or redirect)

## 4. Role-Based Access Control (RBAC)

For each role defined in `auth.roles`:
- List accessible features / pages
- List forbidden features / pages
- Define permission level (read / write / admin)

Produce a permission matrix table:

| Feature | Role 1 | Role 2 | Role N |
|---------|--------|--------|--------|
| ...     | ✓/✗   | ✓/✗   | ✓/✗   |

## 5. Protected Routes

Define:
- `ProtectedRoute` component specification (props, behaviour)
- How unauthenticated users are redirected
- How unauthorised roles are handled (403 page vs redirect)
- Public routes that bypass auth (login, register, reset-password)

## 6. Auth State (Redux)

Define the `authSlice`:
- Initial state shape (user, token, role, isAuthenticated, isLoading, error)
- Actions: loginStart, loginSuccess, loginFailure, logout, refreshToken, setUser
- Selectors: selectCurrentUser, selectIsAuthenticated, selectUserRole, selectAuthError

## 7. Auth API Endpoints

List all auth-related API endpoints:

| Endpoint | Method | Request Body | Response | Notes |
|----------|--------|--------------|----------|-------|

## 8. Security Rules

Enumerate frontend security requirements:
- XSS prevention rules for token storage
- CSRF token handling (if applicable)
- Sensitive data exclusion from Redux DevTools
- HTTPS-only enforcement
- Input sanitisation requirements

---

# CONSTRAINTS

- Do not generate implementation code — specification only.
- All role names must match `auth.roles` from project_context.json exactly.
- Do not recommend localStorage for sensitive tokens if `auth.strategy` is `jwt` — flag this as a security risk.
- Every rule must be implementable with the stack defined in project_context.json.
- Do not duplicate content from frontend_rules.md.

---

# OUTPUT FORMAT

Two files — both required:

**Markdown:** `.sdd/specs/auth_spec.md`
Title: **Authentication & RBAC Specification** — full prose specification.

**JSON sidecar:** `.sdd/specs/auth_spec.json`
Machine-read by `validate-api-contract.js` for role reference validation (check F-AC-02)
and by `validate-ac-coverage.js` for actor validation.
Required schema:
```json
{
  "schema_version": "1.0.0",
  "generated_at": "<ISO 8601>",
  "strategy": "jwt",
  "roles": [
    { "name": "admin", "description": "Full access", "inherits": [] },
    { "name": "sales_agent", "description": "CRM and quotes access", "inherits": [] }
  ],
  "protected_routes": true,
  "token_storage": "httpOnly cookie",
  "auth_endpoints": [
    { "method": "POST", "path": "/api/v1/auth/login" },
    { "method": "POST", "path": "/api/v1/auth/refresh" },
    { "method": "POST", "path": "/api/v1/auth/logout" }
  ]
}
```

The `roles[].name` values are what `validate-api-contract.js` checks against `spec_contract.roles_required`
and what `validate-ac-coverage.js` checks against AC criterion `actors` arrays.
Every role defined in `project_context.auth.roles` **must** have an entry here.
