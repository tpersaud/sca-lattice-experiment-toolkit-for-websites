# CQRS (Command Query Responsibility Segregation)

Separate the read model from the write model — optimize each for its purpose.

---

## CQS: The Foundation

Bertrand Meyer's **Command-Query Separation** principle (1988):

- **Command** — changes state, returns nothing (`void`)
- **Query** — returns data, changes nothing (pure)

```typescript
class Stack<T> {
  private items: T[] = [];

  // Command — mutates, returns void
  push(item: T): void {
    this.items.push(item);
  }

  // Command — mutates, returns void
  pop(): void {
    this.items.pop();
  }

  // Query — reads, no side effects
  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }

  // Query — reads, no side effects
  size(): number {
    return this.items.length;
  }

  // ❌ Violates CQS — both mutates AND returns
  // popAndReturn(): T { ... }
}
```

**Rule:** A function should either **do something** or **answer something**, never both.

---

## CQRS: Scaling CQS to Architecture

CQRS applies CQS at the **system level** — separate models for reading and writing:

```
                    ┌──────────────────────┐
                    │     Application      │
                    └──────┬───────┬───────┘
                           │       │
              Commands     │       │    Queries
              (writes)     │       │    (reads)
                           ▼       ▼
                ┌──────────────┐ ┌──────────────┐
                │ Write Model  │ │  Read Model  │
                │ (normalized) │ │(denormalized)│
                └──────┬───────┘ └───────┬──────┘
                       │                 │
                       ▼                 ▼
                ┌──────────────┐ ┌──────────────┐
                │  Write DB    │ │   Read DB    │
                │ (optimized   │ │ (optimized   │
                │  for writes) │ │  for reads)  │
                └──────────────┘ └──────────────┘
```

### Write Model (Command Side)

Optimized for **validation, business rules, and consistency**.

```typescript
// Command — intent to change state
interface PlaceOrderCommand {
  type: 'PlaceOrder';
  customerId: string;
  items: Array<{ productId: string; quantity: number }>;
}

// Command handler — validates and applies
class PlaceOrderHandler {
  constructor(
    private orders: OrderWriteRepository,
    private inventory: InventoryService
  ) {}

  async handle(command: PlaceOrderCommand): Promise<void> {
    // Validate business rules
    for (const item of command.items) {
      const available = await this.inventory.checkStock(item.productId);
      if (available < item.quantity) {
        throw new Error(`Insufficient stock for ${item.productId}`);
      }
    }

    // Create and persist aggregate
    const order = Order.create(command.customerId, command.items);
    await this.orders.save(order);

    // Emit event for read model sync
    await this.events.publish('OrderPlaced', {
      orderId: order.id,
      customerId: command.customerId,
      items: command.items,
      total: order.total,
    });
  }
}
```

### Read Model (Query Side)

Optimized for **fast lookups and display**. Denormalized, pre-computed, shaped for the UI.

```typescript
// Query — request for data
interface GetOrderSummaryQuery {
  type: 'GetOrderSummary';
  orderId: string;
}

// Read model — pre-shaped for display
interface OrderSummaryView {
  orderId: string;
  customerName: string;     // Denormalized (no join needed)
  items: Array<{
    productName: string;    // Denormalized
    quantity: number;
    lineTotal: number;      // Pre-computed
  }>;
  total: number;
  status: string;
  placedAt: string;
}

// Query handler — simple lookup, no business logic
class GetOrderSummaryHandler {
  constructor(private readDb: OrderReadRepository) {}

  async handle(query: GetOrderSummaryQuery): Promise<OrderSummaryView> {
    return this.readDb.getOrderSummary(query.orderId);
    // Single read from a pre-computed view — fast
  }
}
```

### Synchronizing Read and Write Models

```
Write Model ──→ Event ──→ Event Handler ──→ Read Model

PlaceOrderHandler
  → saves Order aggregate (write DB)
  → publishes OrderPlaced event
      → OrderSummaryProjection listens
          → updates read DB with denormalized view
```

```typescript
// Projection — transforms events into read model
class OrderSummaryProjection {
  constructor(private readDb: OrderReadRepository) {}

  async handle(event: OrderPlacedEvent): Promise<void> {
    await this.readDb.upsert({
      orderId: event.orderId,
      customerName: event.customerName,
      items: event.items.map(i => ({
        productName: i.name,
        quantity: i.quantity,
        lineTotal: i.price * i.quantity,
      })),
      total: event.total,
      status: 'placed',
      placedAt: event.timestamp,
    });
  }
}
```

---

## When (Not) to Use CQRS

### Use When

| Scenario | Why CQRS helps |
|----------|----------------|
| Read and write loads differ drastically | Scale each independently |
| Complex business rules on writes | Isolate validation in write model |
| Multiple read representations needed | Different projections from same events |
| Collaborative domains | Optimistic concurrency on writes, eventual consistency on reads |

### Don't Use When

| Scenario | Why CQRS hurts |
|----------|----------------|
| Simple CRUD | Overhead without benefit |
| Strong consistency required | Sync between models adds latency |
| Small team / small app | Unnecessary complexity |

---

## CQRS + Event Sourcing

CQRS pairs naturally with event sourcing: events are the **write model**, projections are the **read model**.

```
Commands → Event Store (append-only write model)
                ↓
           Events published
                ↓
         Projections → Read Model (denormalized views)
```

This combination gives: complete audit trail + optimized reads + separate scaling. But it adds significant complexity — use only when the domain justifies it.

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Optimized reads** | Read model shaped for queries, no joins |
| **Optimized writes** | Write model focused on validation, no read concerns |
| **Independent scaling** | Scale read and write sides separately |
| **Separation of concerns** | Commands and queries have distinct code paths |
| **Multiple read models** | Same events → dashboard view, report view, search index |

---

## See Also

- `event-driven.md` — Events synchronize read and write models
- `flux.md` — Unidirectional data flow (dispatch = command, selector = query)
- `../functional/pure-functions.md` — Queries are pure, commands are side effects
- `../reactive/streams.md` — Event streams connect write and read sides
