# Clean Architecture

Layers with dependencies pointing inward — business logic at the center, frameworks at the edges.

---

## The Dependency Rule

> Source code dependencies must point only **inward**, toward higher-level policies.

```
┌──────────────────────────────────────────────────────┐
│  Frameworks & Drivers (UI, DB, Web, Devices)         │
│  ┌──────────────────────────────────────────────┐    │
│  │  Interface Adapters (Controllers, Presenters) │    │
│  │  ┌──────────────────────────────────────┐     │    │
│  │  │  Use Cases (Application Logic)        │     │    │
│  │  │  ┌──────────────────────────────┐     │     │    │
│  │  │  │  Entities (Business Rules)    │     │     │    │
│  │  │  └──────────────────────────────┘     │     │    │
│  │  └──────────────────────────────────────┘     │    │
│  └──────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────┘

  Dependencies: Outer → Inner (never inner → outer)
```

Nothing in an inner circle can know about anything in an outer circle. Names, types, functions — nothing from the outer layer is mentioned in inner code.

---

## The Four Layers

### Entities (Enterprise Business Rules)

The core domain objects. They encode business rules that would exist even without software.

```typescript
// Entity — zero framework dependencies
class Money {
  constructor(
    readonly amount: number,
    readonly currency: string
  ) {
    if (amount < 0) throw new Error('Amount cannot be negative');
  }

  add(other: Money): Money {
    if (this.currency !== other.currency) throw new Error('Currency mismatch');
    return new Money(this.amount + other.amount, this.currency);
  }
}

class Order {
  constructor(
    readonly id: string,
    readonly items: ReadonlyArray<OrderItem>,
    readonly status: OrderStatus
  ) {}

  get total(): Money {
    return this.items.reduce(
      (sum, item) => sum.add(item.price),
      new Money(0, 'USD')
    );
  }

  canCancel(): boolean {
    return this.status === 'pending' || this.status === 'confirmed';
  }
}
```

### Use Cases (Application Business Rules)

Orchestrate data flow between entities. Each use case represents **one thing** the application does.

```typescript
// Use case — depends on entities + port interfaces, NOT frameworks
interface OrderRepository {
  findById(id: string): Promise<Order | null>;
  save(order: Order): Promise<void>;
}

interface PaymentGateway {
  charge(amount: Money, method: PaymentMethod): Promise<PaymentResult>;
}

class PlaceOrderUseCase {
  constructor(
    private orders: OrderRepository,   // Port (interface)
    private payments: PaymentGateway   // Port (interface)
  ) {}

  async execute(input: PlaceOrderInput): Promise<PlaceOrderOutput> {
    const order = Order.create(input.items);

    const paymentResult = await this.payments.charge(
      order.total,
      input.paymentMethod
    );

    if (!paymentResult.success) {
      return { success: false, error: paymentResult.error };
    }

    await this.orders.save(order);
    return { success: true, orderId: order.id };
  }
}
```

### Interface Adapters (Controllers, Presenters, Gateways)

Convert data between the use case format and the format needed by external systems.

```typescript
// Controller — adapts HTTP request → use case input
class OrderController {
  constructor(private placeOrder: PlaceOrderUseCase) {}

  async handlePost(req: Request): Promise<Response> {
    const input: PlaceOrderInput = {
      items: req.body.items.map(mapToOrderItem),
      paymentMethod: req.body.payment,
    };

    const result = await this.placeOrder.execute(input);

    if (result.success) {
      return { status: 201, body: { orderId: result.orderId } };
    }
    return { status: 400, body: { error: result.error } };
  }
}

// Gateway — adapts port interface → external API
class StripePaymentGateway implements PaymentGateway {
  async charge(amount: Money, method: PaymentMethod): Promise<PaymentResult> {
    const response = await stripe.charges.create({
      amount: amount.amount * 100,  // Stripe uses cents
      currency: amount.currency,
      source: method.token,
    });
    return { success: response.status === 'succeeded' };
  }
}
```

### Frameworks & Drivers (Outermost)

The glue that connects everything: HTTP server, database driver, UI framework, bundler. This layer contains **no business logic**.

---

## Crossing Boundaries

Inner layers define **interfaces** (ports). Outer layers provide **implementations** (adapters). Data crosses boundaries via simple DTOs — never entities.

```
Use Case Layer:                 Interface Adapter Layer:
┌─────────────────────┐        ┌──────────────────────────┐
│ PlaceOrderUseCase   │        │ StripePaymentGateway     │
│                     │        │                          │
│ uses: PaymentGateway│───────→│ implements PaymentGateway│
│ (interface)         │        │ (concrete)               │
└─────────────────────┘        └──────────────────────────┘

  Inner defines the interface. Outer implements it.
  Dependency arrow: outer → inner. Data flow: either direction.
```

---

## Vertical Slice Architecture

An alternative to horizontal layering: organize by **feature**, not by layer.

```
Horizontal (layer-based):        Vertical (feature-based):
src/                             src/
├── controllers/                 ├── orders/
│   ├── OrderController          │   ├── PlaceOrder.usecase.ts
│   └── UserController           │   ├── PlaceOrder.controller.ts
├── services/                    │   ├── Order.entity.ts
│   ├── OrderService             │   └── Order.repository.ts
│   └── UserService              │
├── repositories/                ├── users/
│   ├── OrderRepository          │   ├── CreateUser.usecase.ts
│   └── UserRepository           │   ├── CreateUser.controller.ts
└── entities/                    │   ├── User.entity.ts
    ├── Order                    │   └── User.repository.ts
    └── User                     └── shared/
                                     └── Money.ts
```

### When to Use Which

| | Horizontal Layers | Vertical Slices |
|-|-------------------|-----------------|
| **Best for** | Small apps, shared infrastructure | Large apps, team autonomy |
| **Change scope** | Touch many folders for one feature | Touch one folder for one feature |
| **Risk** | God services, cross-cutting spaghetti | Code duplication across features |
| **Team model** | Full-stack contributors | Feature team ownership |

---

## Testing Benefit

```
Layer:               Test type:           Dependencies:
Entities             Unit tests           None
Use Cases            Integration tests    Mock ports (interfaces)
Interface Adapters   Integration tests    Mock use cases
Frameworks           E2E tests            Real everything

Inner layers are the easiest to test — zero external dependencies.
```

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Testable** | Inner layers have zero framework dependencies |
| **Framework-independent** | Swap UI framework without touching business logic |
| **Database-independent** | Swap storage without touching use cases |
| **Explicit boundaries** | Each layer has a clear responsibility |
| **Screaming architecture** | Folder structure screams what the app does, not what framework it uses |

---

## See Also

- `hexagonal.md` — Same principle: ports = interfaces, adapters = implementations
- `onion.md` — Same principle: domain at center, infrastructure at edges
- `dependency-injection.md` — How outer layers are wired to inner interfaces
- `../functional/pure-functions.md` — Entities and use cases should be pure
