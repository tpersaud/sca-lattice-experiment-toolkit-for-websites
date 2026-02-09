# MobX

Transparent functional reactive programming — signal-based state management with automatic dependency tracking and minimal boilerplate.

→ `cs/reactive/signals.md`, `reactive-overview.md`

---

## Core Concepts

```
Observable State ─── Actions ──→ State Changes
       │                              │
       └──── Computed Values ←────────┘
                    │
                    └──→ Reactions (autorun, reaction, when)
```

| Concept | Purpose | Signal Equivalent |
|---------|---------|-------------------|
| **observable** | Trackable mutable state | `signal()` (Angular), `ref()` (Vue) |
| **computed** | Derived value — cached, auto-tracked | `computed()` (Angular), `computed` (Vue) |
| **action** | State mutation — the only way to change state | `signal.set()` / `signal.update()` |
| **reaction** | Side effect triggered by state changes | `effect()` (Angular), `watchEffect` (Vue) |

MobX implements the same signal-based reactivity model as Angular Signals, Vue refs, and SolidJS — but predates all of them. See `cs/reactive/signals.md` for the underlying theory.

---

## Installation

```bash
npm install mobx
# For React integration:
npm install mobx-react-lite
```

---

## Observable State

### makeAutoObservable (Recommended)

```typescript
import { makeAutoObservable } from 'mobx';

class TodoStore {
  todos: Todo[] = [];
  filter = 'all';

  constructor() {
    makeAutoObservable(this);
    // All properties → observable
    // All getters → computed
    // All methods → action
  }

  get activeTodos() {
    return this.todos.filter(t => !t.completed);
  }

  get completedCount() {
    return this.todos.filter(t => t.completed).length;
  }

  addTodo(title: string) {
    this.todos.push({ id: Date.now(), title, completed: false });
  }

  toggleTodo(id: number) {
    const todo = this.todos.find(t => t.id === id);
    if (todo) todo.completed = !todo.completed;
  }

  removeTodo(id: number) {
    this.todos = this.todos.filter(t => t.id !== id);
  }
}
```

### makeObservable (Explicit)

```typescript
import { makeObservable, observable, computed, action } from 'mobx';

class TodoStore {
  todos: Todo[] = [];
  filter = 'all';

  constructor() {
    makeObservable(this, {
      todos: observable,
      filter: observable,
      activeTodos: computed,
      completedCount: computed,
      addTodo: action,
      toggleTodo: action,
    });
  }

  get activeTodos() { /* ... */ }
  get completedCount() { /* ... */ }
  addTodo(title: string) { /* ... */ }
  toggleTodo(id: number) { /* ... */ }
}
```

### observable() (Standalone)

```typescript
import { observable } from 'mobx';

// Observable object (no class needed)
const state = observable({
  count: 0,
  name: 'Alice',
});

// Observable array
const items = observable<string>([]);

// Observable map
const cache = observable.map<string, User>();
```

---

## Computed Values

Computed values derive from observable state. They are **cached** — only recompute when dependencies change.

```typescript
import { makeAutoObservable } from 'mobx';

class PriceCalculator {
  items: { price: number; qty: number }[] = [];
  taxRate = 0.08;
  discountPercent = 0;

  constructor() { makeAutoObservable(this); }

  get subtotal() {
    return this.items.reduce((sum, i) => sum + i.price * i.qty, 0);
  }

  get discount() {
    return this.subtotal * (this.discountPercent / 100);
  }

  get tax() {
    return (this.subtotal - this.discount) * this.taxRate;
  }

  get total() {
    return this.subtotal - this.discount + this.tax;
  }
  // Computed chain: items → subtotal → discount → tax → total
  // Changing taxRate only recomputes tax and total (not subtotal or discount)
}
```

Computed values form a **DAG** (directed acyclic graph) — see `cs/reactive/signals.md` → Dependency Graph for the theory.

---

## Actions

Actions are the **only** way to modify observable state. MobX batches changes within an action — reactions only fire after the action completes.

```typescript
import { action, runInAction } from 'mobx';

class Store {
  data: Item[] = [];
  loading = false;
  error: string | null = null;

  constructor() { makeAutoObservable(this); }

  // Method action (via makeAutoObservable)
  setLoading(value: boolean) {
    this.loading = value;
  }

  // Async action — use runInAction for state updates after await
  async fetchData() {
    this.loading = true;
    this.error = null;
    try {
      const response = await fetch('/api/items');
      const data = await response.json();
      runInAction(() => {
        this.data = data;
        this.loading = false;
      });
    } catch (err) {
      runInAction(() => {
        this.error = (err as Error).message;
        this.loading = false;
      });
    }
  }
}
```

### Enforce Actions

