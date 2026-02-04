# API & Data Fetching Rules (2026 Standards)

## Fetch Wrapper

### Standard API Client

```javascript
class ApiClient {
  #baseUrl;
  #defaultHeaders;

  constructor(baseUrl, options = {}) {
    this.#baseUrl = baseUrl;
    this.#defaultHeaders = {
      'Content-Type': 'application/json',
      ...options.headers,
    };
  }

  async #request(endpoint, options = {}) {
    const url = `${this.#baseUrl}${endpoint}`;

    const config = {
      ...options,
      headers: {
        ...this.#defaultHeaders,
        ...options.headers,
      },
      signal: options.signal || AbortSignal.timeout(30000),
    };

    const response = await fetch(url, config);

    if (!response.ok) {
      const error = new Error(`HTTP ${response.status}`);
      error.status = response.status;
      error.response = response;
      throw error;
    }

    const contentType = response.headers.get('content-type');
    if (contentType?.includes('application/json')) {
      return response.json();
    }
    return response.text();
  }

  get(endpoint, options) {
    return this.#request(endpoint, { ...options, method: 'GET' });
  }

  post(endpoint, data, options) {
    return this.#request(endpoint, {
      ...options,
      method: 'POST',
      body: JSON.stringify(data),
    });
  }

  put(endpoint, data, options) {
    return this.#request(endpoint, {
      ...options,
      method: 'PUT',
      body: JSON.stringify(data),
    });
  }

  delete(endpoint, options) {
    return this.#request(endpoint, { ...options, method: 'DELETE' });
  }
}

// Usage
const api = new ApiClient('https://api.example.com');
const users = await api.get('/users');
```

---

## Error Handling

### Typed Error Handling

```javascript
async function fetchWithErrorHandling(url) {
  try {
    const data = await api.get(url);
    return { data, error: null };
  } catch (error) {
    if (error.name === 'AbortError') {
      return {
        data: null,
        error: { type: 'timeout', message: 'Request timed out' },
      };
    }
    if (error.status === 401) {
      return { data: null, error: { type: 'auth', message: 'Please log in' } };
    }
    if (error.status === 404) {
      return {
        data: null,
        error: { type: 'notFound', message: 'Resource not found' },
      };
    }
    if (error.status >= 500) {
      return {
        data: null,
        error: { type: 'server', message: 'Server error. Try again later.' },
      };
    }
    return {
      data: null,
      error: { type: 'unknown', message: 'Something went wrong' },
    };
  }
}
```

---

## Loading States

### Loading UI Pattern

```javascript
function setLoadingState(container, isLoading) {
  if (isLoading) {
    container.setAttribute('aria-busy', 'true');
    container.innerHTML = `
      <div class="loading" role="status">
        <span class="loading__spinner" aria-hidden="true"></span>
        <span class="visually-hidden">Loading...</span>
      </div>
    `;
  } else {
    container.setAttribute('aria-busy', 'false');
  }
}

// Usage
async function loadData(container) {
  setLoadingState(container, true);

  try {
    const { data, error } = await fetchWithErrorHandling('/api/data');

    if (error) {
      renderError(container, error);
      return;
    }

    renderData(container, data);
  } finally {
    setLoadingState(container, false);
  }
}
```

### Skeleton Loading

```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--bg-card) 25%,
    var(--bg-card-alt) 50%,
    var(--bg-card) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 4px;
}

@keyframes shimmer {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}

.skeleton--text {
  height: 1rem;
  width: 80%;
}

.skeleton--title {
  height: 1.5rem;
  width: 60%;
}
```

---

## Caching

### Simple In-Memory Cache

```javascript
class CacheClient {
  #cache = new Map();
  #ttl;

  constructor(ttlMs = 60000) {
    this.#ttl = ttlMs;
  }

  get(key) {
    const item = this.#cache.get(key);
    if (!item) return null;

    if (Date.now() > item.expiry) {
      this.#cache.delete(key);
      return null;
    }

    return item.value;
  }

  set(key, value) {
    this.#cache.set(key, {
      value,
      expiry: Date.now() + this.#ttl,
    });
  }

  invalidate(key) {
    this.#cache.delete(key);
  }

  clear() {
    this.#cache.clear();
  }
}

// Usage
const cache = new CacheClient(5 * 60 * 1000); // 5 minutes

