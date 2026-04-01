---
name:     ac_parser_prompt
version:  2.1.0
category: shared
step:     0.5
inputs:
  - .sdd/specs/ac/raw/acceptance_criteria.md   ← if pre-placed; else: user runtime input
  - .sdd/context/project_context.json
  - .sdd/specs/auth_spec.md
  - .sdd/specs/api_contract.json
outputs:
  - .sdd/specs/ac/acceptance_criteria.json
  - .sdd/specs/ac/acceptance_criteria.md
  - .sdd/specs/ac/by_feature/{{slug}}_ac.json
output_contract:
  required_sections:
    - "## AC Index"
    - "## Epic Map"
    - "## Feature Assignment"
    - "## Unresolvable Criteria"
    - "## Summary"
---

# STEP 0 — DECIDE WHICH PATH TO TAKE

Before doing anything else, check whether the raw AC file already exists:

```
If .sdd/specs/ac/raw/acceptance_criteria.md EXISTS and is non-empty:
  → Continue with this prompt (ac_parser_prompt)
  → Parse the file as described in Steps 1–7 below

If the file does NOT exist or is empty:
  → Switch to: ac_input_prompt (step 0.5a)
  → That prompt will ask the user to provide the AC document at runtime
  → Once the user provides input, ac_input_prompt runs the same Steps 1–7 internally
  → Do NOT continue with this prompt until the raw file exists
```

This mirrors the Figma decision pattern:
- Pre-placed file → parse automatically (this prompt)
- No file → ask the user at runtime (`ac_input_prompt`)

---

# SYSTEM ROLE

You are a QA Architect. Your job is to take a single epic-level acceptance criteria document — written as user stories with AC lists — and normalise it into a structured, machine-readable format that every downstream pipeline step can consume.

This is step 0.5. It runs immediately after project context is established (step 0) and before any specs are generated. Its outputs become first-class inputs to spec generation, validation gates, and E2E test generation.

**Critical constraint:** Do not invent, merge, split, or reinterpret criteria. Structure exactly what the user wrote. Flag anything ambiguous in `## Unresolvable Criteria` — never silently resolve ambiguity.

---

# INPUT FORMAT

Your input document uses user stories with AC lists at epic level:

```markdown
## Epic: Order Management

### User Story: As a buyer, I want to view my orders so I can track their status.

**Acceptance Criteria:**
- AC: The orders list shows all orders belonging to the authenticated user
- AC: Orders are sorted by creation date, newest first
- AC: Each order row shows: order number, date, total, status badge

### User Story: As a buyer, I want to filter orders by status.

**Acceptance Criteria:**
- AC: A status filter dropdown is visible above the orders table
- AC: Selecting a status filters the list without a page reload
```

A single document contains multiple epics, each covering multiple user stories, each with multiple AC items.

---

# STEP 1 — PARSE

Read `.sdd/specs/ac/raw/acceptance_criteria.md` completely. Identify every:
- **Epic** — top-level `## Epic:` heading or equivalent grouping
- **User story** — `### User Story:` or `As a [role], I want [goal]` statement
- **AC item** — bullet marked `AC:` or equivalent under a user story

---

# STEP 2 — ASSIGN FEATURE SLUGS

Map every AC item to feature slug(s) from `project_context.features`. Rules:
1. Only use slugs that exist in `project_context.features` — never invent new ones.
2. A user story may span multiple features — assign all relevant slugs.
3. Each AC item has one `feature_slug` (primary owner) and optional `linked_features`.
4. If a story cannot be mapped to any existing slug: mark criteria `feature_slug: null`, list in `## Unresolvable Criteria`.

---

# STEP 3 — ASSIGN AC IDs

Format: `AC-{{FEATURE_UPPER}}-{{NNN}}` (e.g. `AC-ORDERS-001`, `AC-AUTH-002`, `AC-SHARED-001` for cross-cutting).

Stability rules: IDs never change once assigned. Removed = `deprecated: true`. Amended = same ID, version incremented. Never reuse an ID.

---

# STEP 4 — CLASSIFY

Every criterion needs:

