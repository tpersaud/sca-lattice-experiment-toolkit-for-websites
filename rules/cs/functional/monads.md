# Monads

Chainable containers that handle context (null, async, errors).

---

## What's a Monad?

A monad is a design pattern that:

1. **Wraps a value** in a context
2. **Provides `map`** to transform the value
3. **Provides `flatMap`/`chain`** to chain operations

---

## Promise is a Monad

```javascript
// Promise wraps async value
const promise = Promise.resolve(5);

// map (then) transforms value
promise.then((x) => x * 2); // Promise<10>

// flatMap (then with Promise return) chains
promise
  .then((x) => fetchUser(x)) // Returns Promise
  .then((user) => fetchOrders(user.id)) // Chains
  .then((orders) => orders.length);
```

---

## Maybe Monad (Null Safety)

Handle potentially null values without explicit checks.

```javascript
class Maybe {
  constructor(value) {
    this.value = value;
  }

  static of(value) {
    return new Maybe(value);
  }

  static nothing() {
    return new Maybe(null);
  }

  isNothing() {
    return this.value === null || this.value === undefined;
  }

  map(fn) {
    return this.isNothing() ? this : Maybe.of(fn(this.value));
  }

  flatMap(fn) {
    return this.isNothing() ? this : fn(this.value);
  }

  getOrElse(defaultValue) {
    return this.isNothing() ? defaultValue : this.value;
  }
}

// Usage
const user = { name: 'Alice', address: { city: 'NYC' } };

// Without Maybe — null checks everywhere
const city = user && user.address && user.address.city;

// With Maybe — clean chain
const city = Maybe.of(user)
  .map((u) => u.address)
  .map((a) => a.city)
  .getOrElse('Unknown');
```

---

## Either Monad (Error Handling)

Handle success or failure without exceptions.

```javascript
class Either {
  constructor(value, isRight) {
    this.value = value;
    this.isRight = isRight;
  }

  static right(value) {
    return new Either(value, true);
  }
  static left(value) {
    return new Either(value, false);
  }

  map(fn) {
    return this.isRight ? Either.right(fn(this.value)) : this;
  }

  flatMap(fn) {
    return this.isRight ? fn(this.value) : this;
  }

  fold(leftFn, rightFn) {
    return this.isRight ? rightFn(this.value) : leftFn(this.value);
  }
}

// Usage
function parseJSON(str) {
  try {
    return Either.right(JSON.parse(str));
  } catch (e) {
    return Either.left(e.message);
  }
}

function validateUser(data) {
  if (!data.name) return Either.left('Name required');
  if (!data.email) return Either.left('Email required');
  return Either.right(data);
}

const result = parseJSON('{"name": "Alice", "email": "a@b.com"}')
  .flatMap(validateUser)
  .map((user) => user.name.toUpperCase())
  .fold(
    (error) => `Error: ${error}`,
    (name) => `Welcome, ${name}!`,
  );
```

---

## Array is a Monad

```javascript
const arr = [1, 2, 3];

// map
arr.map((x) => x * 2); // [2, 4, 6]

// flatMap
arr.flatMap((x) => [x, x * 2]); // [1, 2, 2, 4, 3, 6]
```

---

## Practical Patterns

### Optional Chaining (Built-in Maybe)

```javascript
// Modern JS has optional chaining
const city = user?.address?.city ?? 'Unknown';
```

### Result Type Pattern

```typescript
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

function divide(a: number, b: number): Result<number, string> {
  if (b === 0) return { ok: false, error: 'Division by zero' };
  return { ok: true, value: a / b };
}

const result = divide(10, 2);
if (result.ok) {
  console.log(result.value);
} else {
  console.log(result.error);
}
```

---

## Monad Laws

1. **Left Identity**: `M.of(a).flatMap(f) === f(a)`
2. **Right Identity**: `m.flatMap(M.of) === m`
3. **Associativity**: `m.flatMap(f).flatMap(g) === m.flatMap(x => f(x).flatMap(g))`

---

## See Also

- `composition.md` — Monads enable composition
- `pure-functions.md` — Functions in monad chains
- `../reactive/streams.md` — Observable is monadic (map, flatMap/switchMap)
