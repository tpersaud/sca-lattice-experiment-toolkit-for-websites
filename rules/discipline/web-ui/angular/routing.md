# Angular Routing

Router configuration, lazy loading, preloading strategies, resolvers, guards, and non-blocking data prefetch.

---

## Route Configuration (v15)

```typescript
// app-routing.module.ts
const routes: Routes = [
  { path: '', redirectTo: '/dashboard', pathMatch: 'full' },
  { path: 'dashboard', component: DashboardComponent },

  // Lazy-loaded feature module
  {
    path: 'users',
    loadChildren: () => import('./features/users/user.module')
      .then(m => m.UserModule),
  },

  // Lazy-loaded with guard
  {
    path: 'admin',
    loadChildren: () => import('./features/admin/admin.module')
      .then(m => m.AdminModule),
    canActivate: [AuthGuard],
    canLoad: [AuthGuard],
  },

  // Wildcard — must be last
  { path: '**', component: NotFoundComponent },
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```

### Feature Routes

```typescript
// user-routing.module.ts
const routes: Routes = [
  { path: '', component: UserListComponent },
  { path: 'new', component: UserFormComponent },
  {
    path: ':id',
    component: UserDetailComponent,
    resolve: { user: UserResolver },
  },
  { path: ':id/edit', component: UserFormComponent },
];

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule],
})
export class UserRoutingModule {}
```

### `[v16+]` Standalone Lazy Loading

```typescript
// No module needed — load component directly
const routes: Routes = [
  {
    path: 'users',
    loadComponent: () => import('./features/users/user-list.component')
      .then(c => c.UserListComponent),
  },
  {
    path: 'admin',
    loadChildren: () => import('./features/admin/admin.routes')
      .then(r => r.ADMIN_ROUTES),
  },
];
```

---

## Lazy Loading

### Module-Based (v15 Primary)

```typescript
// Each feature module is a separate bundle
{
  path: 'users',
  loadChildren: () => import('./features/users/user.module').then(m => m.UserModule),
}

// Build output:
// main.js          ← App shell + eager modules
// users.chunk.js   ← Downloaded only when /users is visited
// admin.chunk.js   ← Downloaded only when /admin is visited
```

### Preloading Strategies

By default, lazy modules load **on demand** (user navigates → download starts → wait). Preloading downloads bundles **in the background** after the app loads.

```typescript
// No preloading (default) — load on demand only
RouterModule.forRoot(routes, { preloadingStrategy: NoPreloading })

// Preload all lazy modules — simple, good for small apps
RouterModule.forRoot(routes, { preloadingStrategy: PreloadAllModules })
```

### Custom Preloading Strategy

```typescript
// Selective preloading — only preload routes flagged with data.preload
@Injectable({ providedIn: 'root' })
export class SelectivePreloadStrategy implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<any>): Observable<any> {
    return route.data?.['preload'] ? load() : of(null);
  }
}

// Route config
{
  path: 'dashboard',
  loadChildren: () => import('./features/dashboard/dashboard.module')
    .then(m => m.DashboardModule),
  data: { preload: true },  // ← This module will preload
},
{
  path: 'admin',
  loadChildren: () => import('./features/admin/admin.module')
    .then(m => m.AdminModule),
  // No preload flag — loads on demand only
},

// Registration
RouterModule.forRoot(routes, { preloadingStrategy: SelectivePreloadStrategy })
```

### Network-Aware Preloading

```typescript
@Injectable({ providedIn: 'root' })
export class NetworkAwarePreloadStrategy implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<any>): Observable<any> {
    // Only preload on fast connections
    const conn = (navigator as any).connection;
    if (conn) {
      const dominated = conn.saveData || conn.effectiveType === '2g';
      if (dominated) return of(null);  // Skip on slow/data-saver
    }
    return route.data?.['preload'] ? load() : of(null);
  }
}
```

---

## Guards

### Class-Based Guard (v15)

```typescript
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(
    private auth: AuthService,
    private router: Router,
  ) {}

  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot,
  ): Observable<boolean | UrlTree> | boolean | UrlTree {
    if (this.auth.isAuthenticated()) {
      return true;
    }
    return this.router.createUrlTree(['/login'], {
      queryParams: { returnUrl: state.url },
    });
  }
}

// Usage
{ path: 'admin', component: AdminComponent, canActivate: [AuthGuard] }
```

### Functional Guard `[v15+]`

```typescript
// Simpler — no class needed
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isAuthenticated()) return true;
  return router.createUrlTree(['/login'], {
    queryParams: { returnUrl: state.url },
  });
};

// Role-based guard factory
export function roleGuard(...roles: string[]): CanActivateFn {
  return () => {
    const auth = inject(AuthService);
    return roles.includes(auth.currentUser()?.role ?? '');
  };
}

// Usage
{ path: 'admin', component: AdminComponent, canActivate: [roleGuard('admin', 'superadmin')] }
```

### Guard Types

