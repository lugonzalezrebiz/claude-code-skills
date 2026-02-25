# STEP 3 — Migrate the Component

## Output Files

Five files in the **same location as the original file**:

```
path/to/original/component/
  ComponentName.tsx          ← interfaces + Emotion + JSX in a single file
  ComponentName.report.md    ← generated in Step 5
  theme.ts                   ← color tokens (CSS variable references)
  emotion.d.ts               ← Emotion Theme type augmentation
  global.css                 ← actual color values per theme (:root + data-theme)
```

> See the base pattern in `references/coding-style.md`.
> See theme setup and dark mode in `references/color-system.md`.

---

## Migration Order (lowest to highest complexity)

1. Pure UI components — no IPC, no state
2. Components with local state — dropdowns, modals
3. Components with IPC — use hooks from Step 1

---

## Per-Component Checklist

- [ ] Props interface defined and exported
- [ ] `memo()` applied if no own state
- [ ] `displayName` set on the component
- [ ] Emotion styled components in the same `.tsx`
- [ ] Colors via `${({ theme }) => theme.colors.x}` — no hardcoded hex
- [ ] `$` prefix for custom props that should not reach the DOM
- [ ] `import type` for type-only imports
- [ ] Hook extracted if the optional pattern from Step 1 applies
- [ ] No redundant annotations that TS already infers
- [ ] 0 uses of `any` without justification
