# Angular Signals `[v16+]`

Fine-grained reactivity built into Angular — what v15 codebases are missing and why it matters.

---

## Why Signals?

Angular 15 relies **entirely** on RxJS for reactivity. This works but has costs:

| RxJS-Only (v15) | Signals (v16+) |
|------------------|----------------|
| `BehaviorSubject` + `async` pipe | `signal()` + template read |
| Manual subscription management | Automatic dependency tracking |
| Zone.js triggers change detection globally | Signal changes mark specific views dirty |
| Steep learning curve (operators) | Simple get/set API |
| Powerful for async streams | Better for synchronous state |

**Signals don't replace RxJS.** They complement it — signals for synchronous state, RxJS for async streams and complex event composition.

---

## Core Primitives

### Writable Signal

```typescript
import { signal } from '@angular/core';

// Create — initial value required
const count = signal(0);
const user = signal<User | null>(null);
const items = signal<string[]>([]);

// Read — call the signal (it's a getter function)
console.log(count());     // 0
console.log(user());      // null

// Write — three methods
count.set(5);             // Replace value
count.update(n => n + 1); // Transform current value
items.mutate(arr => arr.push('new'));  // Mutate in place (v16 only, removed v17+)
// [v17+] use update instead of mutate:
items.update(arr => [...arr, 'new']);
```

### Computed Signal

```typescript
import { signal, computed } from '@angular/core';

const price = signal(100);
const quantity = signal(3);
const taxRate = signal(0.08);

// Computed — derived value, auto-tracks dependencies
const subtotal = computed(() => price() * quantity());
const tax = computed(() => subtotal() * taxRate());
const total = computed(() => subtotal() + tax());

console.log(total()); // 324

price.set(200);
console.log(total()); // 648 — automatically recomputed

// Properties:
// - Lazy: only computes when read
// - Memoized: caches result, recomputes only when dependencies change
// - Read-only: cannot set a computed signal
// - Glitch-free: consistent within a single evaluation
```

### Effect

```typescript
import { signal, effect } from '@angular/core';

const theme = signal<'light' | 'dark'>('light');

// Effect — runs when any signal it reads changes
effect(() => {
  document.body.classList.toggle('dark-theme', theme() === 'dark');
  console.log('Theme changed to:', theme());
});

// Effects:
// - Run at least once (initial)
// - Re-run when any read signal changes
// - Cleaned up when the owning context is destroyed
// - Should NOT set other signals (avoid cycles)

// ⚠️ Avoid this pattern:
effect(() => {
  // ❌ Setting signals in effects creates cycles
  otherSignal.set(someSignal() * 2);
  // ✅ Use computed() instead:
});
const doubled = computed(() => someSignal() * 2);
```

---

## Signals in Components

### Template Binding

```typescript
@Component({
  selector: 'app-counter',
  template: `
    <p>Count: {{ count() }}</p>
    <p>Doubled: {{ doubled() }}</p>
    <button (click)="increment()">+1</button>
    <button (click)="reset()">Reset</button>
  `,
})
export class CounterComponent {
  count = signal(0);
  doubled = computed(() => this.count() * 2);

  increment(): void {
    this.count.update(n => n + 1);
  }

  reset(): void {
    this.count.set(0);
  }
}
```

### Signal Inputs `[v17+]`

```typescript
// Traditional @Input (v15)
@Component({ selector: 'app-user-card' })
export class UserCardComponent {
  @Input() user!: User;
  @Input() showAvatar = true;
}

// Signal input (v17+) — reactive, type-safe
@Component({ selector: 'app-user-card' })
export class UserCardComponent {
  user = input.required<User>();          // Required signal input
  showAvatar = input(true);               // Optional with default

  // Derive from inputs — automatically updates
  initials = computed(() => {
    const u = this.user();
    return `${u.firstName[0]}${u.lastName[0]}`;
  });
}
```

### Model Inputs (Two-Way Binding) `[v17+]`

