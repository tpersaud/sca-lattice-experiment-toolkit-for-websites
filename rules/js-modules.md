# JavaScript Module Rules

## ES Modules with Extensions

```javascript
import { thing } from './module.js'; // Always include .js
```

## One Export Per File

Split when file exceeds 200 lines or has multiple responsibilities.

## JSON Imports

```javascript
import data from './data.json' with { type: 'json' };
```

## Barrel Exports

```javascript
// index.js
export { moduleA } from './module-a.js';
export { moduleB } from './module-b.js';
```

## Content Separation

Text/descriptions → JSON files (one per entity, combined via barrel).
