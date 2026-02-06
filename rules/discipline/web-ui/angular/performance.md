# Angular Performance

Change detection, Zone.js, OnPush strategy, bundle optimization, and runtime performance techniques.

---

## Change Detection

Angular checks the component tree to determine what needs re-rendering. Understanding how this works is critical for performance.

### Default Strategy

```
Event (click, HTTP response, timer) → Zone.js intercepts → Angular runs change detection on ENTIRE tree

AppComponent          ← checked
├── HeaderComponent   ← checked
├── SidebarComponent  ← checked
│   └── NavComponent  ← checked
└── ContentComponent  ← checked
    ├── ListComponent ← checked
    │   └── ItemComponent × 100  ← ALL checked (even if nothing changed)
    └── FooterComponent ← checked
```

Every async event triggers a full tree check. For large apps with many components, this is expensive.

### OnPush Strategy

```typescript
@Component({
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<h3>{{ user.name }}</h3><p>{{ user.email }}</p>`
})
export class UserCardComponent {
  @Input() user!: User;
}
```

OnPush skips a component unless:

| Trigger | Example |
|---------|---------|
| `@Input()` reference changes | Parent passes new object reference |
| Event handler fires in this component | `(click)="onClick()"` |
| `async` pipe emits | `user$ \| async` receives new value |
| `ChangeDetectorRef.markForCheck()` called | Manual trigger |
| Signal value changes `[v16+]` | `count()` in template |

```
With OnPush:
AppComponent          ← checked (Default)
├── HeaderComponent   ← SKIPPED (OnPush, no input change)
├── SidebarComponent  ← SKIPPED (OnPush, no input change)
└── ContentComponent  ← checked (Default)
    ├── ListComponent ← checked (OnPush, input changed)
    │   ├── ItemComponent  ← SKIPPED (OnPush, same input ref)
    │   ├── ItemComponent  ← checked (OnPush, input changed)
    │   └── ItemComponent  ← SKIPPED (OnPush, same input ref)
    └── FooterComponent ← SKIPPED (OnPush)
```

### Immutable Updates for OnPush

```typescript
// ❌ Mutation — OnPush won't detect this
this.users.push(newUser);
// Same array reference → OnPush skips re-check

// ✅ New reference — OnPush detects this
this.users = [...this.users, newUser];
// New array reference → OnPush triggers re-check
```

### Manual Change Detection

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class LiveFeedComponent implements OnInit {
  data: FeedItem[] = [];

  constructor(
    private cdr: ChangeDetectorRef,
    private feedService: FeedService,
  ) {}

  ngOnInit(): void {
    this.feedService.onMessage(item => {
      this.data = [...this.data, item];
      this.cdr.markForCheck();  // Tell Angular to check this component
    });
  }
}

// Other ChangeDetectorRef methods:
// cdr.detectChanges()  — run CD immediately on this component + children
// cdr.detach()         — remove from CD tree entirely
// cdr.reattach()       — add back to CD tree
```

---

## Zone.js

Zone.js monkey-patches all async APIs (setTimeout, Promise, addEventListener, XHR, etc.) to notify Angular when async work completes.

```
User clicks button
  → Zone.js intercepts addEventListener callback
  → Callback runs (e.g., HTTP call)
  → HTTP response arrives
  → Zone.js intercepts XMLHttpRequest callback
  → Zone.js notifies Angular: "async work done"
  → Angular runs change detection
```

### Running Outside Zone

For performance-sensitive code that doesn't need to trigger change detection:

```typescript
@Component({ /* ... */ })
export class AnimationComponent {
  constructor(private ngZone: NgZone) {}

  startAnimation(): void {
    // ❌ Every requestAnimationFrame triggers change detection
    // requestAnimationFrame(() => this.animate());

    // ✅ Run outside Angular's zone — no CD triggered
    this.ngZone.runOutsideAngular(() => {
      this.animationLoop();
    });
  }

  private animationLoop(): void {
    // High-frequency work — no CD overhead
    requestAnimationFrame(() => {
      this.updateCanvas();
      this.animationLoop();
    });
  }

  // When you DO need to update the view:
  notifyAngular(): void {
    this.ngZone.run(() => {
      this.status = 'Animation complete';
      // This triggers change detection
    });
  }
}
```

### `[v18+]` Zoneless Angular

