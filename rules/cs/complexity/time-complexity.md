# Time Complexity Analysis

How to analyze the running time of algorithms.

---

## Purpose

Time complexity measures **how execution time grows with input size**. It helps predict performance and choose appropriate algorithms.

---

## Analysis Steps

### 1. Identify Input Size

What is "n"?

```javascript
// Array: n = arr.length
function process(arr) { }

// String: n = str.length
function parse(str) { }

// Matrix: n = rows × columns (or just rows if square)
function multiply(matrix) { }

// Graph: V = vertices, E = edges
function traverse(graph) { }

// Multiple inputs: may need multiple variables
function compare(arr1, arr2) { } // n = arr1.length, m = arr2.length
```

### 2. Count Operations

Count primitive operations (constants are ignored):

```javascript
function example(arr) {
  let sum = 0;           // O(1) - assignment
  
  for (let i = 0; i < arr.length; i++) {  // O(n) - loop
    sum += arr[i];       // O(1) - addition, array access
  }
  
  return sum;            // O(1) - return
}
// Total: O(1) + O(n) × O(1) + O(1) = O(n)
```

### 3. Find the Dominant Term

```javascript
function example(arr) {
  // O(n)
  for (const item of arr) {
    console.log(item);
  }
  
  // O(n²)
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length; j++) {
      console.log(arr[i], arr[j]);
    }
  }
}
// Total: O(n) + O(n²) = O(n²)
// n² dominates n
```

---

## Common Patterns

### Sequential Statements

Add complexities:

```javascript
function sequential(arr) {
  doA(arr);  // O(n)
  doB(arr);  // O(n²)
  doC(arr);  // O(log n)
}
// O(n) + O(n²) + O(log n) = O(n²)
```

### Conditionals

Take the worst case:

```javascript
function conditional(arr, flag) {
  if (flag) {
    linearOp(arr);   // O(n)
  } else {
    quadraticOp(arr); // O(n²)
  }
}
// Worst case: O(n²)
```

### Loops

Multiply:

```javascript
// Simple loop: O(n)
for (let i = 0; i < n; i++) { }

// Nested loops: O(n × m) or O(n²) if same size
for (let i = 0; i < n; i++) {
  for (let j = 0; j < m; j++) { }
}

// Triple nested: O(n³)
for (let i = 0; i < n; i++) {
  for (let j = 0; j < n; j++) {
    for (let k = 0; k < n; k++) { }
  }
}

// Logarithmic loop: O(log n)
for (let i = 1; i < n; i *= 2) { }
for (let i = n; i > 0; i /= 2) { }

// Nested with log: O(n log n)
for (let i = 0; i < n; i++) {
  for (let j = 1; j < n; j *= 2) { }
}
```

### Recursion

Use recurrence relations:

```javascript
// Linear recursion: T(n) = T(n-1) + O(1) = O(n)
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

// Binary recursion: T(n) = 2T(n/2) + O(n) = O(n log n)
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = arr.length / 2;
  const left = mergeSort(arr.slice(0, mid));  // T(n/2)
  const right = mergeSort(arr.slice(mid));    // T(n/2)
  return merge(left, right);                   // O(n)
}

// Exponential recursion: T(n) = 2T(n-1) = O(2ⁿ)
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}
```

---

## Master Theorem

For recurrences of form: **T(n) = aT(n/b) + f(n)**

Where:
- a ≥ 1 (number of subproblems)
- b > 1 (factor by which input shrinks)
- f(n) = O(nᵈ) (work outside recursion)

### Cases

| Condition | Result |
|-----------|--------|
| d < log_b(a) | T(n) = Θ(n^(log_b a)) |
| d = log_b(a) | T(n) = Θ(nᵈ log n) |
| d > log_b(a) | T(n) = Θ(nᵈ) |

### Examples

```javascript
// Binary search: T(n) = T(n/2) + O(1)
// a=1, b=2, d=0
// log_2(1) = 0 = d → T(n) = Θ(log n)

// Merge sort: T(n) = 2T(n/2) + O(n)
// a=2, b=2, d=1
// log_2(2) = 1 = d → T(n) = Θ(n log n)

// Matrix multiplication (Strassen): T(n) = 7T(n/2) + O(n²)
// a=7, b=2, d=2
// log_2(7) ≈ 2.81 > d=2 → T(n) = Θ(n^2.81)
```

---

## Amortized Analysis

Average time over sequence of operations:

```javascript
// Dynamic array append
class DynamicArray {
  private arr: number[] = [];
  private size = 0;
  private capacity = 1;

  append(value: number) {
    if (this.size === this.capacity) {
      // Resize: O(n) — but rare
      const newArr = new Array(this.capacity * 2);
      for (let i = 0; i < this.size; i++) {
        newArr[i] = this.arr[i];
      }
      this.arr = newArr;
      this.capacity *= 2;
    }
    this.arr[this.size++] = value;  // O(1) — common
  }
}

// Most appends: O(1)
// Occasional resize: O(n)
// Amortized: O(1) per append
```

---

## Hidden Costs

### JavaScript Built-ins

| Operation | Complexity |
|-----------|------------|
| `arr[i]` | O(1) |
| `arr.push()` | O(1) amortized |
| `arr.pop()` | O(1) |
| `arr.shift()` | O(n) |
| `arr.unshift()` | O(n) |
| `arr.slice()` | O(n) |
| `arr.splice()` | O(n) |
| `arr.includes()` | O(n) |
| `arr.indexOf()` | O(n) |
| `arr.sort()` | O(n log n) |
| `arr.concat()` | O(n) |
| `str + str` | O(n) |
| `Set.has()` | O(1) average |
| `Map.get()` | O(1) average |

### Common Pitfalls

```javascript
// ❌ Hidden O(n²)
function inefficient(arr) {
  let result = '';
  for (const item of arr) {
    result += item;  // String concat is O(n)!
  }
  return result;
}
// O(n) × O(n) = O(n²)

// ✅ O(n)
function efficient(arr) {
  return arr.join('');  // Single O(n) operation
}

// ❌ Hidden O(n²)
function inefficient2(arr) {
  for (let i = 0; i < arr.length; i++) {
    if (arr.includes(target)) { }  // O(n)!
  }
}
// O(n) × O(n) = O(n²)

// ✅ O(n)
function efficient2(arr, target) {
  const set = new Set(arr);  // O(n)
  for (let i = 0; i < arr.length; i++) {
    if (set.has(target)) { }  // O(1)
  }
}
// O(n) + O(n) × O(1) = O(n)
```

---

## Best/Worst/Average Case

```javascript
function quickSort(arr, left = 0, right = arr.length - 1) {
  if (left >= right) return;
  const pivot = partition(arr, left, right);
  quickSort(arr, left, pivot - 1);
  quickSort(arr, pivot + 1, right);
}

// Best case: Θ(n log n) — balanced partitions
// Worst case: O(n²) — already sorted, bad pivot
// Average case: Θ(n log n) — random input
```

---

## See Also

- `space-complexity.md` — Memory analysis
- `amortized.md` — Amortized analysis details
- `big-o.md` — Notation review
