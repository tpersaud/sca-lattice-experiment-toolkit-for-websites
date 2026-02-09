# React — Hooks

Built-in hooks, custom hooks, rules of hooks, and hook composition patterns.

→ `cs/functional/higher-order-functions.md`, `cs/functional/composition.md`

---

## Rules of Hooks

Two inviolable rules:

1. **Only call hooks at the top level** — never inside loops, conditions, or nested functions
2. **Only call hooks from React functions** — components or custom hooks (not regular functions)

```tsx
// ❌ Conditional hook — breaks React's hook order tracking
function UserProfile({ userId }: { userId?: string }) {
  if (!userId) return null;
  const user = useUser(userId); // Hook called conditionally!
}

// ✅ Move condition below hooks
function UserProfile({ userId }: { userId?: string }) {
  const user = useUser(userId ?? '');
  if (!userId) return null;
  return <div>{user.name}</div>;
}
```

---

## Built-in Hooks

### State

#### `useState`

```tsx
const [count, setCount] = useState(0);

// Functional update (when new state depends on previous)
setCount(prev => prev + 1);

// Lazy initialization (expensive initial value)
const [data, setData] = useState(() => computeExpensiveDefault());
```

#### `useReducer`

For complex state logic or when next state depends on previous.

```tsx
type Action =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'reset'; payload: number };

function reducer(state: number, action: Action): number {
  switch (action.type) {
    case 'increment': return state + 1;
    case 'decrement': return state - 1;
    case 'reset': return action.payload;
  }
}

const [count, dispatch] = useReducer(reducer, 0);
dispatch({ type: 'increment' });
```

→ `cs/architecture/state-machines.md` — useReducer models state transitions.

### Effects

#### `useEffect`

Side effects: API calls, subscriptions, DOM manipulation.

```tsx
// Run on mount + cleanup on unmount
useEffect(() => {
  const subscription = eventSource.subscribe(handler);
  return () => subscription.unsubscribe(); // Cleanup
}, []);

// Run when dependencies change
useEffect(() => {
  fetchUser(userId).then(setUser);
}, [userId]);
```

**Common mistakes:**

```tsx
// ❌ Missing dependency
useEffect(() => {
  fetchUser(userId); // userId not in deps — stale closure
}, []);

// ❌ Object/array in deps (new reference every render)
useEffect(() => { /* ... */ }, [{ id: 1 }]); // Runs every render!

// ✅ Use primitive values or useMemo for objects
useEffect(() => { /* ... */ }, [user.id]);
```

#### `useLayoutEffect`

Same as `useEffect` but fires **synchronously after DOM mutations**, before paint. Use for DOM measurements.

```tsx
useLayoutEffect(() => {
  const rect = ref.current?.getBoundingClientRect();
  setWidth(rect?.width ?? 0);
}, []);
```

### Context

#### `useContext`

```tsx
const ThemeContext = createContext<Theme>('light');

function ThemedButton() {
  const theme = useContext(ThemeContext);
  return <button className={`btn--${theme}`}>Click</button>;
}
```

### Refs

#### `useRef`

Mutable value that persists across renders without causing re-renders.

```tsx
// DOM reference
const inputRef = useRef<HTMLInputElement>(null);
useEffect(() => { inputRef.current?.focus(); }, []);

// Mutable value (no re-render)
const renderCount = useRef(0);
renderCount.current += 1;

// Previous value pattern
function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T>();
  useEffect(() => { ref.current = value; });
  return ref.current;
}
```

#### `useImperativeHandle`

Customize ref exposed to parent. Use sparingly.

```tsx
const FancyInput = forwardRef<FancyInputRef, Props>((props, ref) => {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current?.focus(),
    scrollIntoView: () => inputRef.current?.scrollIntoView(),
  }));

  return <input ref={inputRef} {...props} />;
});
```

### Performance

#### `useMemo`

Memoize **computed values**. Only use when computation is expensive or reference stability matters.

