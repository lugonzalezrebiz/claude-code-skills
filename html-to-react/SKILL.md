---
name: vanilla-to-react-ts-migration
description: Migrate Vanilla JS + HTML + CSS projects to React + TypeScript with MUI/Emotion, unit tests, and migration report. Designed for Electron or complex web projects with custom component architecture.
---

# Skill: Vanilla JS + HTML → React + TypeScript Migration

## Context

This skill migrates **Electron + Vanilla JS ESM** projects to React + TypeScript,
preserving the IPC architecture and adopting MUI System + Emotion styled-components.

---

## Workflow

```
STEP 0 → STEP 1 → STEP 2 → STEP 3 → STEP 4 → STEP 5
Audit    Map      Tests    Migrate  Green    Report
                  before            100%
```

**Main rule:** read the corresponding step file before executing it.

**Output per component** — five files in the same location as the original:
- `ComponentName.tsx` — migrated component (interfaces + Emotion + JSX in a single file)
- `ComponentName.report.md` — migration report
- `theme.ts` — color tokens (CSS variable references)
- `emotion.d.ts` — Emotion Theme type augmentation
- `global.css` — actual color values per theme (`:root` + `[data-theme='dark']`)

---

## Index

### Steps
| File | Description |
|---|---|
| `steps/00-audit.md` | Initial project audit |
| `steps/01-architecture.md` | Vanilla → React architecture mapping and IPC contracts |
| `steps/02-tests-before.md` | Contract tests BEFORE migrating |
| `steps/03-migrate.md` | Migrate the component |
| `steps/04-run-tests.md` | Run tests until 100% coverage |
| `steps/05-report.md` | Generate migration report |

### References
| File | Description |
|---|---|
| `references/coding-style.md` | Base React + TS pattern with Emotion |
| `references/color-system.md` | CSS custom properties color system + dark mode |
| `references/typescript-patterns.md` | TS patterns + anti-patterns |
| `references/electron.md` | Electron-specific considerations |
| `references/report-template.md` | Full `.txt` report template |

---

## Final Checklist

- [ ] Audit completed
- [ ] `electron.d.ts` with all preload types
- [ ] `emotion.d.ts` generated alongside the component
- [ ] `global.css` generated alongside the component (`:root` + `[data-theme='dark']`)
- [ ] `theme.ts` generated alongside the component
- [ ] Contract tests written BEFORE migrating
- [ ] Explicit interfaces in all components
- [ ] `memo()` applied where appropriate
- [ ] `displayName` set on all memo-wrapped components
- [ ] Emotion styled components in a single `.tsx`
- [ ] Colors via `${({ theme }) => theme.colors.x}` — no hardcoded hex
- [ ] `$` prefix for custom props that should not reach the DOM
- [ ] `import type` for type-only imports
- [ ] Type guards for external data or `window.*`
- [ ] Optional (`?`) and nullable (`| null`) fields explicit
- [ ] No redundant annotations that TS already infers
- [ ] 0 uses of `any` without justification
- [ ] Tests green — 0 failures
- [ ] **100% coverage** per component
- [ ] `npx tsc --noEmit` with no errors
- [ ] `.md` report generated alongside the component
