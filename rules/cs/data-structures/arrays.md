# Arrays

Contiguous memory with O(1) indexed access.

---

## Characteristics

- **Fixed or dynamic size**
- **O(1) random access** by index
- **O(n) insert/delete** (requires shifting)
- **Cache-friendly** — contiguous memory

---

## Operations

| Operation | Complexity | Notes |
|-----------|------------|-------|
| Access by index | O(1) | `arr[i]` |
| Search (unsorted) | O(n) | Linear scan |
| Search (sorted) | O(log n) | Binary search |
| Insert at end | O(1)* | Amortized for dynamic |
| Insert at start | O(n) | Shift all elements |
| Insert at middle | O(n) | Shift elements |
| Delete at end | O(1) | |
| Delete at start | O(n) | Shift all elements |

---

## JavaScript Arrays

```javascript
// Creation
const arr = [1, 2, 3];
const arr2 = new Array(10);  // length 10, empty slots
const arr3 = Array.from({ length: 10 }, (_, i) => i);

// Access
arr[0];           // O(1)
arr.at(-1);       // Last element, O(1)

// Modification
arr.push(4);      // O(1) amortized
arr.pop();        // O(1)
arr.unshift(0);   // O(n) — avoid!
arr.shift();      // O(n) — avoid!
arr.splice(2, 1); // O(n)

// Search
arr.indexOf(2);   // O(n)
arr.includes(2);  // O(n)
arr.find(x => x > 1);  // O(n)

// Iteration
arr.forEach(x => {});  // O(n)
arr.map(x => x * 2);   // O(n)
arr.filter(x => x > 1); // O(n)
arr.reduce((a, b) => a + b, 0); // O(n)
```

---

## Common Patterns

### Two Pointers

```javascript
function twoSum(arr, target) {
  let left = 0, right = arr.length - 1;
  while (left < right) {
    const sum = arr[left] + arr[right];
    if (sum === target) return [left, right];
    if (sum < target) left++;
    else right--;
  }
  return null;
}
```

### Sliding Window

```javascript
function maxSumSubarray(arr, k) {
  let windowSum = arr.slice(0, k).reduce((a, b) => a + b);
  let maxSum = windowSum;
  
  for (let i = k; i < arr.length; i++) {
    windowSum = windowSum - arr[i - k] + arr[i];
    maxSum = Math.max(maxSum, windowSum);
  }
  return maxSum;
}
```

### Prefix Sum

```javascript
function prefixSum(arr) {
  const prefix = [0];
  for (const num of arr) {
    prefix.push(prefix[prefix.length - 1] + num);
  }
  return prefix;
}

// Range sum [i, j] = prefix[j+1] - prefix[i]
```

---

## When to Use

✅ **Use arrays when:**
- Need O(1) random access
- Size is known or grows at end
- Iterating in order

❌ **Avoid arrays when:**
- Frequent insert/delete at start/middle
- Need O(1) search by value
- Unknown, highly variable size

---

## See Also

- `linked-lists.md` — Better for frequent insertions
- `../algorithms/sorting/` — Sorting arrays
