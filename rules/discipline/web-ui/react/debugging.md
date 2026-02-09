# React — Debugging

React DevTools, profiler, common pitfalls, error boundaries, and source maps.

---

## React DevTools

### Components Tab

- **Component tree** — inspect hierarchy, props, state, hooks
- **Search** — find components by name
- **Highlight updates** — Settings → "Highlight updates when components render"
- **Props/State editing** — click a value to edit in real-time

### Profiler Tab

1. Click **Record** → interact with app → **Stop**
2. **Flame graph** — each bar is a component render; width = duration
3. **Ranked view** — components sorted by render time
4. **Why did this render?** — Enable in Profiler settings

### Profiler Workflow

```
1. Identify slow interaction (user reports lag)
2. Open Profiler → Record → reproduce interaction → Stop
3. Find commits with long render times (> 16ms = dropped frame)
4. Identify which components re-rendered unnecessarily
5. Verify: did props actually change? Check "Why did this render?"
6. Fix: React.memo, useMemo, useCallback, or restructure
7. Re-profile to confirm improvement
```

---

## Console Debugging

### Component State

```tsx
// Temporary: log state changes
useEffect(() => {
  console.log('Users updated:', users);
}, [users]);

// Temporary: log renders
console.log('UserList render', { filter, userCount: users.length });
```

### useDebugValue

Label custom hooks in DevTools:

```tsx
function useAuth() {
  const [user, setUser] = useState<User | null>(null);

  useDebugValue(user ? `Logged in: ${user.name}` : 'Not logged in');

  // ... rest of hook
  return { user };
}
```

### Breakpoint Debugging

```tsx
// Conditional breakpoint
function handleClick(item: Item) {
  if (item.id === 'problem-id') {
    debugger; // Pauses here only for this item
  }
  processItem(item);
}
```

---

## Strict Mode

React's Strict Mode intentionally double-invokes certain functions in development to surface bugs:

```tsx
// main.tsx
<React.StrictMode>
  <App />
</React.StrictMode>
```

### What Gets Double-Invoked

| Function | Double-invoked? | Why |
|----------|----------------|-----|
| Component body (render) | ✅ | Detect impure rendering |
| `useState` initializer | ✅ | Detect side effects in init |
| `useReducer` reducer | ✅ | Detect impure reducers |
| `useEffect` setup + cleanup | ✅ | Detect missing cleanup |
| `useMemo` / `useCallback` | ✅ | Detect impure computations |
| Event handlers | ❌ | Not related to rendering |

### Common Strict Mode Confusion

```tsx
// ❌ Appears broken in Strict Mode — effect runs twice
useEffect(() => {
  const subscription = api.subscribe(handler);
  return () => subscription.unsubscribe(); // Cleanup is required!
}, []);

// ✅ With proper cleanup, double-invoke is harmless:
// Mount → setup → cleanup → setup (Strict Mode)
// Real behavior: Mount → setup, Unmount → cleanup
```

**Rule:** If Strict Mode breaks your code, your code has a bug. Fix the code, don't disable Strict Mode.

---

## Common Pitfalls

### 1. Stale Closures

```tsx
// ❌ count is captured at creation time — always 0
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => {
      setCount(count + 1); // Always 0 + 1 = 1
    }, 1000);
    return () => clearInterval(timer);
  }, []); // Empty deps — closure captures initial count
}

// ✅ Use functional update
useEffect(() => {
  const timer = setInterval(() => {
    setCount(prev => prev + 1); // Uses latest value
  }, 1000);
  return () => clearInterval(timer);
}, []);
```

### 2. Infinite Re-Render Loop

```tsx
// ❌ setState during render
function Bad() {
  const [count, setCount] = useState(0);
  setCount(count + 1); // Triggers re-render → setState → re-render → ...
}

// ❌ Object/array in deps (new reference every render)
useEffect(() => {
  fetchData(options);
}, [{ page: 1, limit: 10 }]); // New object every render!

// ✅ Use primitive deps or useMemo
const options = useMemo(() => ({ page: 1, limit: 10 }), []);
useEffect(() => { fetchData(options); }, [options]);
```

### 3. Missing Dependency

```tsx
// ❌ ESLint warns: userId is missing from deps
useEffect(() => {
  fetchUser(userId).then(setUser);
}, []); // Stale userId!

// ✅ Include all dependencies
useEffect(() => {
  fetchUser(userId).then(setUser);
}, [userId]);
```

### 4. Wrong Key on Lists

