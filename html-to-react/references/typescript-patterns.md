# Reference — TypeScript Patterns

## Patterns

### Use inference (do not annotate the obvious)
```ts
// ❌ redundant
const id: number = 123

// ✅ TS infers number
const id = 123
```

### Interfaces for objects (not inline types)
```ts
// ❌
const data: Array<{ id: number; name: string }> = []

// ✅
interface DataItem { id: number; name: string }
const data: DataItem[] = []
```

### `import type` for type-only imports
```ts
import type { ReactNode, FC } from "react"
import type { SxProps } from "@mui/system"
```

### Type guards for external data
```ts
const isCamera = (value: unknown): value is Camera => {
  return typeof value === "object" && value !== null && "id" in value
}

if (!isCamera(data)) throw new Error("Invalid camera data")
```

### Optional and nullable fields explicit
```ts
interface ComponentState {
  required: string
  optional?: number       // may not be present
  nullable: string | null // present but can be null
}
```

### Helper functions with explicit return type
```ts
const formatDate = (date: Date | undefined): string | null => {
  if (!date) return null
  return date.toISOString()
}
```

### Async with typed Promise
```ts
const fetchData = async (id: string): Promise<DataType> => {
  const result = await DataModel.findById(id)
  return result
}

const [first, second] = await Promise.all([queryOne(), queryTwo()])
```

---

## Anti-patterns

| ❌ Avoid | ✅ Prefer |
|---|---|
| `(window as any).auth.login()` in components | Extract to typed API layer or hook |
| Props with `any` | Explicit interfaces in `electron.d.ts` |
| `useEffect` without cleanup for IPC events | Always `return () => removeEventListener(...)` |
| Inline styles in JSX | Emotion styled components |
| Importing from `renderer.js` directly | Typed hooks and contexts |
| `// @ts-ignore` without comment | `// @ts-expect-error — [specific reason]` |
| Annotating types TS already infers (`const id: number = 123`) | Let TS infer (`const id = 123`) |
| Inline types in arrays (`Array<{ id: number }>`) | Named interfaces (`DataItem[]`) |
| `as any` to access `window.*` | Type guard or declaration in `electron.d.ts` |
| Importing values used only as types (`import { FC }`) | `import type { FC }` |
