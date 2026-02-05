# Debounce and Throttle

Control how often functions execute.

---

## Debounce

Execute after a pause in calls.

```
Calls:    ─●─●─●─────●─●─●─────●────
Debounced:───────●─────────●────────●
                 ↑ waits for silence
```

```javascript
function debounce(fn, delay) {
  let timeoutId;
  return function (...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn.apply(this, args), delay);
  };
}

// Usage: search input
const search = debounce((query) => {
  fetchResults(query);
}, 300);

input.addEventListener('input', (e) => search(e.target.value));
```

---

## Throttle

Execute at most once per interval.

```
Calls:    ─●●●●●●●●●●●●●●●●●──
Throttled:─●─────●─────●─────●─
           ↑ fixed intervals
```

```javascript
function throttle(fn, limit) {
  let inThrottle = false;
  return function (...args) {
    if (!inThrottle) {
      fn.apply(this, args);
      inThrottle = true;
      setTimeout(() => inThrottle = false, limit);
    }
  };
}

// Usage: scroll handler
const onScroll = throttle(() => {
  updatePosition();
}, 100);

window.addEventListener('scroll', onScroll);
```

---

## Comparison

| | Debounce | Throttle |
|-|----------|----------|
| **When** | After pause | At regular intervals |
| **Use case** | Search input | Scroll, resize |
| **Behavior** | Waits for silence | Rate limits |

---

## Advanced Debounce

```javascript
function debounce(fn, delay, { leading = false, trailing = true } = {}) {
  let timeoutId;
  let lastArgs;

  return function (...args) {
    lastArgs = args;
    
    const callNow = leading && !timeoutId;
    
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      timeoutId = null;
      if (trailing && lastArgs) {
        fn.apply(this, lastArgs);
      }
    }, delay);

    if (callNow) {
      fn.apply(this, args);
    }
  };
}

// Leading: fire immediately, then debounce
const instant = debounce(fn, 300, { leading: true, trailing: false });
```

---

## Advanced Throttle

```javascript
function throttle(fn, limit, { leading = true, trailing = true } = {}) {
  let lastCall = 0;
  let timeoutId;

  return function (...args) {
    const now = Date.now();
    
    if (!lastCall && !leading) {
      lastCall = now;
    }

    const remaining = limit - (now - lastCall);

    if (remaining <= 0) {
      clearTimeout(timeoutId);
      timeoutId = null;
      lastCall = now;
      fn.apply(this, args);
    } else if (!timeoutId && trailing) {
      timeoutId = setTimeout(() => {
        lastCall = leading ? Date.now() : 0;
        timeoutId = null;
        fn.apply(this, args);
      }, remaining);
    }
  };
}
```

---

## React Hooks

```javascript
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Usage
function Search() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) fetchResults(debouncedQuery);
  }, [debouncedQuery]);
}
```

---

## Common Use Cases

| Pattern | Use Case |
|---------|----------|
| Debounce | Search input, form validation, resize end |
| Throttle | Scroll position, mouse move, API polling |

---

## See Also

- `memoization.md` — Cache results
- `../concurrency/event-loop.md` — setTimeout behavior
