# CSS — Responsive Design

Media queries, container queries, and fluid design patterns.

---

## Applies When

- Building layouts that work across screen sizes
- Creating adaptive components
- Designing for mobile and desktop

---

## Mobile-First Approach

### Start with Mobile Styles

```css
/* Base: Mobile (default) */
.container {
  padding: 1rem;
}

/* Progressively enhance for larger screens */
@media (min-width: 640px) {
  .container {
    padding: 1.5rem;
  }
}

@media (min-width: 1024px) {
  .container {
    padding: 2rem;
    max-width: 1024px;
    margin-inline: auto;
  }
}
```

### Why Mobile-First?

- Mobile styles are simpler (good base)
- Progressive enhancement
- Smaller CSS for mobile devices
- Forces content prioritization

---

## Standard Breakpoints

```css
:root {
  --breakpoint-sm: 640px;   /* Mobile landscape */
  --breakpoint-md: 768px;   /* Tablet */
  --breakpoint-lg: 1024px;  /* Desktop */
  --breakpoint-xl: 1280px;  /* Large desktop */
  --breakpoint-2xl: 1536px; /* Extra large */
}
```

### Usage

```css
/* Mobile: < 640px (no query needed) */
.grid { grid-template-columns: 1fr; }

/* Tablet: ≥ 768px */
@media (min-width: 768px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* Desktop: ≥ 1024px */
@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
}
```

---

## Container Queries

### Component-Level Responsiveness

```css
/* Define container */
.card-container {
  container-type: inline-size;
  container-name: card;
}

/* Base card styles */
.card {
  display: flex;
  flex-direction: column;
}

/* Responsive to container, not viewport */
@container card (min-width: 400px) {
  .card {
    flex-direction: row;
  }
}
```

### When to Use

| Query Type | Use For |
|------------|---------|
| Media queries | Page-level layout changes |
| Container queries | Component-level responsiveness |

---

## Fluid Layouts

### Fluid Grid with auto-fit

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
  gap: 1.5rem;
}
```

### Fluid Typography

```css
:root {
  --font-size-sm: clamp(0.875rem, 0.8rem + 0.25vw, 1rem);
  --font-size-base: clamp(1rem, 0.9rem + 0.5vw, 1.125rem);
  --font-size-lg: clamp(1.125rem, 1rem + 0.75vw, 1.5rem);
  --font-size-xl: clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem);
  --font-size-2xl: clamp(2rem, 1.5rem + 2.5vw, 4rem);
}
```

### Fluid Spacing

```css
:root {
  --spacing-sm: clamp(0.5rem, 0.4rem + 0.5vw, 0.75rem);
  --spacing-md: clamp(1rem, 0.8rem + 1vw, 1.5rem);
  --spacing-lg: clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem);
  --spacing-xl: clamp(2rem, 1.5rem + 2.5vw, 4rem);
}
```

---

## Safe Viewport Units

### Avoid `vh` on Mobile

```css
/* ❌ 100vh doesn't account for mobile browser UI */
.hero {
  height: 100vh;
}

/* ✅ Use dynamic viewport units */
.hero {
  height: 100dvh;
}

/* ✅ With fallback */
.hero {
  height: 100vh;
  height: 100dvh;
}
```

### Viewport Unit Types

| Unit | Meaning |
|------|---------|
| `svh` | Small viewport (browser UI visible) |
| `lvh` | Large viewport (browser UI hidden) |
| `dvh` | Dynamic viewport (adjusts with UI) |

---

## Touch Targets

### WCAG 2.2 Minimum

```css
button,
a,
input,
select,
[role="button"] {
  min-height: 44px;
  min-width: 44px;
}
```

### Spacing Between Targets

```css
.button-group {
  display: flex;
  gap: 8px; /* Minimum spacing */
}
```

---

## Common Patterns

### Responsive Navigation

```css
/* Mobile: Hamburger menu */
.nav__menu {
  display: none;
}

.nav__toggle {
  display: block;
}

/* Desktop: Horizontal menu */
@media (min-width: 768px) {
  .nav__menu {
    display: flex;
    gap: 1rem;
  }
  
  .nav__toggle {
    display: none;
  }
}
```

### Responsive Images

```css
img {
  max-width: 100%;
  height: auto;
}

/* Art direction with picture */
.hero-image {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

---

## Checklist

- [ ] Mobile-first (min-width queries)
- [ ] Standard breakpoints
- [ ] Fluid typography with clamp()
- [ ] Touch targets minimum 44x44px
- [ ] Safe viewport units (dvh/svh)
- [ ] Container queries for reusable components

---

## See Also

- `architecture.md` — CSS organization
- `variables.md` — Custom properties for responsive values
- `../../discipline/web-ui/css.md` — Browser-specific rules
