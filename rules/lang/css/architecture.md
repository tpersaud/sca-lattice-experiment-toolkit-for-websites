# CSS — Architecture

BEM methodology, naming conventions, and file organization.

---

## Applies When

- Writing stylesheets for any project
- Organizing CSS at scale
- Creating maintainable component styles

---

## BEM Methodology

### Block Element Modifier

```
.block {}
.block__element {}
.block--modifier {}
```

### Examples

```css
/* Block: standalone component */
.card {}

/* Element: part of block */
.card__header {}
.card__body {}
.card__footer {}

/* Modifier: variation of block or element */
.card--featured {}
.card__header--large {}
```

### HTML Usage

```html
<article class="card card--featured">
  <header class="card__header">
    <h2 class="card__title">Title</h2>
  </header>
  <div class="card__body">Content</div>
  <footer class="card__footer">
    <button class="card__button card__button--primary">Action</button>
  </footer>
</article>
```

---

## Flat Selectors Only

### No Native CSS Nesting

```css
/* ❌ Avoid: Native nesting (Safari 16.4+ only) */
.card {
  & .card__header { }
}

/* ✅ Use: Flat selectors */
.card {}
.card__header {}
```

### Why Flat?

- Better browser support
- Easier to search/grep
- No specificity surprises
- Explicit relationships

---

## Naming Conventions

### Component Names

```css
/* ✅ Lowercase, hyphenated */
.user-profile {}
.navigation-menu {}
.search-form {}

/* ❌ Avoid */
.userProfile {}    /* camelCase */
.UserProfile {}    /* PascalCase */
.user_profile {}   /* snake_case */
```

### State Classes

```css
/* ✅ is-* or has-* prefix for states */
.is-active {}
.is-disabled {}
.is-loading {}
.has-error {}
.has-children {}

/* ❌ Avoid generic names */
.active {}
.disabled {}
```

### Utility Classes (Sparingly)

```css
/* ✅ u-* prefix for utilities */
.u-hidden {}
.u-text-center {}
.u-margin-top-lg {}
```

---

## File Organization

### By Component

```
src/css/
├── base/
│   ├── reset.css
│   ├── typography.css
│   └── variables.css
├── components/
│   ├── button.css
│   ├── card.css
│   ├── form.css
│   └── modal.css
├── layouts/
│   ├── header.css
│   ├── footer.css
│   └── sidebar.css
├── utilities/
│   └── helpers.css
└── main.css          ← Imports all
```

### Main Entry Point

```css
/* main.css */
@import './base/reset.css';
@import './base/variables.css';
@import './base/typography.css';

@import './components/button.css';
@import './components/card.css';
/* ... */

@import './utilities/helpers.css';
```

---

## Specificity Rules

### Keep Specificity Low

```css
/* ✅ Low specificity (0-1-0) */
.button {}

/* ⚠️ Higher specificity (0-2-0) */
.form .button {}

/* ❌ Avoid: Very high specificity */
#header .nav .button {}
```

### Never Use `!important`

If you need `!important`, refactor the source instead.

```css
/* ❌ Never */
.button {
  color: blue !important;
}

/* ✅ Fix the original rule */
.button--primary {
  color: blue;
}
```

---

## Component Isolation

### Scope Styles to Component

```css
/* ✅ Scoped to component */
.modal {}
.modal__overlay {}
.modal__content {}
.modal__close {}

/* ❌ Global styles that might conflict */
.overlay {}
.content {}
.close {}
```

### Avoid Element Selectors

```css
/* ❌ Affects all buttons in component */
.card button {}

/* ✅ Explicit class */
.card__button {}
```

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

html {
  -webkit-text-size-adjust: 100%;
}

body {
  min-height: 100vh;
  line-height: 1.5;
}

img, picture, video, canvas, svg {
  display: block;
  max-width: 100%;
}

button, input, select, textarea {
  font: inherit;
}
```

---

## Checklist

- [ ] Using flat BEM selectors
- [ ] No native CSS nesting
- [ ] State classes use `is-*` or `has-*` prefix
- [ ] Files organized by component
- [ ] No `!important`
- [ ] Low specificity throughout

---

## See Also

- `responsive.md` — Media queries and breakpoints
- `variables.md` — Custom properties
- `../../discipline/web-ui/css.md` — Browser-specific CSS rules
