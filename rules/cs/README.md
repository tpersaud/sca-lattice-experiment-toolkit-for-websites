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
├── functional/             ← Functional programming
│   ├── pure-functions.md
│   ├── composition.md
│   ├── currying.md
│   ├── immutability.md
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
    ├── hexagonal.md
    ├── clean-architecture.md
    ├── event-driven.md
    ├── cqrs.md
    └── state-machines.md
```

---

## Why This Matters

| Concept | Practical Application |
|---------|----------------------|
| Complexity | Choose right algorithm for scale |
| Data Structures | Efficient data organization |
| Algorithms | Solve problems optimally |
| Functional | Write predictable, testable code |
| Concurrency | Handle async operations properly |
| Memory | Prevent leaks and optimize usage |

---

## Learning Path

### Foundation
1. **Complexity** — Understand Big-O and analysis
2. **Data Structures** — Arrays, lists, trees, graphs
3. **Algorithms** — Sorting, searching, traversal

### Intermediate
4. **Functional Programming** — Pure functions, composition
5. **Concurrency** — Event loop, async patterns
6. **Memory** — GC, leaks, optimization

### Advanced
7. **Architecture** — System design patterns
8. **Advanced Algorithms** — DP, graph algorithms
9. **Advanced Data Structures** — B-trees, tries, bloom filters

---

## Quick Reference

### Complexity Cheat Sheet

| Notation | Name | Growth |
|----------|------|--------|
| O(1) | Constant | Fastest |
| O(log n) | Logarithmic | Fast |
| O(n) | Linear | Moderate |
| O(n log n) | Linearithmic | Moderate |
| O(n²) | Quadratic | Slow |
| O(2ⁿ) | Exponential | Very slow |
| O(n!) | Factorial | Slowest |

### Data Structure Operations

| Structure | Access | Search | Insert | Delete |
|-----------|--------|--------|--------|--------|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1) |
| Hash Table | N/A | O(1)* | O(1)* | O(1)* |
| BST | O(log n)* | O(log n)* | O(log n)* | O(log n)* |
| Heap | O(1) top | O(n) | O(log n) | O(log n) |

*Average case

---

## See Also

- `../patterns/` — Design patterns
- `../../lang/javascript/` — JS-specific implementations
- `../../lang/typescript/` — TypeScript implementations
