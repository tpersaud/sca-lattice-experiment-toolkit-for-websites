# Dependency Injection

Inversion of Control — supply dependencies from the outside instead of creating them inside.

---

## The Problem

```typescript
// ❌ Hard dependency — tightly coupled
class UserService {
  private http = new HttpClient();        // Creates its own dependency
  private cache = new CacheService();     // Creates its own dependency

  getUser(id: string) {
    const cached = this.cache.get(id);
    if (cached) return cached;
    return this.http.get(`/users/${id}`);
  }
}

// Problems:
// 1. Can't test without real HTTP and cache
// 2. Can't swap implementations (in-memory cache → Redis)
// 3. UserService controls the lifetime of its dependencies
```

```typescript
// ✅ Dependency Injection — dependencies supplied from outside
class UserService {
  constructor(
    private http: HttpClient,       // Injected
    private cache: CacheService     // Injected
  ) {}

  getUser(id: string) {
    const cached = this.cache.get(id);
    if (cached) return cached;
    return this.http.get(`/users/${id}`);
  }
}

// Test: inject mocks
const service = new UserService(mockHttp, mockCache);
```

---

## Inversion of Control (IoC)

The Hollywood Principle: **"Don't call us, we'll call you."**

| Traditional Control | Inverted Control |
|---|---|
| Module creates its dependencies | Module declares what it needs |
| Module controls lifetime | Container controls lifetime |
| Module knows concrete types | Module knows only interfaces |
| High coupling | Low coupling |

DI is one form of IoC. Others include event-driven programming, template method pattern, and service locators.

---

## Three Forms of Injection

### Constructor Injection (Preferred)

```typescript
class OrderService {
  constructor(
    private inventory: InventoryService,
    private payment: PaymentService,
    private notification: NotificationService
  ) {}
}
// All dependencies visible in the constructor signature
// Object is fully initialized after construction
```

### Property Injection

```typescript
class OrderService {
  inventory!: InventoryService;   // Set after construction
  payment!: PaymentService;
}
// ⚠️ Object may be used before dependencies are set
// Use only for optional dependencies
```

### Method Injection

```typescript
class OrderService {
  process(order: Order, payment: PaymentService) {
    return payment.charge(order.total);
  }
}
// Dependency varies per call — not a long-lived dependency
```

---

## DI Container

A container that manages **registration**, **resolution**, and **lifetime** of dependencies.

### Registration

```typescript
// Conceptual DI container
class Container {
  private registry = new Map<string, { factory: Function; scope: Scope }>();

  register<T>(token: string, factory: () => T, scope: Scope = 'transient') {
    this.registry.set(token, { factory, scope });
  }

  resolve<T>(token: string): T {
    const entry = this.registry.get(token);
    if (!entry) throw new Error(`No provider for ${token}`);

    switch (entry.scope) {
      case 'singleton':
        if (!entry.instance) entry.instance = entry.factory();
        return entry.instance as T;
      case 'transient':
        return entry.factory() as T;
    }
  }
}

// Usage
const container = new Container();
container.register('HttpClient', () => new HttpClient(), 'singleton');
container.register('UserService', () =>
  new UserService(container.resolve('HttpClient')), 'transient'
);

const service = container.resolve<UserService>('UserService');
```

### Lifetime Scopes

| Scope | Behavior | Use Case |
|-------|----------|----------|
| **Singleton** | One instance for entire app | HTTP client, config, logger |
| **Transient** | New instance per resolution | Stateful services, per-request handlers |
| **Scoped** | One instance per scope (e.g., per request) | Per-component, per-route services |

```
Singleton:   App ──→ [Instance A] ←── All consumers share
Transient:   App ──→ [Instance A] ←── Consumer 1
             App ──→ [Instance B] ←── Consumer 2
Scoped:      Scope 1 ──→ [Instance A] ←── Consumers in scope 1
             Scope 2 ──→ [Instance B] ←── Consumers in scope 2
```

---

## Hierarchical Injection

Containers can form a tree. Child containers inherit from parents but can override registrations:

```
Root Container
├── register(Logger, ConsoleLogger)
├── register(HttpClient, singleton)
│
├── Feature A Container
│   └── register(Logger, FileLogger)     ← Overrides parent
│       → resolves Logger = FileLogger
│       → resolves HttpClient = from Root (inherited)
│
└── Feature B Container
    → resolves Logger = ConsoleLogger (inherited)
    → resolves HttpClient = from Root (inherited)
```

This enables **scoped overrides** — a feature module can swap implementations without affecting the rest of the app.

---

## Service Locator (Anti-Pattern)

```typescript
// ❌ Service Locator — hides dependencies
class UserService {
  getUser(id: string) {
    const http = ServiceLocator.get('HttpClient');  // Hidden dependency
    return http.get(`/users/${id}`);
  }
}
// Problems:
// 1. Dependencies invisible — not in constructor
// 2. Runtime errors instead of compile-time errors
// 3. Hard to test — must configure global locator

// ✅ DI — dependencies explicit
class UserService {
  constructor(private http: HttpClient) {}  // Visible, testable
}
```

| | DI | Service Locator |
|-|---|----------------|
| **Dependencies** | Explicit (constructor) | Hidden (runtime lookup) |
| **Failures** | Compile-time | Runtime |
| **Testing** | Pass mocks directly | Configure global state |
| **Coupling** | To abstractions | To locator + abstractions |

---

## Composition Root

The **one place** in the app where all dependencies are wired together. Everything else receives dependencies — only the composition root creates them.

```typescript
// composition-root.ts — the ONLY file that knows concrete types
const logger = new ConsoleLogger();
const http = new FetchHttpClient(logger);
const cache = new InMemoryCache();
const userService = new UserService(http, cache);
const app = new App(userService);

app.start();
```

### Rules

1. **One per app** — single wiring point
2. **As close to entry point as possible** — `main.ts`, `index.ts`
3. **Only place that references concrete implementations**
4. **All other code depends on abstractions (interfaces/types)**

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Testable** | Inject mocks/stubs without changing production code |
| **Loosely coupled** | Modules depend on interfaces, not implementations |
| **Swappable** | Change implementations at the composition root |
| **Explicit** | Constructor shows exactly what a class needs |
| **Lifetime control** | Container manages singleton/transient/scoped |

---

## See Also

- `clean-architecture.md` — Dependency rule (inward-pointing dependencies)
- `hexagonal.md` — Ports are interfaces, adapters are injected implementations
- `onion.md` — Infrastructure injected into domain services
- `../../patterns/creational/factory.md` — Factories as dependency providers
