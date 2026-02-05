# Hash Tables

O(1) average lookup using key-value pairs.

---

## How It Works

1. **Hash function** converts key to array index
2. **Store value** at that index
3. **Handle collisions** when keys hash to same index

```
key "name" → hash("name") → 42 → array[42] = "John"
```

---

## Operations (Average Case)

| Operation | Average | Worst |
|-----------|---------|-------|
| Insert | O(1) | O(n) |
| Search | O(1) | O(n) |
| Delete | O(1) | O(n) |

Worst case occurs with many collisions.

---

## JavaScript: Map vs Object

### Map (Preferred)

```javascript
const map = new Map();

map.set('key', 'value');
map.get('key');           // 'value'
map.has('key');           // true
map.delete('key');
map.size;                 // 0
map.clear();

// Any key type
map.set(obj, 'value');
map.set(42, 'value');

// Iteration (insertion order)
for (const [key, value] of map) { }
map.forEach((value, key) => { });
```

### Object (Simple cases)

```javascript
const obj = {};

obj['key'] = 'value';
obj.key;                  // 'value'
'key' in obj;             // true
delete obj.key;
Object.keys(obj).length;

// ⚠️ Only string/symbol keys
// ⚠️ Prototype pollution risk
// ⚠️ No size property
```

### Set (Unique values)

```javascript
const set = new Set([1, 2, 3, 2]);  // {1, 2, 3}

set.add(4);
set.has(3);               // true
set.delete(1);
set.size;                 // 3

// Deduplicate array
const unique = [...new Set(arr)];
```

---

## Common Patterns

### Frequency Counter

```javascript
function countFrequency<T>(arr: T[]): Map<T, number> {
  const freq = new Map<T, number>();
  for (const item of arr) {
    freq.set(item, (freq.get(item) || 0) + 1);
  }
  return freq;
}
```

### Two Sum

```javascript
function twoSum(nums: number[], target: number): [number, number] | null {
  const seen = new Map<number, number>();  // value → index
  
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    if (seen.has(complement)) {
      return [seen.get(complement)!, i];
    }
    seen.set(nums[i], i);
  }
  return null;
}
```

### Group By

```javascript
function groupBy<T, K>(arr: T[], keyFn: (item: T) => K): Map<K, T[]> {
  const groups = new Map<K, T[]>();
  for (const item of arr) {
    const key = keyFn(item);
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key)!.push(item);
  }
  return groups;
}

// Usage
groupBy(users, user => user.role);
```

### LRU Cache

```javascript
class LRUCache<K, V> {
  private cache = new Map<K, V>();
  
  constructor(private capacity: number) {}
  
  get(key: K): V | undefined {
    if (!this.cache.has(key)) return undefined;
    const value = this.cache.get(key)!;
    // Move to end (most recent)
    this.cache.delete(key);
    this.cache.set(key, value);
    return value;
  }
  
  set(key: K, value: V): void {
    if (this.cache.has(key)) {
      this.cache.delete(key);
    } else if (this.cache.size >= this.capacity) {
      // Delete oldest (first item)
      const oldest = this.cache.keys().next().value;
      this.cache.delete(oldest);
    }
    this.cache.set(key, value);
  }
}
```

---

## Collision Resolution

### Chaining

Each slot holds a linked list of entries.

### Open Addressing

Find next available slot (linear probing, quadratic probing).

---

## When to Use

✅ **Use hash tables when:**
- Need O(1) lookup by key
- Counting/frequency problems
- Caching/memoization
- Deduplication

❌ **Avoid when:**
- Need sorted order → Use BST
- Keys aren't hashable
- Memory is very constrained

---

## See Also

- `arrays.md` — Direct indexing
- `../algorithms/` — Hash-based solutions
