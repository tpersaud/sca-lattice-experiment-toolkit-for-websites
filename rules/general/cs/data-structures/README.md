# Data Structures

How to organize and store data efficiently.

---

## Purpose

Data structures determine **how data is organized, accessed, and modified**. Choosing the right structure is critical for performance.

---

## Quick Reference

| Structure | Access | Search | Insert | Delete | Use Case |
|-----------|--------|--------|--------|--------|----------|
| Array | O(1) | O(n) | O(n) | O(n) | Indexed access |
| Linked List | O(n) | O(n) | O(1) | O(1) | Frequent insert/delete |
| Stack | O(n) | O(n) | O(1) | O(1) | LIFO operations |
| Queue | O(n) | O(n) | O(1) | O(1) | FIFO operations |
| Hash Table | - | O(1)* | O(1)* | O(1)* | Key-value lookup |
| BST | O(log n)* | O(log n)* | O(log n)* | O(log n)* | Sorted data |
| Heap | O(1) top | O(n) | O(log n) | O(log n) | Priority queue |
| Graph | - | - | O(1) | O(V+E) | Relationships |

*Average case

---

## Decision Tree

```
Need to store data?
├── Need key-value pairs?
│   └── Yes → Hash Table (Map)
├── Need sorted order?
│   ├── Frequent insertions → BST / TreeMap
│   └── Mostly reads → Sorted Array
├── Need LIFO?
│   └── Yes → Stack
├── Need FIFO?
│   └── Yes → Queue
├── Need priority?
│   └── Yes → Heap / Priority Queue
├── Need relationships?
│   └── Yes → Graph
└── Otherwise → Array
```

---

## Files in This Section

- `arrays.md` — Contiguous memory, indexed access
- `linked-lists.md` — Node-based, efficient insert/delete
- `stacks-queues.md` — LIFO and FIFO structures
- `hash-tables.md` — Key-value with O(1) lookup
- `trees/` — Hierarchical structures
- `heaps.md` — Priority queues
- `graphs.md` — Vertices and edges

---

## JavaScript Built-ins

| Structure | JS Implementation |
|-----------|-------------------|
| Dynamic Array | `Array` |
| Stack | `Array` (push/pop) |
| Queue | `Array` (push/shift) — inefficient |
| Hash Map | `Map`, `Object` |
| Hash Set | `Set` |
| Linked List | Custom class |
| Tree | Custom class |
| Heap | Custom class |

---

## See Also

- `../complexity/` — Analyzing operations
- `../algorithms/` — Using these structures