```typescript
// Opt out of Zone.js entirely
bootstrapApplication(AppComponent, {
  providers: [
    provideExperimentalZonelessChangeDetection(),
  ],
});
// Requires: all components use OnPush or signals
// Signals automatically notify Angular — no Zone.js needed
```

---

## trackBy in *ngFor

Without `trackBy`, Angular destroys and recreates DOM elements when the array reference changes — even if items are the same.

```typescript
// ❌ Without trackBy — entire list re-rendered on every change
<li *ngFor="let user of users">{{ user.name }}</li>

// ✅ With trackBy — only changed items re-rendered
<li *ngFor="let user of users; trackBy: trackById">{{ user.name }}</li>

trackById(index: number, user: User): string {
  return user.id;
}

// [v17+] @for requires track (mandatory)
@for (user of users; track user.id) {
  <li>{{ user.name }}</li>
}
```

---

## Bundle Analysis

### Source Map Explorer

```bash
# Build with source maps
ng build --source-map

# Analyze
npx source-map-explorer dist/my-app/main.js

# Output: visual treemap showing what's in the bundle
# Look for:
# - Unexpected large libraries
# - Duplicate dependencies
# - Code that should be lazy-loaded
```

### Bundle Budget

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
    }
  ]
}
```

---

## Lazy Loading Audit

```
Check each route:
1. Is it lazy-loaded? (loadChildren / loadComponent)
2. If not, should it be? (not needed on initial page)
3. Is the lazy chunk reasonably sized?
4. Does it import SharedModule? (may pull in unused code)

Priority:
- Admin pages → always lazy (most users never visit)
- Settings → lazy (visited infrequently)
- Dashboard → eager if it's the landing page
- Auth → eager (needed immediately)
```

---

## Image Optimization

### NgOptimizedImage `[v15+]`

```typescript
import { NgOptimizedImage } from '@angular/common';

@Component({
  imports: [NgOptimizedImage],  // Standalone, or add to SharedModule
  template: `
    <!-- Optimized image with LCP priority -->
    <img ngSrc="hero.jpg" width="1200" height="600" priority>

    <!-- Responsive with srcset -->
    <img ngSrc="photo.jpg" width="400" height="300"
         sizes="(max-width: 768px) 100vw, 50vw">

    <!-- Placeholder while loading -->
    <img ngSrc="photo.jpg" width="400" height="300" placeholder>
  `
})
```

---

## SSR (Angular Universal)

```bash
ng add @nguniversal/express-engine
```

```typescript
// server.ts — Express server that renders Angular on the server
app.get('*', (req, res) => {
  res.render('index', { req, providers: [{ provide: APP_BASE_HREF, useValue: req.baseUrl }] });
});

// Benefits:
// - Faster First Contentful Paint (FCP)
// - SEO (search engines see rendered HTML)
// - Social media link previews work

// Caveats:
// - No window, document, localStorage on server
// - Use isPlatformBrowser()/isPlatformServer() checks
// - Third-party libs may not be SSR-compatible
```

---

## Performance Checklist

| Category | Action | Impact |
|----------|--------|--------|
| **Change Detection** | Use OnPush on all presentational components | High |
| **Change Detection** | Use async pipe instead of manual subscribe | Medium |
| **Templates** | Always use trackBy with *ngFor | High |
| **Templates** | Avoid function calls in templates | Medium |
| **Templates** | Use pure pipes instead of methods | Medium |
| **Bundles** | Lazy load all non-critical routes | High |
| **Bundles** | Set bundle budgets in angular.json | Medium |
| **Bundles** | Analyze with source-map-explorer | Medium |
| **Images** | Use NgOptimizedImage with priority for LCP | High |
| **Runtime** | Run expensive work outside NgZone | Medium |
| **Runtime** | Use virtual scrolling for large lists | High |
| **Network** | Preload strategic routes | Medium |
| **Network** | Use HTTP caching (interceptors) | Medium |

---

## See Also

- `templates.md` — trackBy, pure pipes, *ngFor optimization
- `rxjs.md` — Subscription management, async pipe
- `signals.md` — `[v16+]` Signals enable fine-grained CD
- `routing.md` — Lazy loading, preloading strategies
- `playbooks/performance.md` — Step-by-step performance audit
- `../../../cs/optimization/` — Memoization, lazy evaluation, tree-shaking theory
- `../../../cs/memory/memory-leaks.md` — Subscription leaks, detached DOM
