# Programming Paradigms

Fundamental approaches to structuring computation.

---

## What is a Paradigm?

A programming paradigm is a **style of programming** — a set of concepts that defines how you structure and reason about code. Most modern languages support multiple paradigms.

---

## Paradigm Taxonomy

```
Programming Paradigms
├── Imperative          ← "How to do it" (step-by-step instructions)
│   ├── Procedural         Organized into procedures/functions
│   └── Object-Oriented    Organized into objects with state + behavior
│
└── Declarative         ← "What to achieve" (describe desired result)
    ├── Functional         Computation via function application
    ├── Dataflow           Computation via data dependency graphs
    ├── Reactive           Computation that responds to change over time
    └── Logic              Computation via rules and constraints (Prolog)
```

---

## Multi-Paradigm Languages

TypeScript and JavaScript support **multiple paradigms simultaneously**:

```javascript
// Imperative — step-by-step mutation
let total = 0;
for (let i = 0; i < items.length; i++) {
  if (items[i].active) {
    total += items[i].price;
  }
}

// Functional — pure transformation
const total = items
  .filter(item => item.active)
  .reduce((sum, item) => sum + item.price, 0);

// Object-Oriented — encapsulated behavior
class Cart {
  #items = [];
  add(item) { this.#items = [...this.#items, item]; }
  get total() { return this.#items.reduce((s, i) => s + i.price, 0); }
}

// Declarative (JSX) — describe desired UI
const CartView = ({ items }) => (
  <ul>{items.map(i => <li key={i.id}>{i.name}</li>)}</ul>
);
```

---

## How Paradigms Combine in Frameworks

### Angular 15

| Paradigm | Usage |
|----------|-------|
| **OOP** | Classes for components, services, directives |
| **Declarative** | Templates (`*ngIf`, `*ngFor`, pipes) |
| **Reactive** | RxJS Observables for async data flow |
| **Functional** | RxJS operators (pure functions on streams) |

### React

| Paradigm | Usage |
|----------|-------|
| **Functional** | Function components, hooks, immutable state |
| **Declarative** | JSX describes UI as function of state |
| **Reactive** | State changes trigger re-renders |
| **Imperative** | Refs, escape hatches (`useImperativeHandle`) |

---

## Files in This Section

| File | Topic |
|------|-------|
| `dataflow.md` | DAGs, dependency tracking, topological sort, glitch-free propagation |
| `declarative.md` | Declarative vs imperative, DSLs, declarative UI, referential transparency |

---

## See Also

- `../functional/` — Functional programming concepts
- `../concurrency/` — Async and parallel execution
- `../../patterns/` — Design patterns (OOP and beyond)
