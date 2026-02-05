# Garbage Collection

Automatic memory management in JavaScript.

---

## How GC Works

JavaScript automatically frees memory that's no longer **reachable**.

```
Root (global, stack) → Object A → Object B
                    → Object C

Object D (no references) → collected!
```

---

## Reachability

An object is reachable if it can be accessed from:
- Global variables
- Current function's local variables
- Closures
- References from other reachable objects

```javascript
let user = { name: 'Alice' };  // Reachable via 'user'
user = null;  // Now unreachable → eligible for GC

function example() {
  const local = { data: 'temp' };  // Reachable
}  // After return, 'local' unreachable → GC
```

---

## Mark-and-Sweep Algorithm

1. **Mark** all objects reachable from roots
2. **Sweep** (delete) unmarked objects

```
Before:        After marking:     After sweep:
[A]→[B]→[C]    [A✓]→[B✓]→[C✓]    [A]→[B]→[C]
[D]→[E]        [D]→[E]            (freed)
    ↑ root         ↑ root
```

---

## Generational GC

V8 divides heap into generations:

| Generation | Contains | Collection |
|------------|----------|------------|
| Young (Nursery) | New objects | Frequent, fast |
| Old | Survived objects | Infrequent, slow |

Most objects die young → optimize for this.

---

## GC Pauses

GC can pause execution ("stop-the-world").

```javascript
// ❌ Creating many temporary objects
function process(items) {
  return items.map(i => ({ ...i, processed: true }));  // Many allocations
}

// ✅ Reuse objects when possible
const pool = [];
function getObject() {
  return pool.pop() || {};
}
function releaseObject(obj) {
  Object.keys(obj).forEach(k => delete obj[k]);
  pool.push(obj);
}
```

---

## Monitoring GC

```javascript
// Chrome DevTools: Performance tab
// Node.js:
node --expose-gc --trace-gc app.js

// Manual trigger (testing only)
if (global.gc) global.gc();
```

---

## Best Practices

1. **Avoid memory leaks** (see memory-leaks.md)
2. **Minimize allocations** in hot paths
3. **Reuse objects** via object pools
4. **Use TypedArrays** for large numeric data
5. **Clear references** when done

---

## See Also

- `memory-leaks.md` — Preventing leaks
- `../optimization/` — Performance techniques
