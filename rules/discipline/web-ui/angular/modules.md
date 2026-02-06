# Angular Modules (NgModules)

NgModules are the organizational unit in Angular 15 — every component, directive, pipe, and service belongs to a module.

---

## NgModule Anatomy

```typescript
@NgModule({
  declarations: [        // Components, directives, pipes OWNED by this module
    UserListComponent,
    UserCardComponent,
    HighlightDirective,
    DateFormatPipe,
  ],
  imports: [             // Other modules whose exports this module needs
    CommonModule,
    FormsModule,
    HttpClientModule,
    SharedModule,
  ],
  exports: [             // Declarations available to importing modules
    UserListComponent,   // Only export what consumers need
  ],
  providers: [           // Services scoped to this module's injector
    UserService,
  ],
})
export class UserModule {}
```

### Declaration Rules

| Property | What goes here | Scope |
|----------|---------------|-------|
| `declarations` | Components, directives, pipes | Private to this module |
| `imports` | Other NgModules | Makes their exports available |
| `exports` | Subset of declarations + re-exported modules | Available to importers |
| `providers` | Services, interceptors, guards | Module-level injector |
| `bootstrap` | Root component (AppModule only) | App entry point |

**Key rule:** A declaration belongs to **exactly one** module. Declaring the same component in two modules is a compile error.

---

## Module Types

### AppModule (Root)

```typescript
@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,         // Only in AppModule (includes CommonModule)
    HttpClientModule,      // App-wide HTTP
    AppRoutingModule,      // Root routes
    CoreModule,            // Singleton services
  ],
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
  ],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

### CoreModule (Singleton Services)

Services that must exist as **one instance** app-wide. Imported **only** in AppModule.

```typescript
@NgModule({
  providers: [
    AuthService,
    LoggerService,
    ErrorHandlerService,
  ],
})
export class CoreModule {
  // Guard: prevent re-import
  constructor(@Optional() @SkipSelf() parentModule: CoreModule) {
    if (parentModule) {
      throw new Error('CoreModule is already loaded. Import it only in AppModule.');
    }
  }
}
```

### SharedModule (Reusable Declarations)

Components, directives, and pipes used across feature modules. **No services** (to avoid multiple instances).

```typescript
@NgModule({
  declarations: [
    ButtonComponent,
    CardComponent,
    SpinnerComponent,
    HighlightDirective,
    TruncatePipe,
    DateFormatPipe,
  ],
  imports: [
    CommonModule,
    FormsModule,
    ReactiveFormsModule,
  ],
  exports: [
    // Re-export Angular modules so features don't import them individually
    CommonModule,
    FormsModule,
    ReactiveFormsModule,
    // Export shared declarations
    ButtonComponent,
    CardComponent,
    SpinnerComponent,
    HighlightDirective,
    TruncatePipe,
    DateFormatPipe,
  ],
})
export class SharedModule {}
```

### Feature Modules

One per business domain. Lazy-loaded via the router.

```typescript
// user.module.ts
@NgModule({
  declarations: [
    UserListComponent,
    UserDetailComponent,
    UserFormComponent,
  ],
  imports: [
    SharedModule,
    UserRoutingModule,
  ],
})
export class UserModule {}

// user-routing.module.ts
const routes: Routes = [
  { path: '', component: UserListComponent },
  { path: ':id', component: UserDetailComponent },
  { path: ':id/edit', component: UserFormComponent },
];

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule],
})
export class UserRoutingModule {}
```

---

## forRoot / forChild Pattern

Modules that provide **both declarations and services** need to control where services are registered.

```typescript
@NgModule({
  declarations: [ToastComponent],
  exports: [ToastComponent],
})
export class ToastModule {
  // forRoot — call once in AppModule, registers singleton service
  static forRoot(config: ToastConfig): ModuleWithProviders<ToastModule> {
    return {
      ngModule: ToastModule,
      providers: [
        ToastService,
        { provide: TOAST_CONFIG, useValue: config },
      ],
    };
  }

  // forChild — call in feature modules, no duplicate service
  static forChild(): ModuleWithProviders<ToastModule> {
    return {
      ngModule: ToastModule,
      providers: [],  // No services — use parent's singleton
    };
  }
}

// AppModule
@NgModule({
  imports: [ToastModule.forRoot({ duration: 3000, position: 'top-right' })],
})
export class AppModule {}

// FeatureModule
@NgModule({
  imports: [ToastModule.forChild()],  // Gets declarations, shares service
})
export class FeatureModule {}
```

---

## Module Organization Pattern

```
src/app/
├── app.module.ts              ← Root module
├── app-routing.module.ts      ← Root routes (lazy-loads features)
├── app.component.ts
│
├── core/                      ← Singleton services, guards, interceptors
│   ├── core.module.ts
│   ├── services/
│   │   ├── auth.service.ts
│   │   └── logger.service.ts
│   ├── guards/
│   │   └── auth.guard.ts
│   └── interceptors/
│       └── auth.interceptor.ts
│
├── shared/                    ← Reusable components, directives, pipes
│   ├── shared.module.ts
│   ├── components/
│   │   ├── button/
│   │   └── card/
│   ├── directives/
│   │   └── highlight.directive.ts
│   └── pipes/
│       └── truncate.pipe.ts
│
└── features/                  ← Feature modules (lazy-loaded)
    ├── users/
    │   ├── user.module.ts
    │   ├── user-routing.module.ts
    │   └── components/
    ├── orders/
    │   ├── order.module.ts
    │   ├── order-routing.module.ts
    │   └── components/
    └── dashboard/
        ├── dashboard.module.ts
        └── components/
```

---

## `[v16+]` Standalone Migration Path

Angular 16+ allows components without NgModules:

```typescript
// Standalone component — no module needed
@Component({
  selector: 'app-user-card',
  standalone: true,                    // [v16+]
  imports: [CommonModule, RouterModule], // Import directly in component
  template: `
    <div *ngIf="user">
      <h3>{{ user.name }}</h3>
      <a [routerLink]="['/users', user.id]">View</a>
    </div>
  `,
})
export class UserCardComponent {
  @Input() user!: User;
}
```

### Bootstrapping Without NgModules `[v17+]`

```typescript
// main.ts — no AppModule
bootstrapApplication(AppComponent, {
  providers: [
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor])),
    provideAnimations(),
  ],
});
```

### Migration Strategy

| Step | Action |
|------|--------|
| 1 | Make leaf components standalone first (shared components) |
| 2 | Migrate feature components, importing deps directly |
| 3 | Replace feature modules with route-level `loadComponent` |
| 4 | Replace SharedModule with direct imports |
| 5 | Replace CoreModule with `provideX()` functions in bootstrap |
| 6 | Remove AppModule, use `bootstrapApplication` |

**Keep NgModules when:** third-party libraries require them, team is on v15, or migration is not a priority.

---

## See Also

- `architecture.md` — How modules map to folder structure
- `dependency-injection.md` — Module-level vs root-level providers
- `routing.md` — Lazy loading via `loadChildren` (modules) vs `loadComponent` (standalone)
- `../../../cs/architecture/clean-architecture.md` — Modules as architectural boundaries