```typescript
import { configure } from 'mobx';

configure({
  enforceActions: 'always', // State can only change inside actions
  computedRequiresReaction: true, // Computed must be observed
  reactionRequiresObservable: true, // Reactions must track observables
});
```

---

## Reactions

Reactions are side effects that run automatically when their tracked observables change.

### autorun — Track and React

```typescript
import { autorun } from 'mobx';

const store = new TodoStore();

// Runs immediately, then re-runs when any accessed observable changes
const dispose = autorun(() => {
  console.log(`Active todos: ${store.activeTodos.length}`);
});

store.addTodo('Buy milk'); // Console: "Active todos: 1"

// Stop reacting
dispose();
```

### reaction — Explicit Trigger

```typescript
import { reaction } from 'mobx';

// Only runs when the selected data changes (not immediately)
const dispose = reaction(
  () => store.activeTodos.length,  // Data function — what to track
  (count, previousCount) => {       // Effect function — what to do
    console.log(`Changed from ${previousCount} to ${count}`);
  },
);
```

### when — One-Time Condition

```typescript
import { when } from 'mobx';

// Runs once when condition becomes true, then auto-disposes
await when(() => store.loading === false);
console.log('Loading complete!');
```

---

## MobX vs Other Signal Libraries

| Feature | MobX | Angular Signals | Preact Signals | Vue refs |
|---------|------|----------------|----------------|----------|
| **Framework** | Any (primarily React) | Angular only | Preact/React | Vue only |
| **Tracking** | Proxy-based (auto) | Explicit read via `()` | Explicit read via `.value` | Proxy-based (auto) |
| **Mutability** | Mutable (direct) | Immutable (set/update) | Mutable (`.value =`) | Mutable (direct) |
| **Classes** | ✅ First-class | ❌ Functions only | ❌ Functions only | ❌ Functions only |
| **Async** | `runInAction` after await | Separate from signals | Separate | Separate |
| **Bundle size** | ~16 KB | Built into Angular | ~1 KB | Built into Vue |
| **Maturity** | Since 2015 | Since 2023 (v16) | Since 2022 | Since 2020 (v3) |

---

## Framework-Agnostic Patterns

### Standalone Store (No Framework)

```typescript
import { makeAutoObservable, autorun } from 'mobx';

class AuthStore {
  user: User | null = null;
  token: string | null = null;

  constructor() { makeAutoObservable(this); }

  get isAuthenticated() { return this.token !== null; }

  login(user: User, token: string) {
    this.user = user;
    this.token = token;
  }

  logout() {
    this.user = null;
    this.token = null;
  }
}

const authStore = new AuthStore();

// React to changes (works in any environment — Node, browser, tests)
autorun(() => {
  if (authStore.isAuthenticated) {
    console.log(`Logged in as ${authStore.user!.name}`);
  }
});
```

### Domain Model

```typescript
class Order {
  items: OrderItem[] = [];
  status: 'draft' | 'submitted' | 'fulfilled' = 'draft';

  constructor() { makeAutoObservable(this); }

  get total() {
    return this.items.reduce((sum, item) => sum + item.price * item.qty, 0);
  }

  get canSubmit() {
    return this.status === 'draft' && this.items.length > 0;
  }

  addItem(item: OrderItem) { this.items.push(item); }
  submit() { if (this.canSubmit) this.status = 'submitted'; }
}
```

---

## Testing

MobX stores are plain JavaScript classes — test them without any framework:

```typescript
import { TodoStore } from './todo-store';

describe('TodoStore', () => {
  let store: TodoStore;

  beforeEach(() => {
    store = new TodoStore();
  });

  test('addTodo increases count', () => {
    store.addTodo('Test');
    expect(store.todos).toHaveLength(1);
  });

  test('toggleTodo marks complete', () => {
    store.addTodo('Test');
    store.toggleTodo(store.todos[0].id);
    expect(store.todos[0].completed).toBe(true);
  });

  test('activeTodos excludes completed', () => {
    store.addTodo('Active');
    store.addTodo('Done');
    store.toggleTodo(store.todos[1].id);
    expect(store.activeTodos).toHaveLength(1);
  });

  test('computed total recalculates', () => {
    const calc = new PriceCalculator();
    calc.items = [{ price: 10, qty: 2 }];
    expect(calc.subtotal).toBe(20);
    calc.taxRate = 0.1;
    expect(calc.tax).toBe(2); // Recomputed from subtotal
  });
});
```

---

## See Also

- `reactive-overview.md` — Streams vs signals decision guide
- `rxjs.md` — RxJS (stream-based reactive library)
- `../../cs/reactive/signals.md` — Signal theory (DAGs, glitch-free propagation)
- `../../cs/reactive/README.md` — Reactive programming overview
- `../../discipline/web-ui/react/mobx.md` — MobX in React (observer, Provider)
