# React — MobX

Observable state, actions, computed values, reactions, and mobx-react-lite integration.

→ `lang/javascript/mobx.md` (framework-agnostic API reference), `patterns/behavioral/observer.md`, `cs/reactive/signals.md`

---

## When to Use MobX

- Prefer OOP-style mutable state over functional immutable patterns
- Complex derived state (computed values auto-track dependencies)
- Fine-grained reactivity needed (only affected components re-render)
- Team familiar with observable patterns (Angular/RxJS background)
- Rapid prototyping (less boilerplate than Redux)

**Don't use MobX when:**

- Team prefers functional patterns (use Zustand/Redux)
- App is simple (useState/Context is enough)
- Need time-travel debugging (Redux is better)
- Server data management (use TanStack Query)

---

## Core Concepts

```
Observable State ─── Actions ──→ State Changes
       │                              │
       └──── Computed Values ←────────┘
                    │
                    └──→ Reactions (autorun, observer)
```

| Concept        | Purpose                                               | Analogy                                  |
| -------------- | ----------------------------------------------------- | ---------------------------------------- |
| **Observable** | Trackable state                                       | Angular Signal / RxJS BehaviorSubject    |
| **Action**     | State mutation (only way to change state)             | NgRx action + reducer combined           |
| **Computed**   | Derived value (auto-cached)                           | Angular computed signal / createSelector |
| **Reaction**   | Side effect on state change                           | RxJS subscribe / useEffect               |
| **Observer**   | React component that re-renders on observable changes | Async pipe                               |

---

## Store Pattern

### makeAutoObservable

```tsx
import { makeAutoObservable, runInAction } from 'mobx';

class UserStore {
  users: User[] = [];
  selectedUserId: string | null = null;
  filter = '';
  loading = false;
  error: string | null = null;

  constructor() {
    makeAutoObservable(this);
    // Automatically:
    // - Properties → observable
    // - Getters → computed
    // - Methods → action
    // - Async methods → flow (with flow annotation)
  }

  // Computed (getter) — auto-cached, recalculates only when dependencies change
  get filteredUsers(): User[] {
    if (!this.filter) return this.users;
    return this.users.filter((u) =>
      u.name.toLowerCase().includes(this.filter.toLowerCase()),
    );
  }

  get selectedUser(): User | undefined {
    return this.users.find((u) => u.id === this.selectedUserId);
  }

  get userCount(): number {
    return this.users.length;
  }

  // Actions — only way to modify state
  setFilter(filter: string): void {
    this.filter = filter;
  }

  selectUser(id: string): void {
    this.selectedUserId = id;
  }

  addUser(user: User): void {
    this.users.push(user); // Direct mutation is fine in MobX
  }

  removeUser(id: string): void {
    this.users = this.users.filter((u) => u.id !== id);
  }

  // Async action — use runInAction for state updates after await
  async fetchUsers(): Promise<void> {
    this.loading = true;
    this.error = null;
    try {
      const response = await api.getUsers();
      runInAction(() => {
        this.users = response.data;
        this.loading = false;
      });
    } catch (error) {
      runInAction(() => {
        this.error = (error as Error).message;
        this.loading = false;
      });
    }
  }
}
```

> **`runInAction`:** Required for state updates after `await` because the code after `await` runs in a new microtask — MobX can't track it as part of the original action.

### makeObservable (Explicit Annotations)

For more control or when `makeAutoObservable` doesn't fit:

```tsx
import { makeObservable, observable, computed, action } from 'mobx';

class TodoStore {
  todos: Todo[] = [];

  constructor() {
    makeObservable(this, {
      todos: observable,
      completedCount: computed,
      addTodo: action,
      toggleTodo: action,
    });
  }

  get completedCount(): number {
    return this.todos.filter((t) => t.completed).length;
  }

  addTodo(text: string): void {
    this.todos.push({ id: crypto.randomUUID(), text, completed: false });
  }

  toggleTodo(id: string): void {
    const todo = this.todos.find((t) => t.id === id);
    if (todo) todo.completed = !todo.completed;
  }
}
```

---

## React Integration (mobx-react-lite)

### observer HOC

Wrap components that read observable state:

```tsx
import { observer } from 'mobx-react-lite';

const UserList = observer(function UserList() {
  const store = useUserStore();

  if (store.loading) return <Spinner />;
  if (store.error) return <ErrorMessage message={store.error} />;

  return (
    <ul>
      {store.filteredUsers.map((user) => (
        <UserItem key={user.id} user={user} />
      ))}
    </ul>
  );
});
```

**Rules:**

- Wrap any component that reads observables with `observer`
- `observer` creates fine-grained subscriptions — only re-renders when read observables change
- Forgetting `observer` means component won't react to state changes

### Providing Stores

```tsx
// Context-based (recommended for React)
const UserStoreContext = createContext<UserStore | null>(null);

function UserStoreProvider({ children }: { children: React.ReactNode }) {
  const [store] = useState(() => new UserStore());
  return (
    <UserStoreContext.Provider value={store}>
      {children}
    </UserStoreContext.Provider>
  );
}

function useUserStore(): UserStore {
  const store = useContext(UserStoreContext);
  if (!store)
    throw new Error('useUserStore must be used within UserStoreProvider');
  return store;
}
```

### Local Observable State

For component-local observable state (alternative to useState for complex local state):

