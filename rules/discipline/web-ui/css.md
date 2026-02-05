# CSS Rules

Architecture (BEM), responsive design, and custom properties for web UI.

---

## Applies When

- Styling browser-based interfaces
- Building responsive layouts
- Creating component styles

## Ignore When

- CSS-in-JS with different conventions (document exceptions)
- Utility-first frameworks (Tailwind) — different paradigm

---

## Architecture: Flat BEM Only

No native CSS nesting. Write explicit selectors.

```css
.block {}
.block__element {}
.block--modifier {}
```

### Why Flat?

- Safari 16.4+ partial support for native nesting
- Explicit selectors are easier to search/grep
- No specificity surprises

---

## Minimal Reset

```css
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

---

## State Classes First

Define all visual states before implementation:

```css
.component--idle {}
.component--active {}
.component--loading {}
.component--error {}
.component--success {}
```

---

## No Override Sections

If you need to override, refactor the original. No `!important`.

---

## Variables for Repetition

```css
:root {
  --color-primary: #3b82f6;
  --color-error: #dc2626;
  --color-success: #10b981;
  
  --spacing-sm: clamp(0.5rem, 0.4rem + 0.5vw, 0.75rem);
  --spacing-md: clamp(1rem, 0.8rem + 1vw, 1.5rem);
  --spacing-lg: clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem);
  
  --transition-fast: 150ms ease;
}
```

---

## Standard Breakpoints

```css
:root {
  --breakpoint-sm: 640px;   /* Mobile landscape */
  --breakpoint-md: 768px;   /* Tablet */
  --breakpoint-lg: 1024px;  /* Desktop */
  --breakpoint-xl: 1280px;  /* Large desktop */
}
```

### Mobile-First Media Queries

```css
/* Base: Mobile (< 640px) */
.container { padding: 1rem; }

/* Small: Mobile landscape (≥ 640px) */
@media (min-width: 640px) {
  .container { padding: 1.5rem; }
}

/* Medium: Tablet (≥ 768px) */
@media (min-width: 768px) {
  .container { padding: 2rem; }
}

/* Large: Desktop (≥ 1024px) */
@media (min-width: 1024px) {
  .container {
    max-width: 1024px;
    margin-inline: auto;
  }
}
```

---

## Container Queries (2026 Standard)

```css
.card-container {
  container-type: inline-size;
  container-name: card;
}

.card {
  display: flex;
  flex-direction: column;
}

@container card (min-width: 400px) {
  .card { flex-direction: row; }
}
```

| Query Type | Use Case |
|------------|----------|
| Media queries | Page-level layout changes |
| Container queries | Component-level responsiveness |

---

## Grid Layouts

### Fluid Grid

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
  gap: 1.5rem;
}
```

### Fixed Column Counts by Breakpoint

```css
.grid {
  display: grid;
  gap: 1rem;
  grid-template-columns: 1fr;
}

@media (min-width: 640px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
}
```

---

## Fluid Typography

```css
:root {
  --font-size-sm: clamp(0.875rem, 0.8rem + 0.25vw, 1rem);
  --font-size-base: clamp(1rem, 0.9rem + 0.5vw, 1.125rem);
  --font-size-lg: clamp(1.125rem, 1rem + 0.75vw, 1.5rem);
  --font-size-xl: clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem);
  --font-size-2xl: clamp(2rem, 1.5rem + 2.5vw, 4rem);
}

h1 { font-size: var(--font-size-2xl); }
h2 { font-size: var(--font-size-xl); }
body { font-size: var(--font-size-base); }
```

---

## Touch Targets (WCAG 2.2)

```css
button,
a,
input,
select {
  min-height: 44px;
  min-width: 44px;
}
```

---

## Safe Viewport Units

```css
/* ❌ Avoid: vh doesn't account for mobile browser UI */
.hero { height: 100vh; }

/* ✅ Use: svh/lvh/dvh */
.hero { height: 100dvh; }

/* Fallback for older browsers */
.hero {
  height: 100vh;
  height: 100dvh;
}
```

| Unit | Meaning |
|------|---------|
| `svh` | Small viewport height (browser UI visible) |
| `lvh` | Large viewport height (browser UI hidden) |
| `dvh` | Dynamic viewport height (changes with UI) |

---

## Form Styling

```css
.form-error {
  color: var(--color-error);
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

.input--invalid {
  border-color: var(--color-error);
  box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.2);
}

.input--valid {
  border-color: var(--color-success);
}
```

---

## Checklist

- [ ] Mobile-first CSS (min-width queries)
- [ ] Flat BEM selectors (no nesting)
- [ ] Touch targets minimum 44x44px
- [ ] Fluid typography with clamp()
- [ ] Grid uses auto-fit/auto-fill for flexibility
- [ ] Safe viewport units (dvh/svh) for full-height
- [ ] No `!important`
- [ ] Variables for repeated values

---

## Depends On

- `../../general/core/00-precedence.md` — Override rules

## See Also

- `html.md` — Document structure
- `accessibility.md` — Focus styles, contrast
