# Architecture Boundaries

Dependency direction rules and layer separation for maintainable systems.

---

## Applies When

- Any project with multiple modules or components
- Code that will be maintained long-term
- Teams larger than one person

## Ignore When

- Quick prototypes or spikes (but refactor before production)
- Single-file scripts

---

## Core Principle: Dependencies Point Inward

```
┌─────────────────────────────────────────┐
│              UI / Presentation          │  ← Depends on everything below
├─────────────────────────────────────────┤
│           Application / Use Cases       │  ← Depends on domain
├─────────────────────────────────────────┤
│              Domain / Business          │  ← Depends on nothing
├─────────────────────────────────────────┤
│           Infrastructure / Data         │  ← Implements domain interfaces
└─────────────────────────────────────────┘
```

**Domain has ZERO external dependencies.** Everything else depends on domain.

---

## Layer Rules

### 1. UI Layer (Outermost)

- Handles user interaction
- Calls application layer
- Never contains business logic
- Can be replaced without touching domain

```javascript
// ✅ UI calls application
button.addEventListener('click', () => {
  orderService.placeOrder(cartItems);
});

// ❌ UI contains business logic
button.addEventListener('click', () => {
  if (cartItems.length > 0 && user.hasPaymentMethod()) {
    const total = cartItems.reduce((sum, i) => sum + i.price, 0);
    // ... more business logic
  }
});
```

### 2. Application Layer

- Orchestrates use cases
- Calls domain objects
- Handles cross-cutting concerns (logging, transactions)
- No business rules here

```javascript
// ✅ Application orchestrates
class OrderService {
  async placeOrder(items) {
    const order = Order.create(items);      // Domain creates
    await this.orderRepo.save(order);       // Infrastructure persists
    await this.notifier.notify(order);      // Infrastructure notifies
    return order;
  }
}
```

### 3. Domain Layer (Core)

- Contains business rules
- Pure functions and entities
- No framework dependencies
- No I/O operations

```javascript
// ✅ Domain is pure
class Order {
  static create(items) {
    if (items.length === 0) {
      throw new BusinessError('EMPTY_ORDER', 'Order must have items');
    }
    return new Order(items, this.calculateTotal(items));
  }
  
  static calculateTotal(items) {
    return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  }
}
```

### 4. Infrastructure Layer

- Implements interfaces defined by domain
- Handles external systems (DB, API, file system)
- Can be swapped without touching domain

```javascript
// Domain defines interface
// infrastructure/OrderRepository.js implements it
class OrderRepository {
  async save(order) {
    await db.query('INSERT INTO orders...', [order.id, order.total]);
  }
}
```

---

## Module Boundaries

### Rule: Modules Communicate Through Interfaces

```javascript
// ❌ Direct import of internal
import { validateEmail } from '../user/internal/validation.js';

// ✅ Import from module's public API
import { UserService } from '../user/index.js';
```

### Barrel Exports Define Public API

```javascript
// user/index.js — the module's public contract
export { UserService } from './UserService.js';
export { User } from './User.js';
// Internal helpers NOT exported
```

### No Circular Dependencies

```
// ❌ Circular
ModuleA → ModuleB → ModuleA

// ✅ Extract shared code
ModuleA → SharedModule
ModuleB → SharedModule
```

---

## Folder Structure (Example)

```
src/
├── domain/           ← Pure business logic (no dependencies)
│   ├── Order.js
│   ├── User.js
│   └── errors.js
├── application/      ← Use cases (depends on domain)
│   ├── OrderService.js
│   └── UserService.js
├── infrastructure/   ← External systems (implements domain interfaces)
│   ├── db/
│   ├── api/
│   └── storage/
└── ui/               ← Presentation (depends on application)
    ├── components/
    └── pages/
```

---

## Dependency Injection

### Why: Testability + Swappability

```javascript
// ✅ Dependencies injected
class OrderService {
  constructor(orderRepo, notifier) {
    this.orderRepo = orderRepo;
    this.notifier = notifier;
  }
}

// In production
new OrderService(new PostgresOrderRepo(), new EmailNotifier());

// In tests
new OrderService(new MockOrderRepo(), new MockNotifier());
```

---

## Validation Checklist

- [ ] Domain layer has zero imports from infrastructure or UI
- [ ] No circular dependencies between modules
- [ ] Each module has a barrel export (index.js) defining its public API
- [ ] Business logic lives in domain, not in UI or infrastructure
- [ ] External dependencies are injected, not hardcoded

---

## Depends On

- `00-precedence.md` — Project rules win
- `01-precision-contracts.md` — Boundary contracts

## See Also

- `03-error-model.md` — Error handling across boundaries
