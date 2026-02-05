# TypeScript — Extends JavaScript

How TypeScript builds on JavaScript and what carries over.

---

## Applies When

- Starting a TypeScript project
- Migrating from JavaScript to TypeScript
- Understanding the TS/JS relationship

---

## Core Principle

```
TypeScript = JavaScript + Static Types
```

TypeScript compiles to JavaScript. **All JavaScript is valid TypeScript.** The type system is erased at compile time — no runtime overhead.

---

## What Carries Over from JavaScript

### Everything Runtime

| JavaScript Concept | TypeScript |
|-------------------|------------|
| ES Modules | ✅ Same syntax |
| Async/await | ✅ Same patterns |
| Data structures | ✅ Same (Array, Map, Set) |
| Web Workers | ✅ Same API |
| DOM manipulation | ✅ Same (with type definitions) |
| Error handling | ✅ Same (with typed errors) |

### Reference JavaScript Rules

For runtime patterns, see `../javascript/`:

- `esm.md` — Import/export patterns
- `async.md` — Promise and async patterns
- `data-structures.md` — Arrays, Maps, Sets
- `workers.md` — Web Workers

---

## What TypeScript Adds

### Type Annotations

```typescript
// JavaScript
function greet(name) {
  return `Hello, ${name}`;
}

// TypeScript
function greet(name: string): string {
  return `Hello, ${name}`;
}
```

### Interfaces

```typescript
interface User {
  id: number;
  name: string;
  email?: string; // Optional
}

function createUser(data: User): User {
  return data;
}
```

### Generics

```typescript
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}
```

### Compile-Time Safety

```typescript
const user: User = {
  id: 1,
  name: 'Alice'
};

user.age = 30; // ❌ Error: 'age' does not exist on type 'User'
```

---

## Migration Path

### Gradual Adoption

1. Rename `.js` to `.ts`
2. Add `tsconfig.json` with `"allowJs": true`
3. Fix errors file by file
4. Enable stricter options over time

### JSDoc to TypeScript

```javascript
// Before (JSDoc)
/**
 * @param {string} name
 * @returns {string}
 */
function greet(name) {
  return `Hello, ${name}`;
}

// After (TypeScript)
function greet(name: string): string {
  return `Hello, ${name}`;
}
```

---

## Type Definitions

### Built-in (lib)

TypeScript includes types for:
- DOM APIs
- ES features
- Web APIs

Configure in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "lib": ["ES2024", "DOM", "DOM.Iterable"]
  }
}
```

### Third-Party (@types)

```bash
npm install --save-dev @types/node
npm install --save-dev @types/lodash
```

### Custom Definitions

```typescript
// types/custom.d.ts
declare module 'untyped-library' {
  export function doThing(input: string): number;
}
```

---

## Key Differences

| Aspect | JavaScript | TypeScript |
|--------|------------|------------|
| File extension | `.js` | `.ts`, `.tsx` |
| Compilation | Optional | Required |
| Type errors | Runtime | Compile time |
| IDE support | Limited | Rich (autocomplete, refactoring) |
| Learning curve | Lower | Higher initially |

---

## Checklist

- [ ] Understand TS compiles to JS (no runtime types)
- [ ] Reference `lang/javascript/*` for runtime patterns
- [ ] Use `lang/typescript/*` for type system rules
- [ ] Enable strict mode from the start
- [ ] Install @types for third-party libraries

---

## See Also

- `../javascript/` — Runtime patterns (load first)
- `strictness.md` — tsconfig strict options
- `generics.md` — Generic type patterns
- `advanced-types.md` — Union types, type guards
