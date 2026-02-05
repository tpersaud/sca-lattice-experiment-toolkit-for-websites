# Big-Theta Notation (Θ)

Tight bound on algorithm growth rate — exact asymptotic behavior.

---

## Definition

**f(n) = Θ(g(n))** means there exist positive constants c₁, c₂, and n₀ such that:

```
c₁ · g(n) ≤ f(n) ≤ c₂ · g(n)  for all n ≥ n₀
```

Equivalently: **f(n) = O(g(n)) AND f(n) = Ω(g(n))**

In plain terms: *"f(n) grows exactly like g(n)"*

---

## Visual Representation

```
Time
  │
  │       c₂·g(n)    ← Upper bound
  │      /
  │     / f(n)       ← Actual function
  │    //
  │   //  c₁·g(n)    ← Lower bound
  │  //
  │ /
  └─┴────────────────── n
    n₀
```

f(n) is sandwiched between c₁·g(n) and c₂·g(n).

---

## When to Use Θ

Use Big-Theta when the algorithm has the **same complexity in best and worst cases**.

### ✅ Appropriate for Θ

```javascript
// Finding sum — always examines all elements
function sum(arr) {
  let total = 0;
  for (const num of arr) {
    total += num;
  }
  return total;
}
// Best case: Θ(n)
// Worst case: Θ(n)
// → Θ(n)

// Merge sort — always n log n
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = Math.floor(arr.length / 2);
  return merge(mergeSort(arr.slice(0, mid)), mergeSort(arr.slice(mid)));
}
// Best case: Θ(n log n)
// Worst case: Θ(n log n)
// → Θ(n log n)

// Matrix multiplication (naive)
function multiply(A, B) {
  const n = A.length;
  const C = Array(n).fill(null).map(() => Array(n).fill(0));
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n; j++) {
      for (let k = 0; k < n; k++) {
        C[i][j] += A[i][k] * B[k][j];
      }
    }
  }
  return C;
}
// Always Θ(n³)
```

### ❌ Not Appropriate for Θ

```javascript
// Linear search — different best/worst
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) return i;  // May return early
  }
  return -1;
}
// Best case: Ω(1) — found first
// Worst case: O(n) — found last
// Cannot say Θ(n) — cases differ

// Quicksort — pivot-dependent
function quickSort(arr) {
  // ...
}
// Best case: Ω(n log n)
// Worst case: O(n²)
// Cannot say Θ(n log n) without qualification
```

---

## Θ vs O vs Ω

| Notation | Meaning | Analogy |
|----------|---------|---------|
| O(n) | At most n | ≤ n |
| Ω(n) | At least n | ≥ n |
| Θ(n) | Exactly n | = n |

### Mathematical Relationship

```
f(n) = Θ(g(n))  ⟺  f(n) = O(g(n)) AND f(n) = Ω(g(n))
```

---

## Common Θ Complexities

| Algorithm | Complexity | Why |
|-----------|------------|-----|
| Array access | Θ(1) | Direct indexing |
| Find min/max | Θ(n) | Must check all |
| Binary search | Θ(log n)* | Halves each step |
| Merge sort | Θ(n log n) | Always divides and merges |
| Bubble sort | Θ(n²) | Always n² comparisons |
| Tree traversal | Θ(n) | Visit all nodes |

*For worst case; best case is Θ(1)

---

## Proving Θ

To prove f(n) = Θ(g(n)), show both:

### Example: f(n) = 3n² + 2n + 1

**Prove f(n) = Θ(n²)**

**Upper bound (O):**
```
3n² + 2n + 1 ≤ 3n² + 2n² + n²  (for n ≥ 1)
            ≤ 6n²
```
So f(n) = O(n²) with c = 6

**Lower bound (Ω):**
```
3n² + 2n + 1 ≥ 3n²  (for all n ≥ 0)
```
So f(n) = Ω(n²) with c = 3

**Therefore: f(n) = Θ(n²)**

---

## Practical Usage

### Algorithm Comparison

```javascript
// Both are O(n) but Θ tells us more:

// Array scan: Θ(n) — always scans all
function countEvens(arr) {
  return arr.filter(x => x % 2 === 0).length;
}

// Early termination: O(n) but not Θ(n)
function hasEven(arr) {
  for (const x of arr) {
    if (x % 2 === 0) return true;  // May exit early
  }
  return false;
}
```

### Documentation

```typescript
/**
 * Sorts array using merge sort.
 * Time: Θ(n log n) — guaranteed, not just worst case
 * Space: Θ(n) — auxiliary array required
 */
function mergeSort<T>(arr: T[]): T[] {
  // ...
}

/**
 * Finds element in sorted array.
 * Time: O(log n) worst, Ω(1) best — NOT Θ(log n)
 */
function binarySearch<T>(arr: T[], target: T): number {
  // ...
}
```

---

## See Also

- `big-o.md` — Upper bound
- `big-omega.md` — Lower bound
- `little-o-omega.md` — Strict bounds
