# Hot vs Cold Sources

Cold streams create a new producer per subscriber. Hot streams share one producer across all subscribers.

---

## Cold Streams (Unicast)

A cold stream is **lazy** — it creates a new, independent producer for each subscriber. Like a **YouTube video**: each viewer starts from the beginning and gets their own playback.

```javascript
// Cold: each subscriber gets independent execution
const cold$ = createStream(observer => {
  console.log('Producer created');     // Runs per subscriber
  observer.next(Math.random());        // Different value per subscriber
  observer.complete();
});

cold$.subscribe({ next: v => console.log('A:', v) });
// "Producer created" → A: 0.7234...

cold$.subscribe({ next: v => console.log('B:', v) });
// "Producer created" → B: 0.1891...  (different value, different execution)
```

### Cold Characteristics

- **Lazy** — no work until someone subscribes
- **Independent** — each subscriber gets its own execution
- **Reproducible** — same input → same sequence for each subscriber
- **Examples:** HTTP requests, timer intervals, array-to-stream conversions

---

## Hot Streams (Multicast)

A hot stream has a **shared producer** that exists independently of subscribers. Like a **live broadcast**: viewers see whatever is currently playing, regardless of when they tuned in.

```javascript
// Hot: single producer, shared across subscribers
const ws = new WebSocket('ws://server');
const hot$ = createStream(observer => {
  ws.addEventListener('message', e => observer.next(e.data));
});

// Both subscribers see the SAME messages from the SAME connection
hot$.subscribe({ next: v => console.log('A:', v) });
// ...later
hot$.subscribe({ next: v => console.log('B:', v) });
// B missed messages that arrived before it subscribed
```

### Hot Characteristics

- **Eager** — producer runs whether anyone is listening or not
- **Shared** — all subscribers see the same values
- **Late subscribers miss past values** (unless replay/buffer is used)
- **Examples:** DOM events, WebSocket, mouse position, stock ticker

---

## Warm Streams

Starts cold (lazy), becomes hot on first subscriber. Subsequent subscribers share the same execution.

```javascript
// Warm: lazy start, shared execution
function createWarm(producerFn) {
  let shared = null;
  let refCount = 0;

  return {
    subscribe(observer) {
      refCount++;
      if (!shared) {
        shared = producerFn();  // Start on first subscriber
      }
      const sub = shared.subscribe(observer);
      return {
        unsubscribe() {
          sub.unsubscribe();
          refCount--;
          if (refCount === 0) {
            shared.cleanup();   // Stop when last subscriber leaves
            shared = null;
          }
        }
      };
    }
  };
}
```

---

## Multicasting Strategies

Converting cold → hot by sharing execution:

### Share (Reference Counted)

```javascript
// Pseudocode — share a single execution
const shared$ = cold$.pipe(share());

// First subscriber triggers producer
shared$.subscribe(a => console.log('A:', a));
// Second subscriber shares execution
shared$.subscribe(b => console.log('B:', b));
// When last subscriber unsubscribes → producer stops
```

### Share with Replay

```javascript
// Late subscribers get N past values immediately
const replayed$ = cold$.pipe(shareReplay(1));

replayed$.subscribe(a => console.log('A:', a));
// A: 'first value'

// Later subscriber gets the last emitted value immediately
replayed$.subscribe(b => console.log('B:', b));
// B: 'first value'  ← replayed from buffer
// Then both receive future values
```

### Reference Counting

Tracks active subscriber count. When count drops to 0, the shared producer is torn down:

```
Timeline:
  A subscribes   ──→ refCount: 1 ──→ producer STARTS
  B subscribes   ──→ refCount: 2
  A unsubscribes ──→ refCount: 1
  B unsubscribes ──→ refCount: 0 ──→ producer STOPS
```

---

## Replay and Buffer

| Strategy | Behavior | Use Case |
|----------|----------|----------|
| **No replay** | Late subscribers only see future values | Real-time events (mouse, keyboard) |
| **Replay(1)** | Late subscribers get last value, then future | Current state (selected tab, auth status) |
| **Replay(N)** | Late subscribers get last N values, then future | Chat history, recent logs |
| **Replay(∞)** | Late subscribers get ALL past values | ⚠️ Memory risk — use carefully |

```javascript
// Replay buffer behavior
const replay$ = source$.pipe(shareReplay(3));

// Source emits: 1, 2, 3, 4, 5
// Late subscriber sees: 3, 4, 5 (last 3), then 6, 7, ... (future)
```

---

## Decision Matrix

```
Do you need the producer to start before subscription?
  YES → Hot (DOM events, WebSocket, shared state)
  NO  → Do multiple subscribers need the same execution?
          YES → Warm / Share (API cache, computed values)
          NO  → Cold (HTTP request, timer, file read)
```

| Scenario | Type | Why |
|----------|------|-----|
| HTTP GET request | Cold | Each call should fetch fresh data |
| WebSocket connection | Hot | Single connection, shared messages |
| DOM click events | Hot | Events fire regardless of listeners |
| Cached API response | Warm | First request fetches, others share |
| Auth state | Warm + Replay(1) | Share state, late subscribers get current |
| Interval timer | Cold → Warm | Per-subscriber unless explicitly shared |

---

## Common Pitfalls

```javascript
// ❌ Accidental multiple HTTP requests (cold stream)
const data$ = httpGet('/api/users');  // Cold — each subscribe = new request
template: `
  <div>{{ data$ | async }}</div>     <!-- Request 1 -->
  <div>{{ data$ | async }}</div>     <!-- Request 2! -->
`

// ✅ Share the execution
const data$ = httpGet('/api/users').pipe(shareReplay(1));
// Now both async pipes share one request

// ❌ Memory leak — replay buffer never cleared
const leaky$ = source$.pipe(shareReplay(Infinity));
// Stores ALL values forever

// ✅ Use refCount to auto-cleanup
const safe$ = source$.pipe(shareReplay({ bufferSize: 1, refCount: true }));
// Cleans up when last subscriber leaves
```

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Cold: predictable** | Each subscriber gets independent, reproducible sequence |
| **Cold: lazy** | No resources wasted if nothing subscribes |
| **Hot: efficient** | One producer serves many consumers |
| **Replay: late-join** | Subscribers don't miss critical state |
| **RefCount: cleanup** | Auto-teardown prevents resource leaks |

---

## See Also

- `streams.md` — Stream fundamentals and lifecycle
- `backpressure.md` — Managing fast hot producers
- `../optimization/lazy-evaluation.md` — Cold streams are lazy
- `../memory/memory-leaks.md` — Subscription leak patterns
