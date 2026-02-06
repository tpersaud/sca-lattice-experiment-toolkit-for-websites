# Async Patterns

Patterns for handling asynchronous operations in JavaScript.

---

## Async/Await Basics

```javascript
async function fetchUser(id) {
  const response = await fetch(`/api/users/${id}`);
  const user = await response.json();
  return user;
}
```

---

## Error Handling

```javascript
// try/catch
async function fetchData() {
  try {
    const data = await api.get('/data');
    return data;
  } catch (error) {
    console.error('Failed:', error);
    throw error; // Re-throw or handle
  }
}

// .catch() for unhandled
fetchData().catch(console.error);

// Wrapper utility
async function safeAsync(promise) {
  try {
    const data = await promise;
    return [null, data];
  } catch (error) {
    return [error, null];
  }
}

const [error, user] = await safeAsync(fetchUser(1));
if (error) handleError(error);
```

---

## Parallel Execution

```javascript
// ❌ Sequential — slow
const user = await fetchUser(1);
const posts = await fetchPosts(1);
const comments = await fetchComments(1);

// ✅ Parallel — fast
const [user, posts, comments] = await Promise.all([
  fetchUser(1),
  fetchPosts(1),
  fetchComments(1),
]);

// Parallel with individual error handling
const results = await Promise.allSettled([
  fetchUser(1),
  fetchPosts(1),
  fetchComments(1),
]);

results.forEach((result, i) => {
  if (result.status === 'fulfilled') {
    console.log(result.value);
  } else {
    console.error(result.reason);
  }
});
```

---

## Race Conditions

```javascript
// First to resolve wins
const fastest = await Promise.race([
  fetch('/api/server1'),
  fetch('/api/server2'),
]);

// Timeout pattern
async function fetchWithTimeout(url, ms) {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), ms);

  try {
    const response = await fetch(url, { signal: controller.signal });
    return response;
  } finally {
    clearTimeout(timeout);
  }
}
```

---

## Sequential Processing

```javascript
// Process array sequentially
async function processSequentially(items) {
  const results = [];
  for (const item of items) {
    results.push(await processItem(item));
  }
  return results;
}

// Reduce pattern
async function processSequentially(items) {
  return items.reduce(async (accPromise, item) => {
    const acc = await accPromise;
    const result = await processItem(item);
    return [...acc, result];
  }, Promise.resolve([]));
}
```

---

## Concurrency Control

```javascript
// Limit concurrent operations
async function mapWithConcurrency(items, fn, limit) {
  const results = [];
  const executing = [];

  for (const item of items) {
    const promise = fn(item).then((result) => {
      executing.splice(executing.indexOf(promise), 1);
      return result;
    });

    results.push(promise);
    executing.push(promise);

    if (executing.length >= limit) {
      await Promise.race(executing);
    }
  }

  return Promise.all(results);
}

// Usage
await mapWithConcurrency(urls, fetch, 5); // Max 5 concurrent
```

---

## Retry Pattern

```javascript
async function retry(fn, maxAttempts = 3, delay = 1000) {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (attempt === maxAttempts) throw error;
      await new Promise((r) => setTimeout(r, delay * attempt));
    }
  }
}

await retry(() => fetch('/api/flaky'), 3, 1000);
```

---

## Debounce/Throttle Async

```javascript
function debounceAsync(fn, ms) {
  let timeoutId;
  let pending;

  return async function (...args) {
    clearTimeout(timeoutId);

    return new Promise((resolve, reject) => {
      timeoutId = setTimeout(async () => {
        try {
          resolve(await fn.apply(this, args));
        } catch (e) {
          reject(e);
        }
      }, ms);
    });
  };
}

const debouncedSearch = debounceAsync(searchAPI, 300);
```

---

## See Also

- `event-loop.md` — How async works
- `parallelism.md` — True parallelism
- `../reactive/push-pull.md` — Push vs pull async models
