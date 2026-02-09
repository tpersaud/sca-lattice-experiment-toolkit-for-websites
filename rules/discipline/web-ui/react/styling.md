# React — Styling

CSS Modules, Tailwind CSS, CSS-in-JS, and comparison matrix.

→ `cs/paradigms/declarative.md`

---

## Styling Approaches Overview

| Approach | Scoping | Runtime Cost | SSR | TypeScript | Bundle Impact |
|----------|---------|-------------|-----|------------|---------------|
| **CSS Modules** | File-scoped | None | ✅ | Partial (typed-css-modules) | Separate CSS files |
| **Tailwind CSS** | Utility classes | None | ✅ | N/A | Purged CSS (small) |
| **styled-components** | Component-scoped | Runtime (~12kb) | ✅ (with SSR setup) | ✅ | JS bundle |
| **Emotion** | Component-scoped | Runtime (~7kb) | ✅ (with SSR setup) | ✅ | JS bundle |
| **vanilla-extract** | File-scoped | None (build-time) | ✅ | ✅ (native) | Separate CSS files |
| **Global CSS/SCSS** | Global (BEM for scoping) | None | ✅ | No | Separate CSS files |

---

## CSS Modules

Locally scoped CSS by default. Class names are transformed to unique identifiers at build time.

### Setup

Works out of the box with Vite. Files must use `.module.css` or `.module.scss` extension.

### Usage

```css
/* UserCard.module.css */
.card {
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 16px;
}

.card__title {
  font-size: 1.25rem;
  font-weight: 600;
}

.card--active {
  border-color: #3b82f6;
}
```

```tsx
import styles from './UserCard.module.css';

function UserCard({ name, isActive }: UserCardProps) {
  return (
    <div className={`${styles.card} ${isActive ? styles['card--active'] : ''}`}>
      <h3 className={styles.card__title}>{name}</h3>
    </div>
  );
}
```

### With clsx (Conditional Classes)

```tsx
import clsx from 'clsx';
import styles from './Button.module.css';

function Button({ variant, size, disabled, children }: ButtonProps) {
  return (
    <button
      className={clsx(
        styles.button,
        styles[`button--${variant}`],
        styles[`button--${size}`],
        { [styles['button--disabled']]: disabled },
      )}
      disabled={disabled}
    >
      {children}
    </button>
  );
}
```

### Composition

```css
/* shared.module.css */
.flexCenter {
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Card.module.css */
.card {
  composes: flexCenter from './shared.module.css';
  padding: 16px;
}
```

### When to Use CSS Modules

- Default choice for most React projects
- Works with BEM naming (see `discipline/web-ui/css.md`)
- Zero runtime cost
- Good IDE support with typed-css-modules

---

## Tailwind CSS

Utility-first CSS framework. Style directly in JSX with utility classes.

### Setup

```bash
npm install -D tailwindcss @tailwindcss/vite
```

```typescript
// vite.config.ts
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

```css
/* src/index.css */
@import "tailwindcss";
```

### Usage

```tsx
function UserCard({ name, email, isActive }: UserCardProps) {
  return (
    <div className={`rounded-lg border p-4 ${isActive ? 'border-blue-500' : 'border-gray-200'}`}>
      <h3 className="text-lg font-semibold text-gray-900">{name}</h3>
      <p className="mt-1 text-sm text-gray-500">{email}</p>
    </div>
  );
}
```

### With clsx/cn

```tsx
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

// Utility to merge Tailwind classes safely
function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

