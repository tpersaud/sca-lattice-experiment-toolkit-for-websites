# React — RxJS

When and why to use RxJS in React, rxjs-hooks, Observable integration patterns, and migration relevance.

→ `lang/javascript/rxjs.md` (framework-agnostic API reference), `cs/reactive/streams.md`, `cs/reactive/operators.md`

---

## When to Use RxJS in React

React's hooks-first model handles most reactive patterns natively. RxJS is **not required** for React projects, but is valuable in specific scenarios:

### ✅ Good Reasons to Use RxJS in React

- **Complex event coordination** — multiple async streams that need to be combined, raced, or sequenced
- **WebSocket/SSE streams** — long-lived connections producing continuous data
- **Debounced/throttled search** with cancellation (switchMap)
- **Migration from Angular** — shared services or logic written in RxJS
- **Shared libraries** — framework-agnostic code using Observables
- **Complex animation sequencing** — coordinated timers and events

### ❌ Use Native React Instead

| Need               | RxJS                          | React Native                                  |
| ------------------ | ----------------------------- | --------------------------------------------- |
| Simple async fetch | `switchMap` + `from`          | TanStack Query / `useEffect` + fetch          |
| Debounced input    | `debounceTime`                | `useDebounce` custom hook                     |
| Derived state      | `combineLatest` + `map`       | `useMemo`                                     |
| Event handling     | `fromEvent`                   | `onClick` / `addEventListener` in `useEffect` |
| Loading states     | `BehaviorSubject`             | `useState` / TanStack Query `isLoading`       |
| Timer              | `interval` / `timer`          | `setInterval` in `useEffect`                  |
| Backpressure       | `throttleTime` / `bufferTime` | `useTransition` / `useDeferredValue`          |

**Rule of thumb:** If you can solve it with hooks alone, do that. Reach for RxJS only when the complexity justifies it.

---

## Decision Matrix: RxJS vs Native React

```
Is it a simple API call?
  → TanStack Query (not RxJS)

Is it a simple debounced input?
  → useDebounce hook (not RxJS)

Are you combining 3+ async streams with race/merge/switch semantics?
  → RxJS (hooks can't express this cleanly)

Is it a WebSocket/SSE with backpressure?
  → RxJS (buffer, throttle, retry built in)

Are you sharing logic with an Angular app during migration?
  → RxJS (framework-agnostic)

Is the team unfamiliar with RxJS?
  → Native React patterns (lower learning curve)
```

---

## rxjs-hooks Library

Bridges RxJS Observables with React hooks.

### Installation

```bash
npm install rxjs rxjs-hooks
```

### useObservable

Subscribe to an Observable and get its current value as React state.

```tsx
import { useObservable } from 'rxjs-hooks';
import { interval, map } from 'rxjs';

function Timer() {
  const seconds = useObservable(
    () => interval(1000).pipe(map((n) => n + 1)),
    0, // Initial value
  );

  return <div>Elapsed: {seconds}s</div>;
}
```

### useEventCallback

Create an event handler that produces an Observable stream.

```tsx
import { useEventCallback } from 'rxjs-hooks';
import { debounceTime, switchMap, map } from 'rxjs';

function SearchInput() {
  const [onChange, results] = useEventCallback<
    React.ChangeEvent<HTMLInputElement>,
    SearchResult[]
  >(
    (event$) =>
      event$.pipe(
        map((e) => e.target.value),
        debounceTime(300),
        switchMap((query) =>
          query.length > 2 ? from(searchApi(query)) : of([]),
        ),
      ),
    [], // Initial value
  );

  return (
    <>
      <input onChange={onChange} placeholder="Search..." />
      <ul>
        {results.map((r) => (
          <li key={r.id}>{r.title}</li>
        ))}
      </ul>
    </>
  );
}
```

---

## Custom Hook Patterns

### useObservableState

Generic hook to bridge an Observable to React state:

```tsx
import { useEffect, useState } from 'react';
import { Observable, Subscription } from 'rxjs';

function useObservableState<T>(observable$: Observable<T>, initial: T): T {
  const [value, setValue] = useState<T>(initial);

  useEffect(() => {
    const sub: Subscription = observable$.subscribe({
      next: setValue,
      error: (err) => console.error('Observable error:', err),
    });
    return () => sub.unsubscribe();
  }, [observable$]);

  return value;
}

// Usage
const price = useObservableState(priceStream$, 0);
```

### useSubscription

Subscribe to an Observable with cleanup:

```tsx
function useSubscription<T>(
  observable$: Observable<T>,
  observer: {
    next?: (value: T) => void;
    error?: (error: Error) => void;
    complete?: () => void;
  },
): void {
  useEffect(() => {
    const sub = observable$.subscribe(observer);
    return () => sub.unsubscribe();
  }, [observable$]); // Re-subscribe if observable changes
}

// Usage
useSubscription(notifications$, {
  next: (notification) => toast.show(notification.message),
});
```

### Subject → useState Bridge

Connect a Subject (imperative push) to React state:

```tsx
import { BehaviorSubject } from 'rxjs';

// Service (framework-agnostic)
class PriceService {
  private price$ = new BehaviorSubject<number>(0);

  getPrice() {
    return this.price$.asObservable();
  }
  updatePrice(price: number) {
    this.price$.next(price);
  }
}

// React hook wrapping the service
function usePriceService(service: PriceService) {
  const price = useObservableState(service.getPrice(), 0);
  const updatePrice = useCallback(
    (price: number) => service.updatePrice(price),
    [service],
  );
  return { price, updatePrice };
}
```

---

## Practical Patterns

