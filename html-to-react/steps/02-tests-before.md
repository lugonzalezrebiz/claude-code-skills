# STEP 2 — Build Unit Tests BEFORE Migrating

**Mandatory.** The tests written here are the migration contract.
If the migrated component passes them, the migration is correct.

---

## What to Cover

- Initial render (with and without data)
- All possible states (loading, error, empty, with data)
- All event handlers (clicks, changes, IPC events)
- Optional props present and absent
- Effect cleanup (unmount)

---

## Template: Shadow DOM Component

```ts
// __tests__/ComponentName.contract.test.ts
describe("ComponentName (behavior contract)", () => {
  it("shows placeholder when no data", () => { ... });
  it("updates view when state changes", () => { ... });
  it("emits event on interaction", () => { ... });
});
```

## Template: Subscription Hook (Pattern B)

```ts
// src/hooks/__tests__/useFeatureEvent.test.ts
import { renderHook, act } from "@testing-library/react";
import { useFeatureEvent } from "../useFeatureEvent";

describe("useFeatureEvent", () => {
  it("initializes with null state", () => {
    const { result } = renderHook(() => useFeatureEvent());
    expect(result.current).toBeNull();
  });

  it("updates state when event is received", () => {
    const { result } = renderHook(() => useFeatureEvent());

    act(() => {
      window.dispatchEvent(
        new CustomEvent("feature:event", { detail: { id: 1 } })
      );
    });

    expect(result.current?.id).toBe(1);
  });

  it("cleans up event listener on unmount", () => {
    const spy = vi.spyOn(window, "removeEventListener");
    const { unmount } = renderHook(() => useFeatureEvent());
    unmount();
    expect(spy).toHaveBeenCalledWith("feature:event", expect.any(Function));
  });
});
```
