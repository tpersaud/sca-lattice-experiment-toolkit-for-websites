# Asymptotic Complexity

Mathematical notation for describing algorithm efficiency.

---

## Purpose

Asymptotic notation describes how an algorithm's resource usage (time or space) **grows as input size increases**. It abstracts away constants and lower-order terms to focus on the dominant factor.

## The Notations

| Notation | Name | Meaning | Use Case |
|----------|------|---------|----------|
| **O(f(n))** | Big-O | Upper bound | Worst case |
| **Ω(f(n))** | Big-Omega | Lower bound | Best case |
| **Θ(f(n))** | Big-Theta | Tight bound | Average/exact |
| **o(f(n))** | Little-o | Strict upper bound | Growth comparison |
| **ω(f(n))** | Little-omega | Strict lower bound | Growth comparison |

---

## Visual Comparison

```
Time
  │
  │     O(n²)    ← Upper bound (worst case)
  │    /
  │   /  Θ(n²)   ← Tight bound (average)
  │  / /
  │ / /  Ω(n²)   ← Lower bound (best case)
  │//
  └──────────────── n
```

---

## Quick Reference

### Common Complexities

| Complexity | Name | Example |
|------------|------|---------|
| O(1) | Constant | Array access by index |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Linear search |
| O(n log n) | Linearithmic | Merge sort |
| O(n²) | Quadratic | Bubble sort |
| O(2ⁿ) | Exponential | Recursive Fibonacci |
| O(n!) | Factorial | Permutations |

### Growth Rates (n = 1,000,000)

| Complexity | Operations |
|------------|------------|
| O(1) | 1 |
| O(log n) | 20 |
| O(n) | 1,000,000 |
| O(n log n) | 20,000,000 |
| O(n²) | 1,000,000,000,000 |

---

## Formal Definitions

### Big-O (Upper Bound)

f(n) = O(g(n)) if there exist constants c > 0 and n₀ such that:
**f(n) ≤ c · g(n)** for all n ≥ n₀

*"f grows no faster than g"*

### Big-Omega (Lower Bound)

f(n) = Ω(g(n)) if there exist constants c > 0 and n₀ such that:
**f(n) ≥ c · g(n)** for all n ≥ n₀

*"f grows at least as fast as g"*

### Big-Theta (Tight Bound)

f(n) = Θ(g(n)) if:
**f(n) = O(g(n))** AND **f(n) = Ω(g(n))**

*"f grows exactly like g"*

### Little-o (Strict Upper Bound)

f(n) = o(g(n)) if for ALL constants c > 0:
**f(n) < c · g(n)** for sufficiently large n

*"f grows strictly slower than g"*

### Little-omega (Strict Lower Bound)

f(n) = ω(g(n)) if for ALL constants c > 0:
**f(n) > c · g(n)** for sufficiently large n

*"f grows strictly faster than g"*

---

## Relationships

```
o(g) ⊂ O(g)      Little-o is stricter than Big-O
ω(g) ⊂ Ω(g)      Little-omega is stricter than Big-Omega
Θ(g) = O(g) ∩ Ω(g)   Theta is the intersection
```

---

## Practical Examples

```javascript
// O(1) - Constant
function getFirst(arr) {
  return arr[0];
}

// O(log n) - Logarithmic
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

// O(n) - Linear
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) return i;
  }
  return -1;
}

// O(n log n) - Linearithmic
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = Math.floor(arr.length / 2);
  return merge(mergeSort(arr.slice(0, mid)), mergeSort(arr.slice(mid)));
}

// O(n²) - Quadratic
function bubbleSort(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length - i - 1; j++) {
      if (arr[j] > arr[j + 1]) [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
    }
  }
  return arr;
}
```

---

## Files in This Section

- `big-o.md` — O(n) upper bound analysis
- `big-omega.md` — Ω(n) lower bound analysis
- `big-theta.md` — Θ(n) tight bound analysis
- `little-o-omega.md` — o(n) and ω(n) strict bounds
- `time-complexity.md` — Analyzing execution time
- `space-complexity.md` — Analyzing memory usage
- `amortized.md` — Average over sequence of operations

---

## See Also

- `../data-structures/` — Data structure complexities
- `../algorithms/` — Algorithm complexities
