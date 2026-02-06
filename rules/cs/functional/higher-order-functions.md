# Higher-Order Functions

Functions that accept or return other functions.

---

## Definition

A **higher-order function** (HOF) does at least one of:

1. **Accepts a function** as an argument
2. **Returns a function** as its result

This is only possible because JavaScript treats functions as **first-class values** — they can be assigned to variables, passed as arguments, and returned from functions.

```javascript
// ✅ Accepts a function
[1, 2, 3].map((x) => x * 2);

// ✅ Returns a function
const multiplier = (factor) => (value) => value * factor;
const double = multiplier(2);
double(5); // 10

// ✅ Both
const pipe =
  (...fns) =>
  (x) =>
    fns.reduce((acc, fn) => fn(acc), x);
```

---

## Built-in Higher-Order Functions

### Array Methods

```javascript
const users = [
  { name: 'Alice', age: 30, active: true },
  { name: 'Bob', age: 25, active: false },
  { name: 'Charlie', age: 35, active: true },
];

// map — transform each element
const names = users.map((u) => u.name);
// ['Alice', 'Bob', 'Charlie']

// filter — keep elements matching predicate
const active = users.filter((u) => u.active);
// [{ name: 'Alice', ... }, { name: 'Charlie', ... }]

// reduce — accumulate into single value
const totalAge = users.reduce((sum, u) => sum + u.age, 0);
// 90

// find — first match
const bob = users.find((u) => u.name === 'Bob');

// some / every — boolean tests
const hasActive = users.some((u) => u.active); // true
const allActive = users.every((u) => u.active); // false

// flatMap — map + flatten one level
const tags = users.flatMap((u) => u.tags ?? []);

// sort — compare function
const sorted = [...users].sort((a, b) => a.age - b.age);
```

### Chaining

```javascript
// Combine HOFs into a pipeline
const result = users
  .filter((u) => u.active)
  .map((u) => u.name)
  .sort((a, b) => a.localeCompare(b));
// ['Alice', 'Charlie']
```

---

## Custom Higher-Order Functions

### Function Factories

```javascript
// Create specialized functions from a template
function createValidator(rules) {
  return function validate(value) {
    return rules.every((rule) => rule(value));
  };
}

const isValidPassword = createValidator([
  (pwd) => pwd.length >= 8,
  (pwd) => /[A-Z]/.test(pwd),
  (pwd) => /[0-9]/.test(pwd),
]);

isValidPassword('Hello123'); // true
isValidPassword('hello'); // false
```

### Decorators (Wrapping Behavior)

```javascript
// Add logging to any function
function withLogging(fn, label) {
  return function (...args) {
    console.log(`[${label}] called with:`, args);
    const result = fn(...args);
    console.log(`[${label}] returned:`, result);
    return result;
  };
}

const add = (a, b) => a + b;
const loggedAdd = withLogging(add, 'add');
loggedAdd(2, 3);
// [add] called with: [2, 3]
// [add] returned: 5
```

### Retry / Error Handling

```javascript
function withRetry(fn, maxAttempts = 3) {
  return async function (...args) {
    for (let attempt = 1; attempt <= maxAttempts; attempt++) {
      try {
        return await fn(...args);
      } catch (error) {
        if (attempt === maxAttempts) throw error;
        await new Promise((r) => setTimeout(r, 1000 * attempt));
      }
    }
  };
}

const fetchWithRetry = withRetry(fetch, 3);
```

### Memoization

```javascript
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}

const expensiveCalc = memoize((n) => {
  console.log('computing...');
  return n * n;
});

expensiveCalc(5); // computing... 25
expensiveCalc(5); // 25 (cached)
```

---

## Practical: Framework Connections

| Framework Concept      | HOF Pattern                                                                       |
| ---------------------- | --------------------------------------------------------------------------------- |
| **RxJS operators**     | `pipe(map(x => ...), filter(x => ...))` — each operator is a HOF                  |
| **Angular pipes**      | Transform functions applied in templates                                          |
| **React hooks**        | `useCallback(fn, deps)`, `useMemo(() => val, deps)` — HOFs that memoize           |
| **React HOCs**         | `withAuth(Component)` — function that takes component, returns enhanced component |
| **Redux middleware**   | `store => next => action => { ... }` — curried HOF chain                          |
| **Express middleware** | `(req, res, next) => { ... }` — HOF composition via `app.use()`                   |

### Higher-Order Observables (RxJS)

RxJS extends the HOF concept to streams: a **higher-order observable** emits other observables. Flattening strategies determine how inner observables are handled:

```typescript
// Array: flatMap flattens nested arrays
[
  [1, 2],
  [3, 4],
].flatMap((x) => x); // [1, 2, 3, 4]

// RxJS: higher-order mapping operators flatten nested observables
// Each uses a DIFFERENT flattening strategy:

click$.pipe(switchMap((e) => http.get('/api')));
// switchMap — cancel previous inner, subscribe to new (autocomplete, route changes)

click$.pipe(mergeMap((e) => http.get('/api')));
// mergeMap  — run all inners concurrently (parallel requests, fire-and-forget)

click$.pipe(concatMap((e) => http.get('/api')));
// concatMap — queue inners, run sequentially (ordered writes, form submissions)

click$.pipe(exhaustMap((e) => http.get('/api')));
// exhaustMap — ignore new while inner active (login button, prevent double-submit)
```

> **Deep dive:** `../reactive/operators.md` covers RxJS operators and marble testing in full.

---

## Implementing map and reduce

Understanding HOFs deeply by building them:

```javascript
// Custom map
function map(arr, fn) {
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    result.push(fn(arr[i], i, arr));
  }
  return result;
}

// Custom reduce
function reduce(arr, fn, initial) {
  let acc = initial;
  for (let i = 0; i < arr.length; i++) {
    acc = fn(acc, arr[i], i, arr);
  }
  return acc;
}

// Everything can be built from reduce
const map2 = (arr, fn) => reduce(arr, (acc, x) => [...acc, fn(x)], []);
const filter2 = (arr, fn) =>
  reduce(arr, (acc, x) => (fn(x) ? [...acc, x] : acc), []);
const find2 = (arr, fn) =>
  reduce(arr, (found, x) => found ?? (fn(x) ? x : null), null);
```

---

## Benefits

| Benefit           | Explanation                                  |
| ----------------- | -------------------------------------------- |
| **Abstraction**   | Separate "what to iterate" from "what to do" |
| **Reusability**   | Same HOF works with any function argument    |
| **Composability** | Chain and combine HOFs into pipelines        |
| **Testability**   | Test the HOF and the callback independently  |
| **Readability**   | Declarative intent over imperative mechanics |

---

## See Also

- `composition.md` — Combining functions via pipe/compose
- `currying.md` — Partial application to create specialized HOFs
- `pure-functions.md` — HOFs work best with pure function arguments
- `../paradigms/declarative.md` — HOFs enable declarative style
