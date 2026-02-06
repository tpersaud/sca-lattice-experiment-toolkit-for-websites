# Computer Science Fundamentals

PhD-level computer science knowledge for software engineering.

---

## Purpose

This section covers **foundational CS concepts** that underpin all software development. Understanding these principles leads to better design decisions, performance optimization, and problem-solving.

## Structure

```
cs/
├── README.md               ← You are here
│
├── complexity/             ← Asymptotic analysis
│   ├── README.md              Overview of all notations
│   ├── big-o.md               O(n) upper bound
│   ├── big-omega.md           Ω(n) lower bound
│   ├── big-theta.md           Θ(n) tight bound
│   ├── little-o-omega.md      o(n), ω(n) strict bounds
│   ├── time-complexity.md     Time analysis
│   ├── space-complexity.md    Memory analysis
│   └── amortized.md           Amortized analysis
│
├── data-structures/        ← How to organize data
│   ├── README.md
│   ├── arrays.md
│   ├── linked-lists.md
│   ├── stacks-queues.md
│   ├── hash-tables.md
│   ├── trees/                 Tree structures
│   ├── heaps.md
│   ├── graphs.md
│   └── advanced/              Bloom filters, skip lists, etc.
│
├── algorithms/             ← How to solve problems
│   ├── README.md
│   ├── sorting/
│   ├── searching/
│   ├── graph/
│   ├── dynamic-programming/
│   ├── recursion/
│   └── string/
│
├── paradigms/              ← Programming paradigm theory
│   ├── README.md              Paradigm taxonomy
│   ├── dataflow.md            DAGs, dependency tracking, topological sort
│   └── declarative.md         Declarative vs imperative, DSLs, declarative UI
│
├── reactive/               ← Reactive programming theory
│   ├── README.md              Reactive overview, FRP, stream vs signal families
│   ├── streams.md             Data over time, next/error/complete, marble diagrams
│   ├── push-pull.md           Push vs pull, Iterator ↔ Observable duality
│   ├── hot-cold.md            Hot vs cold sources, multicasting, replay
│   ├── backpressure.md        Producer/consumer speed mismatch strategies
│   ├── operators.md           Operator categories, composition on streams
│   ├── testing-streams.md     Marble testing, virtual time, stream assertions
│   └── signals.md             Fine-grained reactivity, DAGs, glitch-free
│
├── functional/             ← Functional programming
│   ├── pure-functions.md
│   ├── higher-order-functions.md  Functions that accept/return functions
│   ├── composition.md
│   ├── currying.md
│   ├── immutability.md
│   ├── algebraic-data-types.md    Sum types, product types, discriminated unions
│   └── monads.md
│
├── concurrency/            ← Parallel execution
│   ├── event-loop.md
│   ├── async-patterns.md
│   └── parallelism.md
│
├── memory/                 ← Memory management
│   ├── garbage-collection.md
│   └── memory-leaks.md
│
├── optimization/           ← Performance techniques
│   ├── memoization.md
│   ├── lazy-evaluation.md
│   ├── debounce-throttle.md
│   └── tree-shaking.md
│
├── js-specific/            ← JavaScript concepts
│   ├── hoisting.md
│   ├── closures.md
│   └── scope.md
│
└── architecture/           ← System design
    ├── README.md              Architecture overview, three families
    ├── state-machines.md      FSM, statecharts, UI state modeling
    ├── dependency-injection.md IoC, DI containers, composition root
    ├── event-driven.md        Events, pub/sub, event sourcing
    ├── clean-architecture.md  Layers, dependency rule, vertical slice
    ├── hexagonal.md           Ports & adapters, testability
    ├── onion.md               Domain-centric layers
    ├── cqrs.md                Command/query separation
    ├── mvc-mvp-mvvm.md        MVC → MVP → MVVM evolution
    ├── flux.md                Unidirectional data flow
    └── micro-frontends.md     Module Federation, runtime composition
```

---

## Why This Matters

| Concept         | Practical Application                                 |
| --------------- | ----------------------------------------------------- |
| Complexity      | Choose right algorithm for scale                      |
| Data Structures | Efficient data organization                           |
| Algorithms      | Solve problems optimally                              |
| Paradigms       | Understand dataflow, declarative, and reactive models |
| Reactive        | Master streams, signals, and change propagation       |
| Functional      | Write predictable, testable code                      |
| Concurrency     | Handle async operations properly                      |
| Memory          | Prevent leaks and optimize usage                      |

---

## Learning Path

### Foundation

1. **Complexity** — Understand Big-O and analysis
2. **Data Structures** — Arrays, lists, trees, graphs
3. **Algorithms** — Sorting, searching, traversal

### Intermediate

4. **Paradigms** — Dataflow, declarative, reactive thinking
5. **Reactive Programming** — Streams, signals, operators, backpressure
6. **Functional Programming** — Pure functions, HOFs, composition, ADTs
7. **Concurrency** — Event loop, async patterns
8. **Memory** — GC, leaks, optimization

### Advanced

9. **Architecture** — System design patterns
10. **Advanced Algorithms** — DP, graph algorithms
11. **Advanced Data Structures** — B-trees, tries, bloom filters

---

## Quick Reference

### Complexity Cheat Sheet

| Notation   | Name         | Growth    |
| ---------- | ------------ | --------- |
| O(1)       | Constant     | Fastest   |
| O(log n)   | Logarithmic  | Fast      |
| O(n)       | Linear       | Moderate  |
| O(n log n) | Linearithmic | Moderate  |
| O(n²)      | Quadratic    | Slow      |
| O(2ⁿ)      | Exponential  | Very slow |
| O(n!)      | Factorial    | Slowest   |

### Data Structure Operations

| Structure   | Access     | Search     | Insert     | Delete     |
| ----------- | ---------- | ---------- | ---------- | ---------- |
| Array       | O(1)       | O(n)       | O(n)       | O(n)       |
| Linked List | O(n)       | O(n)       | O(1)       | O(1)       |
| Hash Table  | N/A        | O(1)\*     | O(1)\*     | O(1)\*     |
| BST         | O(log n)\* | O(log n)\* | O(log n)\* | O(log n)\* |
| Heap        | O(1) top   | O(n)       | O(log n)   | O(log n)   |

\*Average case

---

## See Also

- `../patterns/` — Design patterns
- `../../lang/javascript/` — JS-specific implementations
- `../../lang/typescript/` — TypeScript implementations
