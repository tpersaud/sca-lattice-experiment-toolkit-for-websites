# RxJS

Reactive Extensions for JavaScript — the stream-based reactive library for composing asynchronous and event-based programs using Observables.

→ `cs/reactive/streams.md`, `cs/reactive/operators.md`, `reactive-overview.md`

---

## Core Types

| Type | Description | Hot/Cold |
|------|------------|----------|
| **Observable** | Lazy push collection — produces values when subscribed | Cold (by default) |
| **Observer** | Consumer — object with `next`, `error`, `complete` callbacks | — |
| **Subscription** | Disposable — represents an executing Observable, call `.unsubscribe()` | — |
| **Subject** | Multicast Observable + Observer — both producer and consumer | Hot |
| **BehaviorSubject** | Subject that remembers the last value — new subscribers get it immediately | Hot |
| **ReplaySubject** | Subject that replays N previous values to new subscribers | Hot |
| **AsyncSubject** | Subject that emits only the last value, only on complete | Hot |

```typescript
import { Observable, Subject, BehaviorSubject, ReplaySubject } from 'rxjs';

// Observable — cold, each subscriber gets its own execution
const cold$ = new Observable(subscriber => {
  subscriber.next(Math.random()); // Different value per subscriber
  subscriber.complete();
});

// Subject — hot, all subscribers share the same execution
const subject = new Subject<number>();
subject.subscribe(v => console.log('A:', v));
subject.subscribe(v => console.log('B:', v));
subject.next(42); // A: 42, B: 42

// BehaviorSubject — has current value
const state$ = new BehaviorSubject<string>('initial');
console.log(state$.getValue()); // 'initial'
state$.subscribe(v => console.log(v)); // Immediately emits 'initial'
state$.next('updated');

// ReplaySubject — replays last N values
const replay$ = new ReplaySubject<number>(3); // Buffer size 3
replay$.next(1); replay$.next(2); replay$.next(3); replay$.next(4);
replay$.subscribe(v => console.log(v)); // 2, 3, 4 (last 3)
```

For hot vs cold theory, see `cs/reactive/hot-cold.md`.

---

## Creation Functions

```typescript
import {
  of, from, fromEvent, interval, timer,
  defer, EMPTY, NEVER, throwError, generate,
} from 'rxjs';

// Static values
of(1, 2, 3)                              // ──1──2──3──|
of([1, 2, 3])                            // ──[1,2,3]──|  (single emission)

// Iterable / Promise / Array
from([1, 2, 3])                          // ──1──2──3──|  (each element)
from(fetch('/api'))                       // ──response──|
from(generatorFunction())                // Each yielded value

// DOM events
fromEvent(button, 'click')               // ──c──────c────c──→
fromEvent(input, 'input')                // ──e──e──e──→
fromEvent(document, 'keydown')           // ──k──k──→

// Time-based
interval(1000)                           // ──0──1──2──3──→  (every 1s)
timer(2000)                              // ────────0──|     (once after 2s)
timer(0, 1000)                           // ──0──1──2──3──→  (immediately, then every 1s)

// Deferred — create fresh Observable per subscriber
defer(() => from(fetch('/api/data')))    // New fetch per subscriber

// Constants
EMPTY                                    // ──|  (completes immediately)
NEVER                                    // ──→  (never emits, never completes)
throwError(() => new Error('fail'))      // ──#  (errors immediately)
```

---

## Pipe & Operator Composition

Operators are **pure functions** that transform one Observable into another. They compose via `pipe()`:

```typescript
import { map, filter, take } from 'rxjs';

// pipe() is function composition: take(map(filter(source$)))
const result$ = source$.pipe(
  filter(x => x > 0),
  map(x => x * 2),
  take(5),
);
```

### Custom Operators

An operator is just a function `Observable<T> → Observable<R>`:

```typescript
import { pipe, map, filter } from 'rxjs';

// Reusable custom operator
function positiveDoubles() {
  return pipe(
    filter((x: number) => x > 0),
    map((x: number) => x * 2),
  );
}

source$.pipe(positiveDoubles()).subscribe(console.log);
```

---

## Essential Operators

### Transform

```typescript
map(x => x * 2)                    // Transform each value
scan((acc, val) => acc + val, 0)   // Running accumulator (like reduce, but emits each step)
pairwise()                         // Emit [previous, current] pairs
switchScan((acc, val) => http$, 0) // scan + switchMap
```

### Filter

```typescript
filter(x => x > 0)                // Keep values matching predicate
take(5)                            // Take first 5, then complete
takeUntil(stop$)                   // Take until another Observable emits
takeWhile(x => x < 100)           // Take while predicate is true
skip(3)                            // Skip first 3
distinctUntilChanged()             // Skip consecutive duplicates
debounceTime(300)                  // Wait 300ms of silence, emit last
throttleTime(1000)                 // Emit first, ignore for 1000ms
first()                            // First value, then complete
last()                             // Last value (on complete)
```

