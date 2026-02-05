# Browser Compatibility Rules

Target: All modern browsers (last 2 versions) on mobile and desktop.

## Supported Browsers

| Browser | Desktop | Mobile      |
| ------- | ------- | ----------- |
| Chrome  | ✓       | ✓ (Android) |
| Safari  | ✓       | ✓ (iOS)     |
| Firefox | ✓       | ✓           |
| Edge    | ✓       | ✓           |
| Opera   | ✓       | ✓           |

**Not Supported:** Internet Explorer (EOL)

---

## Baseline 2024 (Safe to Use)

These features work in ALL target browsers without polyfills:

### CSS

- Flexbox
- Grid (including `gap`)
- Custom Properties (CSS Variables)
- `clamp()`, `min()`, `max()`
- Logical properties (`margin-inline`, `padding-block`)
- `:focus-visible`
- `aspect-ratio`
- `@media (prefers-color-scheme)`
- `@media (prefers-reduced-motion)`

### JavaScript

- ES Modules (`import`/`export`)
- `async`/`await`
- Arrow functions
- Template literals
- Destructuring
- Spread operator
- `fetch()`
- `Promise`
- `Map`/`Set`
- `Array.prototype.includes()`
- `Object.entries()`/`Object.values()`
- Optional chaining (`?.`)
- Nullish coalescing (`??`)

### HTML

- `<dialog>`
- `<details>`/`<summary>`
- `loading="lazy"`
- `inputmode`

---

## Avoid (Incomplete Support)

| Feature                  | Issue                    | Alternative               |
| ------------------------ | ------------------------ | ------------------------- |
| Native CSS nesting (`&`) | Safari 16.4+, partial    | Flat BEM selectors        |
| `@container` queries     | Safari 16+, partial      | Media queries             |
| `:has()` selector        | Firefox 121+ (late 2023) | JS or restructure HTML    |
| `@layer`                 | Safari 15.4+             | Careful selector ordering |
| View Transitions API     | Chrome only              | Fallback animations       |
| `JSON` import assertions | Varies                   | Dynamic import or fetch   |

---

## Enforcement

### 1. Browserslist Config

Create `.browserslistrc` in project root:

```
# .browserslistrc
last 2 Chrome versions
last 2 Firefox versions
last 2 Safari versions
last 2 Edge versions
last 2 Opera versions
not dead
```

### 2. Package.json (Alternative)

```json
{
  "browserslist": [
    "last 2 Chrome versions",
    "last 2 Firefox versions",
    "last 2 Safari versions",
    "last 2 Edge versions",
    "last 2 Opera versions",
    "not dead"
  ]
}
```

### 3. CSS Autoprefixer

If using build tools, autoprefixer reads browserslist:

```javascript
// postcss.config.js
module.exports = {
  plugins: [require('autoprefixer')],
};
```

### 4. ESLint Browser Globals

```javascript
// eslint.config.js
export default [
  {
    languageOptions: {
      globals: {
        window: 'readonly',
        document: 'readonly',
        fetch: 'readonly',
      },
    },
  },
];
```

---

## Feature Detection (Runtime)

### CSS @supports

```css
/* Only apply if browser supports */
@supports (container-type: inline-size) {
  .card {
    container-type: inline-size;
  }
}

/* Fallback for older browsers */
@supports not (aspect-ratio: 1) {
  .square {
    padding-top: 100%; /* Old aspect ratio hack */
  }
}
```

### JavaScript Feature Detection

```javascript
// Check before using newer APIs
if ('showModal' in HTMLDialogElement.prototype) {
  dialog.showModal();
} else {
  // Fallback
  dialog.setAttribute('open', '');
}

// Check for JSON module support
const loadConfig = async () => {
  try {
    const module = await import('./config.json', { with: { type: 'json' } });
    return module.default;
  } catch {
    // Fallback to fetch
    const response = await fetch('./config.json');
    return response.json();
  }
};
```

---

## Testing Requirements

### Manual Testing Matrix

| Test              | Chrome | Safari | Firefox | Edge | Mobile Safari | Chrome Android |
| ----------------- | ------ | ------ | ------- | ---- | ------------- | -------------- |
| Layout renders    | ☐      | ☐      | ☐       | ☐    | ☐             | ☐              |
| Interactions work | ☐      | ☐      | ☐       | ☐    | ☐             | ☐              |
| Animations smooth | ☐      | ☐      | ☐       | ☐    | ☐             | ☐              |
| Forms submit      | ☐      | ☐      | ☐       | ☐    | ☐             | ☐              |
| No console errors | ☐      | ☐      | ☐       | ☐    | ☐             | ☐              |

### Tools

- **BrowserStack** — Cross-browser testing
- **Can I Use** — Check feature support before using
- **Lighthouse** — Best practices audit
- **Safari Technology Preview** — Test latest Safari features

### CI/CD Integration

```yaml
# Playwright for cross-browser testing
- name: Run tests
  run: npx playwright test --project=chromium --project=firefox --project=webkit
```

---

## Quick Reference

### Before Using Any Feature

1. Check [caniuse.com](https://caniuse.com)
2. Verify support in Safari (often the laggard)
3. Verify support in Firefox
4. Add `@supports` wrapper if partial support
5. Provide fallback if critical

### Safe Defaults

- Flat CSS (no nesting)
- ES2020 JavaScript
- Progressive enhancement
- Mobile-first media queries
