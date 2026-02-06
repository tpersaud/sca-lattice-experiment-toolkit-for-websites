# Playbook: Angular Architecture

End-to-end guide for architecting large Angular applications — from project structure to library extraction.

---

## Decision Tree: Project Structure

```
How many features?
├── < 5 features → Flat feature folders in src/app/
├── 5–15 features → Feature modules + SharedModule + CoreModule
└── 15+ features or multiple apps → Nx monorepo with library boundaries
```

```
How many developers?
├── 1–3 → Single app, feature modules
├── 3–10 → Feature modules with strict boundaries, consider Nx
└── 10+ → Nx monorepo, team-owned libraries, enforced dependency rules
```

```
Will there be multiple apps (customer portal + admin)?
├── No → Single app with feature modules
└── Yes → Nx monorepo with shared libraries
```

---

## Step 1: Define Module Boundaries

### Feature Module Inventory

List every feature area of the application:

```
Feature               | Route        | Team      | Complexity
──────────────────────|──────────────|───────────|──────────
Dashboard             | /dashboard   | Core      | Medium
User Management       | /users       | Core      | High
Order Management      | /orders      | Commerce  | High
Product Catalog       | /products    | Commerce  | Medium
Reports/Analytics     | /reports     | BI        | High
Settings              | /settings    | Core      | Low
Authentication        | /login       | Core      | Medium
```

### Module Dependency Map

```
AppModule (root)
├── CoreModule (singleton services, guards, interceptors)
├── SharedModule (reusable UI components, directives, pipes)
└── Feature modules (lazy-loaded):
    ├── DashboardModule → uses: SharedModule, CoreModule services
    ├── UserModule → uses: SharedModule, CoreModule services
    ├── OrderModule → uses: SharedModule, CoreModule services, ProductModule models
    ├── ProductModule → uses: SharedModule, CoreModule services
    ├── ReportModule → uses: SharedModule, CoreModule services
    └── SettingsModule → uses: SharedModule, CoreModule services

Rule: Feature modules NEVER import other feature modules directly.
Shared data → CoreModule service or shared state library.
```

---

## Step 2: Folder Structure

### Standard Angular App

```
src/app/
├── app.module.ts
├── app-routing.module.ts
├── app.component.ts
│
├── core/
│   ├── core.module.ts
│   ├── guards/
│   │   ├── auth.guard.ts
│   │   └── role.guard.ts
│   ├── interceptors/
│   │   ├── auth.interceptor.ts
│   │   ├── error.interceptor.ts
│   │   └── loading.interceptor.ts
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── logger.service.ts
│   │   └── notification.service.ts
│   └── models/
│       ├── user.model.ts
│       └── api-response.model.ts
│
├── shared/
│   ├── shared.module.ts
│   ├── components/
│   │   ├── button/
│   │   ├── card/
│   │   ├── modal/
│   │   ├── spinner/
│   │   ├── table/
│   │   └── form-field/
│   ├── directives/
│   │   ├── click-outside.directive.ts
│   │   └── autofocus.directive.ts
│   └── pipes/
│       ├── truncate.pipe.ts
│       └── relative-time.pipe.ts
│
├── features/
│   ├── dashboard/
│   │   ├── dashboard.module.ts
│   │   ├── dashboard-routing.module.ts
│   │   ├── pages/
│   │   │   └── dashboard-page/
│   │   │       ├── dashboard-page.component.ts
│   │   │       ├── dashboard-page.component.html
│   │   │       └── dashboard-page.component.spec.ts
│   │   ├── components/
│   │   │   ├── stats-card/
│   │   │   └── activity-feed/
│   │   └── services/
│   │       └── dashboard.service.ts
│   │
│   ├── users/
│   │   ├── user.module.ts
│   │   ├── user-routing.module.ts
│   │   ├── pages/
│   │   │   ├── user-list-page/
│   │   │   └── user-detail-page/
│   │   ├── components/
│   │   │   ├── user-card/
│   │   │   └── user-form/
│   │   ├── services/
│   │   │   └── user.service.ts
│   │   ├── state/                  ← NgRx (if used)
│   │   │   ├── user.actions.ts
│   │   │   ├── user.reducer.ts
│   │   │   ├── user.selectors.ts
│   │   │   └── user.effects.ts
│   │   └── models/
│   │       └── user.interface.ts
│   │
│   └── orders/
│       └── ... (same pattern)
│
└── layouts/
    ├── main-layout/
    │   ├── main-layout.component.ts
    │   ├── main-layout.component.html
    │   └── components/
    │       ├── header/
    │       ├── sidebar/
    │       └── footer/
    └── auth-layout/
        └── auth-layout.component.ts
```

### Nx Monorepo

