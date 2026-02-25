# STEP 1 — Architecture Mapping

## Shadow DOM → React Components

| Vanilla (Shadow DOM) | React + TS |
|---|---|
| `Component.js` (base class) | Not needed — React is already the base |
| `component.html` + `component.css` | JSX + Emotion styled |
| `customElements.define("cms-x", X)` | `export const CmsX: React.FC<Props> = ...` |
| `connectedCallback()` | `useEffect(() => { ... }, [])` |
| `disconnectedCallback()` | `useEffect(() => { return cleanup }, [])` |
| `attributeChangedCallback()` | Props + `useEffect([prop])` |
| `this.shadowRoot.querySelector()` | `useRef<HTMLElement>(null)` |

---

## Global APIs (`window.*`) → Custom Hooks _(optional)_

> Apply only if the component has complex IPC logic, needs to be tested in
> isolation, or is reused across multiple places. If `window.*` works directly,
> migrating to hooks is not required.

### Pattern A — Point-in-time call (invoke/request)
For operations like login, data fetching, file writing.

```ts
// src/hooks/useAuth.ts
import { useState, useCallback } from "react";

export function useAuth() {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const login = useCallback(async (credentials: Credentials) => {
    setLoading(true);
    try {
      return await window.auth.login(credentials);
    } catch (e) {
      setError(String(e));
    } finally {
      setLoading(false);
    }
  }, []);

  return { login, loading, error };
}
```

### Pattern B — Event subscription (event bus)
For channels that continuously emit state via `CustomEvent` or IPC push.

```ts
// src/hooks/useFeatureEvent.ts
import { useEffect, useState } from "react";

interface FeatureState { /* typed event detail */ }

export function useFeatureEvent() {
  const [state, setState] = useState<FeatureState | null>(null);

  useEffect(() => {
    const handler = (e: Event) => {
      setState((e as CustomEvent<FeatureState>).detail);
    };
    window.addEventListener("feature:event", handler);
    return () => window.removeEventListener("feature:event", handler);
  }, []);

  return state;
}
```

> **Cleanup rule:** Pattern B hooks **must always** return `removeEventListener`
> in the `useEffect` cleanup. Without this, the unmount test will fail and
> 100% branch coverage cannot be reached.

---

## `electron.d.ts` — Typing the Preload

`preload.js` can remain in JS during the migration. Add
`src/types/electron.d.ts` to declare all `window.*` types:

```ts
declare global {
  interface Window {
    auth: {
      login(credentials: { username: string; password: string }): Promise<{ token: string }>;
      logout(): Promise<void>;
    };
    monitoring: {
      getCameras(params: { company: number; location: number; date: string }): Promise<Camera[]>;
      syncFootage(params: SyncParams): Promise<void>;
    };
    timeline: {
      seek(position: number): void;
      play(): void;
      pause(): void;
    };
    wndhook: { renderer(): Promise<string> };
    fs: { read(path: string): Promise<string>; write(path: string, data: string): Promise<void> };
    work: { ensure(params: WorkParams): Promise<WorkOrder> };
  }
}
export {};
```
