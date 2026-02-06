# Event-Driven Architecture

Systems where events are first-class citizens — components communicate by producing and reacting to events.

---

## Core Concepts

An **event** is an immutable record of something that happened:

```typescript
interface Event {
  type: string;        // What happened
  payload: unknown;    // Data about what happened
  timestamp: number;   // When it happened
  source: string;      // Who produced it
}

// Events are past-tense facts — they cannot be rejected
{ type: 'UserRegistered', payload: { id: '123', email: 'a@b.com' } }
{ type: 'OrderPlaced', payload: { orderId: '456', total: 99.99 } }
{ type: 'PaymentFailed', payload: { orderId: '456', reason: 'declined' } }
```

### Events vs Commands vs Queries

| | Event | Command | Query |
|-|-------|---------|-------|
| **Tense** | Past (happened) | Imperative (do this) | Question (what is?) |
| **Example** | `UserCreated` | `CreateUser` | `GetUser` |
| **Can reject?** | No (already happened) | Yes (may fail) | No (read-only) |
| **Consumers** | 0 to many | Exactly 1 | Exactly 1 |
| **Coupling** | Producer doesn't know consumers | Sender knows handler | Sender knows handler |

---

## Pub/Sub (Publish-Subscribe)

Decoupled communication where publishers emit events to topics, and subscribers listen to topics — neither knows the other exists.

```
Publisher A ──→ ┌───────────┐ ──→ Subscriber X
Publisher B ──→ │  Topic /  │ ──→ Subscriber Y
                │  Channel  │ ──→ Subscriber Z
                └───────────┘
```

### Implementation

```typescript
class EventBus {
  private topics = new Map<string, Set<(event: Event) => void>>();

  publish(topic: string, event: Event): void {
    this.topics.get(topic)?.forEach(handler => {
      try {
        handler(event);
      } catch (err) {
        console.error(`Handler error on ${topic}:`, err);
      }
    });
  }

  subscribe(topic: string, handler: (event: Event) => void): () => void {
    if (!this.topics.has(topic)) {
      this.topics.set(topic, new Set());
    }
    this.topics.get(topic)!.add(handler);
    return () => this.topics.get(topic)?.delete(handler);
  }
}

// Usage
const bus = new EventBus();

// Subscriber doesn't know who publishes
bus.subscribe('user:created', (event) => {
  sendWelcomeEmail(event.payload.email);
});

// Publisher doesn't know who subscribes
bus.publish('user:created', {
  type: 'UserCreated',
  payload: { id: '123', email: 'a@b.com' },
  timestamp: Date.now(),
  source: 'AuthService',
});
```

### Topic Patterns

| Pattern | Example | Use Case |
|---------|---------|----------|
| **Exact** | `user:created` | Specific event |
| **Wildcard** | `user:*` | All user events |
| **Hierarchical** | `app.user.created` | Namespaced events |

---

## Event Sourcing

Instead of storing current state, store the **sequence of events** that produced it. Current state = replay all events.

```
Traditional (state):
  User { name: 'Bob', email: 'bob@new.com', verified: true }

Event-sourced (log):
  1. UserCreated    { name: 'Bob', email: 'bob@old.com' }
  2. EmailChanged   { email: 'bob@new.com' }
  3. EmailVerified  { email: 'bob@new.com' }

  Current state = fold(events, initialState)
```

### Implementation

```typescript
// Event store — append-only log
class EventStore {
  private events: Event[] = [];

  append(event: Event): void {
    this.events.push({ ...event, timestamp: Date.now() });
  }

  getEvents(source?: string): Event[] {
    if (source) return this.events.filter(e => e.source === source);
    return [...this.events];
  }
}

// Projection — rebuild state from events
function projectUser(events: Event[]): UserState {
  return events.reduce((state, event) => {
    switch (event.type) {
      case 'UserCreated':
        return { ...event.payload, verified: false };
      case 'EmailChanged':
        return { ...state, email: event.payload.email, verified: false };
      case 'EmailVerified':
        return { ...state, verified: true };
      default:
        return state;
    }
  }, {} as UserState);
}

// Replay to any point in time
const allEvents = store.getEvents('user:123');
const currentState = projectUser(allEvents);
const pastState = projectUser(allEvents.slice(0, 2)); // State after 2 events
```

### Benefits of Event Sourcing

| Benefit | Explanation |
|---------|-------------|
| **Complete audit trail** | Every change is recorded |
| **Time travel** | Reconstruct state at any point |
| **Debugging** | Replay events to reproduce bugs |
| **Multiple projections** | Same events → different read models |
| **Undo/Redo** | Reverse events or replay forward |

### Challenges

| Challenge | Mitigation |
|-----------|------------|
| **Storage growth** | Snapshots (periodically save projected state) |
| **Schema evolution** | Event versioning, upcasters |
| **Eventual consistency** | Design for it, use optimistic UI |
| **Query complexity** | Maintain denormalized read models (→ CQRS) |

---

## Message Passing Patterns

### Fire and Forget

```
Producer ──→ Event ──→ Consumer
             (no response expected)
```

### Request-Reply (via events)

```
Requester ──→ RequestEvent ──→ Handler
Requester ←── ReplyEvent ←──── Handler
```

### Event Choreography vs Orchestration

```
Choreography (decentralized):
  OrderPlaced → InventoryService reserves stock
  StockReserved → PaymentService charges card
  PaymentConfirmed → ShippingService ships order
  (each service reacts independently — no coordinator)

Orchestration (centralized):
  OrderSaga:
    1. Send ReserveStock command → InventoryService
    2. Send ChargeCard command → PaymentService
    3. Send ShipOrder command → ShippingService
    (saga coordinator controls the flow)
```

| | Choreography | Orchestration |
|-|-------------|---------------|
| **Coupling** | Very low | Moderate (saga knows steps) |
| **Visibility** | Hard to trace flow | Easy to see in one place |
| **Complexity** | Distributed | Centralized |
| **Failure** | Each service handles own | Saga handles compensation |

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Decoupled** | Producers and consumers don't know each other |
| **Extensible** | Add new subscribers without changing publishers |
| **Scalable** | Events can be processed in parallel |
| **Auditable** | Event log = complete history |
| **Resilient** | Failed consumers can retry from the log |

---

## See Also

- `cqrs.md` — Separate read/write models, often paired with event sourcing
- `flux.md` — Unidirectional data flow via dispatched actions (events)
- `state-machines.md` — Events trigger state transitions
- `../reactive/streams.md` — Event streams as reactive data flows
- `../../patterns/behavioral/observer.md` — Observer pattern is the foundation of pub/sub
