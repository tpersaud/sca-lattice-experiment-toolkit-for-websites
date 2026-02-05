# Big-O Notation

Upper bound on algorithm growth rate — the worst-case scenario.

---

## Definition

**f(n) = O(g(n))** means there exist positive constants c and n₀ such that:

```
f(n) ≤ c · g(n)  for all n ≥ n₀
```

In plain terms: *"f(n) grows no faster than g(n)"*

---

## Visual Representation

```
Time
  │          c·g(n)
  │         /
  │        /
  │       /  f(n)
  │      / /
  │     //
  │    /
  │   /
  └───┴────────────── n
      n₀
```

After n₀, f(n) is always below c·g(n).

---

## Common Big-O Classes

### O(1) — Constant

Time doesn't change with input size.

```javascript
function getElement(arr, index) {
  return arr[index];  // O(1)
}

function isEven(n) {
  return n % 2 === 0;  // O(1)
}

const map = new Map();
map.get('key');  // O(1) average
```

### O(log n) — Logarithmic

Halves the problem each step.

```javascript
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;
  
  while (left <= right) {  // O(log n) iterations
    const mid = Math.floor((left + right) / 2);
    
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  
  return -1;
}

// Also: balanced BST operations, heap operations
```

### O(n) — Linear

Proportional to input size.

```javascript
function findMax(arr) {
  let max = arr[0];
  for (const num of arr) {  // O(n)
    if (num > max) max = num;
  }
  return max;
}

function sum(arr) {
  return arr.reduce((a, b) => a + b, 0);  // O(n)
}
```

### O(n log n) — Linearithmic

Efficient sorting algorithms.

```javascript
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));   // T(n/2)
  const right = mergeSort(arr.slice(mid));     // T(n/2)
  
  return merge(left, right);  // O(n)
}
// Total: O(n log n)

// Also: quicksort (average), heapsort
```

### O(n²) — Quadratic

Nested loops over input.

```javascript
function bubbleSort(arr) {
  for (let i = 0; i < arr.length; i++) {       // O(n)
    for (let j = 0; j < arr.length - 1; j++) { // O(n)
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }
  return arr;
}
// O(n) × O(n) = O(n²)

function hasDuplicates(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] === arr[j]) return true;
    }
  }
  return false;
}
// O(n²)
```

### O(2ⁿ) — Exponential

Doubles with each additional input.

```javascript
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);  // O(2ⁿ)
}

function allSubsets(arr) {
  if (arr.length === 0) return [[]];
  
  const [first, ...rest] = arr;
  const subsetsWithoutFirst = allSubsets(rest);
  const subsetsWithFirst = subsetsWithoutFirst.map(s => [first, ...s]);
  
  return [...subsetsWithoutFirst, ...subsetsWithFirst];  // O(2ⁿ)
}
```

### O(n!) — Factorial

All permutations.

```javascript
function permutations(arr) {
  if (arr.length <= 1) return [arr];
  
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    const rest = [...arr.slice(0, i), ...arr.slice(i + 1)];
    for (const perm of permutations(rest)) {
      result.push([arr[i], ...perm]);
    }
  }
  return result;  // O(n!)
}
```

---

## Rules for Calculating Big-O

### 1. Drop Constants

```javascript
// O(2n) → O(n)
for (let i = 0; i < n; i++) { }
for (let i = 0; i < n; i++) { }
```

### 2. Drop Lower-Order Terms

```javascript
// O(n² + n) → O(n²)
for (let i = 0; i < n; i++) {
  for (let j = 0; j < n; j++) { }  // O(n²)
}
for (let i = 0; i < n; i++) { }    // O(n)
```

### 3. Multiply Nested Loops

```javascript
// O(n × m)
for (let i = 0; i < n; i++) {
  for (let j = 0; j < m; j++) { }
}
```

### 4. Add Sequential Operations

```javascript
// O(n + m)
for (let i = 0; i < n; i++) { }  // O(n)
for (let j = 0; j < m; j++) { }  // O(m)
```

### 5. Different Inputs = Different Variables

```javascript
// ❌ Wrong: O(n²)
// ✅ Correct: O(a × b)
function process(arrA, arrB) {
  for (const a of arrA) {
    for (const b of arrB) { }
  }
}
```

---

## Common Pitfalls

### Hidden Loops

```javascript
// ❌ Looks like O(n), actually O(n²)
function example(arr) {
  for (let i = 0; i < arr.length; i++) {
    arr.includes(arr[i]);  // O(n) hidden!
  }
}

// Other O(n) operations:
// - Array.includes()
// - Array.indexOf()
// - Array.slice()
// - String concatenation with +
```

### Recursive Complexity

```javascript
// Multiple recursive calls = exponential
function fib(n) {
  if (n <= 1) return n;
  return fib(n-1) + fib(n-2);  // 2 calls per level = O(2ⁿ)
}

// Single recursive call = often linear or logarithmic
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);  // O(n)
}
```

---

## Comparison Chart

| n | O(1) | O(log n) | O(n) | O(n log n) | O(n²) | O(2ⁿ) |
|---|------|----------|------|------------|-------|-------|
| 10 | 1 | 3 | 10 | 30 | 100 | 1,024 |
| 100 | 1 | 7 | 100 | 700 | 10,000 | 10³⁰ |
| 1,000 | 1 | 10 | 1,000 | 10,000 | 1,000,000 | 10³⁰⁰ |

---

## See Also

- `big-omega.md` — Lower bound
- `big-theta.md` — Tight bound
- `time-complexity.md` — Analyzing time
- `space-complexity.md` — Analyzing memory
