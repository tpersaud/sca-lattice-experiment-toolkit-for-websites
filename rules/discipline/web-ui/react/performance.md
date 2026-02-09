# React — Performance

React.memo, useMemo, useCallback, Suspense, concurrent features, virtualization, and profiling.

→ `cs/optimization/memoization.md`, `cs/reactive/backpressure.md`

---

## React Rendering Model

React re-renders a component when:
1. Its **state** changes (`useState`, `useReducer`)
2. Its **parent** re-renders (props may or may not change)
3. A **context** it consumes changes

Re-rendering is not the same as DOM updates. React diffs the virtual DOM and only applies necessary DOM changes. **Most re-renders are cheap.** Optimize only when measured.

---

## Memoization

### React.memo

Prevents re-render when props haven't changed (shallow comparison).

```tsx
// ✅ Use when: component re-renders frequently with same props
const UserCard = React.memo(function UserCard({ user }: { user: User }) {
  return (
    <div>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
    </div>
  );
});

// Custom comparison
const UserCard = React.memo(
  function UserCard({ user }: { user: User }) { /* ... */ },
  (prevProps, nextProps) => prevProps.user.id === nextProps.user.id,
);
```

**When to use:**
- List items rendered by a parent that re-renders often
- Components below a frequently updating Context
- Expensive render logic

**When NOT to use:**
- Components that almost always receive new props
- Simple/cheap components (memo overhead > render cost)
- Components that render once or rarely

### useMemo

Memoize expensive computed values.

```tsx
// ✅ Expensive computation
const sortedItems = useMemo(
  () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
  [items],
);

// ✅ Stable reference for child props
const chartData = useMemo(
  () => items.map(i => ({ x: i.date, y: i.value })),
  [items],
);

// ❌ Trivial computation — not worth memoizing
const doubled = useMemo(() => count * 2, [count]);
```

### useCallback

Memoize functions passed to memoized children.

```tsx
// ✅ Stable callback for React.memo child
const handleDelete = useCallback(
  (id: string) => setItems(prev => prev.filter(i => i.id !== id)),
  [],
);

<MemoizedList items={items} onDelete={handleDelete} />
```

### Memoization Decision

```
Is the component re-rendering too often? (Measure with Profiler)
  No → Don't optimize
  Yes ↓

Is the computation expensive? (>1ms)
  Yes → useMemo
  No ↓

Is the component passing callbacks to memoized children?
  Yes → useCallback
  No ↓

Is the component itself expensive to render?
  Yes → React.memo
  No → Don't optimize
```

---

## Code Splitting

### React.lazy + Suspense

```tsx
// Route-level splitting (always do this)
const DashboardPage = React.lazy(() => import('./pages/Dashboard'));
const SettingsPage = React.lazy(() => import('./pages/Settings'));

function App() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Routes>
        <Route path="/dashboard" element={<DashboardPage />} />
        <Route path="/settings" element={<SettingsPage />} />
      </Routes>
    </Suspense>
  );
}
```

### Component-Level Splitting

```tsx
// Heavy components loaded on demand
const ChartLibrary = React.lazy(() => import('./components/Chart'));
const MarkdownEditor = React.lazy(() => import('./components/MarkdownEditor'));

function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <button onClick={() => setShowChart(true)}>Show Chart</button>
      {showChart && (
        <Suspense fallback={<ChartPlaceholder />}>
          <ChartLibrary data={chartData} />
        </Suspense>
      )}
    </div>
  );
}
```

### Named Exports with Lazy

```tsx
// React.lazy only supports default exports by default
// For named exports, use wrapper:
const UserTable = React.lazy(() =>
  import('./components/DataTable').then(module => ({
    default: module.UserTable,
  })),
);
```

---

## Concurrent Features

### useTransition

Mark updates as non-urgent. Keeps UI responsive during expensive state changes.

```tsx
const [isPending, startTransition] = useTransition();

function handleSearch(query: string) {
  setInputValue(query); // Urgent — update input immediately

  startTransition(() => {
    setSearchResults(filterLargeDataset(query)); // Non-urgent — can be interrupted
  });
}

return (
  <>
    <input value={inputValue} onChange={e => handleSearch(e.target.value)} />
    {isPending && <Spinner />}
    <ResultsList results={searchResults} />
  </>
);
```

→ `cs/reactive/backpressure.md` — useTransition is React's backpressure mechanism.

### useDeferredValue

Defer a value that comes from outside (props, context):

```tsx
function SearchResults({ query }: { query: string }) {
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  const results = useMemo(
    () => filterLargeDataset(deferredQuery),
    [deferredQuery],
  );

  return (
    <div style={{ opacity: isStale ? 0.7 : 1 }}>
      <ResultsList results={results} />
    </div>
  );
}
```

### When to Use Concurrent Features

| Scenario | Solution |
|----------|----------|
| Expensive filter/sort on user input | `useTransition` |
| Expensive child receives fast-changing prop | `useDeferredValue` |
| Tab switching with heavy content | `useTransition` |
| Typeahead search | `useTransition` + debounce |

---

## Virtualization

Render only visible items for large lists.

### react-window

