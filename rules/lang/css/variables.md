# CSS — Custom Properties

CSS variables, theming, and design tokens.

---

## Applies When

- Creating consistent design systems
- Implementing theming (light/dark mode)
- Reducing repetition in stylesheets

---

## Basic Syntax

### Declaring Variables

```css
:root {
  --color-primary: #3b82f6;
  --color-secondary: #64748b;
  --spacing-unit: 8px;
}
```

### Using Variables

```css
.button {
  background-color: var(--color-primary);
  padding: calc(var(--spacing-unit) * 2);
}
```

### Fallback Values

```css
.button {
  /* Use fallback if variable undefined */
  color: var(--button-text, white);
}
```

---

## Design Tokens

### Color Tokens

```css
:root {
  /* Primitives (raw values) */
  --blue-500: #3b82f6;
  --blue-600: #2563eb;
  --gray-100: #f3f4f6;
  --gray-900: #111827;
  
  /* Semantic tokens (usage-based) */
  --color-primary: var(--blue-500);
  --color-primary-hover: var(--blue-600);
  --color-background: var(--gray-100);
  --color-text: var(--gray-900);
  
  /* Component tokens */
  --button-bg: var(--color-primary);
  --button-bg-hover: var(--color-primary-hover);
}
```

### Spacing Scale

```css
:root {
  --spacing-0: 0;
  --spacing-1: 0.25rem;  /* 4px */
  --spacing-2: 0.5rem;   /* 8px */
  --spacing-3: 0.75rem;  /* 12px */
  --spacing-4: 1rem;     /* 16px */
  --spacing-6: 1.5rem;   /* 24px */
  --spacing-8: 2rem;     /* 32px */
  --spacing-12: 3rem;    /* 48px */
  --spacing-16: 4rem;    /* 64px */
}
```

### Typography Scale

```css
:root {
  /* Font families */
  --font-sans: system-ui, -apple-system, sans-serif;
  --font-mono: ui-monospace, 'Fira Code', monospace;
  
  /* Font sizes */
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 1.875rem;
  
  /* Font weights */
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
  
  /* Line heights */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;
}
```

---

## Theming

### Light/Dark Mode

```css
:root {
  /* Light theme (default) */
  --color-bg: #ffffff;
  --color-text: #111827;
  --color-border: #e5e7eb;
}

@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #111827;
    --color-text: #f9fafb;
    --color-border: #374151;
  }
}
```

### Theme Classes

```css
:root,
.theme-light {
  --color-bg: #ffffff;
  --color-text: #111827;
}

.theme-dark {
  --color-bg: #111827;
  --color-text: #f9fafb;
}
```

### JavaScript Theme Toggle

```javascript
function setTheme(theme) {
  document.documentElement.className = `theme-${theme}`;
  localStorage.setItem('theme', theme);
}

// Respect system preference initially
const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
const saved = localStorage.getItem('theme');
setTheme(saved || (prefersDark ? 'dark' : 'light'));
```

---

## Scoped Variables

### Component-Level Variables

```css
.card {
  --card-padding: var(--spacing-4);
  --card-radius: 8px;
  --card-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  
  padding: var(--card-padding);
  border-radius: var(--card-radius);
  box-shadow: var(--card-shadow);
}

.card--compact {
  --card-padding: var(--spacing-2);
}
```

### Inheritance

```css
.sidebar {
  --link-color: var(--color-primary);
}

.sidebar a {
  color: var(--link-color); /* Inherits from .sidebar */
}
```

---

## Calculations

### Using calc()

```css
.container {
  padding: calc(var(--spacing-unit) * 2);
  max-width: calc(100% - var(--spacing-8));
}
```

### Responsive with clamp()

```css
:root {
  --font-size-heading: clamp(1.5rem, 1rem + 2vw, 3rem);
  --spacing-section: clamp(2rem, 5vw, 6rem);
}
```

---

## Animation Variables

```css
:root {
  --transition-fast: 150ms ease;
  --transition-normal: 300ms ease;
  --transition-slow: 500ms ease;
  
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
}

.button {
  transition: background-color var(--transition-fast),
              transform var(--transition-fast);
}
```

---

## Best Practices

### Naming Convention

```css
/* ✅ Consistent naming */
--color-primary
--color-primary-hover
--color-primary-active

--spacing-sm
--spacing-md
--spacing-lg

/* ❌ Inconsistent */
--primary
--hoverColor
--space_large
```

### Don't Overuse

```css
/* ❌ Too granular */
--card-title-margin-bottom: 8px;

/* ✅ Use spacing scale */
.card__title {
  margin-bottom: var(--spacing-2);
}
```

---

## Checklist

- [ ] Primitives defined (colors, spacing, typography)
- [ ] Semantic tokens map to primitives
- [ ] Dark mode uses same variable names
- [ ] Component variables scoped appropriately
- [ ] Consistent naming convention
- [ ] No magic numbers (use variables)

---

## See Also

- `architecture.md` — File organization
- `responsive.md` — Fluid variables with clamp()
- `../../discipline/web-ui/css.md` — Browser-specific rules