### Debounced Search with Cancellation

```tsx
function useSearch() {
  const [query, setQuery] = useState('');
  const query$ = useRef(new BehaviorSubject(''));

  useEffect(() => {
    query$.current.next(query);
  }, [query]);

  const results = useObservableState(
    useMemo(
      () =>
        query$.current.pipe(
          debounceTime(300),
          distinctUntilChanged(),
          switchMap((q) =>
            q.length > 2
              ? from(searchApi(q)).pipe(catchError(() => of([])))
              : of([]),
          ),
        ),
      [],
    ),
    [],
  );

  return { query, setQuery, results };
}
```

`switchMap` automatically cancels the previous API call when a new query arrives — something that's difficult to express cleanly with just `useEffect` + `AbortController`.

### WebSocket Stream

```tsx
function useWebSocket<T>(url: string): T | null {
  const message = useObservableState(
    useMemo(
      () =>
        new Observable<T>((subscriber) => {
          const ws = new WebSocket(url);

          ws.onmessage = (event) => {
            subscriber.next(JSON.parse(event.data));
          };

          ws.onerror = (error) => {
            subscriber.error(error);
          };

          return () => ws.close();
        }).pipe(
          retry({ count: 3, delay: 1000 }),
          share(), // Share single connection across subscribers
        ),
      [url],
    ),
    null,
  );

  return message;
}

// Usage
function LivePrices() {
  const price = useWebSocket<PriceUpdate>('wss://api.example.com/prices');
  return <div>Current: {price?.value ?? 'Connecting...'}</div>;
}
```

### Complex Event Coordination

```tsx
// Combine multiple streams: user actions + server events + timer
function useDashboardState() {
  const refresh$ = useRef(new Subject<void>());
  const userAction$ = useRef(new Subject<string>());

  const state = useObservableState(
    useMemo(
      () =>
        merge(
          // Auto-refresh every 30s
          interval(30_000).pipe(map(() => 'auto-refresh')),
          // Manual refresh
          refresh$.current.pipe(map(() => 'manual-refresh')),
          // User actions
          userAction$.current,
        ).pipe(
          throttleTime(5_000), // Don't refresh more than every 5s
          switchMap((trigger) =>
            from(fetchDashboard()).pipe(
              map((data) => ({ data, error: null, trigger })),
              catchError((error) => of({ data: null, error, trigger })),
            ),
          ),
          startWith({ data: null, error: null, trigger: 'init' }),
        ),
      [],
    ),
    { data: null, error: null, trigger: 'init' },
  );

  return {
    ...state,
    refresh: () => refresh$.current.next(),
    action: (a: string) => userAction$.current.next(a),
  };
}
```

---

## RxJS + React vs RxJS + Angular

| Aspect                   | Angular                                     | React                                           |
| ------------------------ | ------------------------------------------- | ----------------------------------------------- |
| **Integration**          | First-class (HttpClient returns Observable) | Third-party (rxjs-hooks) or custom              |
| **Subscription mgmt**    | async pipe, takeUntilDestroyed              | useEffect cleanup                               |
| **DI for services**      | Built-in DI                                 | Context or manual instantiation                 |
| **Default approach**     | RxJS everywhere                             | Hooks for most things, RxJS for complex streams |
| **Learning expectation** | Must know RxJS                              | Optional — most devs don't use it               |

---

## Migration Relevance

When migrating from Angular to React, understanding RxJS patterns helps:

1. **Identify what maps to hooks** — Most Angular RxJS usage (HTTP, simple subscriptions) maps directly to TanStack Query or custom hooks
2. **Identify what stays as RxJS** — Complex stream orchestration may be worth keeping as a shared library
3. **Shared services** — RxJS-based services can be used in both Angular and React during coexistence (see `migration/shared-libraries.md`)

### Common Angular RxJS → React Mapping

| Angular Pattern                   | React Equivalent                                |
| --------------------------------- | ----------------------------------------------- |
| `HttpClient.get().subscribe()`    | `useQuery()` (TanStack Query)                   |
| `BehaviorSubject` as store        | `useState` or Zustand                           |
| `combineLatest` for derived state | `useMemo` with multiple deps                    |
| `switchMap` for search            | `useDebounce` + `useQuery` (or RxJS if complex) |
| `async` pipe in template          | Direct value in JSX                             |
| `takeUntil(destroy$)`             | `useEffect` return cleanup                      |
| `shareReplay(1)`                  | TanStack Query cache / Zustand                  |
| `Subject.next()` for events       | Callback props / Context / Zustand action       |

---

## Checklist

- [ ] RxJS used only when hooks can't express the pattern cleanly
- [ ] All subscriptions cleaned up (useEffect return)
- [ ] Shared Observables use `share()` or `shareReplay()`
- [ ] Error handling in every Observable chain (`catchError`)
- [ ] No memory leaks (Subjects completed on cleanup)
- [ ] Team understands the RxJS patterns used (not black box)
- [ ] Migration paths documented (which RxJS stays, which converts to hooks)

---

## See Also

- `hooks.md` — Native React hooks (preferred for most cases)
- `data-fetching.md` — TanStack Query (replaces most RxJS HTTP patterns)
- `state-management.md` — Zustand/Jotai (replaces BehaviorSubject stores)
- `performance.md` — useTransition/useDeferredValue (React's backpressure)
- `../../cs/reactive/streams.md` — Stream theory
- `../../cs/reactive/operators.md` — Operator composition
- `../../cs/reactive/backpressure.md` — Backpressure theory
- `../angular/rxjs.md` — Angular RxJS patterns (for migration comparison)