```tsx
import { FixedSizeList } from 'react-window';

function VirtualList({ items }: { items: Item[] }) {
  return (
    <FixedSizeList
      height={600}
      width="100%"
      itemCount={items.length}
      itemSize={50}
    >
      {({ index, style }) => (
        <div style={style}>
          <ItemRow item={items[index]} />
        </div>
      )}
    </FixedSizeList>
  );
}
```

### react-virtuoso

```tsx
import { Virtuoso } from 'react-virtuoso';

function VirtualList({ items }: { items: Item[] }) {
  return (
    <Virtuoso
      style={{ height: 600 }}
      data={items}
      itemContent={(index, item) => <ItemRow item={item} />}
    />
  );
}
```

### When to Virtualize

| List size | Action |
|-----------|--------|
| < 100 items | No virtualization needed |
| 100–1000 items | Consider if items are complex |
| > 1000 items | Virtualize |
| Infinite scroll | Always virtualize |

---

## Bundle Analysis

### webpack-bundle-analyzer

```bash
# With Vite
npx vite-bundle-visualizer

# With webpack
npx webpack-bundle-analyzer dist/stats.json
```

### source-map-explorer

```bash
npx source-map-explorer dist/assets/*.js
```

### Bundle Budgets

```json
// package.json scripts
{
  "scripts": {
    "build": "vite build",
    "analyze": "vite build && npx vite-bundle-visualizer",
    "size-check": "vite build && npx bundlesize"
  }
}
```

| Budget | Target |
|--------|--------|
| Initial JS | < 200kb (gzipped) |
| Per-route chunk | < 50kb (gzipped) |
| Total CSS | < 50kb (gzipped) |
| Largest dependency | < 100kb (gzipped) |

### Tree Shaking

```tsx
// ✅ Named imports — tree shakeable
import { format, parseISO } from 'date-fns';

// ❌ Default import — may include entire library
import _ from 'lodash';

// ✅ Named import from lodash
import debounce from 'lodash/debounce';
```

---

## Image Optimization

### Lazy Loading

```tsx
// Native lazy loading
<img src="photo.jpg" alt="Photo" loading="lazy" />

// With dimensions to prevent CLS
<img src="photo.jpg" alt="Photo" loading="lazy" width={800} height={600} />
```

### Responsive Images

```tsx
<picture>
  <source srcSet="photo.avif" type="image/avif" />
  <source srcSet="photo.webp" type="image/webp" />
  <img src="photo.jpg" alt="Photo" loading="lazy" width={800} height={600} />
</picture>
```

### Priority Hints

```tsx
// Above-the-fold hero image — don't lazy load
<img src="hero.jpg" alt="Hero" fetchPriority="high" />

// Below-the-fold — lazy load
<img src="content.jpg" alt="Content" loading="lazy" fetchPriority="low" />
```

---

## React Profiler

### DevTools Profiler

1. Open React DevTools → Profiler tab
2. Click Record → interact with app → Stop
3. Analyze: flame graph shows component render times
4. Look for: unnecessary re-renders, slow components

### Profiler API

```tsx
import { Profiler } from 'react';

function onRender(
  id: string,
  phase: 'mount' | 'update',
  actualDuration: number,
) {
  if (actualDuration > 16) { // > 1 frame (16ms)
    console.warn(`Slow render: ${id} (${phase}) took ${actualDuration}ms`);
  }
}

<Profiler id="UserList" onRender={onRender}>
  <UserList />
</Profiler>
```

### why-did-you-render

Development tool to detect unnecessary re-renders:

```tsx
// src/wdyr.ts (import before React)
import React from 'react';
import whyDidYouRender from '@welldone-software/why-did-you-render';

if (process.env.NODE_ENV === 'development') {
  whyDidYouRender(React, { trackAllPureComponents: true });
}

// Mark specific components
UserList.whyDidYouRender = true;
```

---

## Performance Checklist

### Rendering
- [ ] React.memo only on measured bottlenecks
- [ ] useMemo/useCallback for expensive computations and memoized children
- [ ] No unnecessary re-renders (verify with Profiler)
- [ ] Lists use stable keys (not index)
- [ ] Large lists virtualized (> 100 complex items)

### Loading
- [ ] Route-level code splitting (React.lazy)
- [ ] Heavy components lazy-loaded
- [ ] Images lazy loaded with dimensions
- [ ] Above-the-fold images have `fetchPriority="high"`
- [ ] Tree shaking verified (named imports)

### Bundle
- [ ] Bundle analyzed (no unexpected large deps)
- [ ] Initial JS < 200kb gzipped
- [ ] No duplicate dependencies
- [ ] Dynamic imports for optional features

### Runtime
- [ ] useTransition for expensive state updates
- [ ] Debounced/throttled user inputs
- [ ] Web Workers for CPU-heavy tasks
- [ ] No memory leaks (cleanup in useEffect)

### Monitoring
- [ ] Core Web Vitals tracked (LCP, INP, CLS)
- [ ] Lighthouse score > 90
- [ ] Bundle size tracked in CI

---

## See Also

- `hooks.md` — useMemo, useCallback, useTransition
- `routing.md` — Code splitting, preloading
- `data-fetching.md` — Suspense, caching
- `debugging.md` — React Profiler, DevTools
- `playbooks/performance.md` — Step-by-step performance audit
- `../../cs/optimization/memoization.md` — Memoization theory
- `../../cs/reactive/backpressure.md` — Backpressure (useTransition)
