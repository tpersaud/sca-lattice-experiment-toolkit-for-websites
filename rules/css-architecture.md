# CSS Architecture Rules

## Flat BEM Only

No native CSS nesting. Write explicit selectors.

```css
.block {
}
.block__element {
}
.block--modifier {
}
```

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

## State Classes First

Define all visual states before implementation:

```css
.component--idle {
}
.component--active {
}
.component--loading {
}
.component--error {
}
.component--success {
}
```

## No Override Sections

If you need to override, refactor the original. No `!important`.

## Variables for Repetition

```css
:root {
  --color-primary: #3b82f6;
  --spacing-md: 1rem;
  --transition-fast: 150ms ease;
}
```