```typescript
// Traditional two-way binding (v15)
@Component({ selector: 'app-toggle' })
export class ToggleComponent {
  @Input() checked = false;
  @Output() checkedChange = new EventEmitter<boolean>();

  toggle(): void {
    this.checked = !this.checked;
    this.checkedChange.emit(this.checked);
  }
}
// Usage: <app-toggle [(checked)]="isEnabled"></app-toggle>

// Model input (v17+) — built-in two-way binding
@Component({ selector: 'app-toggle' })
export class ToggleComponent {
  checked = model(false);  // Writable signal, supports [(checked)]

  toggle(): void {
    this.checked.update(v => !v);  // Automatically emits to parent
  }
}
// Usage: <app-toggle [(checked)]="isEnabled"></app-toggle>
```

---

## RxJS ↔ Signal Interop

### toSignal — Observable → Signal

```typescript
import { toSignal } from '@angular/core/rxjs-interop';

@Component({ /* ... */ })
export class UserListComponent {
  private userService = inject(UserService);

  // Convert Observable to Signal
  users = toSignal(this.userService.getUsers(), {
    initialValue: [] as User[],  // Required (signals need initial value)
  });

  // With error handling
  users = toSignal(
    this.userService.getUsers().pipe(
      catchError(() => of([] as User[]))
    ),
    { initialValue: [] }
  );

  // Template reads like a signal
  // {{ users().length }} users
}
```

### toObservable — Signal → Observable

```typescript
import { toObservable } from '@angular/core/rxjs-interop';

@Component({ /* ... */ })
export class SearchComponent {
  query = signal('');

  // Convert Signal to Observable for RxJS operators
  results$ = toObservable(this.query).pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap(q => this.searchService.search(q)),
  );
}
```

### When to Use Which

| Use Case | Signal | RxJS |
|----------|--------|------|
| Synchronous state | ✅ `signal()` | ⚠️ Overkill (`BehaviorSubject`) |
| Derived values | ✅ `computed()` | ⚠️ Complex (`combineLatest` + `map`) |
| HTTP requests | ⚠️ Use `toSignal` wrapper | ✅ Native (`HttpClient` returns Observable) |
| Debounce/throttle | ❌ No operators | ✅ `debounceTime`, `throttleTime` |
| Complex async flows | ❌ Not designed for it | ✅ `switchMap`, `mergeMap`, etc. |
| WebSocket streams | ❌ Not suitable | ✅ Native stream handling |
| Component state | ✅ Simple and direct | ⚠️ Verbose for simple state |

---

## Migration: RxJS → Signals

### Step-by-Step

```typescript
// BEFORE (v15): BehaviorSubject + async pipe
@Injectable({ providedIn: 'root' })
export class CounterService {
  private countSubject = new BehaviorSubject(0);
  count$ = this.countSubject.asObservable();

  increment(): void {
    this.countSubject.next(this.countSubject.getValue() + 1);
  }
}

@Component({
  template: `<p>{{ count$ | async }}</p>`
})
export class CounterComponent {
  count$ = this.counterService.count$;
  constructor(private counterService: CounterService) {}
}

// AFTER (v16+): Signal
@Injectable({ providedIn: 'root' })
export class CounterService {
  count = signal(0);
  doubled = computed(() => this.count() * 2);

  increment(): void {
    this.count.update(n => n + 1);
  }
}

@Component({
  template: `<p>{{ counterService.count() }}</p>`
})
export class CounterComponent {
  constructor(readonly counterService: CounterService) {}
}
```

### Migration Priority

1. **Simple BehaviorSubjects** → `signal()` (biggest bang for buck)
2. **Derived observables** (`combineLatest` + `map`) → `computed()`
3. **Template `| async`** → direct signal reads
4. **Keep RxJS for:** HTTP, WebSocket, complex async, event streams

---

## See Also

- `rxjs.md` — RxJS patterns (complement to signals)
- `performance.md` — Signals enable fine-grained change detection
- `ngrx.md` — SignalStore `[v17+]`
- `../../../cs/reactive/signals.md` — Signal theory (push-pull, dependency tracking)
- `../../../cs/paradigms/dataflow.md` — Signals as a dataflow graph
