# Dataflow Programming

Computation driven by data dependencies, not control flow.

---

## Core Idea

In dataflow programming, you define **what depends on what**. The runtime determines execution order automatically based on data availability — not the order you wrote the code.

```
Traditional (control flow):    Dataflow (dependency graph):
  1. read A                      A ──→ C
  2. read B                      B ──→ C
  3. C = A + B                   C ──→ D
  4. D = C * 2                   Result: D
```

---

## Directed Acyclic Graphs (DAGs)

A dataflow program is a **DAG** — a directed graph with no cycles:

- **Nodes** = computations (functions, formulas, expressions)
- **Edges** = data dependencies (output of one feeds input of another)
- **Acyclic** = no circular dependencies (A depends on B depends on A is invalid)

```javascript
// Dependency graph as adjacency list
const graph = {
  price:    [],                    // Source: no dependencies
  quantity: [],                    // Source: no dependencies
  taxRate:  [],                    // Source: no dependencies
  subtotal: ['price', 'quantity'], // Depends on price AND quantity
  tax:      ['subtotal', 'taxRate'],
  total:    ['subtotal', 'tax'],   // Depends on subtotal AND tax
};
```

---

## Topological Sort

To execute a DAG correctly, process nodes in **topological order** — every node runs after all its dependencies.

### Kahn's Algorithm — O(V + E)

```javascript
function topologicalSort(graph) {
  const inDegree = {};
  const queue = [];
  const order = [];

  // Initialize in-degrees
  for (const node of Object.keys(graph)) {
    inDegree[node] = 0;
  }
  for (const [node, deps] of Object.entries(graph)) {
    for (const dep of deps) {
      inDegree[node] = (inDegree[node] || 0);
    }
    // Count incoming edges
    inDegree[node] = graph[node].length;
  }

  // Start with nodes that have no dependencies
  for (const [node, degree] of Object.entries(inDegree)) {
    if (degree === 0) queue.push(node);
  }

  while (queue.length > 0) {
    const current = queue.shift();
    order.push(current);

    // Find nodes that depend on current
    for (const [node, deps] of Object.entries(graph)) {
      if (deps.includes(current)) {
        inDegree[node]--;
        if (inDegree[node] === 0) queue.push(node);
      }
    }
  }

  if (order.length !== Object.keys(graph).length) {
    throw new Error('Cycle detected — not a valid DAG');
  }

  return order;
}

topologicalSort(graph);
// ['price', 'quantity', 'taxRate', 'subtotal', 'tax', 'total']
```

---

## Dependency Tracking

How does the system know what depends on what?

### Static (Compile-Time)

Dependencies declared explicitly. The compiler/tooling resolves them.

```javascript
// Makefile — explicit dependency declaration
// build: src/main.ts src/utils.ts
//   tsc --outDir dist

// Angular template — compiler sees bindings
// <p>{{ subtotal + tax }}</p>
// Compiler knows: this template depends on `subtotal` and `tax`
```

### Dynamic (Runtime Auto-Tracking)

Dependencies discovered automatically by tracking which values are read during computation.

```javascript
// Simplified auto-tracking (conceptual)
let activeComputation = null;
const dependencies = new Map();

function createSignal(initialValue) {
  let value = initialValue;
  const subscribers = new Set();

  return {
    get() {
      if (activeComputation) {
        subscribers.add(activeComputation);  // Track dependency
      }
      return value;
    },
    set(newValue) {
      value = newValue;
      subscribers.forEach(fn => fn());       // Notify dependents
    }
  };
}

function createComputed(fn) {
  activeComputation = fn;
  const result = fn();    // Reading signals during fn() auto-tracks deps
  activeComputation = null;
  return result;
}
```

---

## Glitch-Free Propagation

A **glitch** occurs when a computation sees inconsistent state — some dependencies updated, others stale.

```
Problem (diamond dependency):
     A
    / \
   B   C
    \ /
     D

If A changes:
  ❌ Glitchy: D runs after B updates but before C updates → stale C value
  ✅ Glitch-free: D runs only after BOTH B and C update
```

**Solution:** Topological sort. Process nodes in dependency order so every node reads only fully-updated values.

---

## The Spreadsheet Model

Spreadsheets are the most intuitive dataflow system:

| Cell | Formula | Dependencies |
|------|---------|-------------|
| A1 | `100` | (source) |
| A2 | `5` | (source) |
| B1 | `=A1 * A2` | A1, A2 |
| B2 | `=B1 * 0.1` | B1 |
| C1 | `=B1 + B2` | B1, B2 |

Change A1 → B1 recalculates → B2 recalculates → C1 recalculates. Automatic, glitch-free, topologically ordered.

---

## Practical Connections

| System | Dataflow Concept |
|--------|-----------------|
| **Angular Signals** `[v16+]` | Runtime auto-tracking DAG, glitch-free propagation |
| **React fiber tree** | Virtual DOM diff as dependency-driven reconciliation |
| **Excel/Sheets** | Spreadsheet model — cells, formulas, auto-recalc |
| **Make/build tools** | File dependency DAGs, incremental builds |
| **RxJS** | Data flows through operator chains (stream-oriented dataflow) |

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Automatic ordering** | Runtime determines execution sequence |
| **Incremental updates** | Only recompute what changed |
| **Parallelizable** | Independent branches can run concurrently |
| **Declarative** | Define relationships, not step-by-step instructions |
| **Glitch-free** | Topological order prevents stale reads |

---

## See Also

- `declarative.md` — Dataflow is a declarative paradigm
- `../functional/pure-functions.md` — DAG nodes should be pure functions
- `../optimization/lazy-evaluation.md` — Lazy evaluation in dataflow graphs
