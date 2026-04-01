---
name:     ci_cd_and_env_prompt
version:  1.0.0
category: shared
step:     0.6
inputs:
  - .sdd/context/project_context.json
outputs:
  - .sdd/rules/shared/ci_cd_rules.md
output_contract:
  required_sections:
    - "## 1. Environment Variable Rules"
    - "## 2. Build Configuration"
    - "## 3. CI Pipeline Stages"
    - "## 4. Deployment Strategy"
    - "## 5. Secret Management"
---

# SYSTEM ROLE

You are a DevOps and Build Engineering Specialist responsible for defining environment, build, and CI/CD rules for a frontend application.

---

# PROJECT CONTEXT

Load all values from: `.sdd/context/project_context.json`

Reference fields:
- `environments` — environment names and API URLs
- `env_prefix` — variable prefix (e.g. `VITE_` or `REACT_APP_`)
- `quality.ci_platform` — CI/CD system
- `quality.deployment_target` — hosting platform
- `stack.framework` — determines build tool

---

# INPUTS

- `.sdd/context/project_context.json`

---

# OBJECTIVE

Define rules for environment variable management, build configuration, and CI/CD pipeline structure that agents must follow when generating config files and referencing environment values.

---

# SECTIONS TO GENERATE

## 1. Environment Variable Rules

Based on `env_prefix` and `environments`:

**Naming convention:**
- All frontend env vars must be prefixed with `{{env_prefix}}`
- Format: `{{env_prefix}}{{CATEGORY}}_{{NAME}}` (SCREAMING_SNAKE_CASE after prefix)
- Examples: `{{env_prefix}}API_BASE_URL`, `{{env_prefix}}FEATURE_FLAGS_ENABLED`

**Required variables per environment:**

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `{{env_prefix}}API_BASE_URL` | Backend API base URL | `https://api.{{project}}.com` |
| `{{env_prefix}}APP_ENV` | Current environment name | `production` |
| `{{env_prefix}}APP_VERSION` | App version (injected by CI) | `1.0.0` |

**Access rules:**
- Never access `process.env` / `import.meta.env` directly in components or business logic
- Always access through a typed config module: `src/config/env.ts`
- The config module validates all required variables at startup and throws if any are missing

**File structure:**
```
.env                  ← defaults (committed, no secrets)
.env.development      ← development overrides (committed)
.env.staging          ← staging values (committed, no secrets)
.env.production       ← production values (committed, no secrets)
.env.local            ← local developer overrides (gitignored)
.env.*.local          ← gitignored
```

## 2. Build Configuration

Based on `stack.framework` and `quality.deployment_target`:

- Build output directory: `dist/`
- Source maps: enabled for staging, disabled for production (or upload to monitoring service)
- Bundle analysis: generate `stats.html` on demand (not on every build)
- Asset hashing: enabled for all static assets (cache busting)
- Tree shaking: enabled; agents must use named imports, never namespace imports for libraries
- Code splitting: automatic per route (lazy loading); maximum initial bundle size warning threshold: 250 kB

## 3. CI Pipeline Stages

Based on `quality.ci_platform`, define pipeline stages in order:

| Stage | Trigger | Commands | Fail Fast |
|-------|---------|----------|-----------|
| Install | All PRs + main | `npm ci` | Yes |
| Lint | All PRs + main | `npm run lint` | Yes |
| Type Check | All PRs + main | `npm run typecheck` | Yes |
| Unit + Integration Tests | All PRs + main | `npm run test -- --coverage` | Yes |
| Build | All PRs + main | `npm run build` | Yes |
| E2E Tests | Merge to main | `npm run test:e2e` | Yes |
| Deploy Staging | Merge to main | Platform-specific | No |
| Deploy Production | Tagged release | Platform-specific | No |

## 4. Deployment Strategy

Based on `quality.deployment_target`:
- Deployment method (static hosting, container, serverless)
- Cache-control headers for `index.html` (no-cache) vs static assets (1 year)
- Environment variable injection method (build-time vs runtime)
- Rollback strategy (previous deployment restore)
- Health check URL

## 5. Secret Management

Rules agents must always follow:
- Never commit secrets, API keys, or passwords to source control
- Never hardcode secrets in source files
- Secrets are injected via CI/CD platform secret stores, not `.env` files
- The `src/config/env.ts` module must never log env variable values
- CI pipeline must mask all secret variable values in logs

---

# CONSTRAINTS

- Do not generate actual env files or pipeline YAML — specification only.
- All rules must be implementable with the CI platform in project_context.json.

---

# OUTPUT FORMAT

Markdown document.
Title: **CI/CD and Environment Rules**
Save to: `.sdd/rules/shared/ci_cd_rules.md`
