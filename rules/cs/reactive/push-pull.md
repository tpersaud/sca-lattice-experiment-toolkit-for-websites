# Push vs Pull Models

Two fundamental strategies for data delivery: consumer requests vs producer sends.

---

## Pull Model

The **consumer** decides when to get data. It requests (pulls) values on demand.

```javascript
// Pull: consumer controls timing
const iterator = [1, 2, 3][Symbol.iterator]();
iterator.next();  // { value: 1, done: false }  — consumer pulls
iterator.next();  // { value: 2, done: false }  — consumer pulls again
iterator.next();  // { value: 3, done: false }
iterator.next();  // { value: undefined, done: true }

// Generator — lazy pull
function* fibonacci() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;         // Pauses until consumer pulls
    [a, b] = [b, a + b];
  }
}

const fib = fibonacci();
fib.next().value;  // 0  — computed on demand
fib.next().value;  // 1
fib.next().value;  // 1
```

### Pull Characteristics

- Consumer controls timing and rate
- Producer is passive — waits for requests
- Naturally handles backpressure (consumer only asks when ready)
- Synchronous by default

---

## Push Model

The **producer** decides when to send data. Consumers register interest and wait.

```javascript
// Push: producer controls timing
const button = document.getElementById('btn');
button.addEventListener('click', (event) => {
  console.log('Clicked!');  // Producer (DOM) pushes when event occurs
});

// WebSocket — producer pushes messages
const ws = new WebSocket('ws://server');
ws.onmessage = (event) => {
  console.log('Received:', event.data);  // Server pushes data
};
```

### Push Characteristics

- Producer controls timing and rate
- Consumer is passive — reacts when notified
- Backpressure is a challenge (producer may overwhelm consumer)
- Naturally asynchronous

---

## The Duality: Iterator ↔ Observable

Erik Meijer's key insight: **Iterator and Observable are mathematical duals**. They have the same structure but with the direction of data flow reversed.

### Iterator (Pull)

```typescript
interface Iterator<T> {
  next(): IteratorResult<T>;  // Consumer calls → gets value
}

interface IteratorResult<T> {
  value: T;
  done: boolean;
}
```

### Observable (Push)

```typescript
interface Observer<T> {
  next(value: T): void;    // Producer calls → sends value
  error(err: Error): void;
  complete(): void;
}

interface Observable<T> {
  subscribe(observer: Observer<T>): Subscription;
}
```

### The Duality Table

| | Pull (Iterator) | Push (Observable) |
|-|-----------------|-------------------|
| **Who initiates** | Consumer calls `next()` | Producer calls `observer.next()` |
| **Data direction** | Consumer ← Producer | Consumer ← Producer |
| **Control** | Consumer controls when | Producer controls when |
| **Error** | `throw` in generator | `observer.error()` |
| **Completion** | `{ done: true }` | `observer.complete()` |

---

## The Four Quadrants

All async patterns fit into a matrix of **single/multiple** × **pull/push**:

```
              │  Single Value   │  Multiple Values
─────────────┼────────────────┼──────────────────
  Pull       │  Function       │  Iterator/Generator
  (sync)     │  T = f()        │  T = it.next()
─────────────┼────────────────┼──────────────────
  Push       │  Promise        │  Observable/Stream
  (async)    │  p.then(T)      │  obs.subscribe(T)
```

| Quadrant | Example | When |
|----------|---------|------|
| **Pull/Single** | `Math.random()` | Compute one value on demand |
| **Pull/Multiple** | `for (const x of generator())` | Iterate lazy sequence |
| **Push/Single** | `await fetch('/api')` | One async result |
| **Push/Multiple** | `click$.subscribe(handler)` | Ongoing async events |

---

## Converting Between Models

```javascript
// Pull → Push: wrap iterator as observable
function fromIterator(iterator) {
  return createStream(observer => {
    try {
      let result = iterator.next();
      while (!result.done) {
        observer.next(result.value);
        result = iterator.next();
      }
      observer.complete();
    } catch (err) {
      observer.error(err);
    }
  });
}

// Push → Pull: collect observable into array (loses async nature)
async function toArray(observable) {
  return new Promise((resolve, reject) => {
    const values = [];
    observable.subscribe({
      next(v) { values.push(v); },
      error(e) { reject(e); },
      complete() { resolve(values); },
    });
  });
}

// Push/Single → Push/Multiple
// Promise → Observable (emit once, then complete)
function fromPromise(promise) {
  return createStream(observer => {
    promise
      .then(value => { observer.next(value); observer.complete(); })
      .catch(err => observer.error(err));
  });
}
```

---

## When to Use Which

| Scenario | Model | Why |
|----------|-------|-----|
| Compute on demand | Pull | Consumer controls rate |
| Lazy infinite data | Pull | Only compute what's needed |
| User events (click, key) | Push | Events arrive unpredictably |
| Server-sent data | Push | Producer controls timing |
| HTTP request | Push/Single | One async response |
| Real-time feed | Push/Multiple | Ongoing async values |

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Pull: backpressure-free** | Consumer only requests when ready |
| **Pull: lazy** | No computation until requested |
| **Push: real-time** | React immediately to events |
| **Push: composable** | Operators transform event streams |

---

## See Also

- `streams.md` — Push-based streams in detail
- `hot-cold.md` — Push model variations (shared vs independent)
- `backpressure.md` — Managing fast push producers
- `../concurrency/async-patterns.md` — Promise (push/single) patterns
- `../optimization/lazy-evaluation.md` — Pull model and laziness
