# TypeScript — Strictness

tsconfig strict options and null safety.

---

## Applies When

- Configuring a TypeScript project
- Maximizing type safety
- Preventing common runtime errors

---

## Golden Rule

**Enable `strict: true` from day one.**

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

This enables all strict options. Don't cherry-pick — use them all.

---

## What `strict: true` Enables

| Option | What It Does |
|--------|--------------|
| `noImplicitAny` | Error on implicit `any` |
| `strictNullChecks` | `null` and `undefined` are distinct types |
| `strictFunctionTypes` | Stricter function parameter checking |
| `strictBindCallApply` | Check `bind`, `call`, `apply` |
| `strictPropertyInitialization` | Class properties must be initialized |
| `noImplicitThis` | Error on implicit `this` |
| `useUnknownInCatchVariables` | `catch(e)` is `unknown`, not `any` |
| `alwaysStrict` | Emit `"use strict"` |

---

## Null Safety (`strictNullChecks`)

### The Problem Without It

```typescript
// Without strictNullChecks
function getUser(id: number): User {
  return users.find(u => u.id === id); // Might be undefined!
}

const user = getUser(1);
console.log(user.name); // 💥 Runtime error if not found
```

### With Strict Null Checks

```typescript
// With strictNullChecks
function getUser(id: number): User | undefined {
  return users.find(u => u.id === id);
}

const user = getUser(1);
console.log(user.name); // ❌ Compile error: 'user' is possibly 'undefined'

// Must handle the undefined case
if (user) {
  console.log(user.name); // ✅ Safe
}
```

### Narrowing Patterns

```typescript
// Type guard
if (user !== undefined) {
  user.name; // User, not undefined
}

// Optional chaining
user?.name; // string | undefined

// Nullish coalescing
const name = user?.name ?? 'Anonymous';

// Assertion (use sparingly)
const name = user!.name; // Assert non-null (dangerous)
```

---

## No Implicit Any

### The Problem

```typescript
// Without noImplicitAny
function process(data) { // data is implicitly 'any'
  return data.foo.bar; // No error, but might crash
}
```

### With No Implicit Any

```typescript
// With noImplicitAny
function process(data) { // ❌ Error: 'data' implicitly has 'any' type
  return data.foo.bar;
}

// Must be explicit
function process(data: ProcessInput): ProcessOutput {
  return data.foo.bar; // ✅ Type-checked
}
```

### When `any` Is Needed

```typescript
// ❌ Avoid any
let value: any = getSomething();

// ✅ Use unknown instead
let value: unknown = getSomething();

// Must narrow before use
if (typeof value === 'string') {
  value.toUpperCase(); // Safe
}
```

---

## Additional Strict Options

### Beyond `strict: true`

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noPropertyAccessFromIndexSignature": true,
    "exactOptionalPropertyTypes": true
  }
}
```

### `noUncheckedIndexedAccess`

```typescript
const arr: string[] = ['a', 'b', 'c'];

// Without: arr[10] is string
// With: arr[10] is string | undefined ✅

const obj: Record<string, number> = { a: 1 };

// Without: obj['missing'] is number
// With: obj['missing'] is number | undefined ✅
```

---

## Recommended tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ES2024", "DOM", "DOM.Iterable"],
    
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noPropertyAccessFromIndexSignature": true,
    
    "skipLibCheck": true,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    
    "outDir": "./dist",
    "declaration": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

---

## Checklist

- [ ] `strict: true` enabled
- [ ] `noUncheckedIndexedAccess: true` for extra safety
- [ ] Never use `any` — use `unknown` instead
- [ ] Handle `null` and `undefined` explicitly
- [ ] Use type narrowing, not assertions

---

## See Also

- `extends-javascript.md` — TS/JS relationship
- `generics.md` — Generic constraints
- `advanced-types.md` — Type narrowing patterns