```tsx
// ✅ Expensive computation
const sortedItems = useMemo(
  () => items.sort((a, b) => a.name.localeCompare(b.name)),
  [items],
);

// ✅ Stable reference for child props (prevents unnecessary re-renders)
const filters = useMemo(() => ({ status: 'active', role }), [role]);

// ❌ Premature optimization
const doubled = useMemo(() => count * 2, [count]); // Trivial — not worth it
```

#### `useCallback`

Memoize **functions**. Same as `useMemo(() => fn, deps)`.

```tsx
// ✅ Stable callback for memoized child
const handleDelete = useCallback(
  (id: string) => dispatch({ type: 'delete', id }),
  [dispatch],
);

// Pass to React.memo'd child — won't cause re-render
<MemoizedList onDelete={handleDelete} />
```

### Identity

#### `useId`

Generate unique IDs for accessibility attributes.

```tsx
function FormField({ label }: { label: string }) {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} />
    </>
  );
}
```

### Concurrent

#### `useTransition`

Mark state updates as non-urgent. UI stays responsive during expensive re-renders.

```tsx
const [isPending, startTransition] = useTransition();

function handleSearch(query: string) {
  // Urgent: update input immediately
  setInputValue(query);

  // Non-urgent: filter large list
  startTransition(() => {
    setFilteredResults(largeList.filter(item => item.includes(query)));
  });
}

return (
  <>
    <input value={inputValue} onChange={e => handleSearch(e.target.value)} />
    {isPending ? <Spinner /> : <Results items={filteredResults} />}
  </>
);
```

→ `cs/reactive/backpressure.md` — useTransition is React's backpressure mechanism.

#### `useDeferredValue`

Defer a value update. Similar to useTransition but for values you receive (e.g., props).

```tsx
function SearchResults({ query }: { query: string }) {
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <div style={{ opacity: isStale ? 0.5 : 1 }}>
      <ExpensiveList query={deferredQuery} />
    </div>
  );
}
```

#### `useSyncExternalStore`

Subscribe to external stores (non-React state sources).

```tsx
function useWindowWidth() {
  return useSyncExternalStore(
    (callback) => {
      window.addEventListener('resize', callback);
      return () => window.removeEventListener('resize', callback);
    },
    () => window.innerWidth,
    () => 1024, // Server snapshot
  );
}
```

---

## React 19 Hooks

### `use()`

Read resources (Promises, Context) during render.

```tsx
// Read a promise (triggers Suspense)
function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise);
  return <div>{user.name}</div>;
}

// Read context (alternative to useContext)
function ThemedButton() {
  const theme = use(ThemeContext);
  return <button className={theme}>Click</button>;
}
```

### `useFormStatus`

Access parent `<form>` submission status.

```tsx
function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Saving...' : 'Save'}</button>;
}
```

### `useOptimistic`

Optimistic UI updates during async operations.

```tsx
function TodoList({ todos }: { todos: Todo[] }) {
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (state, newTodo: Todo) => [...state, { ...newTodo, pending: true }],
  );

  async function handleAdd(formData: FormData) {
    const newTodo = { id: crypto.randomUUID(), text: formData.get('text') as string };
    addOptimisticTodo(newTodo);
    await saveTodo(newTodo); // Server call
  }

  return (
    <form action={handleAdd}>
      {optimisticTodos.map(todo => (
        <div key={todo.id} style={{ opacity: todo.pending ? 0.5 : 1 }}>
          {todo.text}
        </div>
      ))}
    </form>
  );
}
```

### `useActionState`

Manage form action state.

```tsx
async function updateName(prevState: State, formData: FormData) {
  const name = formData.get('name') as string;
  if (!name) return { error: 'Name required' };
  await saveName(name);
  return { error: null };
}

function NameForm() {
  const [state, formAction, isPending] = useActionState(updateName, { error: null });
  return (
    <form action={formAction}>
      <input name="name" />
      <button disabled={isPending}>Update</button>
      {state.error && <p>{state.error}</p>}
    </form>
  );
}
```

