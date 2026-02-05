# Mocking Strategies

Patterns for isolating code under test with mocks, stubs, and spies.

---

## Test Doubles

| Type | Purpose | Example |
|------|---------|---------|
| **Stub** | Returns canned data | `fetchUser.mockReturnValue(fakeUser)` |
| **Mock** | Verifies interactions | `expect(save).toHaveBeenCalledWith(data)` |
| **Spy** | Wraps real implementation | `vi.spyOn(console, 'log')` |
| **Fake** | Working implementation | In-memory database |

---

## Vitest Mocking

### Mock Functions

```javascript
import { vi, describe, test, expect } from 'vitest';

test('calls callback with result', () => {
  const callback = vi.fn();
  
  processData([1, 2, 3], callback);
  
  expect(callback).toHaveBeenCalledWith([1, 2, 3]);
  expect(callback).toHaveBeenCalledTimes(1);
});
```

### Mock Return Values

```javascript
const fetchUser = vi.fn();

// Return once
fetchUser.mockReturnValueOnce({ id: '1', name: 'Test' });

// Always return
fetchUser.mockReturnValue({ id: '2', name: 'Default' });

// Async
fetchUser.mockResolvedValue({ id: '1', name: 'Test' });
fetchUser.mockRejectedValue(new Error('Not found'));
```

### Mock Implementation

```javascript
const calculate = vi.fn().mockImplementation((a, b) => a + b);

// Or inline
const calculate = vi.fn((a, b) => a + b);
```

---

## Mocking Modules

### Mock Entire Module

```javascript
// Automatically mocks all exports
vi.mock('./api-client');

import { ApiClient } from './api-client';

test('uses mocked client', () => {
  ApiClient.get.mockResolvedValue({ data: [] });
  // ...
});
```

### Mock with Implementation

```javascript
vi.mock('./api-client', () => ({
  ApiClient: {
    get: vi.fn().mockResolvedValue({ data: [] }),
    post: vi.fn().mockResolvedValue({ success: true }),
  },
}));
```

### Partial Mock

```javascript
vi.mock('./utils', async () => {
  const actual = await vi.importActual('./utils');
  return {
    ...actual,
    fetchData: vi.fn(), // Only mock this one
  };
});
```

---

## Spies

Wrap real functions to track calls while keeping behavior.

```javascript
import { vi, test, expect } from 'vitest';

test('logs message', () => {
  const logSpy = vi.spyOn(console, 'log');
  
  greet('World');
  
  expect(logSpy).toHaveBeenCalledWith('Hello, World!');
  
  logSpy.mockRestore(); // Restore original
});
```

### Spy on Object Method

```javascript
const user = {
  getName: () => 'John',
};

const spy = vi.spyOn(user, 'getName');
spy.mockReturnValue('Jane');

expect(user.getName()).toBe('Jane');
expect(spy).toHaveBeenCalled();
```

---

## MSW (Mock Service Worker)

**Best practice for mocking HTTP requests.** Works at the network level.

### Setup

```bash
npm install msw --save-dev
```

```javascript
// tests/mocks/handlers.js
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([
      { id: '1', name: 'John' },
      { id: '2', name: 'Jane' },
    ]);
  }),

  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({
      id: params.id,
      name: 'Test User',
    });
  }),

  http.post('/api/users', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json(
      { id: '3', ...body },
      { status: 201 }
    );
  }),
];
```

```javascript
// tests/mocks/server.js
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

```javascript
// tests/setup.js
import { server } from './mocks/server';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Override Handlers Per Test

```javascript
import { http, HttpResponse } from 'msw';
import { server } from './mocks/server';

test('handles API error', async () => {
  server.use(
    http.get('/api/users', () => {
      return HttpResponse.json(
        { error: 'Server error' },
        { status: 500 }
      );
    }),
  );

  await expect(fetchUsers()).rejects.toThrow('Server error');
});
```

### Why MSW Over vi.mock(fetch)?

- **Works with any HTTP client** (fetch, axios, etc.)
- **Tests real request/response flow**
- **Same handlers work in browser dev mode**
- **No implementation details in tests**

---

## Mocking Timers

```javascript
import { vi, test, expect, beforeEach, afterEach } from 'vitest';

beforeEach(() => {
  vi.useFakeTimers();
});

afterEach(() => {
  vi.useRealTimers();
});

test('debounce waits before calling', () => {
  const callback = vi.fn();
  const debounced = debounce(callback, 1000);

  debounced();
  expect(callback).not.toHaveBeenCalled();

  vi.advanceTimersByTime(1000);
  expect(callback).toHaveBeenCalledTimes(1);
});

test('runs all timers', () => {
  const callback = vi.fn();
  setTimeout(callback, 5000);

  vi.runAllTimers();
  expect(callback).toHaveBeenCalled();
});
```

---

## Mocking Dates

```javascript
beforeEach(() => {
  vi.useFakeTimers();
  vi.setSystemTime(new Date('2024-01-15T10:00:00'));
});

afterEach(() => {
  vi.useRealTimers();
});

test('formats current date', () => {
  expect(formatToday()).toBe('January 15, 2024');
});

test('calculates days until deadline', () => {
  const deadline = new Date('2024-01-20');
  expect(daysUntil(deadline)).toBe(5);
});
```

---

## When to Mock

### ✅ Mock These

- **External APIs** — Network calls to third parties
- **Databases** — Slow, stateful, external
- **File system** — Side effects, slow
- **Time/dates** — Non-deterministic
- **Random values** — Non-deterministic

### ❌ Avoid Mocking

- **Your own code** — Test real integration when possible
- **Data structures** — Arrays, objects, simple classes
- **Pure functions** — No side effects, fast
- **Implementation details** — Mock boundaries, not internals

### Signs of Over-Mocking

```javascript
// ❌ Too many mocks = testing the mocks, not the code
test('processes order', () => {
  vi.mock('./cart');
  vi.mock('./inventory');
  vi.mock('./payment');
  vi.mock('./shipping');
  vi.mock('./email');
  
  // What are we even testing here?
});

// ✅ Mock only external boundary
test('processes order', () => {
  vi.mock('./payment-gateway'); // External service
  
  // Test real cart, inventory, etc.
});
```

---

## Dependency Injection

Design for testability by injecting dependencies.

```javascript
// ❌ Hard to test — hidden dependency
class OrderService {
  async processOrder(order) {
    const payment = await stripe.charge(order.total);
    return payment;
  }
}

// ✅ Easy to test — injected dependency
class OrderService {
  constructor(paymentGateway) {
    this.paymentGateway = paymentGateway;
  }

  async processOrder(order) {
    const payment = await this.paymentGateway.charge(order.total);
    return payment;
  }
}

// Test
test('processes payment', async () => {
  const mockGateway = {
    charge: vi.fn().mockResolvedValue({ success: true }),
  };
  
  const service = new OrderService(mockGateway);
  await service.processOrder({ total: 100 });
  
  expect(mockGateway.charge).toHaveBeenCalledWith(100);
});
```

---

## Reset and Cleanup

```javascript
beforeEach(() => {
  vi.clearAllMocks();  // Clear call history
});

afterEach(() => {
  vi.restoreAllMocks(); // Restore original implementations
});

// Or per mock
mockFn.mockClear();   // Clear calls
mockFn.mockReset();   // Clear calls + return values
mockFn.mockRestore(); // Restore original
```

---

## See Also

- `unit.md` — Unit testing patterns
- `integration.md` — Integration testing
- `e2e.md` — End-to-end testing
- `organization.md` — Test organization