```
workspace/
├── apps/
│   ├── customer-portal/
│   │   └── src/app/
│   │       ├── app.module.ts
│   │       └── app-routing.module.ts  ← Composes feature libs
│   └── admin-dashboard/
│       └── src/app/
│
├── libs/
│   ├── shared/
│   │   ├── ui/                        ← Shared UI components
│   │   │   ├── src/lib/
│   │   │   │   ├── button/
│   │   │   │   ├── card/
│   │   │   │   └── shared-ui.module.ts
│   │   │   └── index.ts              ← Public API (barrel)
│   │   ├── models/                    ← Shared interfaces/types
│   │   └── util/                      ← Pure utility functions
│   │
│   ├── users/
│   │   ├── feature/                   ← Smart components, pages
│   │   ├── data-access/               ← Services, state, API
│   │   └── ui/                        ← Presentational components
│   │
│   └── orders/
│       ├── feature/
│       ├── data-access/
│       └── ui/
│
├── nx.json
└── .eslintrc.json                     ← Module boundary enforcement
```

---

## Step 3: State Management Decision

```
Does the feature share state with other features?
├── No → Local state (BehaviorSubject in service, or ComponentStore)
└── Yes →
    How complex is the shared state?
    ├── Simple (1-2 properties) → Shared service with BehaviorSubject
    ├── Medium (entity CRUD) → NgRx with Entity adapter
    └── Complex (many actions, side effects) → Full NgRx (Store + Effects)
```

### State Placement

```
Global state (NgRx Store):
- Authentication status
- Current user
- App-wide settings
- Cross-feature shared entities

Feature state (NgRx forFeature or ComponentStore):
- Feature-specific entities (users list, orders list)
- Feature UI state (filters, pagination, selections)
- Form state

Component state (class properties or signals):
- Toggle visibility
- Form values
- Temporary UI state
```

---

## Step 4: Service Layer Architecture

```
Component (UI)
    ↓ injects
Facade Service (optional, simplifies complex cases)
    ↓ delegates to
Domain Service (business logic) + State (NgRx or BehaviorSubject)
    ↓ calls
API Service (HTTP, WebSocket)
    ↓
Backend
```

```typescript
// API service — pure HTTP, no state, no business logic
@Injectable({ providedIn: 'root' })
export class UserApiService {
  constructor(private http: HttpClient) {}

  getAll(): Observable<UserDto[]> {
    return this.http.get<UserDto[]>('/api/users');
  }

  getById(id: string): Observable<UserDto> {
    return this.http.get<UserDto>(`/api/users/${id}`);
  }
}

// Domain service — business logic, mapping, validation
@Injectable({ providedIn: 'root' })
export class UserDomainService {
  constructor(private api: UserApiService) {}

  getActiveUsers(): Observable<User[]> {
    return this.api.getAll().pipe(
      map(dtos => dtos.filter(d => d.status === 'active')),
      map(dtos => dtos.map(mapDtoToUser)),
    );
  }
}

// Facade — single entry point for components
@Injectable({ providedIn: 'root' })
export class UserFacade {
  readonly users$ = this.store.select(selectAllUsers);
  readonly loading$ = this.store.select(selectLoading);

  constructor(private store: Store) {}

  loadUsers(): void { this.store.dispatch(loadUsers()); }
}
```

---

## Step 5: Lazy Loading Strategy

```
Route              | Loading    | Reason
───────────────────|────────────|──────────
/login             | Eager      | Entry point, needed immediately
/dashboard         | Eager      | Landing page for authenticated users
/users             | Lazy       | Not always needed
/orders            | Lazy       | Not always needed
/reports           | Lazy       | Heavy, rarely used
/admin             | Lazy       | Few users access, large bundle
/settings          | Lazy       | Infrequently visited

Preloading:
- Dashboard: eager (landing page)
- Users, Orders: preload (commonly visited)
- Reports, Admin, Settings: on-demand only
```

---

## Step 6: Standalone Migration Path `[v16+]`

```
Phase 1: Leaf components → standalone
  - Shared components (buttons, cards)
  - Presentational components

Phase 2: Feature pages → standalone
  - Smart/container components
  - Replace feature module imports with direct imports

Phase 3: Routes → standalone
  - Replace loadChildren (module) with loadComponent
  - Use route-level providers

Phase 4: Bootstrap → standalone
  - Replace AppModule with bootstrapApplication
  - Use provideRouter, provideHttpClient, etc.

Phase 5: Remove NgModules
  - Delete empty module files
  - Remove CoreModule/SharedModule if all standalone
```

---

## See Also

- `../modules.md` — NgModule patterns and organization
- `../architecture.md` — Component tree, communication patterns
- `../ngrx.md` — State management patterns
- `../routing.md` — Lazy loading configuration
- `../../../../cs/architecture/clean-architecture.md` — Layered architecture theory
