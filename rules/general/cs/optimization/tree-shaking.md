# Tree Shaking

Remove unused code from bundles.

---

## What Is Tree Shaking?

Bundlers analyze imports and remove **dead code** (unused exports).

```javascript
// math.js
export function add(a, b) { return a + b; }
export function subtract(a, b) { return a - b; }
export function multiply(a, b) { return a * b; }

// app.js
import { add } from './math.js';
console.log(add(1, 2));

// Bundle: Only 'add' included!
// subtract and multiply are "shaken" off
```

---

## Requirements

### 1. ES Modules (ESM)

```javascript
// ✅ Tree-shakeable — static analysis possible
import { add } from './math.js';
export function add() { }

// ❌ Not tree-shakeable — dynamic
const math = require('./math.js');
module.exports = { add };
```

### 2. Side-Effect Free

```javascript
// ❌ Has side effects — can't be removed
let count = 0;
export function increment() {
  count++;
}
increment();  // Side effect on import!

// ✅ Side-effect free — safe to remove
export function increment(count) {
  return count + 1;
}
```

### 3. Package.json sideEffects

```json
{
  "name": "my-library",
  "sideEffects": false
}

// Or specify files with side effects
{
  "sideEffects": [
    "*.css",
    "./src/polyfills.js"
  ]
}
```

---

## Writing Tree-Shakeable Code

### Export Individually

```javascript
// ❌ Single default export — all or nothing
export default {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b,
};

// ✅ Named exports — individual imports
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
```

### Avoid Re-exporting Everything

```javascript
// ❌ Barrel file exports everything
// index.js
export * from './utils';
export * from './helpers';

// ✅ Specific exports
export { formatDate } from './utils';
export { validateEmail } from './helpers';
```

### Isolate Side Effects

```javascript
// ❌ Side effect in module scope
import { polyfill } from './polyfill';
polyfill();  // Runs on import

// ✅ Explicit initialization
import { polyfill } from './polyfill';
export function init() {
  polyfill();
}
```

---

## Import Patterns

```javascript
// ✅ Best — only import what you need
import { debounce } from 'lodash-es';

// ❌ Bad — imports entire library
import _ from 'lodash';
import * as _ from 'lodash-es';

// ✅ Alternative — deep imports
import debounce from 'lodash/debounce';
```

---

## Bundler Configuration

### Webpack

```javascript
// webpack.config.js
module.exports = {
  mode: 'production',  // Enables tree shaking
  optimization: {
    usedExports: true,  // Mark unused exports
    sideEffects: true,  // Respect package.json
  },
};
```

### Vite/Rollup

Tree shaking enabled by default with ESM.

---

## Verifying Tree Shaking

```bash
# Analyze bundle
npx webpack-bundle-analyzer

# Check what's included
npx source-map-explorer dist/bundle.js
```

---

## Common Pitfalls

| Issue | Solution |
|-------|----------|
| CommonJS imports | Use ESM versions (`lodash-es`) |
| Class methods | Consider functional approach |
| Enums (TS) | Use `const enum` or union types |
| Barrel files | Import directly from source |

---

## See Also

- `lazy-evaluation.md` — Code splitting
- `../../../../tooling/bundlers/` — Bundler config
