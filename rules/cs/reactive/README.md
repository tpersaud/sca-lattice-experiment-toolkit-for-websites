# Reactive Programming

Programming with asynchronous data streams and automatic propagation of change.

---

## Definition

Reactive programming is a paradigm where **data flows** trigger **automatic updates** to all dependents. Instead of imperatively pulling data or calling update functions, you declare relationships — and the runtime propagates changes.

```
Traditional (imperative):          Reactive (automatic):
  1. Fetch data                      data$ ──→ transform ──→ UI
  2. Transform data                  (change in data$ automatically
  3. Update UI                        flows through the pipeline)
  4. Repeat on every change
```

---

## Two Families of Reactive

### Stream-Based (Push, Async)

Values emitted over time through observable streams. Subscribers react to each emission.

- **RxJS** (Angular's primary reactive tool in v15)
- Node.js streams, WebSocket messages, DOM events
- Best for: async events, HTTP, real-time data, complex event coordination

### Signal-Based (Pull, Synchronous)

Fine-grained reactive values with automatic dependency tracking. Dependents recompute when sources change.

- **Angular Signals** `[v16+]`, SolidJS, Vue refs, Svelte runes
- Best for: synchronous UI state, derived values, component-local reactivity

### Comparison

| Aspect            | Streams                      | Signals                          |
| ----------------- | ---------------------------- | -------------------------------- |
| **Timing**        | Asynchronous                 | Synchronous                      |
| **Current value** | May not have one             | Always have one                  |
| **Subscription**  | Manual subscribe/unsubscribe | Automatic dependency tracking    |
| **Granularity**   | Coarse (entire stream)       | Fine-grained (individual values) |
| **Use case**      | Events, HTTP, WebSockets     | UI state, derived computations   |

---

## Functional Reactive Programming (FRP)

FRP combines reactive propagation with functional programming:

- **Pure operators** — transform streams without side effects
- **Composition** — small operators compose into complex pipelines
- **Immutable values** — each emission is a new value, not a mutation
- **Declarative** — describe what to react to, not how to update

```javascript
// FRP in practice — pure, composable, declarative
const activeUsers$ = users$.pipe(
  map((users) => users.filter((u) => u.active)),
  distinctUntilChanged(arrayEquals),
  shareReplay(1),
);
// Declare the relationship once — updates propagate automatically
```

---

## Reactive vs Observer Pattern

The Observer pattern (Subject/Observer) is the **foundation**. Reactive programming extends it with:

| Observer Pattern     | Reactive Programming        |
| -------------------- | --------------------------- |
| Simple notify/update | Operators transform streams |
| No lifecycle         | Complete/error channels     |
| Manual wiring        | Declarative composition     |
| No backpressure      | Backpressure strategies     |
| Synchronous notify   | Schedulers control timing   |

---

## Files in This Section

| File                 | Topic                                                  |
| -------------------- | ------------------------------------------------------ |
| `streams.md`         | Data over time, next/error/complete, marble diagrams   |
| `push-pull.md`       | Push vs pull models, Iterator ↔ Observable duality     |
| `hot-cold.md`        | Hot vs cold sources, multicasting, replay              |
| `backpressure.md`    | Producer/consumer speed mismatch strategies            |
| `operators.md`       | Operator categories, composition on streams            |
| `testing-streams.md` | Marble testing, virtual time, stream assertions        |
| `signals.md`         | Fine-grained reactivity, DAGs, glitch-free propagation |

---

## See Also

- `../../lang/javascript/reactive-overview.md` — JS reactive library landscape (streams vs signals decision guide)
- `../../lang/javascript/rxjs.md` — RxJS library API and patterns (JS implementation of streams)
- `../../lang/javascript/mobx.md` — MobX library API and patterns (JS implementation of signals)
- `../functional/` — FRP builds on functional programming
- `../functional/higher-order-functions.md` — Operators are HOFs on streams
- `../concurrency/` — Async execution models
- `../paradigms/dataflow.md` — Signals implement dataflow programming
- `../../patterns/behavioral/observer.md` — Foundation pattern
