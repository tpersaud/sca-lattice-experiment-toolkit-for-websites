# Playbook: Angular Performance Audit

Step-by-step guide for measuring, diagnosing, and optimizing Angular application performance.

---

## Step 1: Measure Baseline

### Lighthouse

```bash
# Run Lighthouse audit (Chrome DevTools → Lighthouse tab)
# Or CLI:
npx lighthouse https://your-app.com --output html --output-path ./report.html

# Key metrics:
# - First Contentful Paint (FCP)     → < 1.8s
# - Largest Contentful Paint (LCP)   → < 2.5s
# - Total Blocking Time (TBT)        → < 200ms
# - Cumulative Layout Shift (CLS)    → < 0.1
# - Time to Interactive (TTI)        → < 3.8s
```

### Angular Profiler

```
1. Open Angular DevTools → Profiler tab
2. Click "Start recording"
3. Perform the slow interaction (navigate, filter, scroll)
4. Click "Stop recording"
5. Analyze:
   - Total CD cycles and their duration
   - Which components are checked in each cycle
   - Which components are slowest
```

### Runtime Metrics

```typescript
// Measure specific operations
const start = performance.now();
// ... operation ...
const duration = performance.now() - start;
console.log(`Operation took ${duration.toFixed(2)}ms`);

// Performance Observer for long tasks
const observer = new PerformanceObserver((list) => {
  list.getEntries().forEach(entry => {
    if (entry.duration > 50) {
      console.warn(`Long task: ${entry.duration.toFixed(0)}ms`, entry);
    }
  });
});
observer.observe({ entryTypes: ['longtask'] });
```

---

## Step 2: Bundle Analysis

### Source Map Explorer

```bash
# Build with source maps
ng build --source-map

# Analyze main bundle
npx source-map-explorer dist/your-app/main.js

# Analyze all bundles
npx source-map-explorer dist/your-app/*.js
```

### What to Look For

```
Red flags in bundle analysis:
├── moment.js (330KB) → Replace with date-fns or dayjs
├── lodash (full, 70KB) → Import specific functions: lodash-es/debounce
├── rxjs (full) → Should be tree-shaken (check imports)
├── Entire UI library → Import only used components
├── Duplicate dependencies → Different versions of same lib
├── Vendor code in main bundle → Should be lazy-loaded
└── Large feature code in initial bundle → Should be lazy-loaded
```

### Bundle Budgets

```json
// angular.json
{
  "budgets": [
    {
      "type": "initial",
      "maximumWarning": "500kb",
      "maximumError": "1mb"
    },
    {
      "type": "anyComponentStyle",
      "maximumWarning": "2kb",
      "maximumError": "4kb"
    },
    {
      "type": "anyScript",
      "maximumWarning": "100kb",
      "maximumError": "200kb"
    }
  ]
}
```

---

## Step 3: Lazy Loading Audit

### Checklist

```
For each route, answer:

Route: /dashboard
  ✅ Is it lazy-loaded? → No (landing page, should be eager)
  ✅ Correct decision? → Yes

Route: /admin
  ❌ Is it lazy-loaded? → No
  ❌ Should it be? → Yes (few users, large bundle)
  🔧 Fix: Convert to loadChildren

Route: /reports
  ✅ Is it lazy-loaded? → Yes
  ❌ Does its chunk include unused SharedModule components? → Yes
  🔧 Fix: Import only needed shared components
```

### Measuring Lazy Chunk Sizes

```bash
# Build and check output
ng build --stats-json
npx webpack-bundle-analyzer dist/your-app/stats.json

# Look for:
# - Lazy chunks > 200KB (may need splitting)
# - Common code duplicated across chunks (needs common chunk)
# - Third-party libs in lazy chunks (should they be shared?)
```

---

## Step 4: Change Detection Audit

### Find Unnecessary Checks

```
1. Open Angular Profiler
2. Record a simple interaction (e.g., click one button)
3. Count how many components were checked
4. Ask: did ALL of those components need checking?

If components far from the clicked component are checked:
→ They use Default change detection
→ Switch to OnPush
```

### Migration to OnPush

```typescript
// Step 1: Add OnPush to leaf components first
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
})

// Step 2: Ensure all @Input data uses new references (immutable updates)
// ❌ this.items.push(newItem)
// ✅ this.items = [...this.items, newItem]

// Step 3: Use async pipe for all Observable bindings
// ❌ subscribe in ngOnInit, assign to property
// ✅ observable$ | async in template

// Step 4: Move up the tree — parent components next
// Step 5: Eventually, all components use OnPush
```

### Template Expression Audit

```typescript
// Find expensive template expressions
// Search for function calls in templates:
grep -rn "{{.*\(.*\).*}}" src/app/ --include="*.html"
grep -rn "\[.*\]=\".*\(.*\)\"" src/app/ --include="*.html"

// Each function call re-executes on EVERY change detection cycle
// Replace with:
// - Component properties (computed once)
// - Pure pipes (memoized)
// - Computed signals [v16+]
```

