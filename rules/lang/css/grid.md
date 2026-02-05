# CSS Grid

Two-dimensional layout for complex page structures.

---

## Core Concepts

Grid operates on rows AND columns simultaneously:

```
       col 1    col 2    col 3
      ┌────────┬────────┬────────┐
row 1 │        │        │        │
      ├────────┼────────┼────────┤
row 2 │        │        │        │
      ├────────┼────────┼────────┤
row 3 │        │        │        │
      └────────┴────────┴────────┘
```

---

## Container Properties

```css
.container {
  display: grid;  /* or inline-grid */
}
```

### Defining Tracks

```css
.container {
  /* Fixed columns */
  grid-template-columns: 200px 1fr 200px;
  
  /* Flexible columns */
  grid-template-columns: 1fr 2fr 1fr;
  
  /* Repeat */
  grid-template-columns: repeat(3, 1fr);
  
  /* Auto-fit responsive */
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  
  /* Rows */
  grid-template-rows: 100px auto 100px;
}
```

### fr Unit

Fractional unit — distributes available space.

```css
.container {
  grid-template-columns: 1fr 2fr 1fr;
  /* 25% | 50% | 25% of available space */
}
```

### minmax()

Set minimum and maximum track sizes.

```css
.container {
  grid-template-columns: minmax(200px, 1fr) 2fr;
  /* First column: at least 200px, up to 1fr */
}
```

### auto-fit vs auto-fill

```css
/* auto-fit: collapse empty tracks */
grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));

/* auto-fill: keep empty tracks */
grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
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

## Grid Areas

Name regions for semantic placement.

```css
.container {
  grid-template-areas:
    "header header header"
    "sidebar main aside"
    "footer footer footer";
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main; }
.aside   { grid-area: aside; }
.footer  { grid-area: footer; }
```

---

## Item Placement

### Line-Based

```css
.item {
  grid-column: 1 / 3;     /* start / end lines */
  grid-row: 2 / 4;
  
  /* Shorthand */
  grid-column: 1 / span 2; /* start, span 2 columns */
  grid-row: 2 / -1;        /* to last line */
}
```

### Named Areas

```css
.item {
  grid-area: main;  /* place in named area */
}
```

---

## Alignment

### Container Level

```css
.container {
  /* Align all items within their cells */
  justify-items: start | end | center | stretch;
  align-items: start | end | center | stretch;
  
  /* Align entire grid within container */
  justify-content: start | end | center | space-between | space-around;
  align-content: start | end | center | space-between | space-around;
}
```

### Item Level

```css
.item {
  justify-self: start | end | center | stretch;
  align-self: start | end | center | stretch;
}
```

---

## Common Patterns

### Holy Grail Layout

```css
.page {
  display: grid;
  grid-template-areas:
    "header header header"
    "nav    main   aside"
    "footer footer footer";
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}
```

### Responsive Card Grid

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
}
```

### Dashboard

```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: auto auto 1fr;
  gap: 1rem;
}

.widget-large {
  grid-column: span 2;
  grid-row: span 2;
}

.widget-wide {
  grid-column: span 2;
}
```

### Image Gallery

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  grid-auto-rows: 200px;
  gap: 0.5rem;
}

.gallery-item.featured {
  grid-column: span 2;
  grid-row: span 2;
}
```

### Sidebar Layout

```css
.layout {
  display: grid;
  grid-template-columns: minmax(200px, 25%) 1fr;
  gap: 2rem;
}

@media (max-width: 768px) {
  .layout {
    grid-template-columns: 1fr;
  }
}
```

---

## Subgrid

Inherit parent grid tracks (limited support).

```css
.parent {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

.child {
  grid-column: span 3;
  display: grid;
  grid-template-columns: subgrid;
}
```

---

## See Also

- `flexbox.md` — One-dimensional layouts
- `layout-choice.md` — When to use Grid vs Flexbox
- `responsive.md` — Responsive patterns