function Button({ variant, size, className, children }: ButtonProps) {
  return (
    <button
      className={cn(
        'rounded font-medium transition-colors',
        variant === 'primary' && 'bg-blue-600 text-white hover:bg-blue-700',
        variant === 'secondary' && 'bg-gray-200 text-gray-800 hover:bg-gray-300',
        size === 'sm' && 'px-3 py-1.5 text-sm',
        size === 'lg' && 'px-6 py-3 text-lg',
        className, // Allow overrides
      )}
    >
      {children}
    </button>
  );
}
```

### Design Tokens with Tailwind

```typescript
// tailwind.config.ts
export default {
  theme: {
    extend: {
      colors: {
        brand: {
          50: '#eff6ff',
          500: '#3b82f6',
          900: '#1e3a8a',
        },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
      spacing: {
        '18': '4.5rem',
      },
    },
  },
};
```

### When to Use Tailwind

- Rapid prototyping and MVPs
- Design-system-heavy projects (with config tokens)
- Teams that want co-located styles without CSS-in-JS runtime
- Component libraries (with `cn` utility for overrides)

---

## styled-components / Emotion

CSS-in-JS libraries. Write CSS inside JavaScript with template literals or object syntax.

### styled-components

```tsx
import styled from 'styled-components';

const Card = styled.div<{ $active?: boolean }>`
  border: 1px solid ${({ $active }) => ($active ? '#3b82f6' : '#e2e8f0')};
  border-radius: 8px;
  padding: 16px;
  transition: border-color 0.2s;
`;

const Title = styled.h3`
  font-size: 1.25rem;
  font-weight: 600;
  color: ${({ theme }) => theme.colors.text};
`;

function UserCard({ name, isActive }: UserCardProps) {
  return (
    <Card $active={isActive}>
      <Title>{name}</Title>
    </Card>
  );
}
```

### Theming

```tsx
import { ThemeProvider } from 'styled-components';

const theme = {
  colors: {
    primary: '#3b82f6',
    text: '#1f2937',
    background: '#ffffff',
  },
  spacing: {
    sm: '8px',
    md: '16px',
    lg: '24px',
  },
};

function App() {
  return (
    <ThemeProvider theme={theme}>
      <Router />
    </ThemeProvider>
  );
}

// Access in components
const Button = styled.button`
  background: ${({ theme }) => theme.colors.primary};
  padding: ${({ theme }) => theme.spacing.md};
`;
```

### Emotion (Lighter Alternative)

```tsx
/** @jsxImportSource @emotion/react */
import { css } from '@emotion/react';
import styled from '@emotion/styled';

// Object syntax
const cardStyle = css({
  borderRadius: '8px',
  padding: '16px',
  border: '1px solid #e2e8f0',
});

// Template literal syntax
const titleStyle = css`
  font-size: 1.25rem;
  font-weight: 600;
`;

// Or with styled API (same as styled-components)
const Card = styled.div`
  border-radius: 8px;
  padding: 16px;
`;
```

### When to Use CSS-in-JS

- Dynamic styles based on props/state
- Strong theming requirements
- Component libraries distributed as packages
- **Avoid** if bundle size or runtime performance is critical

---

## vanilla-extract

Zero-runtime CSS-in-JS. Styles written in TypeScript, compiled to static CSS at build time.

```typescript
// UserCard.css.ts
import { style } from '@vanilla-extract/css';

export const card = style({
  borderRadius: '8px',
  padding: '16px',
  border: '1px solid #e2e8f0',
});

export const title = style({
  fontSize: '1.25rem',
  fontWeight: 600,
});
```

```tsx
import * as styles from './UserCard.css';

function UserCard({ name }: UserCardProps) {
  return (
    <div className={styles.card}>
      <h3 className={styles.title}>{name}</h3>
    </div>
  );
}
```

### When to Use vanilla-extract

- Want CSS-in-JS developer experience with zero runtime
- TypeScript-first projects (full type safety for styles)
- Performance-critical applications
- Design system tokens via `createTheme`

---

## Global Styles and Resets

Regardless of approach, set up a CSS reset and global styles:

```css
/* src/styles/global.css */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  font-family: system-ui, -apple-system, sans-serif;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

img,
picture,
video,
canvas,
svg {
  display: block;
  max-width: 100%;
}

input,
button,
textarea,
select {
  font: inherit;
}
```

---

## Decision Matrix

| Question | Recommendation |
|----------|---------------|
| Default for new project? | **CSS Modules** (zero config, zero runtime) |
| Rapid prototyping / design system? | **Tailwind CSS** |
| Complex dynamic styles / theming? | **styled-components** or **Emotion** |
| TypeScript-first, zero runtime? | **vanilla-extract** |
| Existing SCSS codebase? | **CSS Modules with SCSS** |
| SSR-critical? | **CSS Modules** or **Tailwind** (no runtime) |
| Component library (npm package)? | **vanilla-extract** or **Tailwind** |

---

## Checklist

- [ ] One primary styling approach chosen per project
- [ ] CSS reset / normalize applied
- [ ] Design tokens defined (colors, spacing, fonts)
- [ ] Responsive styles (mobile-first)
- [ ] Dark mode support (if required)
- [ ] No inline styles for reusable patterns
- [ ] Bundle impact measured for CSS-in-JS choices
- [ ] BEM naming if using CSS Modules (see `discipline/web-ui/css.md`)

---

## See Also

- `best-practices.md` — Component co-location (styles next to components)
- `performance.md` — Bundle impact of styling approaches
- `../../discipline/web-ui/css.md` — BEM methodology, CSS architecture
- `../../cs/paradigms/declarative.md` — Declarative styling patterns
