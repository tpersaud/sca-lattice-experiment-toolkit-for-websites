# Grid vs Flexbox: When to Use Each

Decision guide for choosing the right layout system.

---

## Quick Decision

```
Need 2D control (rows AND columns)?
├── Yes → Grid
└── No
    └── Content should dictate size?
        ├── Yes → Flexbox
        └── No (structure dictates) → Grid
```

---

## Comparison Table

| Scenario | Use Grid | Use Flexbox |
|----------|----------|-------------|
| Page layout | ✅ | |
| Card grid with equal heights | ✅ | |
| Dashboard with widgets | ✅ | |
| Image gallery | ✅ | |
| Navbar | | ✅ |
| Centering content | | ✅ |
| Card row (wrapping) | Either | ✅ |
| Form layout | ✅ | |
| Button group | | ✅ |
| Media object | | ✅ |
| Sidebar layout | ✅ | |
| Stack (vertical list) | | ✅ |

---

## Use Grid When

### 1. Two-Dimensional Layout

You need to control both rows AND columns.

```css
/* Dashboard with precise placement */
.dashboard {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: auto auto 1fr;
}
```

### 2. Structure Dictates Layout

The design specifies exact track sizes.

```css
/* Fixed sidebar, flexible main */
.page {
  display: grid;
  grid-template-columns: 250px 1fr;
}
```

### 3. Overlapping Elements

Items need to occupy the same cell.

```css
.stack {
  display: grid;
}
.stack > * {
  grid-area: 1 / 1;  /* all in same cell */
}
```

### 4. Named Areas

Semantic placement makes code clearer.

```css
.layout {
  grid-template-areas:
    "header header"
    "nav    main"
    "footer footer";
}
```

---

## Use Flexbox When

### 1. One-Dimensional Layout

Content flows in a single direction.

```css
/* Horizontal navbar */
.navbar {
  display: flex;
  justify-content: space-between;
}
```

### 2. Content Dictates Size

Items should size based on their content.

```css
/* Tags that size to text */
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
```

### 3. Distribution and Alignment

Spacing items evenly or centering.

```css
/* Perfect centering */
.center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

### 4. Unknown Number of Items

Items should adapt without explicit tracks.

```css
/* Button group */
.buttons {
  display: flex;
  gap: 0.5rem;
}
```

---

## Combine Both

Many layouts benefit from both.

```css
/* Grid for page structure */
.page {
  display: grid;
  grid-template-columns: 250px 1fr;
  grid-template-rows: auto 1fr auto;
}

/* Flexbox for header items */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Grid for card layout */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
}

/* Flexbox inside cards */
.card {
  display: flex;
  flex-direction: column;
}
.card-content { flex: 1; }
```

---

## Common Mistakes

### ❌ Using Grid for Simple Centering

```css
/* Overkill */
.center {
  display: grid;
  place-items: center;
}

/* ✅ Simpler */
.center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

### ❌ Using Flexbox for Grid-Like Layouts

```css
/* Fighting flexbox */
.cards {
  display: flex;
  flex-wrap: wrap;
}
.card {
  width: calc(33.333% - 1rem);  /* Fragile! */
}

/* ✅ Natural with grid */
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
```

### ❌ Nesting Too Deeply

```css
/* ❌ Overcomplication */
.outer { display: grid; }
.middle { display: grid; }
.inner { display: flex; }
.deepest { display: grid; }

/* ✅ Flatten when possible */
```

---

## Decision Flowchart

```
Start
  │
  ▼
┌─────────────────────────────────┐
│ Do you need rows AND columns?   │
└─────────────────────────────────┘
  │           │
  Yes         No
  │           │
  ▼           ▼
 GRID    ┌─────────────────────────────┐
         │ Should items size to content │
         │ or fill available space?     │
         └─────────────────────────────┘
                  │           │
              Content      Fill
                  │           │
                  ▼           ▼
              FLEXBOX    Either works
                         (prefer Flexbox
                          for simplicity)
```

---

## See Also

- `flexbox.md` — Flexbox reference
- `grid.md` — Grid reference
- `responsive.md` — Responsive patterns