| Guard | When it Runs | Use Case |
|-------|-------------|----------|
| `canActivate` | Before route activates | Auth check |
| `canActivateChild` | Before child route activates | Parent-level auth |
| `canDeactivate` | Before leaving route | Unsaved changes warning |
| `canLoad` | Before lazy module downloads | Don't even download if unauthorized |
| `canMatch` `[v16+]` | Before route matching | Conditional route matching |

---

## Resolvers

### Blocking Resolver (v15)

Data is fetched **before** the route activates. The page doesn't render until the resolver completes.

```typescript
@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(
    private userService: UserService,
    private router: Router,
  ) {}

  resolve(route: ActivatedRouteSnapshot): Observable<User> {
    const id = route.paramMap.get('id')!;
    return this.userService.getUser(id).pipe(
      catchError(() => {
        this.router.navigate(['/users']);
        return EMPTY;
      }),
    );
  }
}

// Route config
{ path: ':id', component: UserDetailComponent, resolve: { user: UserResolver } }

// Component receives resolved data
@Component({ /* ... */ })
export class UserDetailComponent implements OnInit {
  user: User;

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.user = this.route.snapshot.data['user'];
    // Or reactively:
    // this.route.data.pipe(map(d => d['user']))
  }
}
```

### Functional Resolver `[v15+]`

```typescript
export const userResolver: ResolveFn<User> = (route) => {
  const userService = inject(UserService);
  const router = inject(Router);
  const id = route.paramMap.get('id')!;

  return userService.getUser(id).pipe(
    catchError(() => {
      router.navigate(['/users']);
      return EMPTY;
    }),
  );
};
```

---

## Non-Blocking Data Prefetch

**Problem with resolvers:** The page shows nothing until data loads — bad UX for slow APIs.

**Solution:** Navigate immediately, show skeleton/spinner, stream data in.

```typescript
// Service — prefetch on navigation
@Injectable({ providedIn: 'root' })
export class UserPrefetchService {
  private userCache$ = new BehaviorSubject<User | null>(null);
  private loading$ = new BehaviorSubject<boolean>(false);

  constructor(
    private userService: UserService,
    private router: Router,
  ) {
    // Listen for navigation events
    this.router.events.pipe(
      filter(e => e instanceof NavigationEnd),
      map(() => this.router.routerState.root),
      map(root => this.extractUserId(root)),
      filter((id): id is string => id !== null),
      distinctUntilChanged(),
    ).subscribe(id => this.prefetch(id));
  }

  private prefetch(id: string): void {
    this.loading$.next(true);
    this.userService.getUser(id).pipe(
      finalize(() => this.loading$.next(false)),
    ).subscribe({
      next: user => this.userCache$.next(user),
      error: () => this.userCache$.next(null),
    });
  }

  private extractUserId(route: ActivatedRouteSnapshot): string | null {
    // Walk the route tree to find :id param
    while (route.firstChild) route = route.firstChild;
    return route.paramMap.get('id');
  }

  get user$(): Observable<User | null> {
    return this.userCache$.asObservable();
  }

  get isLoading$(): Observable<boolean> {
    return this.loading$.asObservable();
  }
}

// Component — renders immediately with skeleton
@Component({
  template: `
    <app-skeleton *ngIf="loading$ | async; else content"></app-skeleton>
    <ng-template #content>
      <div *ngIf="user$ | async as user">
        <h1>{{ user.name }}</h1>
        <p>{{ user.email }}</p>
      </div>
    </ng-template>
  `
})
export class UserDetailComponent {
  user$ = this.prefetch.user$;
  loading$ = this.prefetch.isLoading$;

  constructor(private prefetch: UserPrefetchService) {}
}
```

### Resolver vs Prefetch Decision

| | Blocking Resolver | Non-Blocking Prefetch |
|-|-------------------|----------------------|
| **UX** | Blank page until data loads | Instant navigation + skeleton |
| **Perceived speed** | Slow (user waits) | Fast (immediate feedback) |
| **Implementation** | Simple (built-in) | More code (manual) |
| **Error handling** | Redirect before render | Show error in-page |
| **Best for** | Critical data (can't render without it) | Most data (render skeleton first) |

---

## Nested and Auxiliary Routes

```typescript
// Nested routes — child router-outlet
const routes: Routes = [
  {
    path: 'settings',
    component: SettingsLayoutComponent,
    children: [
      { path: '', redirectTo: 'profile', pathMatch: 'full' },
      { path: 'profile', component: ProfileSettingsComponent },
      { path: 'security', component: SecuritySettingsComponent },
      { path: 'notifications', component: NotificationSettingsComponent },
    ],
  },
];

// Auxiliary routes — named outlets (e.g., sidebar, modal)
const routes: Routes = [
  { path: 'users', component: UserListComponent },
  { path: 'chat', component: ChatComponent, outlet: 'sidebar' },
];
// URL: /users(sidebar:chat)
// <router-outlet></router-outlet>
// <router-outlet name="sidebar"></router-outlet>
```

---

## See Also

- `modules.md` — `loadChildren` with modules vs `loadComponent` standalone
- `performance.md` — Lazy loading impact on bundle size
- `services.md` — Guards and resolvers as injectable services
- `../../../cs/optimization/lazy-evaluation.md` — Lazy loading theory
