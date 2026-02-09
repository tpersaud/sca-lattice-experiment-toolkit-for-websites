# React Playbook — Performance

Step-by-step guide for auditing and optimizing React application performance.

→ `cs/optimization/`

---

## Step 1: Measure Baseline

Before optimizing anything, establish metrics.

### Lighthouse

```bash
# CLI
npx lighthouse http://localhost:5173 --output=html --output-path=./lighthouse.html

# Or use Chrome DevTools → Lighthouse tab
```

Target scores:

| Category | Target |
|----------|--------|
| Performance | > 90 |
| Accessibility | 100 |
| Best Practices | > 95 |
| SEO (if public) | > 95 |

### Core Web Vitals

| Metric | Target | What It Measures |
|--------|--------|-----------------|
| LCP | < 2.5s | Largest contentful paint (loading) |
| INP | < 200ms | Interaction to next paint (responsiveness) |
| CLS | < 0.1 | Cumulative layout shift (visual stability) |

### React Profiler Baseline

1. Open React DevTools → Profiler
2. Record a typical user flow (page load → navigate → interact)
3. Note: total render time per commit, slowest components, re-render count

---

## Step 2: Bundle Analysis

### Analyze

```bash
# Vite
npx vite-bundle-visualizer

# Or source-map-explorer
npx vite build --sourcemap
npx source-map-explorer dist/assets/*.js
```

### Common Issues

| Issue | Fix |
|-------|-----|
| Large dependency (moment.js, lodash full) | Replace with lighter alternative (date-fns, lodash-es) |
| Duplicate dependency versions | Deduplicate in package-lock.json |
| Unused exports included | Verify tree shaking (named imports) |
| Single large chunk | Split via React.lazy |

### Budget Targets

| Metric | Warning | Error |
|--------|---------|-------|
| Initial JS (gzipped) | > 150kb | > 250kb |
| Per-route chunk | > 30kb | > 80kb |
| Largest single dep | > 50kb | > 100kb |
| Total CSS | > 30kb | > 60kb |

---

## Step 3: Code Splitting Audit

### Route-Level (Required)

Every page-level route should be lazy loaded:

```tsx
// ✅ Lazy route
const Dashboard = React.lazy(() => import('./pages/Dashboard'));

// ❌ Eagerly loaded route
import Dashboard from './pages/Dashboard';
```

### Audit Checklist

- [ ] All page routes use `React.lazy`
- [ ] Heavy components (charts, editors, PDF viewers) lazy loaded
- [ ] Large optional dependencies dynamically imported
- [ ] Suspense fallbacks provide meaningful loading states
- [ ] Preloading configured for predictable navigation (hover, idle)

### Verify in Network Tab

1. Open DevTools → Network
2. Navigate between routes
3. Verify separate chunks load per route
4. Check chunk sizes align with budgets

---

## Step 4: Re-Render Audit

### Install why-did-you-render

```tsx
// src/wdyr.ts — import FIRST in main.tsx
import React from 'react';
import whyDidYouRender from '@welldone-software/why-did-you-render';

if (process.env.NODE_ENV === 'development') {
  whyDidYouRender(React, {
    trackAllPureComponents: true,
    logOnDifferentValues: true,
  });
}
```

### Common Re-Render Causes

| Cause | Fix |
|-------|-----|
| Parent re-renders → all children re-render | `React.memo` on expensive children |
| New object/array reference in props | `useMemo` for stable reference |
| New callback reference in props | `useCallback` for stable function |
| Context update re-renders all consumers | Split context by update frequency |
| State at wrong level (too high) | Colocate state lower in tree |

### Profiler Workflow

```
1. Record in React Profiler
2. Find commits with many re-rendered components
3. Click component → "Why did this render?"
4. If "Props changed" → check which prop → stabilize with useMemo/useCallback
5. If "Parent rendered" → consider React.memo on this component
6. If "Context changed" → split or memoize context value
7. Re-profile to verify improvement
```

### Impact Priority

Fix re-renders in this order:

1. **List items** — N items × re-render cost = biggest impact
2. **Components with expensive children** — cascading cost
3. **Components reading frequently-changing context** — broad impact
4. **Individual expensive components** — localized impact

---

## Step 5: Data Fetching Optimization

### Audit

| Question | If No → Fix |
|----------|-------------|
| Using TanStack Query / SWR? | Migrate from manual useEffect + useState |
| staleTime configured? | Set appropriate staleTime (avoid unnecessary refetches) |
| Prefetching on navigation? | Add `queryClient.prefetchQuery` on hover/idle |
| Optimistic updates for mutations? | Add `onMutate` for instant feedback |
| Waterfall requests? | Use `Promise.all` or parallel queries |

### Eliminate Waterfalls

```tsx
// ❌ Waterfall: user loads → then posts load → then comments load
const { data: user } = useQuery({ queryKey: ['user'] });
const { data: posts } = useQuery({
  queryKey: ['posts', user?.id],
  enabled: !!user, // Waits for user
});

// ✅ Parallel: load user + posts simultaneously via loader
function dashboardLoader() {
  return defer({
    user: fetchUser(),
    posts: fetchPosts(), // Starts immediately, not after user
  });
}
```