---

## Custom Hooks

### Extraction Pattern

Extract when logic is **reused** or **complex enough** to benefit from isolation.

```tsx
// Before: logic mixed into component
function UserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    setLoading(true);
    fetchUsers()
      .then(setUsers)
      .catch(setError)
      .finally(() => setLoading(false));
  }, []);

  // ... render
}

// After: extracted hook
function useUsers() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    setLoading(true);
    fetchUsers()
      .then(setUsers)
      .catch(setError)
      .finally(() => setLoading(false));
  }, []);

  return { users, loading, error };
}

// Component is now clean
function UserList() {
  const { users, loading, error } = useUsers();
  if (loading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  return <ul>{users.map(u => <UserItem key={u.id} user={u} />)}</ul>;
}
```

### Common Custom Hooks

```tsx
// useDebounce
function useDebounce<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}

// useLocalStorage
function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

// useMediaQuery
function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(
    () => window.matchMedia(query).matches,
  );

  useEffect(() => {
    const mql = window.matchMedia(query);
    const handler = (e: MediaQueryListEvent) => setMatches(e.matches);
    mql.addEventListener('change', handler);
    return () => mql.removeEventListener('change', handler);
  }, [query]);

  return matches;
}
```

---

## Hook Composition

Hooks compose like functions — build complex behavior from simple hooks.

```tsx
// Compose useDebounce + useQuery
function useDebouncedSearch(query: string) {
  const debouncedQuery = useDebounce(query, 300);

  return useQuery({
    queryKey: ['search', debouncedQuery],
    queryFn: () => searchApi(debouncedQuery),
    enabled: debouncedQuery.length > 2,
  });
}

// Compose multiple hooks into a feature hook
function useUserDashboard() {
  const { user } = useAuth();
  const { data: stats } = useUserStats(user?.id);
  const { data: activity } = useRecentActivity(user?.id);
  const isMobile = useMediaQuery('(max-width: 768px)');

  return { user, stats, activity, isMobile };
}
```

→ `cs/functional/composition.md` — Hook composition is function composition.

---

## When to Use Which Hook

| Need | Hook | Notes |
|------|------|-------|
| Simple state | `useState` | Primitives, simple objects |
| Complex state logic | `useReducer` | State machines, multiple sub-values |
| Side effects | `useEffect` | API calls, subscriptions |
| DOM measurements | `useLayoutEffect` | Before paint |
| Shared state | `useContext` | Theme, auth, locale |
| DOM reference | `useRef` | Focus, scroll, measurements |
| Mutable value (no render) | `useRef` | Timers, previous values |
| Expensive computation | `useMemo` | Sorting, filtering large lists |
| Stable callback | `useCallback` | Passed to memoized children |
| Unique ID | `useId` | Form labels, ARIA |
| Non-urgent update | `useTransition` | Expensive re-renders |
| Deferred value | `useDeferredValue` | Received props |
| External store | `useSyncExternalStore` | Non-React state |
| Read promise/context | `use()` | React 19 |
| Form status | `useFormStatus` | React 19 |
| Optimistic UI | `useOptimistic` | React 19 |

---

## Checklist

- [ ] Hooks called at top level only (not in conditions/loops)
- [ ] Hooks called from React functions only
- [ ] useEffect dependencies are correct (no missing deps)
- [ ] useEffect cleanup functions for subscriptions/timers
- [ ] useMemo/useCallback used only when measured benefit exists
- [ ] Custom hooks prefixed with `use`
- [ ] Complex logic extracted into custom hooks

---

## See Also

- `props-and-state.md` — State patterns
- `performance.md` — When to memoize
- `testing.md` — Testing hooks with renderHook
- `../../cs/functional/higher-order-functions.md` — Hooks as HOFs
- `../../cs/functional/composition.md` — Hook composition theory
- `../../cs/reactive/backpressure.md` — useTransition/useDeferredValue
