# Angular Dependency Injection

Deep dive into Angular's hierarchical DI system — tokens, injectors, providers, and resolution strategies.

---

## How Angular DI Works

Angular maintains a **tree of injectors** that mirrors the component tree. When a component requests a dependency, Angular walks up the injector tree until it finds a provider.

```
NullInjector (throws error if reached)
    │
PlatformInjector (platform-level: browser APIs)
    │
RootInjector (providedIn: 'root', AppModule providers)
    │
ModuleInjector (lazy-loaded module providers)
    │
ElementInjector (component/directive providers)
    ├── ParentComponent providers
    │       │
    │   ChildComponent providers
    │       │
    │   GrandchildComponent (requests service)
    │       → walks UP until found
```

---

## InjectionToken

Type-safe tokens for non-class dependencies:

```typescript
// ❌ String tokens — collision risk, not type-safe
providers: [{ provide: 'API_URL', useValue: '/api' }]

// ✅ InjectionToken — unique, type-safe
export const API_URL = new InjectionToken<string>('API_URL');
export const FEATURE_FLAGS = new InjectionToken<FeatureFlags>('FEATURE_FLAGS');
export const LOGGER = new InjectionToken<Logger>('LOGGER');

// Registration
@NgModule({
  providers: [
    { provide: API_URL, useValue: 'https://api.example.com' },
    { provide: FEATURE_FLAGS, useValue: { darkMode: true, beta: false } },
  ],
})
export class AppModule {}

// Injection
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(
    @Inject(API_URL) private apiUrl: string,
    @Inject(FEATURE_FLAGS) private flags: FeatureFlags,
  ) {}
}
```

### Factory Token

```typescript
// Token with a default factory — tree-shakable
export const LOGGER = new InjectionToken<Logger>('LOGGER', {
  providedIn: 'root',
  factory: () => {
    const isProd = inject(ENVIRONMENT).production;
    return isProd ? new SilentLogger() : new ConsoleLogger();
  },
});
```

---

## Provider Types

### useClass — Substitute Implementation

```typescript
providers: [
  // Default: token and implementation are the same class
  { provide: UserService, useClass: UserService },
  // Shorthand:
  UserService,

  // Swap implementation:
  { provide: Logger, useClass: environment.production ? SilentLogger : ConsoleLogger },
]
```

### useValue — Static Value

```typescript
providers: [
  { provide: API_URL, useValue: 'https://api.example.com' },
  { provide: DEFAULT_TIMEOUT, useValue: 5000 },
  { provide: APP_CONFIG, useValue: { theme: 'dark', lang: 'en' } },
]
```

### useFactory — Dynamic Creation

```typescript
providers: [
  {
    provide: UserService,
    useFactory: (http: HttpClient, config: AppConfig) => {
      if (config.useMockApi) {
        return new MockUserService();
      }
      return new UserService(http, config.apiUrl);
    },
    deps: [HttpClient, APP_CONFIG],  // Factory dependencies
  },
]
```

### useExisting — Alias

```typescript
// Point one token to another — useful for abstract → concrete
providers: [
  ConsoleLogger,
  { provide: Logger, useExisting: ConsoleLogger },
  // Injecting Logger gives you the SAME instance as ConsoleLogger
]
```

---

## Hierarchical Injectors

### Element Injector (Component-Level)

```typescript
// Each instance of WizardComponent gets its OWN WizardState
@Component({
  selector: 'app-wizard',
  providers: [WizardStateService],  // Scoped to this component + children
})
export class WizardComponent {
  constructor(private state: WizardStateService) {}
}

// Two wizards on the same page = two independent state instances
// <app-wizard></app-wizard>  ← Instance A
// <app-wizard></app-wizard>  ← Instance B (different state)
```

### viewProviders vs providers

```typescript
@Component({
  selector: 'app-parent',
  providers: [ServiceA],       // Available to projected content (ng-content)
  viewProviders: [ServiceB],   // NOT available to projected content
  template: `
    <ng-content></ng-content>  <!-- projected children can see ServiceA, NOT ServiceB -->
    <app-child></app-child>    <!-- view children can see BOTH -->
  `
})
```

