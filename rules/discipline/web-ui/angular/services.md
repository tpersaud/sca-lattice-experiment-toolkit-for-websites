# Angular Services

Injectable services — the backbone of Angular's dependency injection system, handling data access, business logic, and cross-cutting concerns.

---

## Injectable Services

```typescript
// Service registered at root — singleton for entire app
@Injectable({ providedIn: 'root' })
export class UserService {
  private apiUrl = '/api/users';

  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl);
  }

  getUser(id: string): Observable<User> {
    return this.http.get<User>(`${this.apiUrl}/${id}`);
  }

  createUser(user: CreateUserDto): Observable<User> {
    return this.http.post<User>(this.apiUrl, user);
  }

  updateUser(id: string, updates: Partial<User>): Observable<User> {
    return this.http.patch<User>(`${this.apiUrl}/${id}`, updates);
  }

  deleteUser(id: string): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }
}
```

---

## Provider Scopes

| Scope | Registration | Lifetime | Use Case |
|-------|-------------|----------|----------|
| **Root** | `providedIn: 'root'` | App singleton | Most services |
| **Module** | `providedIn: SomeModule` | Module-level singleton | Feature-specific |
| **Component** | `providers: [...]` in `@Component` | Per component instance | Stateful per-instance |
| **None (manual)** | `providers: [...]` in NgModule | Depends on where imported | Legacy pattern |

```typescript
// Root-level (preferred for most services)
@Injectable({ providedIn: 'root' })
export class AuthService {}

// Component-level — new instance per component
@Component({
  selector: 'app-wizard',
  providers: [WizardStateService],  // Each wizard gets its own state
})
export class WizardComponent {
  constructor(private wizardState: WizardStateService) {}
}

// Module-level — singleton within that module's injector
@Injectable({ providedIn: UserModule })
export class UserCacheService {}
```

### Tree-Shakable Providers

```typescript
// ✅ Tree-shakable — Angular removes if never injected
@Injectable({ providedIn: 'root' })
export class AnalyticsService {}

// ❌ Not tree-shakable — always included in bundle
@NgModule({
  providers: [AnalyticsService]  // Included even if never used
})
```

---

## HttpClient

### Setup (v15)

```typescript
// app.module.ts
@NgModule({
  imports: [HttpClientModule],  // Import once in AppModule
})
export class AppModule {}
```

### Typed Responses

```typescript
@Injectable({ providedIn: 'root' })
export class ProductService {
  constructor(private http: HttpClient) {}

  // Typed GET — response is Observable<Product[]>
  getProducts(): Observable<Product[]> {
    return this.http.get<Product[]>('/api/products');
  }

  // With query params
  searchProducts(query: string, page: number): Observable<PaginatedResponse<Product>> {
    const params = new HttpParams()
      .set('q', query)
      .set('page', page.toString())
      .set('limit', '20');

    return this.http.get<PaginatedResponse<Product>>('/api/products', { params });
  }

  // With headers
  getProtectedResource(): Observable<SecretData> {
    const headers = new HttpHeaders()
      .set('X-Custom-Header', 'value');

    return this.http.get<SecretData>('/api/secret', { headers });
  }
}
```

### Error Handling

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  getUser(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`).pipe(
      retry({ count: 2, delay: 1000 }),   // Retry twice with 1s delay
      catchError(this.handleError),
    );
  }

  private handleError(error: HttpErrorResponse): Observable<never> {
    let message: string;

    if (error.status === 0) {
      message = 'Network error — check your connection';
    } else if (error.status === 404) {
      message = 'Resource not found';
    } else if (error.status === 401) {
      message = 'Unauthorized — please log in';
    } else {
      message = `Server error: ${error.status} ${error.message}`;
    }

    console.error('API Error:', message, error);
    return throwError(() => new Error(message));
  }
}
```

---

## HTTP Interceptors

### Class-Based Interceptor (v15 Primary)

```typescript
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private auth: AuthService) {}

  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    const token = this.auth.getToken();

    if (token) {
      const cloned = req.clone({
        setHeaders: { Authorization: `Bearer ${token}` },
      });
      return next.handle(cloned);
    }

    return next.handle(req);
  }
}

// Registration in AppModule
@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: LoggingInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true },
  ],
})
export class AppModule {}
```

### Functional Interceptor `[v15+]`

```typescript
// Functional style — simpler, no class needed
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.getToken();

  if (token) {
    req = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` },
    });
  }

  return next(req);
};

