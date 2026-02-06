# Software Architecture

Structural decisions that constrain and enable how software evolves.

---

## Why Architecture Matters

Architecture is not about frameworks or libraries — it's about the **rules you choose** to make change cheap and safe:

- **Separation of concerns** — each module has one reason to change
- **Dependency inversion** — depend on abstractions, not concretions
- **Testability** — business logic runs without frameworks or I/O
- **Replaceability** — swap implementations without rewriting consumers

Good architecture makes the first 90% of changes trivial and the last 10% possible.

---

## Three Architecture Families

### Layered (Where code lives)

Concentric layers with dependencies pointing inward. Business logic at the center, infrastructure at the edges.

| Pattern | Key Idea | Origin |
|---------|----------|--------|
| **Clean Architecture** | Entities → Use Cases → Adapters → Frameworks | Robert C. Martin, 2012 |
| **Hexagonal** | Ports (interfaces) & Adapters (implementations) | Alistair Cockburn, 2005 |
| **Onion** | Domain Model at center, infrastructure at outer ring | Jeffrey Palermo, 2008 |

All three enforce the same core rule: **dependencies point inward**. They differ in vocabulary, not principle.

### Behavioral (How things interact)

Patterns governing communication and state transitions.

| Pattern | Key Idea |
|---------|----------|
| **Event-Driven** | Events as first-class citizens, pub/sub, event sourcing |
| **CQRS** | Separate read and write models |
| **State Machines** | Explicit states, transitions, guards |
| **Flux** | Unidirectional data flow: action → store → view |

### Structural (How systems compose)

Patterns governing how modules are wired together.

| Pattern | Key Idea |
|---------|----------|
| **Dependency Injection** | Inversion of control, composition root |
| **MVC / MVP / MVVM** | UI separation patterns |
| **Micro-Frontends** | Independent deployment, runtime composition |

---

## Clean vs Hexagonal vs Onion

| Aspect | Clean | Hexagonal | Onion |
|--------|-------|-----------|-------|
| **Center** | Entities | Domain | Domain Model |
| **Next ring** | Use Cases | — | Domain Services |
| **Boundary** | Interface Adapters | Ports (interfaces) | Application Services |
| **Outer** | Frameworks & Drivers | Adapters (impls) | Infrastructure |
| **Dependency rule** | Inward only | Inward only | Inward only |
| **Key metaphor** | Concentric circles | Hexagon with ports | Onion layers |
| **Emphasis** | Use case isolation | Port/adapter testability | Domain model purity |

**In practice:** Choose the vocabulary your team understands. The principle is identical.

---

## Files in This Section

| File | Topic | Framework Connection |
|------|-------|---------------------|
| `state-machines.md` | FSM, statecharts, UI state | Loading/error/success, form wizards |
| `dependency-injection.md` | IoC, DI containers, scopes | Angular DI tree, React Context |
| `event-driven.md` | Events, pub/sub, event sourcing | RxJS streams, NgRx/Redux actions |
| `clean-architecture.md` | Layers, dependency rule, vertical slice | Feature-based folders, domain isolation |
| `hexagonal.md` | Ports & adapters | Testable services, swappable backends |
| `onion.md` | Domain-centric layers | Domain model purity |
| `cqrs.md` | Command/query separation | Dispatch = command, selector = query |
| `mvc-mvp-mvvm.md` | UI architecture evolution | Angular ≈ MVVM, React ≈ MV* |
| `flux.md` | Unidirectional data flow | Redux, NgRx, Zustand |
| `micro-frontends.md` | Independent deployment | Module Federation, shell apps |

---

## See Also

- `../paradigms/declarative.md` — Declarative thinking enables architectural clarity
- `../paradigms/dataflow.md` — Dataflow graphs underpin reactive architectures
- `../reactive/` — Reactive patterns complement architectural patterns
- `../../patterns/` — Design patterns are the building blocks of architecture
