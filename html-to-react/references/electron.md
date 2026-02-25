# Reference — Electron Considerations

## Renderer with `file://` Protocol

Vite must be configured with `base: "./"` so assets work with `file://`.

```ts
// vite.config.ts
export default defineConfig({
  base: "./",
  build: { outDir: "dist-renderer" },
});
```

## Environment Variables

`CMS_API` and `CMS_DRIVE` live in the main process. The renderer receives
them via IPC, not via `import.meta.env`.

## Window Management

`WindowController` stays in the main process. The renderer only knows
its own window.

## `contextIsolation: true`

Keep the preload as the security boundary.
Do not use `nodeIntegration: true` in the renderer.

## Reference Commands

```bash
npm run dev          # Vite dev server
npm test             # Vitest
npm test -- --ui     # Vitest UI (visual)
npm run build        # Build for Electron
npx tsc --noEmit     # Type check without compiling
npx eslint src/      # Lint
```
