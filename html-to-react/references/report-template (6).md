# Reference — Migration Report Template

See `steps/05-report.md` for instructions on how to fill in each section.

---

The report is a `.report.md` file placed alongside the migrated component.
It uses standard Markdown so it renders in GitHub, VS Code, or any MD viewer.

---

## Template

````markdown
# Migration Report — {ComponentName}

> **Project:** {project} · **Date:** {date} · **Duration:** {duration}

---

## Executive Summary

| | Before | After | Δ |
|---|:---:|:---:|:---:|
| **Files** | {n} | {n} | {delta} |
| **Lines** | {n} | {n} | -{delta}% |
| **Tests** | 0 | {n} | {n}/{n} ✓ |
| **Coverage** | — | 100% | ✓ |
| **TS errors** | — | 0 | ✓ |
| **`any` used** | — | 0 | ✓ |

| Test Quality | | |
|---|:---:|---|
| [**Behavior Coverage**](#test-quality--error-margin "Step 2 contracts that have a corresponding test") [^1] | 100% | {n}/{n} documented behaviors verified |
| [**Boundary Coverage**](#test-quality--error-margin "Boundary cases tested: null, unmount, loading, undefined props") [^2] | 100% | {n}/{n} edge inputs tested |
| [**Test Density**](#test-quality--error-margin "Total tests / lines of code × 100. Min. recommended: 7%") [^3] | {n}% | (min. recommended: 7%) |

---

## Before vs After

| File | Lines | |
|---|:---:|---|
| `{file1}` | {n} | ❌ deleted |
| `{file2}` | {n} | ❌ deleted |
| `{file3}` | {n} | ❌ deleted |
| **`{ComponentName}.tsx`** | **{n}** | ✅ created |
| `theme.ts` | — | ✅ created |
| `emotion.d.ts` | — | ✅ created |
| `global.css` | — | ✅ created |
| `__tests__/{ComponentName}.test.tsx` | — | ✅ created |

> **{delta}% reduction** — {n} files consolidated into one.

---

## Quality Metrics

| Metric | Result | |
|---|:---:|:---:|
| Type coverage | 100% | ✅ |
| Coverage — statements | 100% | ✅ |
| Coverage — branches | 100% | ✅ |
| Coverage — functions | 100% | ✅ |
| Coverage — lines | 100% | ✅ |
| Compiler errors | 0 | ✅ |
| Explicit `any` | 0 | ✅ |

---

## TypeScript — Definitions Created

**{n} interfaces · {n} types added**

### `{InterfaceA}`

| Field | Type | Required |
|---|---|:---:|
| `{field}` | `{type}` | ✓ |
| `{field}` | `{type}?` | — |

### `{InterfaceB}`

| Field | Type | Required |
|---|---|:---:|
| `{field}` | `{type}` | ✓ |

---

## Changes Made

### Migrated Functions

| Vanilla | React |
|---|---|
| `connectedCallback()` | `useEffect(() => {...}, [])` |
| `disconnectedCallback()` | `useEffect` cleanup return |
| `attributeChangedCallback()` | props + `useEffect([prop])` |

### Applied Patterns

| Pattern | Reason |
|---|---|
| `memo()` | {reason} |
| `shouldForwardProp` | {reason} |
| `import type` | {reason} |
| Type inference | {reason} |
| Named interfaces | {reason} |

---

## Tests — {n}/{n} passing

```
PASS {ComponentName}.test.tsx

  {group}
    ✓ {test description} ({n}ms)
    ✓ {test description} ({n}ms)

  {group}
    ✓ {test description} ({n}ms)
    ✓ {test description} ({n}ms)
```

| File | Stmts | Branch | Funcs | Lines |
|---|:---:|:---:|:---:|:---:|
| `{ComponentName}.tsx` | 100% | 100% | 100% | 100% |

---

## Test Quality & Error Margin

| Metric | Value | Status |
|---|:---:|:---:|
| Tests written | {n} | — |
| Lines of code | {n} | — |
| Test Density | {n}% | ✅ ≥ 7% |
| Behavior Coverage | 100% ({n}/{n}) | ✅ |
| Boundary Coverage | 100% ({n}/{n}) | ✅ |
| Omitted scenarios | {n} | ⚠ accepted risk |

**Omitted:** {list — e.g. network failure, a11y, extreme resolutions}

> ⚠ **100% coverage ≠ correct tests.** This metric measures exhaustiveness,
> not assertion quality.

---

## Issues Found

### 🔴 High

**{description}**
→ {solution}

### 🟡 Medium

**{description}**
→ {solution}

### 🟢 Low

**{description}**
→ {solution}

---

## Final Checklist

- [x] Interfaces defined and exported
- [x] `memo()` applied
- [x] `displayName` set
- [x] Emotion styled components in the same file
- [x] `shouldForwardProp` for props that should not reach the DOM
- [x] Colors via CSS custom properties
- [x] `import type` for type-only imports
- [x] 0 redundant annotations that TS already infers
- [x] {n}/{n} tests passing
- [x] 100% coverage — stmts · branches · funcs · lines
- [x] `tsc --noEmit` — 0 errors
- [x] 0 `any` without justification
- [x] Vanilla files deleted

---

[^1]: **Behavior Coverage** — percentage of Step 2 documented behaviors that have a corresponding test.
[^2]: **Boundary Coverage** — percentage of boundary/edge inputs tested (null, unmount, loading states, undefined props).
[^3]: **Test Density** — total tests divided by lines of code × 100. Measures test coverage density. Min. recommended: 7%.

---

## Glossary

### Test Density
Measures how many tests exist relative to the size of the component.

```
Test Density = (total tests / lines of code) × 100
```

| Range | Meaning |
|---|---|
| < 7% | ⚠ Low — few tests for the component size |
| 7% – 9% | ✓ Acceptable |
| 9% – 15% | ✓ Good |
| > 15% | ✓ Very thorough or very small component |

### Behavior Coverage
Percentage of behaviors documented in Step 2 (before migrating) that have a
corresponding test in the final suite. A behavior is a documented contract like
*"shows placeholder when src is null"* or *"calls onSelect when clicked"*.

```
Behavior Coverage = (behaviors with test / total documented behaviors) × 100
```

> 100% means every documented behavior is verified by at least one test.

### Boundary Coverage
Percentage of boundary and edge-case inputs that are explicitly tested.
Boundary cases are situations that can break the component: `null` values,
unmounting mid-fetch, optional props absent, events firing before mount, etc.

```
Boundary Coverage = (boundary cases tested / total boundary cases identified) × 100
```

> 100% coverage does not catch these automatically — they must be written intentionally.

### Coverage (statements / branches / functions / lines)
Vitest/Istanbul metrics that measure which parts of the source code were
executed during the test run. **100% means every line ran, not that every
scenario was verified correctly.**

| Metric | What it measures |
|---|---|
| Statements | Every executable statement was reached |
| Branches | Every `if/else`, ternary and switch path was taken |
| Functions | Every function was called at least once |
| Lines | Every line was executed at least once |

### Type Coverage
Percentage of values in the codebase that have an explicit or inferred TypeScript
type (i.e. no implicit `any`). 100% means the compiler has full visibility over
all values and can catch type errors at build time.

### Residual Risk
The remaining uncertainty after achieving 100% coverage. Even with full coverage,
tests can be incomplete if assertions are weak or scenarios were never identified.
Residual risk is estimated from Test Density, Behavior Coverage, Boundary Coverage,
and the list of omitted scenarios.

---

*Generated by `vanilla-to-react-ts-migration` skill*
````
