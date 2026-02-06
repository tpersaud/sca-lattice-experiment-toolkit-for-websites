# Lazy Evaluation

Defer computation until the result is needed.

---

## Concept

**Eager**: Compute immediately
**Lazy**: Compute on demand

```javascript
// Eager — computes all, even if unused
const allSquares = numbers.map((n) => n * n);
const firstThree = allSquares.slice(0, 3);

// Lazy — computes only what's needed
function* squares(numbers) {
  for (const n of numbers) {
    yield n * n;
  }
}
const iter = squares(numbers);
// Nothing computed yet!
```

---

## Generators (Lazy Iterators)

```javascript
function* range(start, end) {
  for (let i = start; i <= end; i++) {
    yield i; // Produces value only when requested
  }
}

// Lazy — generates on demand
for (const n of range(1, 1000000)) {
  if (n > 5) break; // Only generated 6 values!
}

// Infinite sequences
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

const first10 = [...take(naturals(), 10)];
```

---

## Lazy Properties

```javascript
class User {
  constructor(id) {
    this.id = id;
    this._profile = null; // Not loaded yet
  }

  get profile() {
    if (!this._profile) {
      this._profile = loadProfile(this.id); // Load on first access
    }
    return this._profile;
  }
}

const user = new User(1); // No profile loaded
console.log(user.profile); // NOW it loads
console.log(user.profile); // Cached
```

---

## Lazy Initialization

```javascript
// Singleton with lazy init
let instance = null;
function getInstance() {
  if (!instance) {
    instance = createExpensiveObject();
  }
  return instance;
}

// Module pattern
const heavyModule = {
  _data: null,
  get data() {
    return (this._data ??= loadHeavyData());
  },
};
```

---

## Lazy Loading (Code Splitting)

```javascript
// Dynamic import — loads when needed
const module = await import('./heavyModule.js');

// React lazy
const HeavyComponent = React.lazy(() => import('./HeavyComponent'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <HeavyComponent />
    </Suspense>
  );
}
```

---

## Lazy Arrays

```javascript
class LazyArray {
  constructor(generator) {
    this.generator = generator;
  }

  map(fn) {
    const gen = this.generator;
    return new LazyArray(function* () {
      for (const item of gen()) {
        yield fn(item);
      }
    });
  }

  filter(pred) {
    const gen = this.generator;
    return new LazyArray(function* () {
      for (const item of gen()) {
        if (pred(item)) yield item;
      }
    });
  }

  take(n) {
    const gen = this.generator;
    return new LazyArray(function* () {
      let count = 0;
      for (const item of gen()) {
        if (count++ >= n) return;
        yield item;
      }
    });
  }

  toArray() {
    return [...this.generator()];
  }
}

// Usage — nothing computed until toArray()
const result = new LazyArray(function* () {
  for (let i = 1; i <= 1000000; i++) yield i;
})
  .map((x) => x * 2)
  .filter((x) => x % 3 === 0)
  .take(5)
  .toArray(); // Only now computes, stops early
```

---

## Benefits

- **Memory efficient** — don't store everything
- **Time efficient** — compute only what's needed
- **Infinite data** — handle unbounded sequences

---

## See Also

- `memoization.md` — Cache computed values
- `../concurrency/async-patterns.md` — Lazy async
- `../reactive/hot-cold.md` — Cold observables are lazy; hot are eager