---

## Resolution Modifiers

### @Optional()

```typescript
// Don't throw if not found — return null
constructor(@Optional() private analytics: AnalyticsService | null) {
  // analytics may be null if no provider exists
  this.analytics?.trackPageView();
}
```

### @Self()

```typescript
// Only look in THIS component's injector — don't walk up
@Component({
  providers: [LocalService],
})
export class MyComponent {
  constructor(@Self() private local: LocalService) {}
  // Fails if LocalService is not in THIS component's providers
}
```

### @SkipSelf()

```typescript
// Skip THIS injector — start looking from parent
@Component({
  providers: [CounterService],  // Local instance
})
export class ChildComponent {
  constructor(
    private local: CounterService,           // This component's instance
    @SkipSelf() private parent: CounterService, // Parent's instance
  ) {}
}
```

### @Host()

```typescript
// Stop searching at the host component — don't go higher
constructor(@Host() private service: SomeService) {}
// Useful in directives to ensure they use the host component's provider
```

### Combined

```typescript
// Optional parent logger — don't fail, don't use local
constructor(@Optional() @SkipSelf() private parentLogger: Logger | null) {}
```

---

## Multi Providers

Register **multiple values** under the same token:

```typescript
export const VALIDATORS = new InjectionToken<Validator[]>('VALIDATORS');

@NgModule({
  providers: [
    { provide: VALIDATORS, useClass: RequiredValidator, multi: true },
    { provide: VALIDATORS, useClass: EmailValidator, multi: true },
    { provide: VALIDATORS, useClass: MinLengthValidator, multi: true },
  ],
})
export class ValidationModule {}

// Injection returns an array
@Injectable()
export class FormValidator {
  constructor(@Inject(VALIDATORS) private validators: Validator[]) {
    // validators = [RequiredValidator, EmailValidator, MinLengthValidator]
  }

  validate(value: unknown): ValidationError[] {
    return this.validators.flatMap(v => v.validate(value));
  }
}
```

Angular uses multi providers internally for `HTTP_INTERCEPTORS`, `APP_INITIALIZER`, `HAMMER_GESTURE_CONFIG`, etc.

---

## inject() Function `[v14+]`

Functional alternative to constructor injection:

```typescript
// Constructor injection (traditional)
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(
    private http: HttpClient,
    @Inject(API_URL) private apiUrl: string,
  ) {}
}

// inject() function (modern, works in constructors and field initializers)
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private apiUrl = inject(API_URL);
}

// Benefits of inject():
// 1. No constructor boilerplate
// 2. Works in functions (guards, interceptors, resolvers)
// 3. Enables composition without class inheritance

// Functional guard using inject()
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isAuthenticated() || router.createUrlTree(['/login']);
};
```

---

## Common Pitfalls

### Circular Dependencies

```typescript
// ❌ ServiceA depends on ServiceB, ServiceB depends on ServiceA
@Injectable({ providedIn: 'root' })
export class ServiceA {
  constructor(private b: ServiceB) {} // → ServiceB needs ServiceA → infinite loop
}

// ✅ Break the cycle with an intermediary or event bus
@Injectable({ providedIn: 'root' })
export class ServiceA {
  constructor(private mediator: MediatorService) {}
}
```

### NullInjectorError

```
NullInjectorError: No provider for UserService!

// Causes:
// 1. Service not decorated with @Injectable()
// 2. Service not in any providers array
// 3. Module not imported where needed
// 4. Lazy-loaded module has its own injector (can't see parent module providers)

// Fix: Use providedIn: 'root' or add to correct providers array
```

---

## See Also

- `services.md` — Service patterns, HttpClient, interceptors
- `modules.md` — Module-level providers, forRoot/forChild
- `testing.md` — Mocking and overriding providers in tests
- `../../../cs/architecture/dependency-injection.md` — DI theory (IoC, composition root)
