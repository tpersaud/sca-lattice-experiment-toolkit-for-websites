# Design Patterns

Reusable solutions to common software design problems.

---

## Purpose

Design patterns are **proven templates** for solving recurring design challenges. They provide a shared vocabulary and battle-tested approaches.

## Pattern Categories

### Creational Patterns

Control object creation mechanisms.

| Pattern          | Purpose                                 | JS/TS Use Case                   |
| ---------------- | --------------------------------------- | -------------------------------- |
| Factory          | Create objects without specifying class | Component factories, API clients |
| Abstract Factory | Create families of related objects      | Theme systems, platform adapters |
| Builder          | Construct complex objects step by step  | Query builders, config objects   |
| Singleton        | Ensure single instance                  | App config, logging, caches      |
| Prototype        | Clone existing objects                  | State snapshots, deep copies     |

### Structural Patterns

Compose objects into larger structures.

| Pattern   | Purpose                      | JS/TS Use Case                    |
| --------- | ---------------------------- | --------------------------------- |
| Adapter   | Convert interface to another | API wrappers, legacy integration  |
| Decorator | Add behavior dynamically     | HOCs, middleware, logging         |
| Facade    | Simplify complex subsystem   | SDK wrappers, service layers      |
| Proxy     | Control access to object     | Lazy loading, caching, validation |
| Composite | Tree structures              | UI components, file systems       |

### Behavioral Patterns

Define object communication.

| Pattern  | Purpose                      | JS/TS Use Case                  |
| -------- | ---------------------------- | ------------------------------- |
| Observer | Notify dependents of changes | Event emitters, React state     |
| Strategy | Interchangeable algorithms   | Validators, formatters, sorters |
| Command  | Encapsulate actions          | Undo/redo, task queues          |
| State    | Behavior based on state      | UI states, workflows            |
| Iterator | Sequential access            | Custom collections, pagination  |

### Functional Patterns

Patterns rooted in functional and reactive programming.

| Pattern    | Purpose                                     | JS/TS Use Case                                             |
| ---------- | ------------------------------------------- | ---------------------------------------------------------- |
| Middleware | Chain handlers for cross-cutting concerns   | Express middleware, Redux middleware, Angular interceptors |
| Pub/Sub    | Decouple producers and consumers via broker | Event buses, RxJS Subjects, NgRx actions, custom hooks     |

---

## When to Use Patterns

### Do Use When

- You recognize a recurring problem
- The pattern fits naturally
- It improves code clarity
- Team understands the pattern

### Don't Use When

- Simpler solution exists
- Pattern adds unnecessary complexity
- You're forcing a fit
- YAGNI applies

---

## Pattern Structure

Each pattern document includes:

1. **Intent** — What problem it solves
2. **When to Use** — Recognition signals
3. **Structure** — UML or diagram
4. **Implementation** — TypeScript example
5. **Real-World Examples** — Framework usage
6. **Trade-offs** — Pros and cons
7. **Related Patterns** — Alternatives

---

## Folder Structure

```
patterns/
├── README.md           ← You are here
├── creational/
│   ├── factory.md
│   ├── abstract-factory.md
│   ├── builder.md
│   ├── singleton.md
│   └── prototype.md
├── structural/
│   ├── adapter.md
│   ├── decorator.md
│   ├── facade.md
│   ├── proxy.md
│   └── composite.md
├── behavioral/
│   ├── observer.md
│   ├── strategy.md
│   ├── command.md
│   ├── state.md
│   └── iterator.md
└── functional/
    ├── middleware.md
    └── pub-sub.md
```

---

## Quick Reference

```typescript
// Factory — Create without new
const button = createButton('primary');

// Builder — Fluent construction
const query = new QueryBuilder()
  .select('*')
  .from('users')
  .where('active')
  .build();

// Singleton — Single instance
const config = AppConfig.getInstance();

// Observer — Event subscription
emitter.on('change', handler);

// Strategy — Swap algorithms
validator.setStrategy(new EmailValidator());

// Decorator — Wrap behavior
const logger = withLogging(service);

// Middleware — Pipeline chain
app.use(auth).use(logging).use(handler);

// Pub/Sub — Decoupled events
eventBus.emit('user:login', { userId });
```

---

## See Also

- `../cs/` — Computer science fundamentals
- `../../lang/javascript/` — JS-specific patterns
- `../../lang/typescript/` — TS-specific patterns