### Combine

```typescript
// All emit latest when ANY source emits (after all have emitted once)
combineLatest([a$, b$, c$])

// Wait for ALL to complete, emit final values as array
forkJoin([a$, b$, c$])

// Merge all into one stream (interleaved)
merge(a$, b$, c$)

// Concatenate sequentially (b$ starts after a$ completes)
concat(a$, b$)

// Emit when source emits, enriched with latest from other
source$.pipe(withLatestFrom(other$))

// First to emit wins
race(a$, b$, c$)

// Pair by index (waits for both to emit)
zip(a$, b$)
```

### Flatten (Higher-Order Mapping)

The four flattening operators handle inner Observable subscriptions differently:

| Operator | Behavior | Use Case |
|----------|----------|----------|
| `switchMap` | Cancel previous inner, subscribe to new | Search autocomplete, navigation |
| `mergeMap` | Run all inners concurrently | Parallel requests (with concurrency limit) |
| `concatMap` | Queue inners, run sequentially | Ordered writes, sequential API calls |
| `exhaustMap` | Ignore new while inner is active | Submit button (prevent double-submit) |

```typescript
// switchMap — cancel previous request when new search term arrives
searchInput$.pipe(
  debounceTime(300),
  switchMap(query => http.get(`/api/search?q=${query}`)),
);

// mergeMap — fetch details for multiple IDs in parallel
ids$.pipe(
  mergeMap(id => http.get(`/api/items/${id}`), 5), // max 5 concurrent
);

// concatMap — save items one at a time, in order
items$.pipe(
  concatMap(item => http.put(`/api/items/${item.id}`, item)),
);

// exhaustMap — ignore clicks while request is in flight
submitClick$.pipe(
  exhaustMap(() => http.post('/api/orders', orderData)),
);
```

### Error Handling

```typescript
// Catch and recover with fallback
source$.pipe(
  catchError(err => of(fallbackValue)),
);

// Catch and rethrow (log first)
source$.pipe(
  catchError(err => {
    console.error(err);
    return throwError(() => err);
  }),
);

// Retry N times
source$.pipe(retry(3));

// Retry with exponential backoff
source$.pipe(
  retry({
    count: 3,
    delay: (error, retryCount) => timer(Math.pow(2, retryCount) * 1000),
  }),
);
```

### Utility

```typescript
tap(x => console.log(x))          // Side effect (logging, debugging)
delay(1000)                        // Delay each emission by 1s
finalize(() => cleanup())         // Run on complete OR error (like finally)
timeout(5000)                      // Error if no emission within 5s
toArray()                          // Collect all into array (on complete)
startWith(initialValue)            // Prepend a value before source emits
```

---

## Subscription Management

Unsubscribed Observables are the most common source of **memory leaks** in RxJS. Every `subscribe()` must have a corresponding unsubscribe path.

### takeUntil Pattern (Preferred)

```typescript
const destroy$ = new Subject<void>();

source$.pipe(
  takeUntil(destroy$),
).subscribe(value => handle(value));

// On cleanup (component destroy, connection close, etc.)
destroy$.next();
destroy$.complete();
```

### Manual Subscription

```typescript
const sub = source$.subscribe(value => handle(value));
// Later...
sub.unsubscribe();
```

### Subscription Collector

```typescript
const subs = new Subscription();
subs.add(a$.subscribe(...));
subs.add(b$.subscribe(...));
subs.add(c$.subscribe(...));
// Unsubscribe all at once
subs.unsubscribe();
```

### Rules

1. **Prefer operators that auto-complete** — `take`, `first`, `takeUntil` end the subscription for you
2. **Never subscribe inside a subscribe** — use flattening operators (`switchMap`, `mergeMap`, etc.)
3. **Always unsubscribe** — if the Observable doesn't complete naturally, you must clean up
4. **Finite Observables are safe** — HTTP requests (`HttpClient.get()`) complete after one emission

---

## Multicasting

By default, each subscriber to a cold Observable triggers a separate execution. Multicasting shares one execution across subscribers.

```typescript
import { share, shareReplay } from 'rxjs';

// share() — multicast to current subscribers
const shared$ = source$.pipe(share());

// shareReplay(1) — multicast + replay last value to late subscribers
const cached$ = http.get('/api/config').pipe(shareReplay(1));
// First subscriber triggers the HTTP call
// Second subscriber gets the cached result
```

| Operator | Shares Execution | Replays to Late Subscribers | Ref Count |
|----------|-----------------|----------------------------|-----------|
| `share()` | ✅ | ❌ | ✅ (auto-unsubscribe when last subscriber leaves) |
| `shareReplay(N)` | ✅ | ✅ (last N values) | ⚠️ Configurable (`refCount: true`) |

For hot vs cold and multicasting theory, see `cs/reactive/hot-cold.md`.

---

## Schedulers

Schedulers control **when** work happens — synchronous, microtask, macrotask, or animation frame.

