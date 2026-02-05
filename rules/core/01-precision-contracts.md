# Precision Contracts

Explicit boundaries between components, modules, and systems.

---

## Applies When

- Any code that crosses module boundaries
- Any async operation
- Any user input processing
- Any external API interaction

## Ignore When

- Pure internal implementation details
- Prototype/spike code (but add contracts before production)

---

## Core Principles

### 1. Fail Fast at Boundaries

Validate inputs at the edge, not deep in the call stack.

```javascript
// ❌ Fails deep inside
function processOrder(order) {
  const items = order.items; // might be undefined
  items.forEach(item => {
    const price = item.price * item.quantity; // NaN if missing
  });
}

// ✅ Fails at boundary
function processOrder(order) {
  if (!order?.items?.length) {
    throw new ValidationError('order', 'Order must have items');
  }
  // Safe to proceed
}
```

### 2. Explicit Error Types

Distinguish between error categories.

```javascript
class ValidationError extends Error {
  constructor(field, message) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}

class NetworkError extends Error {
  constructor(status, message) {
    super(message);
    this.name = 'NetworkError';
    this.status = status;
    this.retryable = status >= 500;
  }
}

class BusinessError extends Error {
  constructor(code, message) {
    super(message);
    this.name = 'BusinessError';
    this.code = code;
  }
}
```

### 3. Contract Documentation

Every public function documents its contract.

```javascript
/**
 * Fetches user by ID.
 * 
 * @param {string} id - User ID (required, non-empty)
 * @returns {Promise<User>} - User object
 * @throws {ValidationError} - If id is invalid
 * @throws {NetworkError} - If fetch fails
 * @throws {BusinessError} - If user not found (code: USER_NOT_FOUND)
 */
async function getUser(id) {
  if (!id || typeof id !== 'string') {
    throw new ValidationError('id', 'User ID is required');
  }
  // ...
}
```

---

## Error Handling Patterns

### Async Try/Catch (Always)

```javascript
async function fetchData(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new NetworkError(response.status, response.statusText);
    }
    return await response.json();
  } catch (error) {
    if (error instanceof NetworkError) throw error;
    throw new NetworkError(0, error.message);
  }
}
```

### Global Error Handlers

```javascript
window.addEventListener('error', (event) => {
  logError({ type: 'uncaught', message: event.message });
});

window.addEventListener('unhandledrejection', (event) => {
  logError({ type: 'unhandled_rejection', reason: event.reason });
  event.preventDefault();
});
```

### Error Boundaries (Component Level)

```javascript
function withErrorBoundary(renderFn, fallbackFn) {
  return function(container, props) {
    try {
      renderFn(container, props);
    } catch (error) {
      logError(error, { component: renderFn.name });
      fallbackFn(container, error);
    }
  };
}
```

---

## User-Facing Messages

### Never Expose Technical Details

| Internal Error | User Message |
|----------------|--------------|
| `SQLException: duplicate key` | "This email is already registered." |
| `ECONNREFUSED` | "Connection issue. Please try again." |
| `TypeError: undefined` | "Something went wrong. We're working on it." |

### Provide Recovery Actions

```javascript
showError('Failed to save.', [
  { label: 'Try Again', action: retry },
  { label: 'Save Offline', action: saveLocal }
]);
```

---

## Structured Logging

```javascript
function logError(error, context = {}) {
  const payload = {
    timestamp: new Date().toISOString(),
    name: error.name,
    message: error.message,
    stack: error.stack,
    url: window.location.href,
    ...context
  };
  
  if (import.meta.env.DEV) {
    console.error('Error:', payload);
  } else {
    navigator.sendBeacon('/api/log', JSON.stringify(payload));
  }
}
```

---

## Checklist

- [ ] All async operations wrapped in try/catch
- [ ] Custom error classes for different error types
- [ ] Global error handlers registered
- [ ] User messages are friendly (no technical details)
- [ ] Errors logged with context
- [ ] Recovery actions provided where possible

---

## Depends On

- `00-precedence.md` — Precedence rules

## See Also

- `../../discipline/web-ui/html.md` — Form validation patterns
