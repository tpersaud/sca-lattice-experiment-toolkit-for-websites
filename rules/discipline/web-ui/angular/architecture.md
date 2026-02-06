# Angular Architecture

Component-based organization, folder conventions, monorepos, and layered architecture for Angular applications.

---

## Component Tree

Angular apps are trees of components. Every UI is a hierarchy:

```
AppComponent
├── HeaderComponent
│   ├── NavComponent
│   └── SearchBarComponent
├── RouterOutlet
│   └── (routed feature component)
│       ├── FilterSidebarComponent
│       └── ContentListComponent
│           └── ContentCardComponent
└── FooterComponent
```

### Component Communication

| Direction | Mechanism | Use Case |
|-----------|-----------|----------|
| Parent → Child | `@Input()` | Pass data down |
| Child → Parent | `@Output()` + EventEmitter | Emit events up |
| Siblings | Shared service | State shared across unrelated components |
| Deep nesting | Service + Observable/Signal | Avoid prop drilling |
| Global | NgRx / Store | App-wide state |

```typescript
// Parent → Child
@Component({
  template: `<app-user-card [user]="selectedUser" (edit)="onEdit($event)"></app-user-card>`
})
export class ParentComponent {
  selectedUser: User;
  onEdit(user: User): void { /* handle */ }
}

// Child
@Component({ selector: 'app-user-card' })
export class UserCardComponent {
  @Input() user!: User;
  @Output() edit = new EventEmitter<User>();
}
```

---

## Folder Structure

### Feature-Based (Recommended)

Organize by **business domain**, not by technical type:

```
src/app/
├── core/                          ← App-wide singletons
│   ├── core.module.ts
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── http-error.interceptor.ts
│   │   └── logger.service.ts
│   ├── guards/
│   │   └── auth.guard.ts
│   └── models/
│       └── user.model.ts
│
├── shared/                        ← Reusable UI components
│   ├── shared.module.ts
│   ├── components/
│   │   ├── button/
│   │   │   ├── button.component.ts
│   │   │   ├── button.component.html
│   │   │   ├── button.component.scss
│   │   │   └── button.component.spec.ts
│   │   └── modal/
│   └── pipes/
│       └── truncate.pipe.ts
│
├── features/                      ← Feature modules
│   ├── users/
│   │   ├── user.module.ts
│   │   ├── user-routing.module.ts
│   │   ├── pages/                 ← Smart (container) components
│   │   │   ├── user-list/
│   │   │   └── user-detail/
│   │   ├── components/            ← Presentational components
│   │   │   └── user-card/
│   │   ├── services/
│   │   │   └── user.service.ts
│   │   └── models/
│   │       └── user.interface.ts
│   │
│   ├── orders/
│   │   ├── order.module.ts
│   │   ├── order-routing.module.ts
│   │   ├── pages/
│   │   ├── components/
│   │   └── services/
│   │
│   └── dashboard/
│
├── layouts/                       ← Layout components
│   ├── main-layout/
│   └── auth-layout/
│
├── app.module.ts
├── app-routing.module.ts
└── app.component.ts
```

### Layered Architecture (Nx Style)

For large apps and monorepos, enforce dependency rules via library boundaries:

```
libs/
├── feature/                       ← Smart components, pages
│   ├── feature-users/
│   └── feature-orders/
│
├── ui/                            ← Presentational components
│   ├── ui-buttons/
│   └── ui-cards/
│
├── data-access/                   ← Services, state, API calls
│   ├── data-access-users/
│   └── data-access-orders/
│
├── util/                          ← Pure utility functions
│   ├── util-date/
│   └── util-validation/
│
└── shared/                        ← Cross-cutting models, interfaces
    └── shared-models/
```

**Dependency rule (enforced by Nx):**

```
feature → data-access → util
feature → ui → util
feature → shared
data-access → shared
ui → shared
util → (nothing)
shared → (nothing)

// ❌ ui cannot import data-access
// ❌ util cannot import feature
// ❌ data-access cannot import feature
```

This maps directly to Clean Architecture: features = use cases, data-access = interface adapters, util = entities.

---

## Monorepo with Nx

```
workspace/
├── apps/
│   ├── customer-portal/           ← Angular app
│   ├── admin-dashboard/           ← Angular app
│   └── api/                       ← Node/Nest backend
│
├── libs/
│   ├── shared/                    ← Cross-app shared code
│   │   ├── models/
│   │   └── util/
│   ├── customer/                  ← Customer domain libs
│   │   ├── feature-profile/
│   │   └── data-access-orders/
│   └── admin/                     ← Admin domain libs
│       ├── feature-user-mgmt/
│       └── data-access-analytics/
│
├── nx.json
├── tsconfig.base.json
└── package.json
```

### Nx Benefits

| Feature | Value |
|---------|-------|
| **Affected commands** | Only test/build what changed |
| **Dependency graph** | `nx graph` — visualize lib dependencies |
| **Boundary enforcement** | `@nx/enforce-module-boundaries` lint rule |
| **Code generation** | `nx generate @nx/angular:component` |
| **Caching** | Local + remote build cache |

---

## Component Patterns

### Barrel Exports

```typescript
// features/users/index.ts
export { UserModule } from './user.module';
export { UserService } from './services/user.service';
export { User } from './models/user.interface';
// Only export the public API — hide internal components
```

### Feature Shell Pattern

Each feature has a shell module that is the **only entry point**:

```typescript
// features/users/user-shell.module.ts — the lazy-loaded entry
@NgModule({
  imports: [
    UserRoutingModule,     // Routes
    SharedModule,          // Shared components
    StoreModule.forFeature('users', userReducer),  // NgRx (if used)
    EffectsModule.forFeature([UserEffects]),
  ],
  declarations: [
    UserListPageComponent,
    UserDetailPageComponent,
    UserCardComponent,
    UserFormComponent,
  ],
})
export class UserShellModule {}

// app-routing.module.ts
const routes: Routes = [
  {
    path: 'users',
    loadChildren: () => import('./features/users/user-shell.module')
      .then(m => m.UserShellModule),
  },
];
```

---

## Architecture Decision Record

When choosing structure, consider:

| Factor | Small App (< 10 features) | Large App (10+ features) | Monorepo (multiple apps) |
|--------|--------------------------|-------------------------|--------------------------|
| **Structure** | Feature folders in `src/app/` | Feature modules + shell pattern | Nx libs with boundary rules |
| **Shared code** | SharedModule | SharedModule + core libs | Shared libs across apps |
| **State** | Services + BehaviorSubject | NgRx per feature | NgRx + shared state libs |
| **Build** | Standard CLI | CLI + lazy loading | Nx affected + caching |
| **Team** | 1–3 devs | 3–10 devs | 10+ devs, multiple teams |

---

## See Also

- `modules.md` — NgModule types and organization
- `services.md` — Service placement in feature vs core
- `routing.md` — Lazy loading strategies for features
- `playbooks/architecture.md` — End-to-end architecture decision guide
- `../../../cs/architecture/clean-architecture.md` — Layered architecture theory
- `../../../cs/architecture/micro-frontends.md` — Multi-app composition
