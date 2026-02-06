# Streams

Data over time — lazy, potentially infinite sequences of values.

---

## Arrays vs Streams

| Aspect | Array | Stream |
|--------|-------|--------|
| **Dimension** | Spatial (all values in memory) | Temporal (values arrive over time) |
| **Size** | Finite, known | Potentially infinite |
| **Timing** | Synchronous | Asynchronous |
| **Consumption** | Pull (index/iterate) | Push (subscribe and wait) |
| **Reuse** | Iterate multiple times | Each subscription may produce new values |

```javascript
// Array — all values exist now
const nums = [1, 2, 3, 4, 5];
nums.map(x => x * 2);  // [2, 4, 6, 8, 10] — immediate

// Stream — values arrive over time
// click events, WebSocket messages, HTTP responses
// You don't know when or how many values will come
```

---

## Three Channels

Every stream communicates through three channels:

```
Stream lifecycle:
  ──a──b──c──d──|
  │  │  │  │    │
  │  │  │  │    └── complete (stream ended normally)
  │  │  │  └─────── next (value 'd')
  │  │  └────────── next (value 'c')
  │  └──────────── next (value 'b')
  └─────────────── next (value 'a')

Error case:
  ──a──b──#
           │
           └── error (stream terminated with failure)
```

| Channel | Purpose | Cardinality |
|---------|---------|-------------|
| **next** | Emit a value | 0 to ∞ |
| **error** | Signal failure, terminate | 0 or 1 (terminal) |
| **complete** | Signal end, terminate | 0 or 1 (terminal) |

A stream that errors does **not** complete. A stream that completes does **not** error. Both are terminal — no more values after either.

---

## Subscribe / Unsubscribe Lifecycle

```javascript
// Pseudocode — framework-agnostic
const subscription = stream.subscribe({
  next(value)  { console.log('Received:', value); },
  error(err)   { console.error('Failed:', err); },
  complete()   { console.log('Done'); },
});

// CRITICAL: unsubscribe to prevent memory leaks
subscription.unsubscribe();
```

### Lifecycle Rules

1. **Subscribe** — starts listening (may trigger producer creation for cold streams)
2. **Next** — called 0+ times as values arrive
3. **Error OR Complete** — called at most once, terminates the stream
4. **Unsubscribe** — stops listening, cleans up resources (can happen before error/complete)

```
Timeline:
  subscribe ──→ next ──→ next ──→ next ──→ complete
       │                                       │
       └── resources allocated          resources freed ──┘

  subscribe ──→ next ──→ unsubscribe
       │                      │
       └── allocated    freed ──┘  (no complete/error)
```

---

## Marble Diagram Notation

A standard ASCII notation for visualizing streams over virtual time:

```
Legend:
  ─     time passing (each dash = one time frame)
  a,b,c values emitted (next channel)
  |     complete
  #     error
  ^     subscription point
  !     unsubscription point
  ()    synchronous grouping (multiple values in same frame)

Examples:
  --a--b--c--|          Three values, then complete
  --a--b--#             Two values, then error
  --a--(bc)--d--|       b and c emitted synchronously
  ^---a---!             Subscribe, one value, unsubscribe

Timing:
  Source:   --a------b------c--|
  Doubled:  --2------4------6--|
  (if a=1, b=2, c=3, mapped with x => x*2)
```

---

## Unicast vs Multicast

### Unicast (One producer per subscriber)

Each subscriber gets its own independent execution:

```javascript
// Cold stream — each subscriber triggers new execution
const cold = createStream(() => {
  console.log('Producer created');  // Called per subscriber
  return fetchData();
});

cold.subscribe(a => console.log('A:', a));
// "Producer created" — A gets its own fetch
cold.subscribe(b => console.log('B:', b));
// "Producer created" — B gets its own fetch (separate execution)
```

### Multicast (One producer shared)

All subscribers share the same execution:

```javascript
// Hot stream — single producer, shared
const hot = createSharedStream(websocketConnection);

hot.subscribe(a => console.log('A:', a));
hot.subscribe(b => console.log('B:', b));
// Both A and B receive the SAME values from the SAME connection
```

---

## Building a Minimal Stream

```javascript
// Framework-agnostic stream implementation
function createStream(producerFn) {
  return {
    subscribe(observer) {
      let active = true;

      const safeObserver = {
        next(value) {
          if (active) observer.next?.(value);
        },
        error(err) {
          if (active) {
            active = false;
            observer.error?.(err);
          }
        },
        complete() {
          if (active) {
            active = false;
            observer.complete?.();
          }
        }
      };

      const cleanup = producerFn(safeObserver);

      return {
        unsubscribe() {
          active = false;
          cleanup?.();
        }
      };
    }
  };
}

// Usage: stream from an interval
const tick$ = createStream(observer => {
  let count = 0;
  const id = setInterval(() => observer.next(count++), 1000);
  return () => clearInterval(id);  // Cleanup on unsubscribe
});

const sub = tick$.subscribe({
  next(v) { console.log(v); }  // 0, 1, 2, 3, ...
});

setTimeout(() => sub.unsubscribe(), 5000);  // Stop after 5s
```

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Composable** | Operators chain to transform streams |
| **Lazy** | No work until subscribed |
| **Cancelable** | Unsubscribe stops execution + cleans up |
| **Error channel** | Built-in error propagation |
| **Backpressure** | Strategies for fast producers |

---

## See Also

- `push-pull.md` — Push vs pull delivery models
- `hot-cold.md` — Unicast vs multicast deep dive
- `operators.md` — Transforming streams
- `../functional/monads.md` — Observable is monadic (map, flatMap)
- `../optimization/lazy-evaluation.md` — Streams are lazy by default
