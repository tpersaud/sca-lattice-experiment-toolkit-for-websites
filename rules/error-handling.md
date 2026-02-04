# Error Handling Rules (2026 Standards)

## JavaScript Error Handling

### Always Use Try/Catch for Async

```javascript
// ❌ Unhandled rejection
async function fetchData() {
  const response = await fetch('/api/data');
  return response.json();
}

// ✅ Proper error handling
async function fetchData() {
  try {
    const response = await fetch('/api/data');
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    return await response.json();
  } catch (error) {
    handleError(error);
    throw error; // Re-throw if caller needs to know
  }
}
```

### Custom Error Classes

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
  }
}

// Usage
throw new ValidationError('email', 'Invalid email format');
```

### Global Error Handler

```javascript
// Catch unhandled errors
window.addEventListener('error', (event) => {
  logError({
    type: 'uncaught',
    message: event.message,
    filename: event.filename,
    line: event.lineno,
    column: event.colno,
  });
});

// Catch unhandled promise rejections
window.addEventListener('unhandledrejection', (event) => {
  logError({
    type: 'unhandled_rejection',
    reason: event.reason,
  });
  event.preventDefault(); // Prevent console error
});
```

---

## User-Facing Error Messages

### Never Expose Technical Details

```javascript
// ❌ Exposes internals
showError('SQLException: duplicate key violation on users.email');

// ✅ User-friendly
showError('This email is already registered. Try logging in instead.');
```

### Error Message Guidelines

| Situation    | Message Pattern                              |
| ------------ | -------------------------------------------- |
| Validation   | "Please enter a valid [field]"               |
| Network      | "Connection issue. Please try again."        |
| Not found    | "We couldn't find what you're looking for."  |
| Server error | "Something went wrong. We're working on it." |
| Auth         | "Please log in to continue."                 |

### Provide Recovery Actions

```javascript
function showError(message, actions = []) {
  errorContainer.innerHTML = `
    <p class="error__message">${message}</p>
    <div class="error__actions">
      ${actions
        .map((a) => `<button onclick="${a.handler}">${a.label}</button>`)
        .join('')}
    </div>
  `;
}

// Usage
showError('Failed to save. Your changes may be lost.', [
  { label: 'Try Again', handler: 'retry()' },
  { label: 'Save Offline', handler: 'saveLocal()' },
]);
```

---

## Form Error Handling

### Inline Validation

```html
<label for="email">Email</label>
<input
  type="email"
  id="email"
  aria-describedby="email-error"
  aria-invalid="false"
  required
/>
<span id="email-error" class="error" role="alert" hidden></span>
```

```javascript
function validateField(input) {
  const error = document.getElementById(`${input.id}-error`);

  if (!input.validity.valid) {
    input.setAttribute('aria-invalid', 'true');
    error.textContent = getErrorMessage(input);
    error.hidden = false;
  } else {
    input.setAttribute('aria-invalid', 'false');
    error.hidden = true;
  }
}

function getErrorMessage(input) {
  if (input.validity.valueMissing) return `${input.name} is required`;
  if (input.validity.typeMismatch) return `Please enter a valid ${input.type}`;
  if (input.validity.tooShort)
    return `Must be at least ${input.minLength} characters`;
  return 'Invalid value';
}
```

---

## Network Error Handling

### Fetch Wrapper with Retry

```javascript
async function fetchWithRetry(url, options = {}, retries = 3) {
  for (let attempt = 1; attempt <= retries; attempt++) {
    try {
      const response = await fetch(url, {
        ...options,
        signal: AbortSignal.timeout(10000), // 10s timeout
      });

      if (!response.ok) {
        throw new NetworkError(response.status, response.statusText);
      }

      return await response.json();
    } catch (error) {
      if (attempt === retries) throw error;

      // Exponential backoff
      await new Promise((r) => setTimeout(r, 1000 * Math.pow(2, attempt)));
    }
  }
}
```

### Offline Detection

```javascript
function isOnline() {
  return navigator.onLine;
}

window.addEventListener('online', () => {
  showNotification('Back online. Syncing...', 'success');
  syncPendingChanges();
});

window.addEventListener('offline', () => {
  showNotification(
    'You are offline. Changes will sync when connected.',
    'warning'
  );
});
```

---

## Logging

### Structured Error Logging

```javascript
function logError(error, context = {}) {
  const payload = {
    timestamp: new Date().toISOString(),
    message: error.message,
    name: error.name,
    stack: error.stack,
    url: window.location.href,
    userAgent: navigator.userAgent,
    ...context,
  };

  // Development: console
  if (import.meta.env.DEV) {
    console.error('Error:', payload);
    return;
  }

  // Production: send to logging service
  navigator.sendBeacon('/api/log', JSON.stringify(payload));
}
```

### Log Levels

```javascript
const Logger = {
  error: (msg, ctx) => log('error', msg, ctx), // Failures
  warn: (msg, ctx) => log('warn', msg, ctx), // Potential issues
  info: (msg, ctx) => log('info', msg, ctx), // Important events
  debug: (msg, ctx) => log('debug', msg, ctx), // Dev only
};
```

---

## Error Boundaries (Component-Level)

### Vanilla JS Pattern

```javascript
function withErrorBoundary(renderFn, fallbackFn) {
  return function (container, props) {
    try {
      renderFn(container, props);
    } catch (error) {
      logError(error, { component: renderFn.name });
      fallbackFn(container, error);
    }
  };
}

// Usage
const SafeComponent = withErrorBoundary(
  (container, props) => {
    container.innerHTML = riskyRender(props);
  },
  (container, error) => {
    container.innerHTML = '<p>Something went wrong loading this section.</p>';
  }
);
```

---

## Server Error Pages

### Accessible Error Pages

```html
<!-- 404.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Page Not Found | Site Name</title>
  </head>
  <body>
    <a href="#main" class="skip-link">Skip to content</a>
    <main id="main" role="main">
      <h1>Page Not Found</h1>
      <p>We couldn't find the page you're looking for.</p>
      <nav aria-label="Error recovery">
        <a href="/">Go to Homepage</a>
        <a href="/search">Search the Site</a>
      </nav>
    </main>
  </body>
</html>
```

---

## Checklist

- [ ] All async operations wrapped in try/catch
- [ ] Global error handlers registered
- [ ] User-facing messages are friendly (no technical details)
- [ ] Form errors linked with aria-describedby
- [ ] Network errors have retry logic
- [ ] Offline state detected and communicated
- [ ] Errors logged with context
- [ ] Error pages are accessible (landmarks, skip links)
- [ ] Error states have recovery actions