### Cache Strategy

| Data Type | staleTime | gcTime | Refetch |
|-----------|-----------|--------|---------|
| User profile | 5 min | 30 min | On window focus |
| List data | 1 min | 10 min | On window focus |
| Static config | 1 hour | 24 hours | Manual only |
| Real-time data | 0 | 5 min | Polling / WebSocket |

---

## Step 6: Image and Asset Optimization

### Images

- [ ] All images below the fold use `loading="lazy"`
- [ ] Hero/above-fold images have `fetchPriority="high"`
- [ ] All images have explicit `width` and `height` (prevents CLS)
- [ ] Serving AVIF/WebP with fallbacks
- [ ] Images appropriately sized (not serving 4000px image in 400px container)
- [ ] Responsive `srcSet` for different viewport sizes

### Fonts

```css
/* Preload critical fonts */
@font-face {
  font-family: 'Inter';
  src: url('/fonts/Inter.woff2') format('woff2');
  font-display: swap; /* Prevent FOIT */
}
```

```html
<link rel="preload" href="/fonts/Inter.woff2" as="font" type="font/woff2" crossorigin>
```

- [ ] `font-display: swap` on all custom fonts
- [ ] Fonts preloaded via `<link rel="preload">`
- [ ] Subset fonts if using limited character sets
- [ ] Self-hosted (not Google Fonts CDN) for privacy/performance

### Third-Party Scripts

- [ ] Analytics loaded after consent (not blocking)
- [ ] Third-party scripts deferred or async
- [ ] No unused third-party scripts
- [ ] Third-party impact measured (Chrome DevTools → Performance → Bottom-Up)

---

## Step 7: Continuous Monitoring

### CI Integration

```yaml
# Bundle size check in CI
- name: Build
  run: npm run build

- name: Bundle size check
  run: |
    BUNDLE_SIZE=$(du -sk dist/assets/*.js | awk '{sum += $1} END {print sum}')
    if [ $BUNDLE_SIZE -gt 250 ]; then
      echo "Bundle size exceeded: ${BUNDLE_SIZE}kb"
      exit 1
    fi
```

### Performance Budget in Vite

```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          router: ['react-router-dom'],
          query: ['@tanstack/react-query'],
        },
      },
    },
    chunkSizeWarningLimit: 250, // kb
  },
});
```

### Monitoring Tools

| Tool | What It Monitors | Cost |
|------|-----------------|------|
| Chrome UX Report (CrUX) | Real user Core Web Vitals | Free |
| web-vitals library | Runtime CWV collection | Free |
| Lighthouse CI | Automated Lighthouse in CI | Free |
| Sentry Performance | Real user transactions | Paid |
| Datadog RUM | Real user monitoring | Paid |

### web-vitals Library

```tsx
import { onLCP, onINP, onCLS } from 'web-vitals';

function reportWebVitals() {
  onLCP(console.log);
  onINP(console.log);
  onCLS(console.log);
}
```

---

## Impact Matrix

| Optimization | Effort | Impact | Priority |
|-------------|--------|--------|----------|
| Route-level code splitting | Low | High | P0 |
| Image lazy loading + dimensions | Low | High | P0 |
| TanStack Query (replace manual fetch) | Medium | High | P0 |
| Bundle analysis + tree shaking | Low | Medium-High | P1 |
| Font optimization | Low | Medium | P1 |
| React.memo on list items | Low | Medium | P1 |
| Virtualization for long lists | Medium | High (if applicable) | P1 |
| useTransition for heavy updates | Low | Medium | P2 |
| Prefetching routes/data | Medium | Medium | P2 |
| Web Workers for CPU tasks | High | High (if applicable) | P2 |
| SSR / pre-rendering | High | High (if SEO needed) | P2 |
| Custom preloading strategy | Medium | Low-Medium | P3 |

---

## Performance Checklist

### Loading
- [ ] Initial bundle < 200kb gzipped
- [ ] All routes lazy loaded
- [ ] Images optimized (lazy, dimensions, modern formats)
- [ ] Fonts preloaded with `font-display: swap`
- [ ] No render-blocking third-party scripts

### Rendering
- [ ] No unnecessary re-renders (verified with Profiler)
- [ ] React.memo on measured bottleneck components
- [ ] Long lists virtualized
- [ ] useTransition for heavy state updates

### Data
- [ ] Server state via TanStack Query (not manual)
- [ ] Cache configured (staleTime, gcTime)
- [ ] No waterfall requests
- [ ] Prefetching for predictable navigation

### Monitoring
- [ ] Lighthouse score > 90 (Performance)
- [ ] Core Web Vitals passing
- [ ] Bundle size tracked in CI
- [ ] Performance regression alerts configured

---

## See Also

- `../performance.md` — React performance APIs (memo, useMemo, etc.)
- `../routing.md` — Code splitting, preloading
- `../data-fetching.md` — TanStack Query caching
- `../debugging.md` — React Profiler usage
- `../../../cs/optimization/memoization.md` — Memoization theory
- `../../../cs/reactive/backpressure.md` — Backpressure (useTransition)
