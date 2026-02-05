# Amortized Analysis

Average cost over a sequence of operations.

---

## Definition

Amortized analysis considers the **average cost per operation** over a worst-case sequence, not just the worst single operation.

---

## Key Insight

Some operations are expensive but rare. Amortized analysis spreads expensive costs across cheap operations.

```
Operations: O(1), O(1), O(1), ..., O(n), O(1), O(1), ...
                               ↑ rare expensive operation

Amortized cost = Total work / Number of operations
```

---

## Example: Dynamic Array

```javascript
class DynamicArray {
  private arr: number[] = new Array(1);
  private size = 0;
  private capacity = 1;

  push(value: number) {
    if (this.size === this.capacity) {
      // Double capacity: O(n)
      const newArr = new Array(this.capacity * 2);
      for (let i = 0; i < this.size; i++) {
        newArr[i] = this.arr[i];
      }
      this.arr = newArr;
      this.capacity *= 2;
    }
    this.arr[this.size++] = value;  // O(1)
  }
}
```

### Analysis

For n pushes:
- Resizes at: 1, 2, 4, 8, ..., n/2
- Total copy work: 1 + 2 + 4 + ... + n/2 = n - 1

**Amortized cost per push: O(n) / n = O(1)**

---

## Analysis Methods

### 1. Aggregate Method

Sum total cost, divide by operations.

### 2. Accounting Method

Assign "credits" to cheap operations, spend on expensive ones.

```
Push without resize: Charge 3 (1 for push, 2 saved)
Push with resize: Use saved credits

Each element "pays" for its future copy.
```

### 3. Potential Method

Define potential function Φ tracking "stored energy."

```
Φ = 2 × size - capacity

After resize: Φ = 0
Before resize: Φ = capacity (enough to pay for copy)
```

---

## Common Examples

| Operation | Worst Case | Amortized |
|-----------|------------|-----------|
| Dynamic array push | O(n) | O(1) |
| Dynamic array pop | O(1) | O(1) |
| Hash table insert | O(n) | O(1) |
| Union-Find | O(log n) | O(α(n)) ≈ O(1) |
| Splay tree access | O(n) | O(log n) |

---

## See Also

- `time-complexity.md` — Basic time analysis
- `../data-structures/arrays.md` — Dynamic arrays
