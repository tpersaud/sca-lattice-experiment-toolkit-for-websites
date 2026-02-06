# Signals

Fine-grained reactive primitives with automatic dependency tracking and glitch-free propagation.

---

## Paradigms Signals Draw From

Signals sit at the intersection of multiple CS paradigms:

| Paradigm | How Signals Use It |
|----------|-------------------|
| **Reactive** | Values automatically propagate changes to dependents |
| **Functional** | Computed signals are pure derivations, state updates are immutable |
| **Dataflow** | Signals form a DAG — data flows from writable → computed → effect |
| **Declarative** | Declare _what_ derived state is, not _how_ to update it |
| **Observer** | Under the hood, signals use subscription/notification |

---

## Three Primitives

### Signal (Writable State)

A mutable value that notifies dependents when it changes.

```javascript
// Create a writable signal with initial value
const count = signal(0);

// Read current value
console.log(count());      // 0

// Write new value
count.set(5);              // Dependents notified
count.update(c => c + 1);  // 6 — transform based on current value
```

### Computed (Derived State)

A pure derivation that automatically tracks which signals it reads. Recomputes only when dependencies change.

```javascript
const firstName = signal('Alice');
const lastName = signal('Smith');

// Computed automatically tracks dependencies
const fullName = computed(() => `${firstName()} ${lastName()}`);

console.log(fullName());  // 'Alice Smith'

firstName.set('Bob');
console.log(fullName());  // 'Bob Smith' — automatically recomputed
// lastName didn't change → its part is not re-read unnecessarily
```

### Effect (Side Effect)

Runs a function whenever its tracked dependencies change. Used for I/O, DOM updates, logging.

```javascript
const theme = signal('dark');

// Effect runs immediately, then re-runs when dependencies change
effect(() => {
  document.body.className = theme();  // Side effect: DOM update
  console.log('Theme changed to:', theme());
});

theme.set('light');  // Effect re-runs automatically
```

---

## Dependency Graph (DAG)

Signals form a **directed acyclic graph**. The runtime tracks which computations depend on which signals — automatically, at runtime.

```
Writable Signals         Computed Signals         Effects
┌─────────┐
│ firstName├──┐
└─────────┘  │   ┌──────────┐
              ├──→│ fullName ├──┐
┌─────────┐  │   └──────────┘  │   ┌────────────┐
│ lastName ├──┘                  ├──→│ updateDOM  │
└─────────┘      ┌──────────┐  │   └────────────┘
                  │ initials ├──┘
┌─────────┐  ┌──→└──────────┘
│ firstName├──┘
└─────────┘

DAG guarantees:
  1. No cycles (acyclic)
  2. Every node runs AFTER all its dependencies
  3. Topological ordering prevents stale reads
```

### Automatic Dependency Tracking

The runtime discovers dependencies dynamically by tracking which signals are **read** during a computation:

```javascript
// Simplified auto-tracking mechanism
let activeComputation = null;

function computed(fn) {
  const deps = new Set();
  const node = {
    value: undefined,
    dirty: true,
    recompute() {
      activeComputation = node;     // Register as active
      node.value = fn();            // Reading signals during fn() records deps
      activeComputation = null;
      node.dirty = false;
    }
  };
  return node;
}

function signal(initial) {
  let value = initial;
  const subscribers = new Set();
  return {
    get() {
      if (activeComputation) {
        subscribers.add(activeComputation);  // Dependency recorded!
      }
      return value;
    },
    set(newValue) {
      value = newValue;
      subscribers.forEach(s => s.dirty = true);  // Mark dependents dirty
    }
  };
}
```

---

## Topological Sorting for Glitch-Free Propagation

A **glitch** occurs when a computation reads both a source and a derived value before the derived value has updated:

```
Problem (diamond dependency):
     count
    /     \
  double   triple
    \     /
     sum

count = signal(1)
double = computed(() => count() * 2)   // 2
triple = computed(() => count() * 3)   // 3
sum = computed(() => double() + triple()) // 5

count.set(2)
  ❌ Glitchy: sum reads double=4 but triple still=3 → sum=7 (wrong!)
  ✅ Glitch-free: double=4, triple=6, THEN sum=10 (correct)
```

