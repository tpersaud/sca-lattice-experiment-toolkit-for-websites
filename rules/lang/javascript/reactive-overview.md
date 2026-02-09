# Reactive JavaScript Libraries

Decision guide mapping JavaScript reactive libraries to the two CS families — streams (push, async) and signals (pull, sync).

→ `cs/reactive/README.md`, `cs/reactive/streams.md`, `cs/reactive/signals.md`

---

## Two Families of Reactivity

All reactive JavaScript libraries belong to one of two families rooted in different CS paradigms:

```
                    Reactive Programming
                    ┌────────┴────────┐
              Stream-Based         Signal-Based
              (push, async)        (pull, sync)
              ┌─────┴─────┐       ┌─────┴─────┐
            RxJS       Node.js   MobX      Preact
                       Streams            Signals
                                 Angular   Vue
                                 Signals   refs
                                 SolidJS   Jotai
                                 signals   Valtio
```

| Aspect | Stream-Based | Signal-Based |
|--------|-------------|-------------|
| **Mental model** | Values arriving over time (events) | Values that change in place (state) |
| **Timing** | Asynchronous | Synchronous |
| **Current value** | May not have one | Always has one |
| **Subscription** | Manual subscribe/unsubscribe | Automatic dependency tracking |
| **Memory model** | Each emission is a new value | Mutates or replaces current value |
| **Composition** | Operators (map, filter, switchMap) | Computed/derived values |
| **Best for** | Events, HTTP, WebSockets, complex async coordination | UI state, derived values, component-local reactivity |
| **CS foundation** | `cs/reactive/streams.md` | `cs/reactive/signals.md` |

---

## JavaScript Library Landscape

### Stream-Based Libraries

| Library | Description | Framework Tie | When to Use |
|---------|------------|---------------|-------------|
| **RxJS** | Full reactive streams (Observable, operators, schedulers) | Angular (built-in), React (optional) | Complex async: multi-stream coordination, cancellation, backpressure |
| **Node.js Streams** | Built-in readable/writable/transform streams | Node.js only | File I/O, HTTP request/response bodies, piping data |
| **most.js** | High-performance reactive streams | None | Performance-critical stream processing |
| **xstream** | Simplified streams (fewer operators) | Cycle.js | Simpler mental model than RxJS |

### Signal-Based Libraries

| Library | Description | Framework Tie | When to Use |
|---------|------------|---------------|-------------|
| **MobX** | Observable state with automatic tracking | React (primary), Vue, Angular (rare) | OOP-style mutable state, complex derived values |
| **Angular Signals** | Built-in fine-grained reactivity `[v16+]` | Angular only | Component state, replacing BehaviorSubject for sync state |
| **Preact Signals** | Lightweight signals with React compat | Preact / React | Minimal bundle, fine-grained updates |
| **Vue `ref()`/`reactive()`** | Built-in reactivity system | Vue only | All Vue state management |
| **SolidJS signals** | Compiler-optimized signals | Solid only | Fine-grained DOM updates without virtual DOM |
| **Jotai** | Atomic state (signal-like) | React | Bottom-up atomic state, minimal boilerplate |
| **Valtio** | Proxy-based mutable state | React | MobX-like simplicity with smaller API |

### Hybrid / Neither

| Library | Category | Description |
|---------|----------|-------------|
| **Zustand** | Store (not reactive in the signals sense) | Minimal flux store — subscribe manually or via `useSyncExternalStore` |
| **Redux / NgRx** | Store (event-driven) | Action → reducer → state; predictable but not auto-tracking |
| **TanStack Query** | Async state manager | Server cache, not general reactivity — handles fetch/cache/stale/retry |
| **EventTarget / EventEmitter** | Native events | Built into browser/Node.js — simple pub/sub, no operators or tracking |

---

## Decision Matrix

```
What kind of data are you reacting to?
│
├── Async events arriving over time (clicks, WebSocket, HTTP, timers)
│   │
│   ├── Simple (one request, one response)?
│   │   → Promise / async-await  (lang/javascript/async.md)
│   │
│   ├── Complex (multiple streams, cancellation, retry, backpressure)?
│   │   → RxJS  (lang/javascript/rxjs.md)
│   │
│   └── Server data (fetch, cache, invalidate, paginate)?
│       → TanStack Query  (react/data-fetching.md)
│
├── Synchronous UI state (form values, toggles, selections, derived values)
│   │
│   ├── Angular?
│   │   → Angular Signals  (angular/signals.md)
│   │
│   ├── React + want auto-tracking?
│   │   → MobX  (lang/javascript/mobx.md → react/mobx.md)
│   │
│   ├── React + want simplicity?
│   │   → Zustand or Jotai  (react/state-management.md)
│   │
│   └── Vue / Solid / Preact?
│       → Built-in signals / refs
│
└── Simple one-off events (button click, form submit)?
    → Native DOM events — no library needed
```

---

## Streams + Signals Together

Streams and signals are complementary, not competing. Many apps use both:

- **Signals** for synchronous UI state (counters, toggles, form values)
- **Streams** for async operations (HTTP, WebSocket, complex event coordination)

### Angular: `toSignal()` / `toObservable()`

Angular v16+ provides explicit bridges between the two worlds:

```typescript
import { toSignal, toObservable } from '@angular/core/rxjs-interop';

// Observable → Signal (subscribe and hold latest value)
const users = toSignal(this.http.get<User[]>('/api/users'), { initialValue: [] });

// Signal → Observable (emit on each change)
const count = signal(0);
const count$ = toObservable(count);
```

### React: Observable → State

React doesn't have a built-in bridge, but the pattern is simple:

```tsx
function useObservableState<T>(obs$: Observable<T>, initial: T): T {
  const [value, setValue] = useState(initial);
  useEffect(() => {
    const sub = obs$.subscribe(setValue);
    return () => sub.unsubscribe();
  }, [obs$]);
  return value;
}
```

Or use MobX's `observer()` for signal-style auto-tracking with React components.

### When to Mix

| Scenario | Signal | Stream | Together |
|----------|--------|--------|----------|
| Counter + button | ✅ | | Signal only |
| Search autocomplete | | ✅ | Stream only (debounce + cancel) |
| Dashboard: live data + UI state | ✅ UI toggles | ✅ WebSocket feed | Both — signal for filters, stream for data |
| Form with async validation | ✅ form values | ✅ validation API calls | Both — signal for local state, stream for async |

---

## See Also

- `rxjs.md` — RxJS library deep dive (stream-based)
- `mobx.md` — MobX library deep dive (signal-based)
- `async.md` — Promises and async/await (single-value async)
- `../../cs/reactive/README.md` — Abstract reactive theory
- `../../cs/reactive/streams.md` — Stream concepts
- `../../cs/reactive/signals.md` — Signal concepts
- `../../discipline/web-ui/angular/rxjs.md` — RxJS in Angular
- `../../discipline/web-ui/angular/signals.md` — Angular Signals
- `../../discipline/web-ui/react/rxjs.md` — RxJS in React
- `../../discipline/web-ui/react/mobx.md` — MobX in React
