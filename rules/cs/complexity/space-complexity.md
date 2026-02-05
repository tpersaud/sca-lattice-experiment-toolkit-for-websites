# Space Complexity Analysis

How to analyze the memory usage of algorithms.

---

## Purpose

Space complexity measures **how memory usage grows with input size**. It's critical for:

- Memory-constrained environments
- Large-scale data processing
- Recursive algorithms (stack space)
- Choosing between time/space trade-offs

---

## Types of Space

### 1. Input Space

Memory for the input itself (usually not counted).

```javascript
function process(arr) {  // arr takes O(n) space
  // Analysis focuses on additional space
}
```

### 2. Auxiliary Space

**Additional** memory beyond input — this is what we typically measure.

```javascript
function example(arr) {
  const copy = [...arr];    // O(n) auxiliary
  const map = new Map();    // Up to O(n) auxiliary
  let sum = 0;              // O(1) auxiliary
}
```

### 3. Total Space

Input + Auxiliary (sometimes used in analysis).

---

## Common Space Complexities

### O(1) — Constant Space

Uses fixed amount of memory regardless of input.

```javascript
function findMax(arr) {
  let max = arr[0];  // O(1)
  for (const num of arr) {
    if (num > max) max = num;
  }
  return max;
}
// Only uses: max variable
// Space: O(1)

function swap(arr, i, j) {
  const temp = arr[i];  // O(1)
  arr[i] = arr[j];
  arr[j] = temp;
}
// Only uses: temp variable
// Space: O(1)

function bubbleSort(arr) {
  // In-place sorting
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }
  return arr;
}
// Space: O(1) — modifies input, no extra arrays
```

### O(log n) — Logarithmic Space

Often from recursion depth in divide-and-conquer.

```javascript
function binarySearch(arr, target, left = 0, right = arr.length - 1) {
  if (left > right) return -1;
  const mid = Math.floor((left + right) / 2);
  if (arr[mid] === target) return mid;
  if (arr[mid] < target) {
    return binarySearch(arr, target, mid + 1, right);
  }
  return binarySearch(arr, target, left, mid - 1);
}
// Recursion depth: O(log n)
// Each frame: O(1)
// Total space: O(log n)
```

### O(n) — Linear Space

Proportional to input size.

```javascript
function copyArray(arr) {
  return [...arr];  // O(n) for the copy
}

function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));   // Creates new array
  const right = mergeSort(arr.slice(mid));      // Creates new array
  return merge(left, right);                    // Creates merged array
}
// Space: O(n) for auxiliary arrays
// Plus O(log n) for recursion stack

function countFrequencies(arr) {
  const freq = new Map();  // Up to O(n) entries
  for (const item of arr) {
    freq.set(item, (freq.get(item) || 0) + 1);
  }
  return freq;
}
// Space: O(n) worst case (all unique)
```

### O(n²) — Quadratic Space

Often for 2D structures.

```javascript
function createMatrix(n) {
  return Array(n).fill(null).map(() => Array(n).fill(0));
}
// Space: O(n²)

function allPairs(arr) {
  const pairs = [];
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      pairs.push([arr[i], arr[j]]);
    }
  }
  return pairs;
}
// Space: O(n²) — stores n(n-1)/2 pairs
```

---

## Recursion and Stack Space

### Call Stack Memory

Each recursive call uses stack space:

```javascript
// O(n) stack space
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);  // n frames on stack
}

// O(log n) stack space
function binaryRecursion(n) {
  if (n <= 1) return;
  binaryRecursion(n / 2);  // Only one call at a time
}

// O(n) stack space (worst case for unbalanced)
function treeTraversal(node) {
  if (!node) return;
  treeTraversal(node.left);
  treeTraversal(node.right);
}
// Stack depth = tree height
// Balanced: O(log n), Unbalanced: O(n)
```

### Tail Call Optimization

Some engines optimize tail recursion to O(1) space:

```javascript
// Not tail recursive — O(n) space
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);  // Multiplication after call
}

// Tail recursive — O(1) space (if optimized)
function factorialTail(n, acc = 1) {
  if (n <= 1) return acc;
  return factorialTail(n - 1, n * acc);  // Nothing after call
}
```

---

## Space vs Time Trade-offs

### Trading Space for Time

```javascript
// O(1) space, O(n) time per lookup
function findDuplicatesSlow(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] === arr[j]) return arr[i];
    }
  }
  return null;
}
// Time: O(n²), Space: O(1)

// O(n) space, O(1) time per lookup
function findDuplicatesFast(arr) {
  const seen = new Set();
  for (const item of arr) {
    if (seen.has(item)) return item;
    seen.add(item);
  }
  return null;
}
// Time: O(n), Space: O(n)
```

### Memoization

```javascript
// O(1) space, O(2ⁿ) time
function fibSlow(n) {
  if (n <= 1) return n;
  return fibSlow(n - 1) + fibSlow(n - 2);
}

// O(n) space, O(n) time
function fibMemo(n, memo = new Map()) {
  if (n <= 1) return n;
  if (memo.has(n)) return memo.get(n);
  const result = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
  memo.set(n, result);
  return result;
}

// O(1) space, O(n) time — best of both
function fibIterative(n) {
  if (n <= 1) return n;
  let prev = 0, curr = 1;
  for (let i = 2; i <= n; i++) {
    [prev, curr] = [curr, prev + curr];
  }
  return curr;
}
```

---

## In-Place Algorithms

Algorithms that use O(1) auxiliary space:

```javascript
// In-place array reversal
function reverse(arr) {
  let left = 0, right = arr.length - 1;
  while (left < right) {
    [arr[left], arr[right]] = [arr[right], arr[left]];
    left++;
    right--;
  }
}
// Space: O(1)

// In-place quicksort partition
function partition(arr, low, high) {
  const pivot = arr[high];
  let i = low - 1;
  for (let j = low; j < high; j++) {
    if (arr[j] < pivot) {
      i++;
      [arr[i], arr[j]] = [arr[j], arr[i]];
    }
  }
  [arr[i + 1], arr[high]] = [arr[high], arr[i + 1]];
  return i + 1;
}
// Space: O(1) (excluding recursion stack)
```

---

## Summary Table

| Algorithm | Time | Space |
|-----------|------|-------|
| Binary Search | O(log n) | O(1) or O(log n) recursive |
| Linear Search | O(n) | O(1) |
| Bubble Sort | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n) |
| Quick Sort | O(n log n) avg | O(log n) |
| Heap Sort | O(n log n) | O(1) |
| Counting Sort | O(n + k) | O(k) |
| BFS | O(V + E) | O(V) |
| DFS | O(V + E) | O(V) |

---

## See Also

- `time-complexity.md` — Time analysis
- `amortized.md` — Amortized analysis
- `../optimization/memoization.md` — Space/time trade-offs
