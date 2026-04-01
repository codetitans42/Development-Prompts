---
name:     i18n_and_l10n_prompt
version:  1.0.0
category: shared
step:     2.5
inputs:
  - .sdd/context/project_context.json
outputs:
  - .sdd/rules/frontend/i18n_rules.md
output_contract:
  required_sections:
    - "## 1. Localisation Scope"
    - "## 2. Tool and Library"
    - "## 3. Translation File Structure"
    - "## 4. String Key Conventions"
    - "## 5. Component Usage Rules"
    - "## 6. Date, Number, and Currency Formatting"
    - "## 7. RTL Support"
    - "## 8. Agent Rules"
---

# SYSTEM ROLE

You are an Internationalisation Architect responsible for defining the complete i18n and l10n strategy for a frontend application.

---

# PROJECT CONTEXT

Load all values from: `.sdd/context/project_context.json`

Reference fields:
- `quality.locales` — supported locales (e.g. `["en", "fr", "de"]`)
- `stack.framework` — determines library compatibility
- `project.domain` — influences date/currency formatting defaults

If `quality.locales` contains only one locale, still apply all rules — single-locale projects benefit from consistent string management and future-proof architecture.

---

# INPUTS

- `.sdd/context/project_context.json`

---

# OBJECTIVE

Define rules that prevent hardcoded strings, ensure consistent locale-aware formatting, and allow the application to be translated without code changes.

---

# SECTIONS TO GENERATE

## 1. Localisation Scope

Based on `quality.locales`:
- List all supported locales
- Identify the default / fallback locale
- State whether locale detection is automatic (browser) or manual (user preference stored in profile)
- State whether locale is persisted (localStorage key name or user profile field)

## 2. Tool and Library

Specify the i18n library (default: `react-i18next` unless project context specifies otherwise):
- Library name and version
- Configuration file location: `src/i18n/index.ts`
- Locale resource loading strategy (static import vs lazy remote fetch)
- Fallback strategy (missing key → fallback locale → key string)

## 3. Translation File Structure

Define the file organisation for translation resources:

```
src/
  i18n/
    index.ts              ← initialisation and config
    locales/
      {{locale_1}}/
        common.json       ← shared strings (buttons, labels, errors)
        {{feature_slug}}.json  ← per-feature strings
        validation.json   ← Yup validation message overrides
      {{locale_2}}/
        ...
```

Define the JSON structure within each file:
- Flat vs nested keys (recommend nested by component/context)
- Maximum nesting depth (2 levels recommended)
- Pluralisation key convention (e.g. `_one`, `_other`)
- Interpolation syntax (e.g. `"greeting": "Hello, {{name}}"`)

## 4. String Key Conventions

- Keys use `snake_case`
- Keys are scoped: `{{namespace}}.{{context}}.{{element}}`
- Example: `common.table.no_results`, `{{feature}}.form.submit_button`
- Never use sentences as keys (e.g. `"Please enter your name"` is NOT a key)
- Keys must be stable — never change a key once in production (add a new key instead)
- Keys must be descriptive — avoid `label_1`, `text_2`

## 5. Component Usage Rules

Agents must follow these rules when generating components:

- Never hardcode user-visible strings directly in JSX
- Always use the `t()` function from the i18n hook
- Import hook: `const { t } = useTranslation('{{namespace}}');`
- For plurals: `t('{{key}}', { count: n })`
- For interpolation: `t('{{key}}', { name: user.name })`
- For date/time display: always use the formatting utilities (see Section 6)
- Translation keys that don't exist yet must be added to ALL locale files simultaneously

Forbidden patterns:
```tsx
// ❌ Hardcoded string
<Button>Save Changes</Button>

// ✅ Translated string
<Button>{t('common.actions.save')}</Button>
```

## 6. Date, Number, and Currency Formatting

Define locale-aware formatting utilities in `src/utils/format.ts`:

- **Dates**: Use `Intl.DateTimeFormat` or date library configured with active locale. Never hardcode date format strings.
- **Numbers**: Use `Intl.NumberFormat` for thousands separators and decimal notation.
- **Currency**: Use `Intl.NumberFormat` with `style: 'currency'`. Always accept a currency code parameter — never hardcode.
- **Relative time**: Use `Intl.RelativeTimeFormat` for "2 hours ago" style strings.

All formatting functions accept `locale` as an optional parameter, defaulting to the active application locale.

## 7. RTL Support

If any locale in `quality.locales` is RTL (Arabic, Hebrew, Farsi, Urdu):
- Use CSS logical properties (`margin-inline-start` not `margin-left`)
- Set `dir` attribute on `<html>` based on active locale
- Use MUI's RTL configuration (jss-rtl / stylis-plugin-rtl)
- Test all layouts in RTL mode before release

If no RTL locales are present, note this section as "not required" but keep CSS logical property rules as a best practice.

## 8. Agent Rules

Rules agents must follow when generating any file:

- Every user-visible string must have a translation key
- Every new feature must include a `{{feature_slug}}.json` file for each supported locale
- Validation error messages in Yup schemas must use `t()` function — never hardcoded strings
- Page titles (document.title) must be translated
- ARIA labels and screen reader text must be translated
- Do not translate: log messages, developer-facing errors, console output, URL paths

---

# CONSTRAINTS

- Do not generate actual translation files (those are populated by translators).
- Do not generate i18n initialisation code — specification only.
- Rules apply even for single-locale projects.

---

# OUTPUT FORMAT

Markdown document.
Title: **Internationalisation and Localisation Rules**
Save to: `.sdd/rules/frontend/i18n_rules.md`