| Scheduler | Execution | Use Case |
|-----------|-----------|----------|
| `queueScheduler` | Synchronous, breadth-first | Recursive operations (avoid stack overflow) |
| `asapScheduler` | Microtask (`Promise.resolve()`) | After current synchronous code, before next macrotask |
| `asyncScheduler` | Macrotask (`setTimeout`) | Default for time-based operators |
| `animationFrameScheduler` | `requestAnimationFrame` | Smooth visual updates |

```typescript
import { observeOn, asyncScheduler, animationFrameScheduler } from 'rxjs';

// Move processing to async (macrotask)
heavyWork$.pipe(observeOn(asyncScheduler));

// Sync animation updates to frame rate
position$.pipe(observeOn(animationFrameScheduler));
```

Most code doesn't need explicit schedulers — they're primarily useful for performance tuning and testing.

---

## Framework-Agnostic Patterns

### Event Bus

```typescript
// Decoupled communication between modules
class EventBus {
  private subjects = new Map<string, Subject<unknown>>();

  emit<T>(event: string, data: T): void {
    this.subjects.get(event)?.next(data);
  }

  on<T>(event: string): Observable<T> {
    if (!this.subjects.has(event)) {
      this.subjects.set(event, new Subject());
    }
    return this.subjects.get(event)!.asObservable() as Observable<T>;
  }
}
```

### WebSocket Stream

```typescript
import { webSocket } from 'rxjs/webSocket';

const ws$ = webSocket<Message>('wss://api.example.com/ws');

// Auto-reconnect on error
ws$.pipe(
  retry({ delay: 3000 }),
).subscribe(msg => handle(msg));

// Send a message
ws$.next({ type: 'subscribe', channel: 'trades' });
```

### Polling with Backoff

```typescript
// Poll every 5s, back off on error
timer(0, 5000).pipe(
  switchMap(() => http.get('/api/status')),
  retry({
    count: Infinity,
    delay: (_, attempt) => timer(Math.min(attempt * 5000, 60000)),
  }),
);
```

### BehaviorSubject Store

```typescript
// Minimal framework-agnostic state container
class Store<T> {
  private state$: BehaviorSubject<T>;

  constructor(initial: T) {
    this.state$ = new BehaviorSubject(initial);
  }

  get value(): T { return this.state$.getValue(); }
  select(): Observable<T> { return this.state$.asObservable(); }

  update(fn: (state: T) => T): void {
    this.state$.next(fn(this.state$.getValue()));
  }
}
```

---

## Testing

### Marble Testing

RxJS provides `TestScheduler` for synchronous testing of async streams:

```typescript
import { TestScheduler } from 'rxjs/testing';

const scheduler = new TestScheduler((actual, expected) => {
  expect(actual).toEqual(expected);
});

scheduler.run(({ cold, expectObservable }) => {
  const source$ = cold('--a--b--c--|');
  const expected =     '--a--b--c--|';

  expectObservable(source$).toBe(expected);
});
```

### Marble Syntax

| Symbol | Meaning |
|--------|---------|
| `-` | One virtual time frame (10ms by default) |
| `a-z` | Emitted value |
| `\|` | Complete |
| `#` | Error |
| `^` | Subscription point |
| `!` | Unsubscription point |
| `()` | Synchronous grouping |

For full marble testing patterns, see `cs/reactive/testing-streams.md`.

---

## Version Notes (v7+)

| Change | v6 | v7 |
|--------|----|----|
| `toPromise()` | ✅ Available | ❌ Removed — use `firstValueFrom()` / `lastValueFrom()` |
| Bundle size | Larger | Smaller (better tree-shaking) |
| Types | Good | Stricter (better inference) |
| `import` paths | `rxjs/operators` | `rxjs` (all from root) |
| `subscribe(next, error, complete)` | ✅ Positional args | ⚠️ Deprecated — use observer object `{ next, error, complete }` |

```typescript
// v6
import { map } from 'rxjs/operators';
source$.pipe(map(x => x * 2)).toPromise();
source$.subscribe(val => {}, err => {}, () => {});

// v7+
import { map, firstValueFrom } from 'rxjs';
await firstValueFrom(source$.pipe(map(x => x * 2)));
source$.subscribe({ next: val => {}, error: err => {}, complete: () => {} });
```

---

## See Also

- `reactive-overview.md` — Streams vs signals decision guide
- `async.md` — Promises and async/await
- `../../cs/reactive/streams.md` — Abstract stream theory
- `../../cs/reactive/operators.md` — Operator categories
- `../../cs/reactive/hot-cold.md` — Hot vs cold, multicasting
- `../../cs/reactive/backpressure.md` — Backpressure strategies
- `../../cs/reactive/testing-streams.md` — Marble testing theory
- `../../discipline/web-ui/angular/rxjs.md` — RxJS in Angular
- `../../discipline/web-ui/react/rxjs.md` — RxJS in React
