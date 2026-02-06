# Angular Debugging

Angular DevTools, common errors, RxJS debugging, and troubleshooting strategies.

---

## Angular DevTools

Chrome extension that provides component inspection and profiling.

### Component Explorer

```
Angular DevTools → Components tab

Features:
- Component tree visualization (mirrors the DOM tree)
- Select a component → see its properties, inputs, outputs
- Edit property values in real-time
- View injected dependencies
- Navigate component hierarchy

Tips:
- Click the crosshair icon to select a component by clicking in the page
- Filter components by name in the search bar
- Expand/collapse subtrees to focus on specific areas
```

### Profiler

```
Angular DevTools → Profiler tab

1. Click "Start recording"
2. Interact with the app (click buttons, navigate, etc.)
3. Click "Stop recording"

Output:
- Timeline of change detection cycles
- Which components were checked in each cycle
- How long each component took to check
- What triggered the change detection (event, timer, etc.)

Look for:
- Components checked unnecessarily (add OnPush)
- Slow components (optimize template expressions)
- Too-frequent change detection (run outside NgZone)
```

---

## Console Debugging

### ng.getComponent / ng.probe

```typescript
// In browser console:

// Get component instance from DOM element
const el = document.querySelector('app-user-list');
const component = ng.getComponent(el);
console.log(component.users);        // Inspect state
component.refresh();                  // Call methods
ng.applyChanges(component);          // Trigger change detection

// Get injector
const injector = ng.getOwningNgModule(el);

// [v9+] These replaced the old ng.probe() API
// ng.probe() still works in development mode for older codebases
```

### Augury (Legacy)

```
// Augury was the predecessor to Angular DevTools
// If you see Augury references in docs, they're outdated
// Use Angular DevTools instead (official, actively maintained)
```

---

## Common Errors

### ExpressionChangedAfterItHasBeenCheckedError

**The #1 Angular error.** Angular's dev mode runs change detection twice. If a value changes between the two runs, this error fires.

```typescript
// ❌ Causes the error — value changes during change detection
@Component({
  template: `<p>{{ getValue() }}</p>`
})
export class BadComponent {
  getValue(): string {
    return Math.random().toString(); // Different value each time!
  }
}

// ❌ Also causes it — parent changes child's input during CD
@Component({
  template: `<app-child [data]="getData()"></app-child>`
})
export class ParentComponent {
  getData() {
    return { ...this.data, timestamp: Date.now() }; // New object every call
  }
}

// ✅ Fix 1: Stabilize the value
@Component({
  template: `<p>{{ stableValue }}</p>`
})
export class GoodComponent implements OnInit {
  stableValue: string;
  ngOnInit(): void {
    this.stableValue = this.computeValue(); // Computed once
  }
}

// ✅ Fix 2: Use async scheduling (last resort)
@Component({ /* ... */ })
export class WorkaroundComponent implements AfterViewInit {
  constructor(private cdr: ChangeDetectorRef) {}

  ngAfterViewInit(): void {
    // Schedule update after current CD cycle
    setTimeout(() => {
      this.dynamicValue = this.compute();
      this.cdr.markForCheck();
    });
  }
}
```

### NullInjectorError

```
NullInjectorError: No provider for UserService!

Diagnosis checklist:
1. Is @Injectable() decorator present on the service?
2. Is providedIn: 'root' set (or registered in a module)?
3. If module-level, is the module imported where needed?
4. For lazy-loaded modules: is the service in that module's providers?
5. For class-based interceptors: is { provide: HTTP_INTERCEPTORS, useClass: ..., multi: true } correct?

Common causes in v15:
- Forgot to import HttpClientModule in AppModule
- Service declared in a lazy module but injected from eager component
- InjectionToken without a provider
```

### NG0100: Circular Dependency

```
Circular dependency detected:
  UserService → AuthService → UserService

Fix options:
1. Extract shared logic into a third service
2. Use forwardRef() (last resort):
   constructor(@Inject(forwardRef(() => AuthService)) private auth: AuthService)
3. Restructure to break the cycle (preferred)
```

### NG0200: Circular Module Import

```
// ❌ Module A imports Module B, Module B imports Module A
// Fix: Extract shared declarations into a SharedModule

// ❌ Component in two modules
// Fix: Move to SharedModule or create a dedicated module for it
```

### Template Parse Errors

```
// "Can't bind to 'ngForOf' since it isn't a known property"
// → CommonModule not imported in this module

// "app-user-card is not a known element"
// → Component not declared in a module that this template's module can see
// → Check declarations array and exports array

// "'routerLink' is not a known property"
// → RouterModule not imported
```

---

## RxJS Debugging

### tap Operator

```typescript
// Add logging at any point in the stream
this.http.get<User[]>('/api/users').pipe(
  tap({
    next: users => console.log('[Users] Received:', users.length),
    error: err => console.error('[Users] Error:', err),
    complete: () => console.log('[Users] Complete'),
  }),
  map(users => users.filter(u => u.active)),
  tap(active => console.log('[Users] Active:', active.length)),
);
```

### Subscription Leak Detection

```typescript
// Track active subscriptions in development
const originalSubscribe = Observable.prototype.subscribe;
let activeSubscriptions = 0;

if (!environment.production) {
  Observable.prototype.subscribe = function (...args: any[]) {
    activeSubscriptions++;
    console.log(`[Sub+] Active: ${activeSubscriptions}`);

    const sub = originalSubscribe.apply(this, args);
    const originalUnsubscribe = sub.unsubscribe.bind(sub);

    sub.unsubscribe = () => {
      activeSubscriptions--;
      console.log(`[Sub-] Active: ${activeSubscriptions}`);
      originalUnsubscribe();
    };

    return sub;
  };
}
```

### RxJS DevTools

```typescript
// Install: npm install rxjs-spy --save-dev
import { create } from 'rxjs-spy';
import { tag } from 'rxjs-spy/operators';

// Initialize in main.ts (dev only)
if (!environment.production) {
  const spy = create();
  spy.log(); // Log all tagged observables
}

// Tag observables for tracing
this.userService.getUsers().pipe(
  tag('user-list'),  // Shows in rxjs-spy console
);
```

---

## Source Maps

```json
// angular.json — enable for debugging
{
  "configurations": {
    "development": {
      "sourceMap": true     // Enables source maps
    },
    "production": {
      "sourceMap": false    // Disable for production
    }
  }
}

// With source maps enabled:
// - Browser DevTools show original TypeScript files
// - Stack traces reference .ts files, not compiled .js
// - Breakpoints work on TypeScript source
```

---

## Debugging Checklist

| Symptom | Likely Cause | Investigation |
|---------|-------------|---------------|
| Blank page | Route misconfiguration, missing component | Check console, verify route config |
| Data not updating | OnPush + mutation, missing async pipe | Check change detection strategy |
| Memory leak | Unsubscribed observables, detached DOM | Chrome DevTools → Memory tab |
| Slow rendering | Too many CD cycles, expensive templates | Angular DevTools → Profiler |
| HTTP not working | Missing HttpClientModule, wrong URL | Network tab, check interceptors |
| Styles not applied | View encapsulation, specificity | Check encapsulation mode |
| Tests failing | TestBed config, missing providers | Check test module imports |

---

## See Also

- `performance.md` — Performance profiling, change detection analysis
- `rxjs.md` — Observable error handling patterns
- `testing.md` — Test-driven debugging with TestBed
- `best-practices.md` — Common anti-patterns that cause bugs
