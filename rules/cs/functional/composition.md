# Function Composition

Combining simple functions to build complex ones.

---

## Definition

**Composition**: `(f ∘ g)(x) = f(g(x))`

Apply g first, then f to the result.

---

## Basic Composition

```javascript
// Manual composition
const addOne = x => x + 1;
const double = x => x * 2;

const doubleThenAddOne = x => addOne(double(x));
doubleThenAddOne(5);  // 11

// Compose utility
const compose = (...fns) => x => fns.reduceRight((acc, fn) => fn(acc), x);

const doubleThenAddOne = compose(addOne, double);
doubleThenAddOne(5);  // 11 (reads right to left)

// Pipe utility (left to right)
const pipe = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x);

const addOneThenDouble = pipe(addOne, double);
addOneThenDouble(5);  // 12 (reads left to right)
```

---

## Practical Examples

### Data Transformation Pipeline

```javascript
const users = [
  { name: 'Alice', age: 25, active: true },
  { name: 'Bob', age: 30, active: false },
  { name: 'Charlie', age: 35, active: true },
];

// Imperative
let result = users.filter(u => u.active);
result = result.map(u => u.name);
result = result.map(n => n.toUpperCase());

// Composition
const getActiveUsers = users => users.filter(u => u.active);
const getNames = users => users.map(u => u.name);
const toUpperCase = names => names.map(n => n.toUpperCase());

const getActiveUserNames = pipe(
  getActiveUsers,
  getNames,
  toUpperCase
);

getActiveUserNames(users);  // ['ALICE', 'CHARLIE']
```

### String Processing

```javascript
const trim = str => str.trim();
const toLowerCase = str => str.toLowerCase();
const replaceSpaces = str => str.replace(/\s+/g, '-');

const slugify = pipe(trim, toLowerCase, replaceSpaces);

slugify('  Hello World  ');  // 'hello-world'
```

### Validation

```javascript
const isNotEmpty = str => str.length > 0;
const isEmail = str => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(str);
const isNotDisposable = str => !str.includes('tempmail');

const validateEmail = pipe(
  str => ({ value: str, valid: true, errors: [] }),
  result => isNotEmpty(result.value) 
    ? result 
    : { ...result, valid: false, errors: [...result.errors, 'Required'] },
  result => result.valid && isEmail(result.value) 
    ? result 
    : { ...result, valid: false, errors: [...result.errors, 'Invalid email'] },
);
```

---

## Point-Free Style

Omit the data argument when composing.

```javascript
// With explicit parameter
const processUsers = users => pipe(filter, map, sort)(users);

// Point-free (tacit)
const processUsers = pipe(filter, map, sort);
```

---

## Async Composition

```javascript
const pipeAsync = (...fns) => x => 
  fns.reduce((acc, fn) => acc.then(fn), Promise.resolve(x));

const fetchUser = async id => { /* ... */ };
const getOrders = async user => { /* ... */ };
const calculateTotal = orders => orders.reduce((sum, o) => sum + o.amount, 0);

const getUserTotal = pipeAsync(
  fetchUser,
  getOrders,
  calculateTotal
);

await getUserTotal('user-123');
```

---

## Benefits

- **Readability** — Clear data flow
- **Reusability** — Small functions combine
- **Testability** — Test each function in isolation
- **Maintainability** — Easy to modify pipeline

---

## See Also

- `pure-functions.md` — Functions to compose
- `currying.md` — Partial application for composition
