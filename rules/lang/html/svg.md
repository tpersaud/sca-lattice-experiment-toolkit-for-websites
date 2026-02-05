# HTML — SVG

Inline SVG, optimization, and animation patterns.

---

## Applies When

- Using icons in web interfaces
- Creating scalable graphics
- Adding animated illustrations

---

## Inline SVG (Preferred for Icons)

### Basic Icon

```html
<button aria-label="Close">
  <svg
    width="24"
    height="24"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
    aria-hidden="true"
  >
    <path d="M6 6l12 12M6 18L18 6" />
  </svg>
</button>
```

### Why Inline?

- Style with CSS (color, size)
- No extra HTTP request
- Animate with CSS or JS
- Better than icon fonts for accessibility

---

## SVG Accessibility

### Decorative Icons

```html
<!-- Hide from screen readers -->
<svg aria-hidden="true" focusable="false">
  ...
</svg>
```

### Meaningful Icons (Standalone)

```html
<!-- With title for screen readers -->
<svg role="img" aria-labelledby="icon-title">
  <title id="icon-title">Settings</title>
  ...
</svg>
```

### Icon with Text Label

```html
<!-- Hide icon, text provides meaning -->
<button>
  <svg aria-hidden="true">...</svg>
  <span>Settings</span>
</button>
```

### Icon-Only Button

```html
<!-- Use aria-label on button -->
<button aria-label="Settings">
  <svg aria-hidden="true">...</svg>
</button>
```

---

## SVG Optimization

### Essential Attributes

```html
<svg
  xmlns="http://www.w3.org/2000/svg"
  viewBox="0 0 24 24"
  width="24"
  height="24"
  fill="currentColor"
>
```

### Remove Unnecessary Content

```html
<!-- ❌ Before (from design tool) -->
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"
     version="1.1" id="Layer_1" x="0px" y="0px" width="512px" height="512px"
     viewBox="0 0 512 512" style="enable-background:new 0 0 512 512;"
     xml:space="preserve">
  <metadata>Created by Illustrator</metadata>
  <defs>...</defs>
  <!-- ... -->
</svg>

<!-- ✅ After (optimized) -->
<svg viewBox="0 0 24 24" fill="currentColor">
  <path d="..." />
</svg>
```

### SVGO Configuration

```json
{
  "plugins": [
    "preset-default",
    "removeDimensions",
    {
      "name": "removeAttrs",
      "params": { "attrs": ["fill", "stroke"] }
    }
  ]
}
```

---

## Styling with CSS

### Using currentColor

```html
<svg fill="currentColor">...</svg>
```

```css
.icon {
  color: var(--color-primary);
  width: 1.5rem;
  height: 1.5rem;
}

.icon:hover {
  color: var(--color-primary-hover);
}
```

### Stroke Styling

```css
.icon-outline {
  fill: none;
  stroke: currentColor;
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
}
```

---

## SVG Sprite

### Define Symbols

```html
<!-- Hidden sprite sheet -->
<svg style="display: none;">
  <symbol id="icon-home" viewBox="0 0 24 24">
    <path d="M3 12l9-9 9 9v9a1 1 0 01-1 1h-5v-6H9v6H4a1 1 0 01-1-1z"/>
  </symbol>
  
  <symbol id="icon-user" viewBox="0 0 24 24">
    <circle cx="12" cy="8" r="4"/>
    <path d="M4 20c0-4 4-6 8-6s8 2 8 6"/>
  </symbol>
</svg>
```

### Use Symbols

```html
<svg class="icon" aria-hidden="true">
  <use href="#icon-home" />
</svg>

<svg class="icon" aria-hidden="true">
  <use href="#icon-user" />
</svg>
```

---

## CSS Animation

### Spin Animation

```css
@keyframes spin {
  to { transform: rotate(360deg); }
}

.icon-spinner {
  animation: spin 1s linear infinite;
}
```

### Stroke Animation

```css
@keyframes draw {
  to { stroke-dashoffset: 0; }
}

.icon-checkmark path {
  stroke-dasharray: 100;
  stroke-dashoffset: 100;
  animation: draw 0.5s ease forwards;
}
```

### Hover Animation

```css
.icon-arrow {
  transition: transform 0.2s ease;
}

.button:hover .icon-arrow {
  transform: translateX(4px);
}
```

---

## Complex Illustrations

### When to Use External SVG

- Large illustrations (>5KB)
- Rarely used graphics
- Complex animations

```html
<img src="illustration.svg" alt="Description of illustration" loading="lazy">
```

### When to Use Inline

- Icons (repeated many times)
- Interactive graphics
- CSS-styled graphics

---

## viewBox Explained

```
viewBox="minX minY width height"
viewBox="0 0 24 24"
```

- **minX, minY**: Origin point (usually 0, 0)
- **width, height**: Coordinate system size

```html
<!-- Same icon, different sizes -->
<svg viewBox="0 0 24 24" width="16" height="16">...</svg>
<svg viewBox="0 0 24 24" width="24" height="24">...</svg>
<svg viewBox="0 0 24 24" width="48" height="48">...</svg>
```

---

## Checklist

- [ ] Decorative icons have `aria-hidden="true"`
- [ ] Meaningful icons have title or aria-label
- [ ] SVGs optimized (no metadata, editor cruft)
- [ ] Using `currentColor` for CSS styling
- [ ] viewBox attribute present
- [ ] Sprite sheet for repeated icons

---

## See Also

- `semantic.md` — Document structure
- `../../discipline/web-ui/accessibility.md` — ARIA patterns
- `../../discipline/web-ui/performance.md` — Image optimization