**Solution:** Process the DAG in **topological order** — each node runs only after ALL its dependencies have updated. See `../paradigms/dataflow.md` for the full algorithm.

---

## Push-Pull Hybrid

Signals use a **push-pull** strategy — different from pure push (streams) or pure pull (iterators):

1. **Push invalidation** — When a source signal changes, it pushes "dirty" flags down the graph
2. **Pull recomputation** — Computed values only actually recompute when someone **reads** them

```
count.set(2)
  → push: mark double as dirty, mark sum as dirty
  → NO recomputation yet (lazy!)

console.log(sum())
  → pull: sum needs double → double recomputes → sum recomputes
  → Only the path that was READ is recomputed
```

| Model | When computation happens | Used by |
|-------|------------------------|---------|
| **Push** | Immediately on source change | RxJS, EventEmitter |
| **Pull** | When consumer requests | Iterator, generator |
| **Push-Pull** | Push dirty flags, pull on read | Signals (Angular, Solid, Vue) |

### Benefits of Push-Pull

- **Lazy** — unused computed values never recompute
- **Efficient** — only recompute what's actually read
- **Glitch-free** — topological order on the pull path
- **Batched** — multiple source changes → single recomputation

---

## Signals vs Streams

| Aspect | Signals | Streams (Observables) |
|--------|---------|----------------------|
| **Timing** | Synchronous | Asynchronous |
| **Current value** | Always have one | May not have one |
| **Dependency tracking** | Automatic | Manual (subscribe/unsubscribe) |
| **Subscription** | Implicit (read = track) | Explicit (must subscribe) |
| **Completion/Error** | No concept | Built-in channels |
| **Operators** | Computed (pure derivation) | map, filter, switchMap, etc. |
| **Memory model** | Auto-tracked, auto-cleanup | Manual unsubscribe required |
| **Use case** | Synchronous UI state | Async events, HTTP, WebSockets |

### When Signals Replace Streams

```javascript
// ✅ Use signals for synchronous derived state
const count = signal(0);
const doubled = computed(() => count() * 2);
const isEven = computed(() => count() % 2 === 0);

// ❌ These used to require RxJS in Angular v15:
// count$ = new BehaviorSubject(0);
// doubled$ = count$.pipe(map(c => c * 2));
// isEven$ = count$.pipe(map(c => c % 2 === 0));
```

### When Streams Are Still Needed

```javascript
// Async events — signals can't model time-based operations
const search$ = fromEvent(input, 'keyup').pipe(
  debounceTime(300),       // Time-based — signals can't do this
  switchMap(q => http.get(`/search?q=${q}`)),  // Async + cancellation
  catchError(err => of([]))  // Error recovery
);

// WebSocket — continuous async push
const messages$ = webSocket('ws://server');

// Complex event coordination — merge, race, zip
const result$ = merge(source1$, source2$).pipe(
  bufferTime(1000),
  filter(batch => batch.length > 0)
);
```

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Automatic tracking** | No manual subscription management |
| **Glitch-free** | Topological order prevents stale reads |
| **Lazy** | Push-pull only recomputes what's read |
| **Simple API** | Three primitives: signal, computed, effect |
| **No leaks** | Dependencies auto-tracked and auto-cleaned |
| **Fine-grained** | Updates only the exact DOM nodes that changed |

---

## See Also

- `../paradigms/dataflow.md` — DAGs, topological sort, glitch-free propagation
- `streams.md` — Stream-based reactivity (what signals complement)
- `push-pull.md` — Push vs pull models (signals are push-pull hybrid)
- `../functional/pure-functions.md` — Computed signals are pure derivations
- `../optimization/memoization.md` — Computed signals are memoized
- `../optimization/lazy-evaluation.md` — Push-pull is lazy recomputation