```tsx
// ❌ Index as key — bugs on reorder/delete
{items.map((item, i) => <Item key={i} data={item} />)}

// ✅ Stable unique ID
{items.map(item => <Item key={item.id} data={item} />)}
```

### 5. useEffect for Derived State

```tsx
// ❌ Extra render cycle
const [items, setItems] = useState<Item[]>([]);
const [total, setTotal] = useState(0);
useEffect(() => {
  setTotal(items.reduce((sum, i) => sum + i.price, 0));
}, [items]);

// ✅ Derive during render
const total = items.reduce((sum, i) => sum + i.price, 0);
// Or useMemo if expensive:
const total = useMemo(() => items.reduce((sum, i) => sum + i.price, 0), [items]);
```

### 6. Memory Leaks

```tsx
// ❌ No cleanup — subscription persists after unmount
useEffect(() => {
  const ws = new WebSocket('wss://api.example.com');
  ws.onmessage = (event) => setMessages(prev => [...prev, event.data]);
  // Missing: return () => ws.close();
}, []);

// ✅ Always clean up
useEffect(() => {
  const ws = new WebSocket('wss://api.example.com');
  ws.onmessage = (event) => setMessages(prev => [...prev, event.data]);
  return () => ws.close();
}, []);

// ❌ setState on unmounted component (fetch race condition)
useEffect(() => {
  fetchData().then(setData); // Component may unmount before resolve
}, []);

// ✅ Use AbortController
useEffect(() => {
  const controller = new AbortController();
  fetchData({ signal: controller.signal })
    .then(setData)
    .catch(err => {
      if (err.name !== 'AbortError') throw err;
    });
  return () => controller.abort();
}, []);
```

---

## Error Boundaries

### Class-Based (Built-in)

```tsx
class ErrorBoundary extends Component<
  { fallback: React.ReactNode; children: React.ReactNode },
  { hasError: boolean; error: Error | null }
> {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // Log to error tracking service
    errorTracker.captureException(error, { extra: info });
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}

// Usage
<ErrorBoundary fallback={<ErrorPage />}>
  <App />
</ErrorBoundary>
```

### react-error-boundary (Library)

```tsx
import { ErrorBoundary } from 'react-error-boundary';

function ErrorFallback({ error, resetErrorBoundary }: FallbackProps) {
  return (
    <div role="alert">
      <h2>Something went wrong</h2>
      <pre>{error.message}</pre>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

<ErrorBoundary
  FallbackComponent={ErrorFallback}
  onError={(error, info) => errorTracker.captureException(error)}
  onReset={() => queryClient.invalidateQueries()}
>
  <App />
</ErrorBoundary>
```

### Granular Error Boundaries

```tsx
function Dashboard() {
  return (
    <div>
      <ErrorBoundary fallback={<ChartError />}>
        <Chart />
      </ErrorBoundary>

      <ErrorBoundary fallback={<ListError />}>
        <UserList />
      </ErrorBoundary>

      {/* Each section fails independently */}
    </div>
  );
}
```

**Note:** Error boundaries only catch errors during rendering, lifecycle methods, and constructors. They do NOT catch errors in event handlers, async code, or SSR. Use try/catch for those.

---

## Source Maps

### Development

Source maps are enabled by default in Vite/webpack dev mode.

### Production

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    sourcemap: 'hidden', // Generate but don't reference in bundle
  },
});
```

- **`true`** — generates `.map` files, references them in bundle (exposes source)
- **`'hidden'`** — generates `.map` files, no reference in bundle (upload to error tracker)
- **`false`** — no source maps

**Recommendation:** Use `'hidden'` and upload source maps to your error tracking service (Sentry, Datadog, etc.). Never serve source maps publicly in production.

---

## Debugging Checklist

- [ ] React DevTools installed
- [ ] Strict Mode enabled (don't disable for "double render" issues)
- [ ] Error boundaries at route and section level
- [ ] Error tracking service configured (Sentry, Datadog, etc.)
- [ ] Source maps uploaded to error tracker (not served publicly)
- [ ] No console.log in production (use proper logging)
- [ ] useEffect cleanup for all subscriptions/timers
- [ ] ESLint react-hooks/exhaustive-deps enabled (catches stale closures)

---

## See Also

- `hooks.md` — useEffect cleanup, dependency rules
- `performance.md` — React Profiler for performance debugging
- `testing.md` — Test-driven debugging
- `best-practices.md` — Anti-patterns that cause bugs
- `../../core/03-error-model.md` — Error classification
- `../../core/05-observability-baseline.md` — Production monitoring
