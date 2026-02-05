# CSS Flexbox

One-dimensional layout for distributing space and aligning items.

---

## Core Concepts

Flexbox operates on two axes:

```
Main Axis (default: horizontal →)
┌─────────────────────────────────────┐
│ [Item 1] [Item 2] [Item 3]          │ ← Cross Axis
│                                     │   (default: vertical ↓)
└─────────────────────────────────────┘
```

---

## Container Properties

Apply to the **parent** element.

```css
.container {
  display: flex;  /* or inline-flex */
}
```

### flex-direction

```css
.container {
  flex-direction: row;            /* → default */
  flex-direction: row-reverse;    /* ← */
  flex-direction: column;         /* ↓ */
  flex-direction: column-reverse; /* ↑ */
}
```

### flex-wrap

```css
.container {
  flex-wrap: nowrap;       /* default — single line */
  flex-wrap: wrap;         /* wrap to new lines */
  flex-wrap: wrap-reverse; /* wrap upward */
}
```

### justify-content (Main Axis)

```css
.container {
  justify-content: flex-start;    /* ←←← pack start */
  justify-content: flex-end;      /* →→→ pack end */
  justify-content: center;        /* →←→ center */
  justify-content: space-between; /* ↔ ↔ edges flush */
  justify-content: space-around;  /* ↔↔↔ equal around */
  justify-content: space-evenly;  /* ↔↔↔ equal gaps */
}
```

### align-items (Cross Axis)

```css
.container {
  align-items: stretch;    /* default — fill height */
  align-items: flex-start; /* ↑ top */
  align-items: flex-end;   /* ↓ bottom */
  align-items: center;     /* ↕ center */
  align-items: baseline;   /* text baseline */
}
```

### gap

```css
.container {
  gap: 1rem;           /* row and column */
  gap: 1rem 2rem;      /* row column */
  row-gap: 1rem;
  column-gap: 2rem;
}
```

---

## Item Properties

Apply to **children** of the flex container.

### flex (Shorthand)

```css
.item {
  flex: 1;           /* grow: 1, shrink: 1, basis: 0% */
  flex: 0 1 auto;    /* default */
  flex: 1 1 200px;   /* grow, shrink, basis */
}
```

### flex-grow

How much item should grow relative to siblings.

```css
.item { flex-grow: 0; }  /* default — don't grow */
.item { flex-grow: 1; }  /* take available space */
.item { flex-grow: 2; }  /* take 2x share */
```

### flex-shrink

How much item should shrink relative to siblings.

```css
.item { flex-shrink: 1; }  /* default — can shrink */
.item { flex-shrink: 0; }  /* don't shrink */
```

### flex-basis

Initial size before growing/shrinking.

```css
.item { flex-basis: auto; }   /* default — use width/height */
.item { flex-basis: 0; }      /* ignore content size */
.item { flex-basis: 200px; }  /* start at 200px */
```

### align-self

Override container's align-items for one item.

```css
.item {
  align-self: auto;       /* inherit from container */
  align-self: flex-start;
  align-self: flex-end;
  align-self: center;
  align-self: stretch;
}
```

### order

Change visual order without changing DOM.

```css
.item { order: 0; }   /* default */
.item { order: -1; }  /* move earlier */
.item { order: 1; }   /* move later */
```

---

## Common Patterns

### Center Anything

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

### Navbar

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.navbar-links {
  display: flex;
  gap: 1rem;
}
```

### Card Row

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.card {
  flex: 1 1 300px;  /* grow, shrink, min 300px */
}
```

### Sticky Footer

```css
.page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.content {
  flex: 1;  /* grow to fill space */
}

.footer {
  flex-shrink: 0;
}
```

### Input with Button

```css
.input-group {
  display: flex;
}

.input-group input {
  flex: 1;  /* take remaining space */
}

.input-group button {
  flex-shrink: 0;  /* don't shrink */
}
```

---

## See Also

- `grid.md` — Two-dimensional layouts
- `layout-choice.md` — When to use Flexbox vs Grid
- `responsive.md` — Responsive patterns
