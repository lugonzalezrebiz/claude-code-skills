# STEP 5 — Generate Migration Report

Create `ComponentName.report.md` in the **same location as the original file**.
Use the template from `references/report-template.md` and fill in each `{field}`
with real data from the migrated component.

The report uses standard Markdown — it renders in GitHub, VS Code, or any MD viewer.

> Do not leave any `{field}` empty. If a data point does not apply, write `N/A`.

---

## How to Fill Each Section

### Header
- `{project}` — project name (e.g. CMS Web)
- `{component}` — original vanilla component name
- `{date}` — today's date
- `{duration}` — actual time spent on the migration

### Executive Summary
Count real files and lines before and after. Calculate delta in %.
Tests, coverage and TypeScript data come from the actual Vitest output.

### Before vs After
List the eliminated vanilla files with their real line counts.

### TypeScript — Definitions Created
One table per interface with its real fields and types.

### Changes Made
- **Migrated functions:** map each vanilla method to its React equivalent
- **Applied patterns:** only those actually used, with the reason

### Tests
Copy the real Vitest output (test names and timings) inside a code block.

### Test Quality & Error Margin
- **Test Density** = (total tests / lines in `.tsx`) × 100 — tests relative to code size
- **Behavior Coverage** = Step 2 contracts that have a corresponding test
- **Boundary Coverage** = boundary cases tested (null, unmount, loading, undefined props...)
- **Omitted scenarios** = what is NOT tested and why (accepted risk)

### Issues Found
Only real issues found during the migration. Use 🔴 High / 🟡 Medium / 🟢 Low.
Remove any severity level that had no issues.
