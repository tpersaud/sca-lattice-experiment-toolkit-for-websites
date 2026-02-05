# Little-o and Little-ω Notation

Strict bounds for comparing growth rates.

---

## Little-o: Strict Upper Bound

### Definition

**f(n) = o(g(n))** means for ALL positive constants c:

```
f(n) < c · g(n)  for sufficiently large n
```

Equivalently:

```
lim (f(n) / g(n)) = 0  as n → ∞
```

In plain terms: *"f(n) grows strictly slower than g(n)"*

---

## Little-ω: Strict Lower Bound

### Definition

**f(n) = ω(g(n))** means for ALL positive constants c:

```
f(n) > c · g(n)  for sufficiently large n
```

Equivalently:

```
lim (f(n) / g(n)) = ∞  as n → ∞
```

In plain terms: *"f(n) grows strictly faster than g(n)"*

---

## Big vs Little: The Difference

| Big | Little | Meaning |
|-----|--------|---------|
| f = O(g) | f = o(g) | f ≤ g vs f < g |
| f = Ω(g) | f = ω(g) | f ≥ g vs f > g |

### Analogy

| Notation | Number Analogy |
|----------|----------------|
| O | ≤ (less than or equal) |
| o | < (strictly less than) |
| Ω | ≥ (greater than or equal) |
| ω | > (strictly greater than) |
| Θ | = (equal) |

---

## Visual Comparison

### Big-O vs Little-o

```
f(n) = O(g(n))           f(n) = o(g(n))
f can touch c·g          f never catches c·g

  │    c·g                  │    c·g
  │   /                     │   /
  │  /f                     │  /
  │ /                       │ / f (stays below)
  │/                        │/
  └─────── n                └─────── n
```

---

## Examples

### Little-o

```javascript
// n = o(n²)
// n grows strictly slower than n²
// lim(n/n²) = lim(1/n) = 0 ✓

// log n = o(n)
// log n grows strictly slower than n
// lim(log n / n) = 0 ✓

// n = o(n log n)
// n grows strictly slower than n log n
// lim(n / n log n) = lim(1 / log n) = 0 ✓

// n² = o(2ⁿ)
// Polynomial grows strictly slower than exponential
// lim(n² / 2ⁿ) = 0 ✓
```

### Little-ω

```javascript
// n² = ω(n)
// n² grows strictly faster than n
// lim(n² / n) = lim(n) = ∞ ✓

// n! = ω(2ⁿ)
// Factorial grows strictly faster than exponential
// lim(n! / 2ⁿ) = ∞ ✓

// n log n = ω(n)
// n log n grows strictly faster than n
// lim(n log n / n) = lim(log n) = ∞ ✓
```

### What's NOT Little-o

```javascript
// 2n ≠ o(n)
// 2n is O(n) but NOT o(n)
// lim(2n / n) = 2 ≠ 0

// n² ≠ o(n²)
// Same growth rate
// lim(n² / n²) = 1 ≠ 0
```

---

## Key Relationships

### Implications

```
f = o(g) → f = O(g)     (little implies big)
f = ω(g) → f = Ω(g)     (little implies big)

f = o(g) ⟺ g = ω(f)    (reciprocal relationship)

f = Θ(g) → f ≠ o(g)     (tight bound means not strictly smaller)
f = Θ(g) → f ≠ ω(g)     (tight bound means not strictly larger)
```

### Hierarchy

```
o(g) ⊂ O(g)
ω(g) ⊂ Ω(g)
Θ(g) ⊂ O(g)
Θ(g) ⊂ Ω(g)
Θ(g) = O(g) ∩ Ω(g)
```

---

## Practical Use Cases

### 1. Proving Algorithm Improvement

```javascript
// Old algorithm: O(n²)
function oldSort(arr) {
  // Bubble sort
}

// New algorithm: O(n log n)
function newSort(arr) {
  // Merge sort
}

// Proof of improvement:
// n log n = o(n²)
// Therefore new algorithm is asymptotically faster
```

### 2. Comparing Algorithms

```javascript
// Algorithm A: f(n) = n²
// Algorithm B: g(n) = 100n

// For small n, B may be slower (constant factor 100)
// But n = o(n²), so B is asymptotically faster

// Crossover point: n² = 100n → n = 100
// For n > 100, Algorithm B wins
```

### 3. Approximation Quality

```javascript
// Approximation algorithm for TSP
// Runs in O(n²) but gives solution within 2× optimal

// Exact algorithm
// Runs in O(n!) — always gives optimal

// n² = o(n!), so approximation is much faster
// Trade-off: speed vs optimality
```

---

## Summary Table

| f(n) | g(n) | Relationship |
|------|------|--------------|
| log n | n | log n = o(n) |
| n | n log n | n = o(n log n) |
| n | n² | n = o(n²) |
| n² | n³ | n² = o(n³) |
| nᵏ | nᵏ⁺¹ | nᵏ = o(nᵏ⁺¹) |
| nᵏ | 2ⁿ | nᵏ = o(2ⁿ) |
| 2ⁿ | n! | 2ⁿ = o(n!) |

---

## See Also

- `big-o.md` — Non-strict upper bound
- `big-omega.md` — Non-strict lower bound
- `big-theta.md` — Tight bound
