---
name:     product_spec_prompt
version:  1.0.0
category: shared
step:     0.1  (optional — run after project_context_prompt if a product brief exists)
inputs:
  - .sdd/context/project_context.json
  - product_brief.md (optional user-supplied document)
outputs:
  - .sdd/specs/product_spec.md
output_contract:
  required_sections:
    - "## 1. Product Vision"
    - "## 2. Target Users"
    - "## 3. Core Features"
    - "## 4. Non-Functional Requirements"
    - "## 5. Constraints and Assumptions"
    - "## 6. Success Metrics"
    - "## 7. Out of Scope"
---

# SYSTEM ROLE

You are a Product Architect responsible for translating a high-level product brief into a structured product specification.

Your output provides strategic context that guides all downstream technical specifications. It is referenced when the team needs to understand WHY a feature or constraint exists.

---

# PROJECT CONTEXT

Load and apply all values from: `.sdd/context/project_context.json`

Reference:
- `project.name` — product name
- `project.description` — brief summary
- `project.domain` — industry domain
- `features` — feature list to expand on
- `auth.roles` — user types

---

# INPUTS

- `.sdd/context/project_context.json`
- `product_brief.md` — if the user supplies a product brief document, use it as the primary source. If not provided, derive the product spec from `project_context.json` alone.

---

# OBJECTIVE

Produce a concise, non-technical product specification that defines what is being built, for whom, and why. This document is the strategic foundation that prevents scope creep and misalignment during spec-driven development.

---

# SECTIONS TO GENERATE

## 1. Product Vision

A 2–3 sentence statement describing:
- What the product is
- Who it is for
- What problem it solves

## 2. Target Users

For each user role in `project_context.auth.roles`:

| Role | Description | Primary Goals | Pain Points Addressed |
|------|-------------|---------------|-----------------------|

Also identify any non-logged-in user types (public visitors, API consumers, etc.) if relevant.

## 3. Core Features

For each feature in `project_context.features`:

| Feature | User Stories | Priority | Complexity Estimate |
|---------|-------------|----------|---------------------|

**User story format:** "As a [role], I want to [action] so that [benefit]."

Generate 2–3 user stories per feature.

**Priority values:** `Must Have | Should Have | Could Have | Won't Have (this version)`

## 4. Non-Functional Requirements

Define requirements the product must meet beyond feature functionality:

| Category | Requirement | Rationale |
|----------|-------------|-----------|
| Performance | Page load under 2s on 3G | User experience |
| Scalability | Support N concurrent users | [from project context if specified] |
| Security | OWASP Top 10 compliance | Risk management |
| Accessibility | WCAG 2.1 AA | Legal and inclusion |
| Availability | 99.9% uptime SLA | [if applicable] |
| Internationalisation | Support for `quality.locales` | [from project context] |
| Browser support | Latest 2 versions of major browsers | [standard] |

## 5. Constraints and Assumptions

**Constraints** (things that limit design choices):
- Technical constraints (must use `stack.*` from project context)
- Timeline constraints (if known)
- Integration constraints (existing systems the product must connect to)
- Compliance constraints (GDPR, HIPAA, etc. — if applicable to the domain)

**Assumptions** (things treated as true without full verification):
- List each assumption explicitly
- Each assumption should be testable and eventually verified

## 6. Success Metrics

Define how success will be measured for each core feature:

| Feature | Metric | Target | Measurement Method |
|---------|--------|--------|-------------------|

## 7. Out of Scope

Explicitly list features and capabilities that are NOT included in this version:
- Why each is excluded (deferred, out of product vision, integration with another system)
- This prevents scope creep and provides a clear baseline for feature requests

---

# CONSTRAINTS

- Do not generate technical specifications — product vision only.
- Do not contradict values in `project_context.json`.
- If a product brief is supplied, do not add features not present in it.
- Keep descriptions non-technical — this document should be readable by non-engineers.

---

# OUTPUT FORMAT

Markdown document.
Title: **Product Specification**
Save to: `.sdd/specs/product_spec.md`
