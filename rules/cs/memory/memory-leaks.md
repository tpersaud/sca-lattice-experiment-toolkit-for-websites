# Memory Leaks

When objects are unintentionally kept in memory.

---

## Common Causes

### 1. Forgotten Event Listeners

```javascript
// ❌ Leak — listener keeps reference to component
class Component {
  mount() {
    window.addEventListener('resize', this.handleResize);
  }
  // Never removed!
}

// ✅ Fixed — remove on cleanup
class Component {
  mount() {
    window.addEventListener('resize', this.handleResize);
  }
  unmount() {
    window.removeEventListener('resize', this.handleResize);
  }
}

// React pattern
useEffect(() => {
  window.addEventListener('resize', handler);
  return () => window.removeEventListener('resize', handler);
}, []);
```

### 2. Forgotten Timers

```javascript
// ❌ Leak — interval never cleared
function startPolling() {
  setInterval(() => fetchData(), 1000);
}

// ✅ Fixed — clear on cleanup
function startPolling() {
  const id = setInterval(() => fetchData(), 1000);
  return () => clearInterval(id);
}
```

### 3. Closures Holding References

```javascript
// ❌ Leak — closure holds large data
function createHandler() {
  const largeData = new Array(1000000);
  return () => {
    console.log(largeData.length); // Holds largeData forever
  };
}

// ✅ Fixed — only keep what's needed
function createHandler() {
  const largeData = new Array(1000000);
  const length = largeData.length; // Extract needed value
  return () => {
    console.log(length);
  };
}
```

### 4. DOM References

```javascript
// ❌ Leak — holds detached DOM
const elements = [];
function addElement() {
  const el = document.createElement('div');
  document.body.appendChild(el);
  elements.push(el); // Keeps reference even after removal
}

// ✅ Fixed — use WeakRef or clean up
function removeElement(el) {
  document.body.removeChild(el);
  const index = elements.indexOf(el);
  elements.splice(index, 1); // Remove reference
}
```

### 5. Global Variables

```javascript
// ❌ Leak — accidental global
function process() {
  data = fetchData(); // Missing 'const' — creates global!
}

// ✅ Fixed — use 'use strict' or proper declaration
('use strict');
function process() {
  const data = fetchData();
}
```

### 6. Caches Without Bounds

```javascript
// ❌ Leak — unbounded cache
const cache = new Map();
function getValue(key) {
  if (!cache.has(key)) {
    cache.set(key, compute(key)); // Grows forever!
  }
  return cache.get(key);
}

// ✅ Fixed — LRU cache with max size
class LRUCache {
  constructor(maxSize) {
    this.maxSize = maxSize;
    this.cache = new Map();
  }
  get(key) {
    const value = this.cache.get(key);
    if (value) {
      this.cache.delete(key);
      this.cache.set(key, value); // Move to end
    }
    return value;
  }
  set(key, value) {
    if (this.cache.size >= this.maxSize) {
      const oldest = this.cache.keys().next().value;
      this.cache.delete(oldest);
    }
    this.cache.set(key, value);
  }
}
```

---

## WeakMap and WeakSet

Allow GC when no other references exist.

```javascript
// Regular Map — prevents GC
const cache = new Map();
let obj = { data: 'large' };
cache.set(obj, 'cached');
obj = null; // Object still in cache!

// WeakMap — allows GC
const cache = new WeakMap();
let obj = { data: 'large' };
cache.set(obj, 'cached');
obj = null; // Object can be GC'd, entry removed
```

---

## Detecting Leaks

### Chrome DevTools

1. **Memory tab** → Take heap snapshot
2. Perform action
3. Take another snapshot
4. Compare snapshots

### Node.js

```bash
node --inspect app.js
# Connect Chrome DevTools
```

---

## Prevention Checklist

- [ ] Remove event listeners on cleanup
- [ ] Clear intervals/timeouts
- [ ] Use WeakMap/WeakSet for object keys
- [ ] Bound cache sizes
- [ ] Null out large objects when done
- [ ] Use 'strict mode'
- [ ] Profile regularly

---

## See Also

- `garbage-collection.md` — How GC works
- `../concurrency/event-loop.md` — Event handling
- `../reactive/hot-cold.md` — Subscription leaks in reactive streams
