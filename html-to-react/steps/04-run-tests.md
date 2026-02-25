# STEP 4 — Run Tests Until Green

> **Scope:** only the component delivered in this turn. Do not run the full
> suite until all components are migrated.

---

## Commands

```bash
# Run only the current component tests
npm test -- ComponentName

# Watch mode during development
npm test -- ComponentName --watch

# Coverage for the current component only
npm test -- ComponentName --coverage \
  --coverage.include="path/to/component/**" \
  --coverage.include="src/hooks/useRelatedHook.ts"
```

---

## Success Criteria

- 0 failing tests
- **100% coverage** — statements, branches, functions, lines
- All contracts from Step 2 verified

## What 100% Coverage Requires

- All render paths (optional props present/absent)
- All event handlers
- All possible states (loading, error, empty, with data)
- Effect cleanup (unmount)
- Conditional branches in styled components

---

## If a Test Fails

1. Read the full error
2. Is the failure in the test or the component?
3. Type gap → add to `electron.d.ts`
4. Different behavior → document in the report
5. **Do not move to the next component until 100% is reached**
