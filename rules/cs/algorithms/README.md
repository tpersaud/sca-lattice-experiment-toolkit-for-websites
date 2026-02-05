# Algorithms

Systematic procedures for solving computational problems.

---

## Categories

### Sorting

Arranging elements in order.

| Algorithm | Time (Avg) | Time (Worst) | Space | Stable |
|-----------|------------|--------------|-------|--------|
| Bubble Sort | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(1) | No |
| Counting Sort | O(n + k) | O(n + k) | O(k) | Yes |
| Radix Sort | O(nk) | O(nk) | O(n + k) | Yes |

### Searching

Finding elements in data structures.

| Algorithm | Time | Requirements |
|-----------|------|--------------|
| Linear Search | O(n) | None |
| Binary Search | O(log n) | Sorted array |
| Hash Lookup | O(1) avg | Hash table |
| BFS | O(V + E) | Graph |
| DFS | O(V + E) | Graph |

### Graph Algorithms

- **Traversal:** BFS, DFS
- **Shortest Path:** Dijkstra, Bellman-Ford, A*
- **Minimum Spanning Tree:** Prim, Kruskal
- **Topological Sort:** For DAGs

### Dynamic Programming

Solving problems by breaking into overlapping subproblems.

---

## Algorithm Design Paradigms

### Divide and Conquer

Split problem, solve parts, combine.

```javascript
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  return merge(left, right);
}
```

### Greedy

Make locally optimal choices.

```javascript
function coinChange(coins, amount) {
  coins.sort((a, b) => b - a);
  let count = 0;
  for (const coin of coins) {
    count += Math.floor(amount / coin);
    amount %= coin;
  }
  return amount === 0 ? count : -1;
}
```

### Dynamic Programming

Store and reuse subproblem solutions.

```javascript
function fibonacci(n, memo = {}) {
  if (n <= 1) return n;
  if (memo[n]) return memo[n];
  return memo[n] = fibonacci(n - 1, memo) + fibonacci(n - 2, memo);
}
```

### Backtracking

Try all possibilities, abandon invalid paths.

```javascript
function permute(nums) {
  const result = [];
  function backtrack(path, remaining) {
    if (remaining.length === 0) {
      result.push([...path]);
      return;
    }
    for (let i = 0; i < remaining.length; i++) {
      path.push(remaining[i]);
      backtrack(path, [...remaining.slice(0, i), ...remaining.slice(i + 1)]);
      path.pop();
    }
  }
  backtrack([], nums);
  return result;
}
```

---

## Choosing an Algorithm

```
Problem Type?
├── Sorting → See sorting/
├── Searching → See searching/
├── Shortest path → Dijkstra/BFS
├── Optimization → DP or Greedy
├── All possibilities → Backtracking
└── Subproblems overlap → DP
```

---

## Files in This Section

- `sorting/` — All sorting algorithms
- `searching/` — Search algorithms
- `graph/` — Graph algorithms
- `dynamic-programming/` — DP techniques
- `recursion/` — Recursive patterns
- `string/` — String algorithms

---

## See Also

- `../data-structures/` — Data structures used
- `../complexity/` — Analyzing algorithms