async function getCachedData(url) {
  const cached = cache.get(url);
  if (cached) return cached;

  const data = await api.get(url);
  cache.set(url, data);
  return data;
}
```

### Stale-While-Revalidate

```javascript
async function staleWhileRevalidate(key, fetchFn) {
  const cached = cache.get(key);

  // Return stale data immediately
  if (cached) {
    // Revalidate in background
    fetchFn().then((fresh) => cache.set(key, fresh));
    return cached;
  }

  // No cache, fetch and wait
  const fresh = await fetchFn();
  cache.set(key, fresh);
  return fresh;
}
```

---

## Request Cancellation

### AbortController Pattern

```javascript
class DataLoader {
  #controller = null;

  async load(url) {
    // Cancel previous request
    this.#controller?.abort();
    this.#controller = new AbortController();

    try {
      return await api.get(url, { signal: this.#controller.signal });
    } catch (error) {
      if (error.name === 'AbortError') {
        return null; // Request was cancelled, not an error
      }
      throw error;
    }
  }

  cancel() {
    this.#controller?.abort();
  }
}

// Usage (e.g., search with debounce)
const loader = new DataLoader();

searchInput.addEventListener(
  'input',
  debounce(async (e) => {
    const results = await loader.load(`/api/search?q=${e.target.value}`);
    if (results) renderResults(results);
  }, 300)
);
```

---

## Retry Logic

### Exponential Backoff

```javascript
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await fetch(url, options);
    } catch (error) {
      if (attempt === maxRetries) throw error;

      // Exponential backoff: 1s, 2s, 4s
      const delay = Math.pow(2, attempt - 1) * 1000;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

### Retry Only Idempotent Requests

```javascript
const RETRYABLE_METHODS = ['GET', 'HEAD', 'OPTIONS'];
const RETRYABLE_STATUS = [408, 429, 500, 502, 503, 504];

async function smartRetry(url, options = {}) {
  const method = options.method || 'GET';

  if (!RETRYABLE_METHODS.includes(method)) {
    return fetch(url, options); // No retry for POST, PUT, DELETE
  }

  return fetchWithRetry(url, options);
}
```

---

## Pagination

### Cursor-Based Pagination

```javascript
async function* paginatedFetch(endpoint) {
  let cursor = null;

  while (true) {
    const url = cursor ? `${endpoint}?cursor=${cursor}` : endpoint;
    const { data, nextCursor } = await api.get(url);

    yield data;

    if (!nextCursor) break;
    cursor = nextCursor;
  }
}

// Usage
for await (const page of paginatedFetch('/api/items')) {
  renderItems(page);
}
```

### Infinite Scroll

```javascript
class InfiniteScroll {
  #container;
  #endpoint;
  #page = 1;
  #loading = false;
  #hasMore = true;

  constructor(container, endpoint) {
    this.#container = container;
    this.#endpoint = endpoint;
    this.#setupObserver();
  }

  #setupObserver() {
    const sentinel = document.createElement('div');
    sentinel.className = 'scroll-sentinel';
    this.#container.appendChild(sentinel);

    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0].isIntersecting && !this.#loading && this.#hasMore) {
          this.loadMore();
        }
      },
      { rootMargin: '200px' }
    );

    observer.observe(sentinel);
  }

  async loadMore() {
    this.#loading = true;

    const { data, hasMore } = await api.get(
      `${this.#endpoint}?page=${this.#page}`
    );

    renderItems(data);
    this.#page++;
    this.#hasMore = hasMore;
    this.#loading = false;
  }
}
```

---

## Optimistic Updates

### Optimistic UI Pattern

```javascript
async function updateItem(id, updates) {
  // 1. Save current state for rollback
  const previousState = getItemState(id);

  // 2. Optimistically update UI
  updateItemUI(id, updates);

  try {
    // 3. Send to server
    await api.put(`/items/${id}`, updates);
  } catch (error) {
    // 4. Rollback on failure
    updateItemUI(id, previousState);
    showError('Failed to save. Please try again.');
  }
}
```

---

## Security

### Never Trust Client Data

```javascript
// Server-side validation required
// Client validation is UX only
```

### Sanitize Displayed Data

```javascript
function renderUserContent(content) {
  const div = document.createElement('div');
  div.textContent = content; // Safe: textContent escapes HTML
  return div;
}
```

### CORS Headers (Server)

```javascript
// Only allow specific origins
app.use((req, res, next) => {
  res.setHeader('Access-Control-Allow-Origin', 'https://example.com');
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  next();
});
```

---

## Checklist

- [ ] Centralized API client with error handling
- [ ] Timeout on all requests (AbortSignal.timeout)
- [ ] Loading states with aria-busy
- [ ] User-friendly error messages
- [ ] Request cancellation for search/typeahead
- [ ] Caching strategy appropriate for data
- [ ] Retry logic for transient failures
- [ ] Pagination for large datasets
- [ ] Server-side validation (never trust client)