// Registration with provideHttpClient [v15+]
// (Used with standalone bootstrap in v17+)
bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor, loggingInterceptor]),
    ),
  ],
});
```

### Common Interceptor Patterns

```typescript
// Loading indicator interceptor
@Injectable()
export class LoadingInterceptor implements HttpInterceptor {
  constructor(private loading: LoadingService) {}

  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    this.loading.show();
    return next.handle(req).pipe(
      finalize(() => this.loading.hide()),
    );
  }
}

// Cache interceptor
@Injectable()
export class CacheInterceptor implements HttpInterceptor {
  private cache = new Map<string, HttpResponse<unknown>>();

  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    if (req.method !== 'GET') {
      return next.handle(req);
    }

    const cached = this.cache.get(req.urlWithParams);
    if (cached) {
      return of(cached.clone());
    }

    return next.handle(req).pipe(
      tap(event => {
        if (event instanceof HttpResponse) {
          this.cache.set(req.urlWithParams, event.clone());
        }
      }),
    );
  }
}
```

### Interceptor Execution Order

```
Request:   AuthInterceptor → LoggingInterceptor → ErrorInterceptor → Server
Response:  Server → ErrorInterceptor → LoggingInterceptor → AuthInterceptor

// Order matches the providers array — first registered, first to process requests
// Responses flow in REVERSE order
```

---

## Service Patterns

### State Management via BehaviorSubject

```typescript
@Injectable({ providedIn: 'root' })
export class UserStateService {
  private usersSubject = new BehaviorSubject<User[]>([]);
  private loadingSubject = new BehaviorSubject<boolean>(false);

  readonly users$ = this.usersSubject.asObservable();
  readonly loading$ = this.loadingSubject.asObservable();

  constructor(private http: HttpClient) {}

  loadUsers(): void {
    this.loadingSubject.next(true);
    this.http.get<User[]>('/api/users').pipe(
      finalize(() => this.loadingSubject.next(false)),
    ).subscribe({
      next: users => this.usersSubject.next(users),
      error: err => console.error('Failed to load users', err),
    });
  }

  addUser(user: User): void {
    const current = this.usersSubject.getValue();
    this.usersSubject.next([...current, user]);
  }
}
```

### Facade Pattern

```typescript
// Facade hides complexity behind a simple API
@Injectable({ providedIn: 'root' })
export class UserFacade {
  readonly users$ = this.store.select(selectAllUsers);
  readonly loading$ = this.store.select(selectUsersLoading);
  readonly selectedUser$ = this.store.select(selectSelectedUser);

  constructor(private store: Store) {}

  loadUsers(): void { this.store.dispatch(loadUsers()); }
  selectUser(id: string): void { this.store.dispatch(selectUser({ id })); }
  deleteUser(id: string): void { this.store.dispatch(deleteUser({ id })); }
}

// Components interact with the facade — never the store directly
@Component({
  template: `
    <app-user-list
      [users]="facade.users$ | async"
      [loading]="facade.loading$ | async"
      (select)="facade.selectUser($event)">
    </app-user-list>
  `
})
export class UserPageComponent {
  constructor(readonly facade: UserFacade) {}
}
```

---

## See Also

- `dependency-injection.md` — DI tokens, hierarchical injectors, advanced providers
- `rxjs.md` — Observable patterns used in services
- `best-practices.md` — Service naming and organization
- `../../../cs/architecture/dependency-injection.md` — IoC theory
- `../../../cs/architecture/hexagonal.md` — Services as adapters
