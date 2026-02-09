# RxJS in Angular

RxJS is Angular 15's **primary reactive tool** — Observables power HttpClient, Router, Forms, and component communication.

→ `lang/javascript/rxjs.md` (framework-agnostic API reference), `lang/javascript/reactive-overview.md`

---

## Where Angular Uses RxJS

| API                          | Returns                 | Example                          |
| ---------------------------- | ----------------------- | -------------------------------- |
| `HttpClient`                 | `Observable<T>`         | `http.get<User[]>('/api/users')` |
| `Router.events`              | `Observable<Event>`     | Navigation lifecycle             |
| `ActivatedRoute.params`      | `Observable<Params>`    | Route parameter changes          |
| `ActivatedRoute.queryParams` | `Observable<Params>`    | Query string changes             |
| `FormControl.valueChanges`   | `Observable<T>`         | Form input changes               |
| `FormControl.statusChanges`  | `Observable<string>`    | Validation status changes        |
| `@Output() EventEmitter`     | Extends `Subject`       | Child → parent events            |
| `ViewChildren.changes`       | `Observable<QueryList>` | Dynamic child changes            |

---

## Essential Operator Patterns

### HTTP: switchMap (Cancel Previous)

```typescript
// Search with autocomplete — cancel previous request when new input arrives
@Component({
  template: `<input [formControl]="searchControl" />
    <div *ngFor="let r of results$ | async">{{ r.name }}</div>`,
})
export class SearchComponent {
  searchControl = new FormControl('');

  results$ = this.searchControl.valueChanges.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    filter((q) => q.length >= 2),
    switchMap((query) => this.searchService.search(query)),
    // switchMap cancels the previous HTTP request if a new query arrives
  );
}
```

### HTTP: concatMap (Queue in Order)

```typescript
// Save operations must complete in order
saveAll(items: Item[]): Observable<Item[]> {
  return from(items).pipe(
    concatMap(item => this.http.put<Item>(`/api/items/${item.id}`, item)),
    // concatMap waits for each save to complete before starting the next
    toArray(),
  );
}
```

### HTTP: mergeMap (Parallel)

```typescript
// Fetch details for multiple IDs in parallel
loadUserDetails(ids: string[]): Observable<UserDetail[]> {
  return from(ids).pipe(
    mergeMap(id => this.http.get<UserDetail>(`/api/users/${id}`), 5),
    // mergeMap runs up to 5 requests concurrently
    toArray(),
  );
}
```

### HTTP: exhaustMap (Ignore While Busy)

```typescript
// Submit button — ignore clicks while request is in flight
@Component({
  template: `<button (click)="submit$.next()">Submit</button>`,
})
export class FormComponent implements OnInit {
  submit$ = new Subject<void>();

  ngOnInit(): void {
    this.submit$
      .pipe(
        exhaustMap(() => this.orderService.placeOrder(this.form.value)),
        // exhaustMap ignores new clicks until the current request completes
        takeUntil(this.destroy$),
      )
      .subscribe({
        next: (result) => this.router.navigate(['/orders', result.id]),
        error: (err) => (this.errorMessage = err.message),
      });
  }
}
```

---

## Combining Streams

### combineLatest — Latest from Each

```typescript
// Dashboard needs data from multiple sources
@Component({
  template: `
    <app-dashboard
      *ngIf="vm$ | async as vm"
      [users]="vm.users"
      [orders]="vm.orders"
      [stats]="vm.stats"
    >
    </app-dashboard>
  `,
})
export class DashboardComponent {
  vm$ = combineLatest({
    users: this.userService.getUsers(),
    orders: this.orderService.getOrders(),
    stats: this.analyticsService.getStats(),
  })
    .pipe
    // Emits when ALL have emitted at least once,
    // then re-emits when ANY changes
    ();
}
```

### forkJoin — Wait for All to Complete

```typescript
// Load initial data — all must complete
loadInitialData(): Observable<InitialData> {
  return forkJoin({
    config: this.configService.load(),
    user: this.authService.getCurrentUser(),
    permissions: this.permissionService.load(),
  });
  // Emits ONCE when all complete, then completes
  // ⚠️ If any errors, entire forkJoin errors
}
```

### withLatestFrom — Enrich with Current Value

```typescript
// When user clicks save, grab current form value
this.save$.pipe(
  withLatestFrom(this.form.valueChanges),
  switchMap(([_, formValue]) => this.http.post('/api/save', formValue)),
);
```

---

## Subscription Management

### async Pipe (Preferred)

