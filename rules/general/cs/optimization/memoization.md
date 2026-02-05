# Memoization

Cache function results to avoid recomputation.

---

## Basic Memoization

```javascript
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      return cache.get(key);
    }
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

// Usage
const expensiveCalc = memoize((n) => {
  console.log('Computing...');
  return n * n;
});

expensiveCalc(5);  // Computing... → 25
expensiveCalc(5);  // → 25 (cached)
```

---

## Fibonacci Example

```javascript
// ❌ Without memoization: O(2ⁿ)
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}

// ✅ With memoization: O(n)
const fib = memoize(function(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
});

fib(50);  // Instant instead of years
```

---

## React Memoization

### useMemo

```javascript
function Component({ items, filter }) {
  // Recomputed only when items or filter change
  const filtered = useMemo(
    () => items.filter(item => item.includes(filter)),
    [items, filter]
  );
  
  return <List items={filtered} />;
}
```

### useCallback

```javascript
function Parent({ id }) {
  // Same function reference unless id changes
  const handleClick = useCallback(() => {
    fetchData(id);
  }, [id]);
  
  return <Child onClick={handleClick} />;
}
```

### React.memo

```javascript
const ExpensiveChild = React.memo(function({ data }) {
  // Only re-renders if props change
  return <div>{/* expensive render */}</div>;
});
```

---

## When to Memoize

✅ **Good candidates:**
- Pure functions with expensive computation
- Frequently called with same arguments
- Deterministic results

❌ **Avoid memoizing:**
- Functions with side effects
- Functions with many unique arguments
- Simple/fast computations

---

## Advanced: LRU Memoization

```javascript
function memoizeLRU(fn, maxSize = 100) {
  const cache = new Map();
  
  return function (...args) {
    const key = JSON.stringify(args);
    
    if (cache.has(key)) {
      const value = cache.get(key);
      cache.delete(key);
      cache.set(key, value);  // Move to end
      return value;
    }
    
    const result = fn.apply(this, args);
    cache.set(key, result);
    
    if (cache.size > maxSize) {
      const oldest = cache.keys().next().value;
      cache.delete(oldest);
    }
    
    return result;
  };
}
```

---

## See Also

- `lazy-evaluation.md` — Defer computation
- `../functional/pure-functions.md` — Required for memoization