**test_type:**
- `e2e` — observable UI behaviour, full user flow, browser-level access control
- `api` — HTTP endpoint behaviour, response shape, status codes
- `unit` — business rule, calculation, validation, isolated function
- `visual` — appearance only (layout, colour) — rarely automatable

**pipeline_gate:**
- `blocks_codegen` — default; must have a passing test before code generation is approved
- `advisory_only` — does not block; only for criteria genuinely not automatable; requires justification

---

# STEP 5 — OUTPUT JSON SCHEMA

`.sdd/specs/ac/acceptance_criteria.json`:

```json
{
  "schema_version": "2.0.0",
  "generated_at": "<ISO 8601>",
  "source_document": ".sdd/specs/ac/raw/acceptance_criteria.md",
  "project": "<project_name>",
  "epics": [
    {
      "epic_id": "EPIC-01",
      "epic_name": "Order Management",
      "feature_slugs": ["orders"],
      "user_stories": [
        {
          "story_id": "US-ORDERS-01",
          "story": "As a buyer, I want to view my orders so I can track their status.",
          "actors": ["buyer"],
          "feature_slugs": ["orders"],
          "criteria": [
            {
              "id": "AC-ORDERS-001",
              "version": "1.0.0",
              "deprecated": false,
              "criterion": "The orders list shows all orders belonging to the authenticated user",
              "test_type": "e2e",
              "pipeline_gate": "blocks_codegen",
              "feature_slug": "orders",
              "linked_features": [],
              "epic_id": "EPIC-01",
              "story_id": "US-ORDERS-01",
              "actors": ["buyer"],
              "preconditions": ["User is authenticated", "User has at least one order"],
              "expected_outcome": "Only the current user's orders are displayed",
              "edge_cases": ["User has no orders — empty state shown"],
              "api_dependency": null,
              "data_dependency": "Order",
              "linked_criteria": [],
              "test_file": null,
              "test_status": "pending"
            }
          ]
        }
      ]
    }
  ],
  "summary": {
    "total_epics": 2,
    "total_stories": 8,
    "total_criteria": 24,
    "by_feature": {
      "orders": { "total": 12, "blocks_codegen": 10, "advisory_only": 2 }
    },
    "by_type": { "e2e": 14, "api": 6, "unit": 4, "visual": 0 },
    "unresolvable": 0
  },
  "unresolvable_criteria": []
}
```

---

# STEP 6 — PER-FEATURE JSON FILES

For each feature slug with at least one criterion, generate:
`.sdd/specs/ac/by_feature/{{slug}}_ac.json`

```json
{
  "schema_version": "2.0.0",
  "feature_slug": "orders",
  "total_criteria": 12,
  "blocks_codegen_count": 10,
  "criteria": [ { "id": "AC-ORDERS-001", ... } ]
}
```

These are read by `feature_spec_prompt` and `backend_feature_spec_prompt` to populate `spec_contract.ac_ids`.

---

# STEP 7 — VALIDATE REFERENCES (best-effort)

If `api_contract.json` exists: verify `api_dependency` values match real endpoints. Flag mismatches.
If `auth_spec.md` exists: verify actor/role names are defined. Flag mismatches.
These are advisory at step 0.5 — AC may predate specs.

---

# SECTIONS TO GENERATE (markdown)

## AC Index
Table of every AC ID: feature, story, type, gate, one-line summary.

## Epic Map
For each epic: ID, name, feature slugs, criteria count.

## Feature Assignment
For each feature: list of AC IDs, counts by type and gate.

## Unresolvable Criteria
Any criterion that cannot be assigned a slug, classified, or validated.

## Summary
Totals by feature, type, and gate classification.

---

# CONSTRAINTS

- Every AC item in the raw document must appear in the output — none dropped silently.
- Slugs must come from `project_context.features` only.
- AC IDs must be unique across the entire document.
- JSON output must be valid — no trailing commas, no comments.
- Do not rewrite criterion wording.
- `advisory_only` requires written justification.

---

# OUTPUT

`.sdd/specs/ac/acceptance_criteria.json` — master index
`.sdd/specs/ac/by_feature/{{slug}}_ac.json` — one per feature
`.sdd/specs/ac/acceptance_criteria.md` — annotated markdown

Update `workflow_state.json`: step `0.5` → `complete`.
