# Operators

Pure functions that transform streams into new streams.

---

## Core Principle

An operator **never mutates** the source stream. It returns a **new stream** that applies a transformation. This mirrors function composition — operators compose just like functions.

```javascript
// Operator = function: Stream → Stream
const doubled$ = source$.pipe(
  map(x => x * 2)      // New stream, source$ unchanged
);

// Composition = chaining operators
const result$ = source$.pipe(
  filter(x => x > 0),   // Stream → Stream
  map(x => x * 2),      // Stream → Stream
  take(5)               // Stream → Stream
);
// pipe() is function composition: take(map(filter(source$)))
```

---

## Operator Categories

### Creation — Produce streams from static data or events

```javascript
// From values
of(1, 2, 3)                    // ──1──2──3──|

// From array
from([1, 2, 3])                // ──1──2──3──|

// From event
fromEvent(button, 'click')     // ──c──────c────c──→ (never completes)

// From promise
from(fetch('/api'))            // ──────response──|

// Timer
interval(1000)                 // ──0──1──2──3──→ (every 1s)
timer(3000)                    // ──────────0──|  (after 3s)

// Empty / Error / Never
EMPTY                          // ──|            (completes immediately)
throwError('oops')             // ──#            (errors immediately)
NEVER                          // ──→            (never emits, never completes)
```

### Transformation — Change emitted values

```javascript
// map: transform each value
source: ──1──2──3──|
map(x => x * 10)
result: ──10─20─30─|

// scan: accumulate over time (like reduce, but emits each step)
source: ──1──2──3──4──|
scan((acc, x) => acc + x, 0)
result: ──1──3──6──10─|

// pluck: extract a property
source: ──{name:'A'}──{name:'B'}──|
pluck('name')
result: ──'A'─────────'B'────────|

// pairwise: emit previous and current as pair
source: ──1──2──3──4──|
pairwise()
result: ────[1,2]──[2,3]──[3,4]──|
```

### Filtering — Control which values pass through

```javascript
// filter: keep values matching predicate
source: ──1──2──3──4──5──|
filter(x => x % 2 === 0)
result: ─────2─────4─────|

// take: only first N values, then complete
source: ──1──2──3──4──5──→
take(3)
result: ──1──2──3──|

// skip: ignore first N values
source: ──1──2──3──4──5──|
skip(2)
result: ────────3──4──5──|

// distinctUntilChanged: suppress consecutive duplicates
source: ──1──1──2──2──3──1──|
distinctUntilChanged()
result: ──1─────2─────3──1──|

// debounceTime: wait for silence, emit latest
source: ──a─b─c────────d──e────|
debounceTime(3)
result: ──────────c────────────e|

// throttleTime: rate limit emissions
source: ──a─b─c─d─e─f──|
throttleTime(3)
result: ──a─────d────f──|
```

### Combination — Merge multiple streams

```javascript
// merge: interleave emissions from multiple sources (order by arrival time)
A:      ──1────3────5──|
B:      ────2────4──|
merge(A, B)
result: ──1─2──3─4──5──|

// concat: subscribe to sources sequentially (B starts after A completes)
A:      ──1──2──|
B:      ──3──4──|
concat(A, B)
result: ──1──2──3──4──|

// combineLatest: emit array of latest from each source when ANY emits
A:      ──1────3──────|
B:      ────2────4──|
combineLatest([A, B])
result: ────[1,2]─[3,2]─[3,4]──|

// zip: pair by index (waits for both to emit)
A:      ──1────3────5──|
B:      ────2────4──|
zip(A, B)
result: ────[1,2]──[3,4]──|

// withLatestFrom: main stream emits, grabs latest from other
main:   ──a────b────c──|
other:  ────1──────2──|
main.pipe(withLatestFrom(other))
result: ──────[b,1]──[c,2]──|
```

### Flattening — Handle inner streams (higher-order observables)

When an operator returns a stream for each value, you need a flattening strategy:

```javascript
// switchMap: cancel previous inner, subscribe to new
source: ──A──────B──────C──|
         └─1─2─  └─1─2─  └─1─2─3─|
switchMap(x => inner$)
result: ──1─2────1─2────1─2─3─|
// Previous inner canceled when new outer value arrives

// mergeMap: run all inners concurrently
source: ──A──────B──|
         └─1─2─3    └─1─2─3
mergeMap(x => inner$)
result: ──1─2─3──1─2─3──|
// All inners run in parallel

// concatMap: queue inners, run sequentially
source: ──A──B──|
         └─1─2─3  └─4─5─6
concatMap(x => inner$)
result: ──1─2─3─4─5─6──|
// B's inner waits for A's inner to complete

// exhaustMap: ignore new while inner is active
source: ──A──B──────C──|
         └─1─2─3       └─4─5─|
exhaustMap(x => inner$)
result: ──1─2─3──────4─5─|
// B ignored because A's inner was still running
```

### Flattening Decision Matrix

| Operator | Strategy | Use Case |
|----------|----------|----------|
| **switchMap** | Cancel previous | Autocomplete, route changes, latest-wins |
| **mergeMap** | Run all concurrently | Parallel requests, fire-and-forget |
| **concatMap** | Queue sequentially | Ordered writes, sequential form submissions |
| **exhaustMap** | Ignore during active | Login button, prevent double-submit |

### Error Handling — Recover from failures

```javascript
// catchError: handle error, return replacement stream
source: ──1──2──#
catchError(err => of('fallback'))
result: ──1──2──'fallback'──|

// retry: re-subscribe on error
source: ──1──#  (attempt 1)
         ──1──2──|  (attempt 2)
retry(2)
result: ──1──1──2──|

// finalize: run cleanup on complete OR error OR unsubscribe
source$.pipe(
  finalize(() => console.log('Cleanup!'))
)
// "Cleanup!" runs no matter how the stream ends
```

### Utility — Side effects and timing

```javascript
// tap: side effect without modifying stream (for debugging/logging)
source: ──1──2──3──|
tap(x => console.log('Debug:', x))
result: ──1──2──3──|  (unchanged, but logs each value)

// delay: shift emissions forward in time
source: ──1──2──3──|
delay(2)
result: ────1──2──3──|

// timeout: error if no emission within duration
source: ──────────a──|
timeout(5)
result: ──────#        (timed out before 'a' arrived)
```

---

## Operator Composition = Function Composition

```javascript
// pipe() chains operators — same as composing functions
const transform = pipe(
  filter(x => x > 0),
  map(x => x * 2),
  take(5)
);

// Equivalent to:
// take(5, map(x => x*2, filter(x => x>0, source)))

// Custom operator = just a function: Observable → Observable
function doublePositives() {
  return (source$) => source$.pipe(
    filter(x => x > 0),
    map(x => x * 2)
  );
}

source$.pipe(doublePositives(), take(5));
```

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Pure** | Operators don't mutate source — safe, testable |
| **Composable** | Small operators chain into complex pipelines |
| **Declarative** | Describe transformations, not imperative loops |
| **Reusable** | Custom operators encapsulate common patterns |
| **Lazy** | No work until subscribed |

---

## See Also

- `streams.md` — Stream fundamentals (what operators transform)
- `testing-streams.md` — Testing operators with marble diagrams
- `../functional/composition.md` — `pipe()` is function composition
- `../functional/pure-functions.md` — Operators are pure functions
- `../functional/higher-order-functions.md` — Operators are HOFs on streams
