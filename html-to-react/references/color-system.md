# Reference — Color System

Colors use a **ThemeProvider + CSS variables** approach. The theme object holds
references to CSS variables — not actual color values. Switching themes is just
toggling `data-theme` on `<html>`, no React re-render needed.

---

## Files

### `src/theme.ts`
Defines the theme object with CSS variable references. Shared across all components.

```ts
export const theme = {
  colors: {
    bg:      'var(--color-bg)',
    text:    'var(--color-text)',
    primary: 'var(--color-primary)',
    surface: 'var(--color-surface)',
    border:  'var(--color-border)',
  },
};

export type AppTheme = typeof theme;
```

### `src/emotion.d.ts`
Augments Emotion's Theme interface so TypeScript knows the shape of `theme`
inside every styled component — no casting needed.

```ts
import '@emotion/react';
import { AppTheme } from './theme';

declare module '@emotion/react' {
  export interface Theme extends AppTheme {}
}
```

### `src/global.css`
Defines the actual color values per theme. Light mode as `:root` defaults,
dark mode under `[data-theme='dark']`.

```css
:root {
  --color-bg:      #ffffff;
  --color-text:    #111111;
  --color-primary: #0070f3;
  --color-surface: #f5f5f5;
  --color-border:  #e0e0e0;
}

[data-theme='dark'] {
  --color-bg:      #111111;
  --color-text:    #eeeeee;
  --color-primary: #3291ff;
  --color-surface: #1e1e1e;
  --color-border:  #2e2e2e;
}
```

---

## Pattern: Styled Components with Theme

Access colors via `({ theme }) => theme.colors.x`. No hardcoded values in components.

```tsx
import styled from '@emotion/styled';

const Card = styled.div`
  background:    ${({ theme }) => theme.colors.surface};
  color:         ${({ theme }) => theme.colors.text};
  border:        1px solid ${({ theme }) => theme.colors.border};
  border-radius: 8px;
  padding:       1.5rem;
`;

const Button = styled.button<{ $active?: boolean }>`
  background: ${({ theme, $active }) => ($active ? theme.colors.primary : 'transparent')};
  color:      ${({ theme, $active }) => ($active ? '#fff' : theme.colors.text)};
  border:     1px solid ${({ theme }) => theme.colors.border};
`;
```

> Use `$` prefix for props that should not reach the DOM (e.g. `$active`, `$accentColor`).
> Emotion's `shouldForwardProp` is not needed when using the `$` prefix convention.

---

## Pattern: ThemeProvider at Root

Wrap the app once at the root. All styled components below receive the theme automatically.

```tsx
// App.tsx
import { ThemeProvider } from '@emotion/react';
import { theme } from './theme';
import './global.css';

export default function App() {
  return (
    <ThemeProvider theme={theme}>
      {/* all components */}
    </ThemeProvider>
  );
}
```

---

## Pattern: Dark Mode Toggle

Toggle `data-theme` on `<html>` — no React re-render of the component tree needed.

```ts
// src/hooks/useColorScheme.ts
import { useEffect, useState } from 'react';

type Scheme = 'light' | 'dark' | 'system';

export function useColorScheme() {
  const [preference, setPreference] = useState<Scheme>(
    () => (localStorage.getItem('color-scheme') as Scheme) ?? 'system'
  );

  useEffect(() => {
    const root = document.documentElement;

    if (preference === 'system') {
      const mql = window.matchMedia('(prefers-color-scheme: dark)');
      root.dataset.theme = mql.matches ? 'dark' : 'light';
      const handler = (e: MediaQueryListEvent) => {
        root.dataset.theme = e.matches ? 'dark' : 'light';
      };
      mql.addEventListener('change', handler);
      return () => mql.removeEventListener('change', handler);
    } else {
      root.dataset.theme = preference;
    }

    localStorage.setItem('color-scheme', preference);
  }, [preference]);

  return { preference, setPreference };
}
```

---

## Rules

- **All color values live in `global.css`** — never hardcode hex values in components
- **`theme.ts` holds only CSS variable references** — `'var(--color-bg)'`, not `'#ffffff'`
- **`emotion.d.ts` is required** — without it TypeScript cannot type `theme` in styled components
- **`ThemeProvider` wraps the app once** — not per component
- **`$` prefix for custom styled props** — prevents them from reaching the DOM
- **Dark mode via `data-theme` on `<html>`** — not via React state or class toggling
