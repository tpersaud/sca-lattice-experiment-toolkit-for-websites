# Onion Architecture

Domain model at the center, infrastructure at the outer ring — all dependencies point inward.

---

## Origin

Jeffrey Palermo (2008). A reaction to traditional layered architecture where business logic depended on data access. The onion inverts this: **infrastructure depends on the domain, never the reverse**.

```
┌─────────────────────────────────────────────────────┐
│  Infrastructure (DB, HTTP, File I/O, Frameworks)    │
│  ┌─────────────────────────────────────────────┐    │
│  │  Application Services (orchestration, DTOs)  │    │
│  │  ┌─────────────────────────────────────┐     │    │
│  │  │  Domain Services (domain logic that  │     │    │
│  │  │  spans multiple entities)            │     │    │
│  │  │  ┌─────────────────────────────┐     │     │    │
│  │  │  │  Domain Model (entities,    │     │     │    │
│  │  │  │  value objects, interfaces) │     │     │    │
│  │  │  └─────────────────────────────┘     │     │    │
│  │  └─────────────────────────────────────┘     │    │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘

  → Dependencies point INWARD
  → Domain Model has ZERO external dependencies
```

---

## The Four Layers

### Domain Model (Innermost)

Pure business objects with no knowledge of persistence, UI, or any framework. This is the **heart** of the application.

```typescript
// Value Object — immutable, equality by value
class EmailAddress {
  constructor(readonly value: string) {
    if (!value.includes('@')) throw new Error('Invalid email');
  }

  equals(other: EmailAddress): boolean {
    return this.value === other.value;
  }
}

// Entity — identity + behavior
class User {
  constructor(
    readonly id: string,
    private _email: EmailAddress,
    private _role: UserRole
  ) {}

  get email(): EmailAddress { return this._email; }

  changeEmail(newEmail: EmailAddress): void {
    if (this._role === 'suspended') {
      throw new Error('Suspended users cannot change email');
    }
    this._email = newEmail;
  }

  canAccessAdmin(): boolean {
    return this._role === 'admin' || this._role === 'superadmin';
  }
}

// Repository interface — defined in domain, implemented in infrastructure
interface UserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<void>;
  findByEmail(email: EmailAddress): Promise<User | null>;
}
```

### Domain Services

Logic that involves **multiple entities** or doesn't naturally belong to a single entity.

```typescript
// Domain service — uses domain model, no infrastructure
class TransferService {
  transfer(from: Account, to: Account, amount: Money): void {
    if (!from.canWithdraw(amount)) {
      throw new Error('Insufficient funds');
    }
    from.withdraw(amount);
    to.deposit(amount);
  }
}
```

### Application Services

Orchestrate domain objects to fulfill a use case. They coordinate but contain **no business logic** themselves.

```typescript
// Application service — orchestrates domain + ports
class ChangeEmailUseCase {
  constructor(
    private users: UserRepository,          // Port (interface)
    private notifications: NotificationPort  // Port (interface)
  ) {}

  async execute(userId: string, newEmail: string): Promise<void> {
    const user = await this.users.findById(userId);
    if (!user) throw new Error('User not found');

    const email = new EmailAddress(newEmail);  // Domain validation

    const existing = await this.users.findByEmail(email);
    if (existing) throw new Error('Email already taken');

    user.changeEmail(email);  // Domain logic
    await this.users.save(user);
    await this.notifications.send(userId, 'Email changed');
  }
}
```

### Infrastructure (Outermost)

Concrete implementations of ports, framework integrations, and I/O operations.

```typescript
// Infrastructure — implements domain interface
class PostgresUserRepository implements UserRepository {
  constructor(private db: Database) {}

  async findById(id: string): Promise<User | null> {
    const row = await this.db.query('SELECT * FROM users WHERE id = $1', [id]);
    return row ? mapToDomainUser(row) : null;
  }

  async save(user: User): Promise<void> {
    await this.db.query(
      'INSERT INTO users (id, email, role) VALUES ($1, $2, $3) ON CONFLICT (id) DO UPDATE SET email = $2, role = $3',
      [user.id, user.email.value, user.role]
    );
  }
}
```

---

## Key Difference from Clean Architecture

| Aspect | Onion | Clean |
|--------|-------|-------|
| **Center** | Domain Model (entities + value objects + interfaces) | Entities (business rules only) |
| **Second ring** | Domain Services | Use Cases |
| **Key distinction** | Domain Model defines repository interfaces | Entities are pure, use cases define ports |
| **Emphasis** | Domain model is THE source of truth | Use cases are the primary decomposition |

In practice, the difference is subtle. Onion puts **repository interfaces in the domain layer** (because the domain needs to express "I need to find users"). Clean puts them in the **use case layer** (because finding users is application logic, not business rules).

---

## Key Difference from Hexagonal

| Aspect | Onion | Hexagonal |
|--------|-------|-----------|
| **Vocabulary** | Layers (domain, application, infrastructure) | Ports and adapters |
| **Boundary style** | Concentric rings with clear layer names | Hexagon sides with named ports |
| **Focus** | Domain model purity | Testability via adapter swapping |
| **Structure** | 4 explicit layers | 2 sides (driving/driven) + core |

Hexagonal doesn't prescribe internal structure of the core — onion does (domain model → domain services → application services).

---

## Comparison Table

| | Onion | Clean | Hexagonal |
|-|-------|-------|-----------|
| **Layers** | 4 named rings | 4 named circles | Core + adapters |
| **Center** | Domain Model | Entities | Application |
| **Interfaces defined by** | Domain layer | Use case layer | Port definitions |
| **Outer layer** | Infrastructure | Frameworks & Drivers | Adapters |
| **Dependency rule** | Inward | Inward | Inward |
| **Primary metaphor** | Peeling layers | Concentric circles | Pluggable ports |
| **Best when** | Domain is complex | Many use cases | Many external integrations |

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Domain purity** | Domain model has zero external dependencies |
| **Testable** | Domain logic testable without infrastructure |
| **Flexible** | Swap infrastructure without touching domain |
| **Maintainable** | Business rules in one place, not scattered |
| **Framework-independent** | Domain model survives framework migrations |

---

## See Also

- `clean-architecture.md` — Same dependency rule, use-case-centric vocabulary
- `hexagonal.md` — Same dependency rule, port/adapter vocabulary
- `dependency-injection.md` — How infrastructure is wired to domain interfaces
- `../functional/pure-functions.md` — Domain model should be as pure as possible
