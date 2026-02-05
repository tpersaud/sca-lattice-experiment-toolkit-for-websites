# CSS-in-JS

Styling approaches that write CSS in JavaScript.

---

## Preference Order

```
Vanilla CSS > Tailwind > CSS-in-JS
```

**Use CSS-in-JS only when you have a compelling reason.**

---

## When to Consider CSS-in-JS

### ✅ Valid Use Cases

- **Dynamic styles** based on props/state
- **Component library** distribution (single package)
- **Truly scoped styles** without BEM discipline
- **Co-located styles** preference (styles next to logic)

### ❌ Avoid When

- **Static styles** — vanilla CSS is simpler
- **SSR concerns** — adds complexity
- **Performance critical** — runtime overhead
- **Team unfamiliar** — learning curve

---

## Popular Libraries

| Library | Approach | SSR | Zero-Runtime |
|---------|----------|-----|--------------|
| styled-components | Tagged templates | ✅ | ❌ |
| Emotion | Tagged templates | ✅ | ❌ |
| vanilla-extract | Build-time | ✅ | ✅ |
| Linaria | Build-time | ✅ | ✅ |
| CSS Modules | Build-time | ✅ | ✅ |

**Recommendation:** If you must use CSS-in-JS, prefer **zero-runtime** options (vanilla-extract, CSS Modules).

---

## styled-components

```jsx
import styled from 'styled-components';

const Button = styled.button`
  padding: 0.5rem 1rem;
  background: ${props => props.primary ? '#3b82f6' : '#e5e7eb'};
  color: ${props => props.primary ? 'white' : '#1f2937'};
  border: none;
  border-radius: 0.25rem;
  cursor: pointer;

  &:hover {
    opacity: 0.9;
  }
`;

// Usage
<Button primary>Primary</Button>
<Button>Secondary</Button>
```

---

## Emotion

```jsx
/** @jsxImportSource @emotion/react */
import { css } from '@emotion/react';
import styled from '@emotion/styled';

// Object syntax
const buttonStyles = css({
  padding: '0.5rem 1rem',
  borderRadius: '0.25rem',
});

// Template syntax
const Button = styled.button`
  padding: 0.5rem 1rem;
  background: ${props => props.primary ? '#3b82f6' : '#e5e7eb'};
`;
```

---

## vanilla-extract (Recommended)

Zero-runtime, type-safe CSS.

```typescript
// button.css.ts
import { style } from '@vanilla-extract/css';

export const button = style({
  padding: '0.5rem 1rem',
  borderRadius: '0.25rem',
  cursor: 'pointer',
  ':hover': {
    opacity: 0.9,
  },
});

export const primary = style({
  background: '#3b82f6',
  color: 'white',
});
```

```tsx
// Button.tsx
import { button, primary } from './button.css';

function Button({ isPrimary, children }) {
  return (
    <button className={`${button} ${isPrimary ? primary : ''}`}>
      {children}
    </button>
  );
}
```

---

## CSS Modules

Built-in scoping, zero runtime.

```css
/* Button.module.css */
.button {
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
}

.primary {
  background: #3b82f6;
  color: white;
}
```

```jsx
import styles from './Button.module.css';

function Button({ primary, children }) {
  return (
    <button className={`${styles.button} ${primary ? styles.primary : ''}`}>
      {children}
    </button>
  );
}
```

---

## Tradeoffs

| Aspect | CSS-in-JS | Vanilla CSS |
|--------|-----------|-------------|
| **Scoping** | Automatic | Manual (BEM) |
| **Dynamic styles** | Easy | CSS variables |
| **Bundle size** | Runtime overhead | None |
| **SSR** | Extra setup | Just works |
| **Debugging** | Generated classes | Readable classes |
| **Caching** | Per component | Separate file |
| **Learning curve** | Library-specific | Standard CSS |

---

## Performance Considerations

### Runtime CSS-in-JS (styled-components, Emotion)

- **Hydration mismatch risk** with SSR
- **Runtime parsing** of template literals
- **Style injection** on each render
- **Larger bundle** with library code

### Zero-Runtime (vanilla-extract, CSS Modules)

- **Build-time extraction** — no runtime cost
- **Standard CSS output** — browser-optimized
- **Better caching** — separate CSS files

---

## Migration Path

If moving away from CSS-in-JS:

1. **Audit dynamic styles** — most are actually static
2. **Extract to CSS variables** — for true dynamic values
3. **Convert component by component**
4. **Use CSS Modules** as intermediate step

```jsx
// Before (styled-components)
const Box = styled.div`
  padding: ${props => props.size === 'lg' ? '2rem' : '1rem'};
  background: ${props => props.theme.colors.primary};
`;

// After (CSS + variables)
.box { padding: var(--box-padding, 1rem); }
.box-lg { --box-padding: 2rem; }

// Or with CSS Modules
import styles from './Box.module.css';
<div className={`${styles.box} ${size === 'lg' ? styles.lg : ''}`} />
```

---

## Recommendation

```
Need CSS-in-JS?
├── No → Vanilla CSS or Tailwind
└── Yes
    └── Need dynamic styles?
        ├── Few → CSS variables + vanilla CSS
        └── Many → vanilla-extract or CSS Modules
```

**Avoid runtime CSS-in-JS** (styled-components, Emotion) for new projects.

---

## See Also

- `architecture.md` — CSS organization
- `tailwind.md` — Utility-first alternative
- `variables.md` — CSS custom properties for dynamic styles
