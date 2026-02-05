# JavaScript — Data Structures

Built-in data structures and when to use them.

---

## Applies When

- Choosing how to store and access data
- Optimizing for performance
- Working with collections

---

## Quick Reference

| Structure | Use When | Access | Order |
|-----------|----------|--------|-------|
| `Array` | Ordered list, indexed access | O(1) by index | Maintained |
| `Object` | String keys, simple records | O(1) by key | Not guaranteed |
| `Map` | Any key type, frequent add/delete | O(1) | Insertion order |
| `Set` | Unique values, membership tests | O(1) | Insertion order |
| `WeakMap` | Object keys, garbage collection | O(1) | N/A |
| `WeakSet` | Object membership, GC-friendly | O(1) | N/A |

---

## Arrays

### When to Use

- Ordered collections
- Need index-based access
- Iteration in order

### Key Methods

```javascript
// Transform
const doubled = numbers.map(n => n * 2);

// Filter
const evens = numbers.filter(n => n % 2 === 0);

// Reduce
const sum = numbers.reduce((acc, n) => acc + n, 0);

// Find
const user = users.find(u => u.id === targetId);

// Check existence
const hasAdmin = users.some(u => u.role === 'admin');
const allActive = users.every(u => u.active);
```

### Performance Tips

```javascript
// ✅ Pre-allocate if size known
const arr = new Array(1000);

// ✅ Use includes() for membership
if (allowedIds.includes(id)) { }

// ❌ Avoid for large arrays (O(n))
const index = largeArray.indexOf(item);
```

---

## Objects

### When to Use

- Simple key-value records
- JSON-compatible data
- String keys only

### Patterns

```javascript
// Destructuring
const { name, age } = user;

// Spread (shallow copy)
const updated = { ...user, age: 30 };

// Computed keys
const key = 'dynamicKey';
const obj = { [key]: value };

// Check property existence
if ('name' in user) { }
if (Object.hasOwn(user, 'name')) { } // Preferred
```

---

## Map

### When to Use Over Object

- Non-string keys (objects, numbers)
- Frequent additions/deletions
- Need size property
- Need iteration order

```javascript
const cache = new Map();

// Any key type
cache.set(userObject, userData);
cache.set(123, 'numeric key');

// Methods
cache.get(key);
cache.has(key);
cache.delete(key);
cache.clear();
cache.size; // Property, not method

// Iteration
for (const [key, value] of cache) { }
```

### Object as Key

```javascript
// Object keys are by reference
const key1 = { id: 1 };
const key2 = { id: 1 };

map.set(key1, 'value1');
map.get(key2); // undefined (different reference)
map.get(key1); // 'value1'
```

---

## Set

### When to Use

- Unique values
- Fast membership testing
- Removing duplicates

```javascript
const uniqueIds = new Set();

uniqueIds.add(1);
uniqueIds.add(2);
uniqueIds.add(1); // Ignored (already exists)

uniqueIds.has(1); // true
uniqueIds.size;   // 2

// Remove duplicates from array
const unique = [...new Set(arrayWithDupes)];
```

---

## WeakMap / WeakSet

### When to Use

- Private data associated with objects
- Caching without preventing garbage collection
- Object keys that may be garbage collected

```javascript
// Private data pattern
const privateData = new WeakMap();

class User {
  constructor(name) {
    privateData.set(this, { name });
  }
  
  getName() {
    return privateData.get(this).name;
  }
}

// When User instance is garbage collected,
// its private data is also collected
```

### Limitations

- Only object keys (no primitives)
- Not iterable
- No size property

---

## Choosing the Right Structure

```
Need ordered list?
  → Array

Need key-value pairs?
  ├── String keys only? → Object
  ├── Any key type? → Map
  └── Object keys + GC? → WeakMap

Need unique values?
  ├── Primitives or objects? → Set
  └── Objects + GC? → WeakSet
```

---

## Checklist

- [ ] Use `Map` for non-string keys
- [ ] Use `Set` for unique values
- [ ] Use `WeakMap` for object-associated private data
- [ ] Use array methods (map, filter, reduce) over loops
- [ ] Consider memory with large collections

---

## See Also

- `async.md` — Async iteration patterns
- `../../general/core/02-architecture-boundaries.md` — Data at boundaries