```typescript
// ✅ Best practice — auto-subscribes and auto-unsubscribes
@Component({
  template: `
    <div *ngIf="user$ | async as user">
      <h1>{{ user.name }}</h1>
      <p>{{ user.email }}</p>
    </div>
  `,
})
export class UserComponent {
  user$ = this.route.params.pipe(
    switchMap((params) => this.userService.getUser(params['id'])),
  );
}
```

### takeUntil + destroy$ (v15 Pattern)

```typescript
// When you must subscribe in the component class
@Component({
  /* ... */
})
export class MyComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit(): void {
    this.someService.data$.pipe(takeUntil(this.destroy$)).subscribe((data) => {
      this.processData(data);
    });

    this.anotherService.events$
      .pipe(takeUntil(this.destroy$))
      .subscribe((event) => {
        this.handleEvent(event);
      });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

### takeUntilDestroyed `[v16+]`

```typescript
// Cleaner — no manual Subject needed
@Component({
  /* ... */
})
export class MyComponent {
  constructor() {
    this.someService.data$
      .pipe(
        takeUntilDestroyed(), // Auto-unsubscribes when component is destroyed
      )
      .subscribe((data) => this.processData(data));
  }
}
```

### Subscription Sink (Alternative)

```typescript
@Component({
  /* ... */
})
export class MyComponent implements OnDestroy {
  private subs = new Subscription();

  ngOnInit(): void {
    this.subs.add(this.service.data$.subscribe((d) => this.handle(d)));
    this.subs.add(this.service.events$.subscribe((e) => this.process(e)));
  }

  ngOnDestroy(): void {
    this.subs.unsubscribe(); // Unsubscribes all at once
  }
}
```

---

## Error Handling

```typescript
// Retry with backoff
getData(): Observable<Data> {
  return this.http.get<Data>('/api/data').pipe(
    retry({
      count: 3,
      delay: (error, retryCount) => timer(retryCount * 1000),
    }),
    catchError(error => {
      this.logger.error('Failed after retries', error);
      return of(fallbackData); // or throwError(() => error) to propagate
    }),
  );
}

// Keep stream alive after error (for long-lived observables)
this.source$.pipe(
  switchMap(id => this.http.get(`/api/${id}`).pipe(
    catchError(err => {
      this.showError(err);
      return EMPTY; // Swallow error, keep outer stream alive
    }),
  )),
);
```

---

## Subjects: When to Use Which

| Subject Type       | Behavior                             | Use Case                        |
| ------------------ | ------------------------------------ | ------------------------------- |
| `Subject`          | No replay, multicast                 | Event bus, action streams       |
| `BehaviorSubject`  | Replays last value, requires initial | State containers, current value |
| `ReplaySubject(n)` | Replays last `n` values              | Late subscriber needs history   |
| `AsyncSubject`     | Emits only last value on complete    | One-shot async result           |

```typescript
// BehaviorSubject for state
private userSubject = new BehaviorSubject<User | null>(null);
user$ = this.userSubject.asObservable();
// New subscribers immediately get current value

// Subject for events (no replay needed)
private refreshSubject = new Subject<void>();
refresh$ = this.refreshSubject.asObservable();
// Only future subscribers get events
```

---

## Custom Operators

```typescript
// Reusable operator — log and handle errors
function withErrorHandling<T>(fallback: T) {
  return (source: Observable<T>) =>
    source.pipe(
      retry({ count: 2, delay: 1000 }),
      catchError((err) => {
        console.error('Stream error:', err);
        return of(fallback);
      }),
    );
}

// Usage
this.http.get<User[]>('/api/users').pipe(withErrorHandling([]));

// Reusable operator — debug logging
function debug<T>(tag: string) {
  return (source: Observable<T>) =>
    source.pipe(
      tap({
        next: (val) => console.log(`[${tag}] next:`, val),
        error: (err) => console.error(`[${tag}] error:`, err),
        complete: () => console.log(`[${tag}] complete`),
      }),
    );
}
```

---

## See Also

- `signals.md` — `[v16+]` Signals complement RxJS for synchronous state
- `services.md` — HttpClient patterns, interceptors
- `ngrx.md` — NgRx Effects use RxJS extensively
- `testing.md` — Marble testing for RxJS streams
- `../../../cs/reactive/operators.md` — Operator theory
- `../../../cs/reactive/streams.md` — Stream fundamentals
- `../../../cs/reactive/hot-cold.md` — Hot vs cold Observables
- `../../../cs/reactive/backpressure.md` — Debounce, throttle theory
