# Responsive Breakpoints Rules (2026 Standards)

## Standard Breakpoints

```css
:root {
  --breakpoint-sm: 640px; /* Mobile landscape */
  --breakpoint-md: 768px; /* Tablet */
  --breakpoint-lg: 1024px; /* Desktop */
  --breakpoint-xl: 1280px; /* Large desktop */
  --breakpoint-2xl: 1536px; /* Extra large */
}
```

### Mobile-First Media Queries

```css
/* Base: Mobile (< 640px) */
.container {
  padding: 1rem;
}

/* Small: Mobile landscape (≥ 640px) */
@media (min-width: 640px) {
  .container {
    padding: 1.5rem;
  }
}

/* Medium: Tablet (≥ 768px) */
@media (min-width: 768px) {
  .container {
    padding: 2rem;
  }
}

/* Large: Desktop (≥ 1024px) */
@media (min-width: 1024px) {
  .container {
    max-width: 1024px;
    margin-inline: auto;
  }
}

/* Extra Large (≥ 1280px) */
@media (min-width: 1280px) {
  .container {
    max-width: 1200px;
  }
}
```

---

## Container Queries (2026 Standard)

### Component-Based Responsiveness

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
  .card {
    flex-direction: row;
  }
}

@container card (min-width: 600px) {
  .card__title {
    font-size: 1.5rem;
  }
}
```

### When to Use

| Query Type        | Use Case                       |
| ----------------- | ------------------------------ |
| Media queries     | Page-level layout changes      |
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
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (min-width: 1280px) {
  .grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

---

## Typography Scaling

### Fluid Typography with clamp()

```css
:root {
  --font-size-sm: clamp(0.875rem, 0.8rem + 0.25vw, 1rem);
  --font-size-base: clamp(1rem, 0.9rem + 0.5vw, 1.125rem);
  --font-size-lg: clamp(1.125rem, 1rem + 0.75vw, 1.5rem);
  --font-size-xl: clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem);
  --font-size-2xl: clamp(2rem, 1.5rem + 2.5vw, 4rem);
}

h1 {
  font-size: var(--font-size-2xl);
}

h2 {
  font-size: var(--font-size-xl);
}

body {
  font-size: var(--font-size-base);
}
```

---

## Spacing Scaling

### Fluid Spacing

```css
:root {
  --spacing-sm: clamp(0.5rem, 0.4rem + 0.5vw, 0.75rem);
  --spacing-md: clamp(1rem, 0.8rem + 1vw, 1.5rem);
  --spacing-lg: clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem);
  --spacing-xl: clamp(2rem, 1.5rem + 2.5vw, 4rem);
}

section {
  padding-block: var(--spacing-xl);
}
```

---

## Touch Targets

### Minimum Sizes (WCAG 2.2)

```css
button,
a,
input,
select {
  min-height: 44px;
  min-width: 44px;
}

/* 24px minimum with 8px spacing alternative */
.small-button {
  min-height: 24px;
  min-width: 24px;
  margin: 8px; /* Ensures combined target area */
}
```

---

## Viewport Units

### Safe Viewport Units (Mobile Address Bar)

```css
/* ❌ Avoid: vh doesn't account for mobile browser UI */
.hero {
  height: 100vh;
}

/* ✅ Use: svh/lvh/dvh (2022+ standard) */
.hero {
  height: 100svh; /* Small viewport (address bar visible) */
}

.hero {
  height: 100dvh; /* Dynamic (responds to address bar) */
}

/* Fallback for older browsers */
.hero {
  height: 100vh;
  height: 100dvh;
}
```

### Viewport Unit Definitions

| Unit  | Meaning                                    |
| ----- | ------------------------------------------ |
| `svh` | Small viewport height (browser UI visible) |
| `lvh` | Large viewport height (browser UI hidden)  |
| `dvh` | Dynamic viewport height (changes with UI)  |

---

## Navigation Patterns

### Mobile Menu

```css
.nav {
  display: none;
}

.nav--open {
  display: flex;
  flex-direction: column;
  position: fixed;
  inset: 0;
  background: var(--bg-body);
  padding: 2rem;
}

@media (min-width: 768px) {
  .nav {
    display: flex;
    position: static;
    background: transparent;
    padding: 0;
  }

  .nav-toggle {
    display: none;
  }
}
```

---

## Images

### Responsive Images

```html
<img
  src="image-800.webp"
  srcset="image-400.webp 400w, image-800.webp 800w, image-1200.webp 1200w"
  sizes="
    (max-width: 640px) 100vw,
    (max-width: 1024px) 50vw,
    33vw
  "
  alt="Description"
/>
```

---

## Testing

### Device Widths to Test

| Device            | Width  |
| ----------------- | ------ |
| iPhone SE         | 375px  |
| iPhone 14         | 390px  |
| iPhone 14 Pro Max | 430px  |
| iPad Mini         | 768px  |
| iPad Pro          | 1024px |
| Laptop            | 1366px |
| Desktop           | 1920px |

### DevTools Testing

1. Chrome DevTools → Toggle device toolbar
2. Test at each breakpoint boundary
3. Test portrait AND landscape
4. Test with zoom (200%)

---

## Checklist

- [ ] Mobile-first CSS (min-width queries)
- [ ] Touch targets minimum 44x44px
- [ ] Fluid typography with clamp()
- [ ] Grid uses auto-fit/auto-fill for flexibility
- [ ] Container queries for component responsiveness
- [ ] Safe viewport units (dvh/svh) for full-height
- [ ] Tested on actual devices or accurate emulators
- [ ] Tested at 200% zoom