```tsx
import { useLocalObservable } from 'mobx-react-lite';

const FormComponent = observer(function FormComponent() {
  const form = useLocalObservable(() => ({
    name: '',
    email: '',
    get isValid() {
      return this.name.length > 0 && this.email.includes('@');
    },
    setName(name: string) {
      this.name = name;
    },
    setEmail(email: string) {
      this.email = email;
    },
  }));

  return (
    <form>
      <input value={form.name} onChange={(e) => form.setName(e.target.value)} />
      <input
        value={form.email}
        onChange={(e) => form.setEmail(e.target.value)}
      />
      <button disabled={!form.isValid}>Submit</button>
    </form>
  );
});
```

---

## Reactions

### autorun

Runs immediately and re-runs whenever observed values change:

```tsx
import { autorun } from 'mobx';

// Logging
const dispose = autorun(() => {
  console.log(`User count: ${store.userCount}`);
});

// Cleanup when done
dispose();
```

### reaction

Runs only when a specific tracked value changes:

```tsx
import { reaction } from 'mobx';

const dispose = reaction(
  () => store.selectedUserId, // Data function — what to track
  (userId, previousUserId) => {
    // Effect function — what to do
    if (userId) {
      analytics.track('user_selected', { userId });
    }
  },
);
```

### when

Runs once when a condition becomes true:

```tsx
import { when } from 'mobx';

// Promise-based
await when(() => store.users.length > 0);
console.log('Users loaded!');

// Callback-based
const dispose = when(
  () => store.error !== null,
  () => showErrorNotification(store.error!),
);
```

### Using Reactions in React

```tsx
const UserWatcher = observer(function UserWatcher() {
  const store = useUserStore();

  useEffect(() => {
    // Reaction tied to component lifecycle
    const dispose = reaction(
      () => store.selectedUser,
      (user) => {
        if (user) document.title = `${user.name} - App`;
      },
    );
    return dispose; // Cleanup on unmount
  }, [store]);

  return null; // Or some UI
});
```

---

## MobX vs Redux Decision Matrix

| Criteria                   | MobX                                        | Redux (RTK)                                |
| -------------------------- | ------------------------------------------- | ------------------------------------------ |
| **Mental model**           | Mutable, observable                         | Immutable, action → reducer                |
| **Boilerplate**            | Low                                         | Medium (RTK reduces it)                    |
| **Learning curve**         | Low (familiar to OOP devs)                  | Medium                                     |
| **Derived state**          | Computed (auto-tracked)                     | createSelector (manual deps)               |
| **Async**                  | runInAction / flow                          | createAsyncThunk / RTK Query               |
| **DevTools**               | MobX DevTools (less mature)                 | Redux DevTools (excellent)                 |
| **Time travel**            | Limited                                     | Built-in                                   |
| **Performance**            | Fine-grained (per-observable)               | Selector-based                             |
| **Bundle size**            | ~15kb                                       | ~10kb (RTK)                                |
| **Predictability**         | Implicit tracking (magic)                   | Explicit data flow                         |
| **Migration from Angular** | Familiar (observable pattern)               | Different paradigm                         |
| **Best for**               | Rapid dev, OOP teams, complex derived state | Large teams, auditability, strict patterns |

---

## Common Pitfalls

### Forgetting `observer`

```tsx
// ❌ Won't re-render when store changes
function UserList() {
  const store = useUserStore();
  return <div>{store.userCount}</div>; // Stale!
}

// ✅ Wrapped with observer
const UserList = observer(function UserList() {
  const store = useUserStore();
  return <div>{store.userCount}</div>; // Reactive!
});
```

### Destructuring Observables

```tsx
// ❌ Breaks reactivity — destructured values are plain values
const UserInfo = observer(function UserInfo() {
  const { name, email } = useUserStore().selectedUser!;
  // name and email are now plain strings — not tracked
  return <div>{name}</div>;
});

// ✅ Access via store reference
const UserInfo = observer(function UserInfo() {
  const store = useUserStore();
  const user = store.selectedUser;
  return <div>{user?.name}</div>; // Tracked via user reference
});
```

### Missing `runInAction` After Await

```tsx
// ❌ State update not tracked as action
async fetchUsers() {
  this.loading = true; // ✅ In action context
  const data = await api.getUsers();
  this.users = data; // ❌ After await — not in action context
}

// ✅ Wrap post-await mutations
async fetchUsers() {
  this.loading = true;
  const data = await api.getUsers();
  runInAction(() => {
    this.users = data;
    this.loading = false;
  });
}
```

---

## Checklist

- [ ] All components reading observables wrapped with `observer`
- [ ] Stores use `makeAutoObservable` or `makeObservable`
- [ ] Post-`await` state updates wrapped in `runInAction`
- [ ] Computed values used for derived state (not manual calculation)
- [ ] Reactions disposed on cleanup (useEffect return)
- [ ] Don't destructure observables in observer components
- [ ] Stores provided via Context (not global singletons in React)
- [ ] `configure({ enforceActions: 'always' })` in development

---

## See Also

- `state-management.md` — Comparison with Context, Zustand, Jotai
- `redux.md` — Redux alternative
- `hooks.md` — React hooks that MobX complements
- `../../patterns/behavioral/observer.md` — Observer pattern theory
- `../../cs/reactive/signals.md` — Signals (similar reactive model)
- `../../cs/reactive/streams.md` — Reactive streams theory
