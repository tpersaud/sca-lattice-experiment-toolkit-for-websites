# Hexagonal Architecture (Ports & Adapters)

Isolate the application core from external systems through explicit interfaces (ports) and swappable implementations (adapters).

---

## Origin

Alistair Cockburn (2005). The hexagon shape is arbitrary — it simply provides enough sides to draw multiple ports. The key idea: **the application doesn't know what's driving it or what it's driving**.

```
                    ┌──────────────┐
     Driving        │              │        Driven
    (Primary)       │  Application │       (Secondary)
                    │     Core     │
  ┌──────────┐     │              │     ┌──────────────┐
  │ REST API ├────→ Port    Port ──────→│   Database   │
  └──────────┘     │              │     └──────────────┘
  ┌──────────┐     │              │     ┌──────────────┐
  │   CLI    ├────→ Port    Port ──────→│  Email Svc   │
  └──────────┘     │              │     └──────────────┘
  ┌──────────┐     │              │     ┌──────────────┐
  │  Tests   ├────→ Port    Port ──────→│  File Store  │
  └──────────┘     │              │     └──────────────┘
                    └──────────────┘
```

---

## Ports and Adapters

### Port = Interface (What the app needs)

A port is a **contract** defined by the application core. It declares what the core needs without knowing how it's provided.

```typescript
// Driving port — how the outside world uses the app
interface OrderService {
  placeOrder(items: OrderItem[]): Promise<OrderResult>;
  cancelOrder(orderId: string): Promise<void>;
}

// Driven port — what the app needs from the outside world
interface OrderRepository {
  save(order: Order): Promise<void>;
  findById(id: string): Promise<Order | null>;
}

interface NotificationSender {
  send(to: string, message: string): Promise<void>;
}
```

### Adapter = Implementation (How it's provided)

An adapter implements a port with a specific technology. Multiple adapters can implement the same port.

```typescript
// Production adapter — PostgreSQL
class PostgresOrderRepository implements OrderRepository {
  constructor(private pool: Pool) {}

  async save(order: Order): Promise<void> {
    await this.pool.query(
      'INSERT INTO orders (id, items, status) VALUES ($1, $2, $3)',
      [order.id, JSON.stringify(order.items), order.status]
    );
  }

  async findById(id: string): Promise<Order | null> {
    const result = await this.pool.query('SELECT * FROM orders WHERE id = $1', [id]);
    return result.rows[0] ? mapToOrder(result.rows[0]) : null;
  }
}

// Test adapter — in-memory
class InMemoryOrderRepository implements OrderRepository {
  private orders = new Map<string, Order>();

  async save(order: Order): Promise<void> {
    this.orders.set(order.id, order);
  }

  async findById(id: string): Promise<Order | null> {
    return this.orders.get(id) ?? null;
  }
}
```

---

## Driving vs Driven

### Driving (Primary) — Who calls the app

The outside world initiates action on the application core.

```
User → REST Controller (adapter) → OrderService (port) → Application Core
User → CLI Command (adapter)     → OrderService (port) → Application Core
Test → Direct call (adapter)     → OrderService (port) → Application Core
```

- REST API adapter
- CLI adapter
- GraphQL adapter
- Test harness adapter
- Message queue consumer adapter

### Driven (Secondary) — What the app calls

The application core reaches out to external systems through driven ports.

```
Application Core → OrderRepository (port) → PostgresAdapter → Database
Application Core → OrderRepository (port) → InMemoryAdapter → Map
Application Core → NotificationSender (port) → EmailAdapter → SMTP
Application Core → NotificationSender (port) → MockAdapter → Test spy
```

- Database adapter
- HTTP client adapter
- File system adapter
- Email/SMS adapter
- Cache adapter

---

## Wiring It Together

```typescript
// Composition root — only place that knows concrete types
function createApp(config: Config) {
  // Driven adapters (secondary)
  const orderRepo = config.env === 'test'
    ? new InMemoryOrderRepository()
    : new PostgresOrderRepository(config.dbPool);

  const notifier = config.env === 'test'
    ? new MockNotificationSender()
    : new EmailNotificationSender(config.smtpHost);

  // Application core
  const orderService = new OrderServiceImpl(orderRepo, notifier);

  // Driving adapters (primary)
  const restAdapter = new RestOrderController(orderService);
  const cliAdapter = new CliOrderCommand(orderService);

  return { restAdapter, cliAdapter, orderService };
}
```

---

## Testability

The primary benefit: **swap real adapters for test doubles without changing the core**.

```typescript
// Unit test — test core logic with in-memory adapters
describe('PlaceOrder', () => {
  const repo = new InMemoryOrderRepository();
  const notifier = new MockNotificationSender();
  const service = new OrderServiceImpl(repo, notifier);

  it('saves order and sends notification', async () => {
    const result = await service.placeOrder([
      { product: 'Widget', quantity: 2, price: 9.99 }
    ]);

    expect(result.success).toBe(true);

    const saved = await repo.findById(result.orderId);
    expect(saved).not.toBeNull();
    expect(saved!.items).toHaveLength(1);

    expect(notifier.sentMessages).toHaveLength(1);
  });
});

// Integration test — test with real database, mock external APIs
// E2E test — test through REST adapter with everything real
```

---

## Hexagonal vs Clean vs Onion

| Aspect | Hexagonal | Clean | Onion |
|--------|-----------|-------|-------|
| **Vocabulary** | Ports, Adapters | Entities, Use Cases, Adapters | Domain Model, Domain Services, Infrastructure |
| **Boundary** | Port (interface) | Interface Adapter layer | Application Service layer |
| **Emphasis** | Testability via swappable adapters | Use case isolation | Domain model purity |
| **Visualization** | Hexagon with ports | Concentric circles | Concentric onion layers |
| **Core rule** | App doesn't know what drives it | Dependencies point inward | Dependencies point inward |

**They are the same pattern** with different metaphors. Choose the vocabulary that resonates with your team.

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Testable** | Swap adapters without touching core logic |
| **Technology-agnostic** | Core doesn't know about databases, HTTP, or frameworks |
| **Parallel development** | Core and adapters can be built independently |
| **Swappable** | Change storage, UI, or external services by writing new adapters |
| **Explicit contracts** | Ports document exactly what the app needs |

---

## See Also

- `clean-architecture.md` — Same principle with layer-based vocabulary
- `onion.md` — Same principle with domain-centric vocabulary
- `dependency-injection.md` — How adapters are wired to ports
- `../../patterns/structural/adapter.md` — Adapter pattern (the OOP building block)
