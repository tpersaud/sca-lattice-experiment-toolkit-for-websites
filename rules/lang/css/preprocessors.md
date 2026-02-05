# CSS Preprocessors

Sass, SCSS, and Less — when to use them (and when not to).

---

## Status: Largely Superseded

Modern CSS now includes most preprocessor features. **Prefer vanilla CSS** for new projects.

| Feature | Was Preprocessor-Only | Now Native CSS |
|---------|----------------------|----------------|
| Variables | `$color: red` | `var(--color)` ✅ |
| Nesting | `.a { .b {} }` | Native nesting ✅ |
| Math | `$x * 2` | `calc()`, `min()`, `max()` ✅ |
| Color functions | `darken()`, `lighten()` | `color-mix()`, `oklch()` ✅ |
| Imports | `@import` | `@import` / `@layer` ✅ |

---

## Still Preprocessor-Only

### Mixins

Reusable blocks of styles (no CSS equivalent).

```scss
@mixin button-variant($bg, $color) {
  background: $bg;
  color: $color;
  &:hover {
    background: darken($bg, 10%);
  }
}

.btn-primary { @include button-variant(blue, white); }
.btn-danger  { @include button-variant(red, white); }
```

### @extend

Inheritance (use sparingly — can bloat output).

```scss
%button-base {
  padding: 0.5rem 1rem;
  border-radius: 4px;
}

.btn-primary { @extend %button-base; }
.btn-secondary { @extend %button-base; }
```

### Custom Functions

```scss
@function rem($px) {
  @return calc($px / 16) * 1rem;
}

.element {
  font-size: rem(18);  // 1.125rem
}
```

### Partials System

Organized imports with `_partial.scss` convention.

```scss
// _variables.scss, _mixins.scss, _components.scss
@use 'variables';
@use 'mixins';
@use 'components';
```

---

## When to Use Preprocessors

### ✅ Use When

- **Legacy project** already uses Sass/Less
- **Complex theming** requiring mixins
- **Design system** with shared utilities
- **Team preference** with established tooling

### ❌ Avoid When

- **New project** — start with vanilla CSS
- **Simple styles** — preprocessor adds build complexity
- **Using Tailwind** — already handles utilities
- **Using CSS-in-JS** — different paradigm

---

## Sass vs SCSS vs Less

| Feature | Sass | SCSS | Less |
|---------|------|------|------|
| Syntax | Indented | CSS-like | CSS-like |
| Variables | `$var` | `$var` | `@var` |
| Mixins | `+mixin` | `@include` | `.mixin()` |
| Popularity | Low | High | Low |
| Recommendation | ❌ | ⚠️ | ❌ |

**If you must use a preprocessor, use SCSS** — most familiar syntax.

---

## Migration to Vanilla CSS

### Variables

```scss
// Before (SCSS)
$primary: #3490dc;
.button { background: $primary; }

// After (CSS)
:root { --primary: #3490dc; }
.button { background: var(--primary); }
```

### Nesting

```scss
// Before (SCSS)
.card {
  padding: 1rem;
  .title { font-weight: bold; }
  &:hover { box-shadow: 0 2px 4px; }
}

// After (CSS — native nesting)
.card {
  padding: 1rem;
  .title { font-weight: bold; }
  &:hover { box-shadow: 0 2px 4px; }
}
```

### Color Functions

```scss
// Before (SCSS)
$primary: #3490dc;
.button:hover { background: darken($primary, 10%); }

// After (CSS)
:root { --primary: #3490dc; }
.button:hover { 
  background: color-mix(in srgb, var(--primary), black 10%);
}
```

---

## Build Tools

If using preprocessors:

```bash
# Sass (Dart Sass recommended)
npm install -D sass

# In package.json
"scripts": {
  "build:css": "sass src/styles:dist/styles"
}
```

Modern bundlers (Vite, Webpack) handle Sass automatically.

---

## Recommendation

```
New project?
├── Yes → Vanilla CSS (+ Tailwind if needed)
└── No
    └── Has existing Sass?
        ├── Yes → Keep, migrate gradually
        └── No → Vanilla CSS
```

---

## See Also

- `variables.md` — CSS custom properties
- `architecture.md` — Organization patterns
- `tailwind.md` — Utility-first alternative
