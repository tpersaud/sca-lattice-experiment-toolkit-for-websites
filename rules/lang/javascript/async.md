# JavaScript — Async Patterns

Promises, async/await, and concurrency patterns.

---

## Applies When

- Any asynchronous JavaScript code
- API calls, file I/O, timers
- Event-driven programming

---

## Async/Await (Preferred)

### Basic Pattern

```javascript
async function fetchUser(id) {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }
  return response.json();
}
```

### Always Use Try/Catch

```javascript
async function loadData() {
  try {
    const data = await fetchData();
    return data;
  } catch (error) {
    handleError(error);
    throw error; // Re-throw or return fallback
  }
}
```

---

## Promise Patterns

### Promise.all (Parallel, All Must Succeed)

```javascript
const [users, posts, comments] = await Promise.all([
  fetchUsers(),
  fetchPosts(),
  fetchComments()
]);
```

### Promise.allSettled (Parallel, Handle Mixed Results)

```javascript
const results = await Promise.allSettled([
  fetchUser(1),
  fetchUser(2),
  fetchUser(3)
]);

results.forEach((result, i) => {
  if (result.status === 'fulfilled') {
    console.log(`User ${i}:`, result.value);
  } else {
    console.error(`User ${i} failed:`, result.reason);
  }
});
```

### Promise.race (First to Complete)

```javascript
const result = await Promise.race([
  fetchFromPrimary(),
  fetchFromBackup()
]);
```

### Promise.any (First to Succeed)

```javascript
const result = await Promise.any([
  fetchFromServer1(),
  fetchFromServer2(),
  fetchFromServer3()
]); // Returns first success, ignores failures
```

---

## Timeout Pattern

### AbortSignal.timeout (Modern)

```javascript
const response = await fetch(url, {
  signal: AbortSignal.timeout(10000) // 10 second timeout
});
```

### Manual Timeout

```javascript
function withTimeout(promise, ms) {
  const timeout = new Promise((_, reject) => {
    setTimeout(() => reject(new Error('Timeout')), ms);
  });
  return Promise.race([promise, timeout]);
}

const data = await withTimeout(fetchData(), 5000);
```

---

## Retry Pattern

```javascript
async function fetchWithRetry(url, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url);
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return await response.json();
    } catch (error) {
      if (attempt === maxRetries) throw error;
      
      // Exponential backoff: 1s, 2s, 4s
      const delay = 1000 * Math.pow(2, attempt - 1);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}
```

---

## Sequential vs Parallel

### Sequential (One at a Time)

```javascript
// ❌ Slow - waits for each
for (const id of userIds) {
  const user = await fetchUser(id);
  users.push(user);
}

// Use when order matters or rate limiting required
```

### Parallel (All at Once)

```javascript
// ✅ Fast - runs simultaneously
const users = await Promise.all(
  userIds.map(id => fetchUser(id))
);
```

### Controlled Concurrency

```javascript
async function mapWithConcurrency(items, fn, concurrency = 5) {
  const results = [];
  const executing = new Set();
  
  for (const item of items) {
    const promise = fn(item).then(result => {
      executing.delete(promise);
      return result;
    });
    
    executing.add(promise);
    results.push(promise);
    
    if (executing.size >= concurrency) {
      await Promise.race(executing);
    }
  }
  
  return Promise.all(results);
}
```

---

## Event Loop Awareness

### Yield to Main Thread

```javascript
// Break up long tasks
async function processLargeArray(items) {
  for (let i = 0; i < items.length; i++) {
    processItem(items[i]);
    
    // Yield every 100 items
    if (i % 100 === 0) {
      await new Promise(r => setTimeout(r, 0));
    }
  }
}
```

### requestIdleCallback

```javascript
// Non-critical work
requestIdleCallback(() => {
  analytics.track('page_view');
});
```

---

## Checklist

- [ ] All async functions use try/catch
- [ ] Timeouts on external requests
- [ ] Retry logic for transient failures
- [ ] Parallel execution where order doesn't matter
- [ ] Long tasks yield to main thread

---

## See Also

- `../../general/core/03-error-model.md` — Error handling patterns
- `workers.md` — Offload heavy work to Web Workers
