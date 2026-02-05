# JavaScript Rules

ES modules, browser compatibility, and DOM interaction for web UI.

---

## Applies When

- Writing client-side JavaScript
- Building browser-based interactions
- Creating vanilla JS or framework code

## Ignore When

- Node.js/server-side code (different module rules)
- Build tooling scripts

---

## ES Modules

### Always Include Extensions

```javascript
import { thing } from './module.js'; // Always include .js
```

### One Export Per File

Split when file exceeds 200 lines or has multiple responsibilities.

### JSON Imports

```javascript
import data from './data.json' with { type: 'json' };
```

### Barrel Exports

```javascript
// index.js
export { moduleA } from './module-a.js';
export { moduleB } from './module-b.js';
```

### Content Separation

Text/descriptions → JSON files (one per entity, combined via barrel).

---

## Browser Support

Target: All modern browsers (last 2 versions) on mobile and desktop.

| Browser | Desktop | Mobile |
|---------|---------|--------|
| Chrome | ✓ | ✓ (Android) |
| Safari | ✓ | ✓ (iOS) |
| Firefox | ✓ | ✓ |
| Edge | ✓ | ✓ |

**Not Supported:** Internet Explorer (EOL)

---

## Baseline 2024 (Safe to Use)

These features work in ALL target browsers without polyfills:

- ES Modules (`import`/`export`)
- `async`/`await`
- Arrow functions, template literals
- Destructuring, spread operator
- `fetch()`, `Promise`
- `Map`/`Set`
- Optional chaining (`?.`)
- Nullish coalescing (`??`)

---

## Avoid (Incomplete Support)

| Feature | Issue | Alternative |
|---------|-------|-------------|
| `JSON` import assertions | Varies | Dynamic import or fetch |
| Decorators | Stage 3 | Manual patterns |
| Top-level await in scripts | Module context only | Wrap in async IIFE |

---

## Browserslist Config

```
# .browserslistrc
last 2 Chrome versions
last 2 Firefox versions
last 2 Safari versions
last 2 Edge versions
not dead
```

---

## Feature Detection

### JavaScript

```javascript
// Check before using newer APIs
if ('showModal' in HTMLDialogElement.prototype) {
  dialog.showModal();
} else {
  dialog.setAttribute('open', '');
}

// Check for JSON module support
const loadConfig = async () => {
  try {
    const module = await import('./config.json', { with: { type: 'json' } });
    return module.default;
  } catch {
    const response = await fetch('./config.json');
    return response.json();
  }
};
```

### CSS @supports (from JS)

```javascript
if (CSS.supports('container-type', 'inline-size')) {
  // Use container queries
}
```

---

## DOM Best Practices

### Event Delegation

```javascript
document.querySelector('.list').addEventListener('click', (e) => {
  const item = e.target.closest('.list__item');
  if (item) handleItemClick(item);
});
```

### AbortController for Cleanup

```javascript
const controller = new AbortController();

element.addEventListener('click', handler, { signal: controller.signal });

// Cleanup all listeners at once
controller.abort();
```

### Batch DOM Updates

```javascript
// ❌ Multiple reflows
items.forEach(item => {
  container.appendChild(createEl(item));
});

// ✅ Single reflow
const fragment = document.createDocumentFragment();
items.forEach(item => {
  fragment.appendChild(createEl(item));
});
container.appendChild(fragment);
```

---

## Async Patterns

### Always Try/Catch

```javascript
async function fetchData(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (error) {
    handleError(error);
    throw error;
  }
}
```

### Timeout with AbortSignal

```javascript
const response = await fetch(url, {
  signal: AbortSignal.timeout(10000) // 10s timeout
});
```

---

## Testing Matrix

| Test | Chrome | Safari | Firefox | Mobile Safari | Chrome Android |
|------|--------|--------|---------|---------------|----------------|
| Layout renders | ☐ | ☐ | ☐ | ☐ | ☐ |
| Interactions work | ☐ | ☐ | ☐ | ☐ | ☐ |
| No console errors | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Checklist

- [ ] ES Modules with `.js` extensions
- [ ] One responsibility per file
- [ ] Barrel exports for folders with 2+ files
- [ ] Feature detection for newer APIs
- [ ] AbortController for event cleanup
- [ ] Try/catch on all async operations
- [ ] Tested in Safari (often the laggard)

---

## Depends On

- `../../general/core/01-precision-contracts.md` — Error handling

## See Also

- `html.md` — DOM structure
- `performance.md` — INP optimization