---

## Step 5: Runtime Optimization

### Virtual Scrolling

```typescript
// For lists > 100 items, use CDK virtual scroll
import { ScrollingModule } from '@angular/cdk/scrolling';

@Component({
  template: `
    <cdk-virtual-scroll-viewport itemSize="50" class="viewport">
      <div *cdkVirtualFor="let item of items; trackBy: trackById" class="item">
        {{ item.name }}
      </div>
    </cdk-virtual-scroll-viewport>
  `,
  styles: [`.viewport { height: 400px; }`],
})
export class LargeListComponent {
  items: Item[] = [];  // Can be 10,000+ items
  trackById = (i: number, item: Item) => item.id;
}
```

### Detach Change Detection

```typescript
// For components that update via WebSocket at high frequency
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class LiveTickerComponent implements OnInit {
  constructor(private cdr: ChangeDetectorRef) {}

  ngOnInit(): void {
    // Detach from CD tree
    this.cdr.detach();

    // Manually trigger CD at controlled intervals
    setInterval(() => {
      this.cdr.detectChanges();
    }, 1000); // Update UI at most once per second
  }
}
```

### Web Workers

```bash
# Generate a web worker
ng generate web-worker heavy-computation

# app/heavy-computation.worker.ts
addEventListener('message', ({ data }) => {
  const result = expensiveCalculation(data);
  postMessage(result);
});
```

```typescript
// Use from component
if (typeof Worker !== 'undefined') {
  const worker = new Worker(new URL('./heavy-computation.worker', import.meta.url));
  worker.onmessage = ({ data }) => {
    this.result = data;
    this.cdr.markForCheck();
  };
  worker.postMessage(this.inputData);
}
```

---

## Step 6: Network Optimization

### HTTP Caching

```typescript
// Cache interceptor for GET requests
@Injectable()
export class CacheInterceptor implements HttpInterceptor {
  private cache = new Map<string, { response: HttpResponse<any>; expiry: number }>();

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    if (req.method !== 'GET') return next.handle(req);

    const cached = this.cache.get(req.urlWithParams);
    if (cached && cached.expiry > Date.now()) {
      return of(cached.response.clone());
    }

    return next.handle(req).pipe(
      tap(event => {
        if (event instanceof HttpResponse) {
          this.cache.set(req.urlWithParams, {
            response: event.clone(),
            expiry: Date.now() + 60_000, // 1 minute
          });
        }
      }),
    );
  }
}
```

### Preloading Strategy

```
High-traffic routes → PreloadAllModules or selective preload
Low-traffic routes → On-demand only
Data-saver mode → Disable preloading (check navigator.connection.saveData)
```

---

## Step 7: Continuous Monitoring

### CI Performance Budget

```yaml
# In CI pipeline
- name: Build
  run: ng build --configuration production
  # Bundle budgets in angular.json enforce size limits
  # Build fails if budget exceeded

- name: Lighthouse CI
  uses: treosh/lighthouse-ci-action@v10
  with:
    urls: |
      https://staging.example.com/
      https://staging.example.com/users
    budgetPath: ./lighthouse-budget.json
```

### Lighthouse Budget File

```json
// lighthouse-budget.json
[
  {
    "path": "/*",
    "timings": [
      { "metric": "first-contentful-paint", "budget": 1800 },
      { "metric": "largest-contentful-paint", "budget": 2500 },
      { "metric": "total-blocking-time", "budget": 200 }
    ],
    "resourceSizes": [
      { "resourceType": "script", "budget": 300 },
      { "resourceType": "total", "budget": 500 }
    ]
  }
]
```

---

## Quick Reference: Impact Matrix

| Optimization | Effort | Impact | Priority |
|-------------|--------|--------|----------|
| OnPush on all presentational components | Low | High | P0 |
| trackBy on all *ngFor | Low | High | P0 |
| Lazy load non-critical routes | Medium | High | P0 |
| Remove unused imports/deps | Low | Medium | P1 |
| Replace function calls in templates with pipes | Medium | Medium | P1 |
| Virtual scrolling for large lists | Medium | High | P1 |
| Bundle budgets in CI | Low | Medium | P1 |
| HTTP caching interceptor | Medium | Medium | P2 |
| NgOptimizedImage for LCP images | Low | Medium | P2 |
| Web Workers for CPU-intensive work | High | Medium | P2 |
| SSR for FCP/SEO | High | High | P2 |
| Preloading strategy tuning | Low | Low | P3 |

---

## See Also

- `../performance.md` — Change detection, Zone.js, OnPush reference
- `../routing.md` — Lazy loading and preloading configuration
- `../templates.md` — trackBy, pure pipes
- `../rxjs.md` — Subscription management to prevent leaks
- `../../../../cs/optimization/` — Memoization, lazy evaluation theory
- `../../../../cs/memory/memory-leaks.md` — Leak detection
