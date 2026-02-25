# Reference — Target Coding Style

## Base Pattern

```tsx
import { memo } from "react";
import type { ReactNode } from "react";
import styled from "@emotion/styled";

// 1. Interfaces
interface ComponentNameProps {
  label: string;
  children?: ReactNode;
  $noBorder?: boolean;
}

// 2. Styled components — colors via theme, layout via literals
const Wrapper = styled.div<{ $noBorder?: boolean }>`
  background:    ${({ theme }) => theme.colors.surface};
  color:         ${({ theme }) => theme.colors.text};
  border:        ${({ $noBorder, theme }) =>
    $noBorder ? "none" : `1px solid ${theme.colors.border}`};
  border-radius: 0.25rem;
  padding:       1rem;
`;

// 3. Component
const ComponentName = memo(({ label, children, $noBorder }: ComponentNameProps) => (
  <Wrapper $noBorder={$noBorder}>
    <span>{label}</span>
    {children}
  </Wrapper>
));

ComponentName.displayName = "ComponentName";

export default ComponentName;
```

## Rules

- Interfaces for all props — never `any`, never `type` without justification
- `memo()` on all components that do not manage their own state
- `displayName` set on all memo-wrapped components
- Styled components with `@emotion/styled` using template literal syntax
- Colors always via `${({ theme }) => theme.colors.x}` — never hardcoded hex
- `$` prefix for custom props that should not reach the DOM (replaces `shouldForwardProp`)
- Named exports + default export per file
- No inline JSX for complex logic → extract sub-components
- `import type` for imports used only as types
- See `references/color-system.md` for theme setup and dark mode
