# JavaScript — ES Modules

Import/export patterns for modern JavaScript modules.

---

## Applies When

- Any modern JavaScript project
- Browser code with `type="module"`
- Node.js with `"type": "module"` in package.json

---

## Basic Syntax

### Named Exports

```javascript
// math.js
export function add(a, b) {
  return a + b;
}

export const PI = 3.14159;
```

### Named Imports

```javascript
// main.js
import { add, PI } from './math.js';
```

### Default Export (One Per File)

```javascript
// Logger.js
export default class Logger {
  log(message) { console.log(message); }
}

// main.js
import Logger from './Logger.js';
```

---

## Rules

### Always Include File Extensions

```javascript
// ✅ Correct
import { helper } from './utils/helper.js';

// ❌ Wrong (works in bundlers, not native)
import { helper } from './utils/helper';
```

### One Primary Export Per File

Split when file exceeds 200 lines or has multiple responsibilities.

### Barrel Exports for Folders

```javascript
// utils/index.js
export { formatDate } from './formatDate.js';
export { formatCurrency } from './formatCurrency.js';
export { debounce } from './debounce.js';

// Usage
import { formatDate, debounce } from './utils/index.js';
```

---

## Dynamic Imports

### Lazy Loading

```javascript
// Load only when needed
async function loadEditor() {
  const { Editor } = await import('./Editor.js');
  return new Editor();
}
```

### Conditional Loading

```javascript
const locale = navigator.language;
const messages = await import(`./i18n/${locale}.js`);
```

---

## JSON Imports

```javascript
// With import assertion (ES2025)
import data from './config.json' with { type: 'json' };

// Fallback for older environments
const data = await fetch('./config.json').then(r => r.json());
```

---

## Re-Exports

### Re-Export Everything

```javascript
export * from './module.js';
```

### Re-Export with Rename

```javascript
export { default as Button } from './Button.js';
export { helper as utilHelper } from './utils.js';
```

---

## Module Patterns

### Feature-Based Organization

```
src/
├── features/
│   ├── auth/
│   │   ├── index.js      ← Barrel export
│   │   ├── login.js
│   │   └── logout.js
│   └── cart/
│       ├── index.js
│       ├── addItem.js
│       └── checkout.js
└── shared/
    └── index.js
```

### Circular Dependency Prevention

```javascript
// ❌ Circular
// a.js imports b.js, b.js imports a.js

// ✅ Extract shared code
// a.js imports shared.js
// b.js imports shared.js
```

---

## Checklist

- [ ] All imports include `.js` extension
- [ ] One primary export per file
- [ ] Folders with 2+ exports have barrel file
- [ ] No circular dependencies
- [ ] Dynamic imports for large/optional modules

---

## See Also

- `async.md` — Async patterns for dynamic imports
- `../../discipline/web-ui/javascript.md` — Browser-specific module rules
