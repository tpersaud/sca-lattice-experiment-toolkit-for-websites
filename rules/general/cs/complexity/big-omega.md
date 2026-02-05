# Big-Omega Notation (Ω)

Lower bound on algorithm growth rate — the best-case scenario.

---

## Definition

**f(n) = Ω(g(n))** means there exist positive constants c and n₀ such that:

```
f(n) ≥ c · g(n)  for all n ≥ n₀
```

In plain terms: *"f(n) grows at least as fast as g(n)"*

---

## Visual Representation

```
Time
  │
  │        f(n)
  │       /
  │      /
  │     /
  │    /  c·g(n)
  │   / /
  │  //
  │ /
  └─┴──────────────── n
    n₀
```

After n₀, f(n) is always above c·g(n).

---

## Purpose

While Big-O describes the **worst case**, Big-Omega describes:

1. **Best-case performance** of an algorithm
2. **Lower bound** that any algorithm for a problem must have
3. **Guaranteed minimum** resource usage

---

## Examples

### Linear Search

```javascript
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) return i;
  }
  return -1;
}

// Best case: Ω(1) — target is first element
// Worst case: O(n) — target is last or not present
// Tight bound: Not Θ(n) because best ≠ worst
```

### Comparison-Based Sorting

Any comparison-based sorting algorithm has a **lower bound of Ω(n log n)**.

This is a fundamental limit — you cannot sort faster by only comparing elements.

```
Decision tree argument:
- n! possible orderings
- Each comparison is binary (yes/no)
- Need log₂(n!) comparisons minimum
- log₂(n!) = Ω(n log n)
```

### Finding Minimum

```javascript
function findMin(arr) {
  let min = arr[0];
  for (const num of arr) {
    if (num < min) min = num;
  }
  return min;
}

// Ω(n) — must examine every element
// Also O(n) — never more than n comparisons
// Therefore Θ(n)
```

### Binary Search

```javascript
function binarySearch(arr, target) {
  let left = 0, right = arr.length - 1;
  while (left <= right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  return -1;
}

// Best case: Ω(1) — target is middle element
// Worst case: O(log n) — target not present
```

---

## Ω vs O

| Big-O | Big-Omega |
|-------|-----------|
| Upper bound | Lower bound |
| Worst case | Best case |
| "No worse than" | "At least as good as" |
| Performance guarantee | Theoretical minimum |

### Relationship

```
f(n) = O(g(n))  ⟺  g(n) = Ω(f(n))
```

If f is O(g), then g is Ω(f), and vice versa.

---

## Practical Use

### Algorithm Analysis

Big-Omega helps understand:

1. **Best-case scenarios** — When algorithm performs optimally
2. **Problem complexity** — Fundamental limits
3. **Algorithm optimality** — Is algorithm as fast as possible?

### Example: Is Merge Sort Optimal?

```
Merge Sort: O(n log n) and Ω(n log n) → Θ(n log n)
Lower bound for comparison sorts: Ω(n log n)

Merge sort matches the lower bound → optimal for comparison sorting!
```

### Example: Is Linear Search Optimal?

```
Linear Search (unsorted array):
- Best: Ω(1)
- Worst: O(n)

Lower bound for unsorted search: Ω(n) in worst case
(Must potentially examine all elements)

Linear search is optimal for unsorted arrays.
```

---

## Common Lower Bounds

| Problem | Lower Bound | Reasoning |
|---------|-------------|-----------|
| Find element (unsorted) | Ω(n) | Must check all |
| Find element (sorted) | Ω(log n) | Binary search optimal |
| Comparison sort | Ω(n log n) | Decision tree |
| Find minimum | Ω(n) | Must check all |
| Matrix multiplication | Ω(n²) | Must read all entries |

---

## Why It Matters

```javascript
// Knowing lower bounds helps you:

// 1. Stop optimizing when you've hit the limit
function findMax(arr) {
  // Ω(n) lower bound - this is optimal
  return Math.max(...arr);  // O(n)
}

// 2. Choose the right algorithm
// If problem has Ω(n log n) lower bound,
// don't waste time looking for O(n) solution

// 3. Prove algorithm optimality
// If your algorithm matches lower bound → optimal
```

---

## See Also

- `big-o.md` — Upper bound
- `big-theta.md` — Tight bound (when O = Ω)
- `../algorithms/sorting/` — Sorting lower bounds
