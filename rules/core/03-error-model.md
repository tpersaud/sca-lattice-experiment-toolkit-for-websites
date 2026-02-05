# Error Model

Error classification, recovery strategies, and handling patterns.

---

## Applies When

- Any code that can fail
- User-facing applications
- Systems with external dependencies

## Ignore When

- Never (errors happen everywhere)

---

## Error Categories

| Category | Cause | Recoverable? | User Action |
|----------|-------|--------------|-------------|
| **Validation** | Bad input | Yes | Fix input and retry |
| **Network** | Connection/timeout | Maybe | Retry or wait |
| **Business** | Rule violation | Yes | Change approach |
| **System** | Unexpected failure | No | Contact support |

---

## Error Classes

```javascript
// Base application error
class AppError extends Error {
  constructor(message, code, recoverable = false) {
    super(message);
    this.name = this.constructor.name;
    this.code = code;
    this.recoverable = recoverable;
    this.timestamp = new Date().toISOString();
  }
}

// Validation: bad input from user
class ValidationError extends AppError {
  constructor(field, message) {
    super(message, 'VALIDATION_ERROR', true);
    this.field = field;
  }
}

// Network: connection issues
class NetworkError extends AppError {
  constructor(status, message) {
    super(message, 'NETWORK_ERROR', status >= 500);
    this.status = status;
    this.retryable = status >= 500 || status === 0;
  }
}

// Business: rule violation
class BusinessError extends AppError {
  constructor(code, message) {
    super(message, code, true);
  }
}

// System: unexpected failure
class SystemError extends AppError {
  constructor(message, cause) {
    super(message, 'SYSTEM_ERROR', false);
    this.cause = cause;
  }
}
```

---

## Recovery Strategies

### Validation Errors → Guide User

```javascript
function handleValidationError(error) {
  // Highlight the field
  const input = document.getElementById(error.field);
  input.setAttribute('aria-invalid', 'true');
  
  // Show friendly message
  showFieldError(error.field, error.message);
  
  // Focus for correction
  input.focus();
}
```

### Network Errors → Retry with Backoff

```javascript
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url, {
        ...options,
        signal: AbortSignal.timeout(10000)
      });
      
      if (!response.ok) {
        throw new NetworkError(response.status, response.statusText);
      }
      
      return await response.json();
    } catch (error) {
      if (attempt === maxRetries || !error.retryable) {
        throw error;
      }
      
      // Exponential backoff: 1s, 2s, 4s
      await new Promise(r => setTimeout(r, 1000 * Math.pow(2, attempt - 1)));
    }
  }
}
```

### Business Errors → Explain and Suggest

```javascript
function handleBusinessError(error) {
  const suggestions = {
    'INSUFFICIENT_FUNDS': 'Add funds to your account or choose a different payment method.',
    'ITEM_OUT_OF_STOCK': 'This item is no longer available. View similar items?',
    'SESSION_EXPIRED': 'Your session has expired. Please log in again.',
  };
  
  showError(error.message, {
    suggestion: suggestions[error.code],
    actions: getRecoveryActions(error.code)
  });
}
```

### System Errors → Apologize and Log

```javascript
function handleSystemError(error) {
  // Log full details for debugging
  logError(error, { level: 'critical' });
  
  // Show generic message to user
  showError('Something went wrong. Our team has been notified.', {
    actions: [
      { label: 'Try Again', action: () => location.reload() },
      { label: 'Contact Support', action: () => openSupport() }
    ]
  });
}
```

---

## Error Handler Pattern

```javascript
function handleError(error) {
  // Log all errors
  logError(error);
  
  // Route to appropriate handler
  if (error instanceof ValidationError) {
    return handleValidationError(error);
  }
  
  if (error instanceof NetworkError) {
    return handleNetworkError(error);
  }
  
  if (error instanceof BusinessError) {
    return handleBusinessError(error);
  }
  
  // Unknown errors treated as system errors
  return handleSystemError(
    new SystemError('An unexpected error occurred', error)
  );
}
```

---

## User-Facing Messages

### Never Expose Technical Details

| Internal | User Message |
|----------|--------------|
| `TypeError: Cannot read property 'x' of undefined` | "Something went wrong. Please try again." |
| `ECONNREFUSED 127.0.0.1:5432` | "We're having trouble connecting. Please try again in a moment." |
| `Unique constraint violation on users.email` | "This email is already registered." |

### Message Templates

```javascript
const userMessages = {
  VALIDATION_ERROR: (field) => `Please check your ${field} and try again.`,
  NETWORK_ERROR: 'Connection issue. Please check your internet and try again.',
  NETWORK_TIMEOUT: 'The request is taking too long. Please try again.',
  SESSION_EXPIRED: 'Your session has expired. Please log in again.',
  PERMISSION_DENIED: 'You don\'t have permission to perform this action.',
  NOT_FOUND: 'The requested item could not be found.',
  SERVER_ERROR: 'Something went wrong on our end. Please try again later.',
};
```

---

## Error Boundaries

### Contain Failures

```javascript
function withErrorBoundary(fn, fallback) {
  return async function(...args) {
    try {
      return await fn(...args);
    } catch (error) {
      handleError(error);
      return fallback;
    }
  };
}

// Usage
const safeLoadUser = withErrorBoundary(loadUser, null);
const user = await safeLoadUser(userId); // Returns null on error
```

### Component-Level Boundaries

```javascript
function renderWithBoundary(container, renderFn, errorFn) {
  try {
    renderFn(container);
  } catch (error) {
    logError(error);
    errorFn(container, error);
  }
}
```

---

## Checklist

- [ ] All errors extend a base AppError class
- [ ] Errors are categorized (Validation, Network, Business, System)
- [ ] Each category has a recovery strategy
- [ ] User messages never expose technical details
- [ ] All errors are logged with context
- [ ] Critical paths have error boundaries

---

## Depends On

- `01-precision-contracts.md` — Contract definitions
- `02-architecture-boundaries.md` — Error handling across layers

## See Also

- `05-observability-baseline.md` — Error logging and tracking
