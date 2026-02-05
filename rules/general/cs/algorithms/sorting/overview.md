# Sorting Algorithms

Complete reference for all sorting algorithms.

---

## Comparison Sorts

Limited to Ω(n log n) — must compare elements.

### Bubble Sort — O(n²)

Repeatedly swap adjacent elements.

```javascript
function bubbleSort(arr) {
  const n = arr.length;
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }
  return arr;
}
```

### Selection Sort — O(n²)

Find minimum, place at start.

```javascript
function selectionSort(arr) {
  for (let i = 0; i < arr.length; i++) {
    let minIdx = i;
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[j] < arr[minIdx]) minIdx = j;
    }
    [arr[i], arr[minIdx]] = [arr[minIdx], arr[i]];
  }
  return arr;
}
```

### Insertion Sort — O(n²)

Insert each element into sorted portion.

```javascript
function insertionSort(arr) {
  for (let i = 1; i < arr.length; i++) {
    const key = arr[i];
    let j = i - 1;
    while (j >= 0 && arr[j] > key) {
      arr[j + 1] = arr[j];
      j--;
    }
    arr[j + 1] = key;
  }
  return arr;
}
```

**Best for:** Nearly sorted data, small arrays.

### Merge Sort — O(n log n)

Divide, sort halves, merge.

```javascript
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  
  return merge(left, right);
}

function merge(left, right) {
  const result = [];
  let i = 0, j = 0;
  
  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) result.push(left[i++]);
    else result.push(right[j++]);
  }
  
  return [...result, ...left.slice(i), ...right.slice(j)];
}
```

**Best for:** Linked lists, stable sort needed, guaranteed O(n log n).

### Quick Sort — O(n log n) average

Partition around pivot, sort partitions.

```javascript
function quickSort(arr, low = 0, high = arr.length - 1) {
  if (low < high) {
    const pivot = partition(arr, low, high);
    quickSort(arr, low, pivot - 1);
    quickSort(arr, pivot + 1, high);
  }
  return arr;
}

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
```

**Best for:** General purpose, in-place needed.

### Heap Sort — O(n log n)

Build max-heap, extract maximum repeatedly.

```javascript
function heapSort(arr) {
  const n = arr.length;
  
  // Build max heap
  for (let i = Math.floor(n / 2) - 1; i >= 0; i--) {
    heapify(arr, n, i);
  }
  
  // Extract elements
  for (let i = n - 1; i > 0; i--) {
    [arr[0], arr[i]] = [arr[i], arr[0]];
    heapify(arr, i, 0);
  }
  
  return arr;
}

function heapify(arr, n, i) {
  let largest = i;
  const left = 2 * i + 1;
  const right = 2 * i + 2;
  
  if (left < n && arr[left] > arr[largest]) largest = left;
  if (right < n && arr[right] > arr[largest]) largest = right;
  
  if (largest !== i) {
    [arr[i], arr[largest]] = [arr[largest], arr[i]];
    heapify(arr, n, largest);
  }
}
```

**Best for:** Guaranteed O(n log n), O(1) space.

---

## Non-Comparison Sorts

Can beat O(n log n) with assumptions.

### Counting Sort — O(n + k)

Count occurrences, reconstruct.

```javascript
function countingSort(arr, max) {
  const count = new Array(max + 1).fill(0);
  
  for (const num of arr) count[num]++;
  
  const result = [];
  for (let i = 0; i <= max; i++) {
    while (count[i]-- > 0) result.push(i);
  }
  
  return result;
}
```

**Best for:** Small integer range, k = O(n).

### Radix Sort — O(nk)

Sort by each digit.

```javascript
function radixSort(arr) {
  const max = Math.max(...arr);
  
  for (let exp = 1; Math.floor(max / exp) > 0; exp *= 10) {
    countingSortByDigit(arr, exp);
  }
  
  return arr;
}
```

**Best for:** Fixed-length integers/strings.

### Bucket Sort — O(n + k)

Distribute into buckets, sort buckets.

```javascript
function bucketSort(arr, bucketCount = 10) {
  const buckets = Array.from({ length: bucketCount }, () => []);
  const max = Math.max(...arr);
  
  for (const num of arr) {
    const idx = Math.floor((num / (max + 1)) * bucketCount);
    buckets[idx].push(num);
  }
  
  return buckets.flatMap(bucket => bucket.sort((a, b) => a - b));
}
```

**Best for:** Uniformly distributed data.

---

## Comparison Table

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes |
| Radix | O(nk) | O(nk) | O(nk) | O(n+k) | Yes |

---

## JavaScript Built-in

```javascript
// TimSort: O(n log n), stable
arr.sort((a, b) => a - b);  // Numbers
arr.sort((a, b) => a.localeCompare(b));  // Strings
arr.sort((a, b) => a.name.localeCompare(b.name));  // Objects
```

---

## Decision Guide

```
Need stable sort?
├── Yes, small data → Insertion Sort
├── Yes, any size → Merge Sort
└── No
    ├── In-place needed?
    │   ├── Yes → Quick Sort or Heap Sort
    │   └── No → Merge Sort
    └── Integer range small?
        └── Yes → Counting Sort
```

---

## See Also

- `../README.md` — Algorithm overview
- `../../complexity/` — Complexity analysis
