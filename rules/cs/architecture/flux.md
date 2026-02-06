# Flux (Unidirectional Data Flow)

One-way data cycle: Action → Dispatcher → Store → View — predictable state management by construction.

---

## Origin

Facebook (2014). Created to solve the "cascading update" problem in MVC — where one Model update could trigger a chain of updates across multiple Models and Views, making the system unpredictable.

```
MVC (bidirectional):
  Model A ←→ View A
  Model A ←→ View B
  Model B ←→ View B
  Model B ←→ View C
  (Change in A triggers B, which triggers C — hard to trace)

Flux (unidirectional):
  Action → Dispatcher → Store → View → Action
  (One direction. Always. Every time.)
```

---

## The Four Parts

```
┌──────┐   action   ┌────────────┐   notify   ┌───────┐   render   ┌──────┐
│ View │ ──────────→│ Dispatcher │ ──────────→│ Store │ ──────────→│ View │
└──────┘            └────────────┘            └───────┘            └──────┘
    ↑                                                                  │
    └──────────────────── user interaction ────────────────────────────┘
```

### Action

A plain object describing **what happened**. The only way to express intent.

```typescript
// Action = { type, payload }
interface Action<T = unknown> {
  type: string;
  payload?: T;
}

// Examples
{ type: 'ADD_TODO', payload: { text: 'Buy milk' } }
{ type: 'TOGGLE_TODO', payload: { id: 42 } }
{ type: 'SET_FILTER', payload: { filter: 'completed' } }
```

### Dispatcher

A central hub that receives actions and broadcasts them to all registered stores. **Single dispatcher per app.**

```typescript
class Dispatcher {
  private handlers = new Set<(action: Action) => void>();

  register(handler: (action: Action) => void): () => void {
    this.handlers.add(handler);
    return () => this.handlers.delete(handler);
  }

  dispatch(action: Action): void {
    this.handlers.forEach(handler => handler(action));
  }
}

const dispatcher = new Dispatcher();
```

### Store

Holds application state and logic. Responds to dispatched actions by updating state and notifying the View. **Stores are the single source of truth.**

```typescript
class TodoStore {
  private state: TodoState = { items: [], filter: 'all' };
  private listeners = new Set<() => void>();

  constructor(dispatcher: Dispatcher) {
    dispatcher.register(action => this.handleAction(action));
  }

  getState(): Readonly<TodoState> { return this.state; }

  subscribe(fn: () => void): () => void {
    this.listeners.add(fn);
    return () => this.listeners.delete(fn);
  }

  private handleAction(action: Action): void {
    switch (action.type) {
      case 'ADD_TODO':
        this.state = {
          ...this.state,
          items: [...this.state.items, {
            id: Date.now(),
            text: action.payload.text,
            done: false,
          }],
        };
        break;
      case 'TOGGLE_TODO':
        this.state = {
          ...this.state,
          items: this.state.items.map(item =>
            item.id === action.payload.id
              ? { ...item, done: !item.done }
              : item
          ),
        };
        break;
      case 'SET_FILTER':
        this.state = { ...this.state, filter: action.payload.filter };
        break;
      default:
        return;  // No change — don't notify
    }
    this.listeners.forEach(fn => fn());
  }
}
```

### View

Renders the store's state. User interactions create actions, completing the cycle.

```typescript
class TodoView {
  constructor(
    private store: TodoStore,
    private dispatcher: Dispatcher
  ) {
    store.subscribe(() => this.render());
  }

  render(): void {
    const { items, filter } = this.store.getState();
    const visible = items.filter(item => {
      if (filter === 'completed') return item.done;
      if (filter === 'active') return !item.done;
      return true;
    });
    // Render visible items to DOM...
  }

  handleAddClick(text: string): void {
    this.dispatcher.dispatch({ type: 'ADD_TODO', payload: { text } });
  }

  handleToggleClick(id: number): void {
    this.dispatcher.dispatch({ type: 'TOGGLE_TODO', payload: { id } });
  }
}
```

---

## Why Unidirectional?

| Property | Bidirectional (MVC) | Unidirectional (Flux) |
|----------|--------------------|-----------------------|
| **Predictability** | Hard to trace cascading updates | Every state change follows the same path |
| **Debugging** | Which model triggered which view? | Log actions → see exact sequence |
| **Time-travel** | Not possible | Replay actions forward/backward |
| **Testing** | Mock many bidirectional connections | Test reducer: `f(state, action) → state` |
| **Complexity growth** | Exponential (N models × M views) | Linear (all through dispatcher) |

---

## Evolution: Flux → Redux → Modern

### Redux (Dan Abramov, 2015)

Simplified Flux: single store, pure reducer functions, no dispatcher class.

```typescript
// Redux reducer = pure function: (state, action) → newState
function todoReducer(state: TodoState = initialState, action: Action): TodoState {
  switch (action.type) {
    case 'ADD_TODO':
      return { ...state, items: [...state.items, action.payload] };
    case 'TOGGLE_TODO':
      return {
        ...state,
        items: state.items.map(item =>
          item.id === action.payload.id ? { ...item, done: !item.done } : item
        ),
      };
    default:
      return state;
  }
}

// Three principles:
// 1. Single source of truth (one store)
// 2. State is read-only (only actions change it)
// 3. Changes via pure functions (reducers)
```

### Modern Variants

| Library | Key Innovation |
|---------|---------------|
| **Redux Toolkit** | Less boilerplate, createSlice, immer integration |
| **NgRx** | Redux for Angular, RxJS-based effects |
| **Zustand** | Minimal API, no boilerplate, hooks-based |
| **Pinia** | Vue's Flux — reactive, composable stores |
| **MobX** | Observable state, automatic tracking (not pure Flux) |

---

## Flux vs MVC/MVVM

```
MVC:
  User → Controller → Model ←→ View
                         ↕
                    Other Models
  (Changes cascade unpredictably)

Flux:
  User → Action → Store → View
            ↑               │
            └───────────────┘
  (Single cycle, always same direction)
```

| | MVC/MVVM | Flux |
|-|----------|------|
| **Data flow** | Bidirectional | Unidirectional |
| **State** | Distributed across Models | Centralized in Store(s) |
| **Updates** | Direct mutation | Action → reducer → new state |
| **Traceability** | Low (cascading) | High (action log) |

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Predictable** | Same action + same state = same result |
| **Debuggable** | Action log shows exact sequence of changes |
| **Testable** | Reducers are pure functions — trivial to test |
| **Time-travel** | Replay/undo by re-applying actions |
| **Serializable** | State and actions are plain objects — persist, sync, transfer |

---

## See Also

- `mvc-mvp-mvvm.md` — Bidirectional patterns that Flux replaces
- `cqrs.md` — dispatch = command, selector = query
- `event-driven.md` — Actions are events, reducers are event handlers
- `state-machines.md` — Reducers are degenerate state machines
- `../functional/immutability.md` — Immutable state is central to Flux
- `../functional/pure-functions.md` — Reducers must be pure
