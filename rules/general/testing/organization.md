# Test Organization

Patterns for structuring tests, naming conventions, and coverage.

---

## File Structure

### Co-located Tests (Recommended)

Tests live next to the code they test.

```
src/
├── components/
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx
│   │   └── Button.stories.tsx
│   └── Card/
│       ├── Card.tsx
│       └── Card.test.tsx
├── utils/
│   ├── format.ts
│   └── format.test.ts
└── services/
    ├── auth.ts
    └── auth.test.ts
```

**Benefits:**
- Easy to find tests
- Clear what's tested
- Tests move with code

### Separate Test Folder

For larger projects or when tests need shared setup.

```
src/
├── components/
├── utils/
└── services/

tests/
├── unit/
│   ├── components/
│   └── utils/
├── integration/
│   └── services/
└── e2e/
    └── flows/
```

### E2E Tests (Always Separate)

```
e2e/
├── fixtures/
│   └── auth.json
├── pages/
│   ├── LoginPage.ts
│   └── DashboardPage.ts
├── tests/
│   ├── auth.spec.ts
│   └── checkout.spec.ts
└── playwright.config.ts
```

---

## Naming Conventions

### Test Files

```
// Unit/Integration
Component.test.tsx
utils.test.ts
service.test.ts

// E2E
auth.spec.ts
checkout.spec.ts
```

### Test Names

**Describe what it does:**

```javascript
test('formats currency with dollar sign', () => {});
test('returns empty array when no items match', () => {});
test('throws error for invalid email', () => {});
```

**Or use "should" style:**

```javascript
test('should format currency with dollar sign', () => {});
test('should return empty array when no items match', () => {});
```

**Be specific about conditions:**

```javascript
// ❌ Vague
test('handles error', () => {});

// ✅ Specific
test('returns null when user not found', () => {});
test('throws AuthError when token expired', () => {});
```

### Describe Blocks

Group related tests:

```javascript
describe('UserService', () => {
  describe('createUser', () => {
    test('creates user with valid data', () => {});
    test('throws on invalid email', () => {});
    test('throws on duplicate email', () => {});
  });

  describe('deleteUser', () => {
    test('deletes existing user', () => {});
    test('throws for non-existent user', () => {});
  });
});
```

---

## Test Utilities

### Shared Helpers

```javascript
// tests/helpers.ts
export function createMockUser(overrides = {}) {
  return {
    id: 'usr_123',
    email: 'test@example.com',
    name: 'Test User',
    ...overrides,
  };
}

export function createMockOrder(overrides = {}) {
  return {
    id: 'ord_123',
    userId: 'usr_123',
    items: [],
    total: 0,
    ...overrides,
  };
}
```

### Custom Matchers

```javascript
// tests/matchers.ts
expect.extend({
  toBeValidEmail(received) {
    const pass = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(received);
    return {
      pass,
      message: () => `expected ${received} to be a valid email`,
    };
  },
});

// Usage
expect(user.email).toBeValidEmail();
```

### Render Helpers (React)

```javascript
// tests/render.tsx
import { render } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { BrowserRouter } from 'react-router-dom';

export function renderWithProviders(ui, options = {}) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  return render(
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        {ui}
      </BrowserRouter>
    </QueryClientProvider>,
    options
  );
}
```

---

## Fixtures and Factories

### Static Fixtures

Use for consistent test data:

```javascript
// tests/fixtures/users.ts
export const validUser = {
  id: 'usr_123',
  email: 'test@example.com',
  name: 'Test User',
  role: 'user',
};

export const adminUser = {
  ...validUser,
  id: 'usr_admin',
  email: 'admin@example.com',
  role: 'admin',
};

export const invalidUserData = {
  email: 'not-an-email',
  name: '',
};
```

### Factory Functions

Use when you need unique data:

```javascript
// tests/factories/user.ts
let idCounter = 0;

export function createUser(overrides = {}) {
  idCounter++;
  return {
    id: `usr_${idCounter}`,
    email: `user${idCounter}@example.com`,
    name: `User ${idCounter}`,
    createdAt: new Date().toISOString(),
    ...overrides,
  };
}

// Usage
const user1 = createUser();                    // usr_1
const user2 = createUser({ role: 'admin' });   // usr_2
```

### Database Factories

```javascript
// tests/factories/db.ts
export async function createTestUser(overrides = {}) {
  const data = createUser(overrides);
  return db.users.create({ data });
}

export async function createTestOrder(userId, items = []) {
  return db.orders.create({
    data: {
      userId,
      items: { create: items },
      total: items.reduce((sum, i) => sum + i.price * i.quantity, 0),
    },
  });
}
```

---

## Setup and Teardown

### Global Setup

```javascript
// vitest.config.ts
export default {
  test: {
    setupFiles: ['./tests/setup.ts'],
    globalSetup: './tests/global-setup.ts',
  },
};
```

```javascript
// tests/setup.ts
import '@testing-library/jest-dom';
import { server } from './mocks/server';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Per-File Setup

```javascript
describe('OrderService', () => {
  let service;
  
  beforeAll(async () => {
    await db.migrate();
  });

  beforeEach(() => {
    service = new OrderService();
  });

  afterEach(async () => {
    await db.orders.deleteMany();
  });

  afterAll(async () => {
    await db.close();
  });
});
```

---

## Test Coverage

### Configuration

```javascript
// vitest.config.ts
export default {
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      exclude: [
        'node_modules/',
        'tests/',
        '**/*.d.ts',
        '**/*.config.*',
      ],
      thresholds: {
        statements: 80,
        branches: 80,
        functions: 80,
        lines: 80,
      },
    },
  },
};
```

### Coverage Goals

| Metric | Minimum | Notes |
|--------|---------|-------|
| Statements | 80% | Overall code execution |
| Branches | 75% | if/else, ternary |
| Functions | 80% | Function definitions |
| Lines | 80% | Line coverage |

### Coverage Limits

**High coverage ≠ good tests.**

```javascript
// 100% coverage, useless test
test('renders', () => {
  render(<App />);
  // No assertions!
});
```

**Focus on:**
- Critical paths (auth, payments, data mutations)
- Business logic
- Edge cases
- Error handling

**Acceptable to skip:**
- Generated code
- Type definitions
- Config files
- Trivial getters/setters

---

## Running Tests

### Commands

```bash
# Run all tests
npm test

# Watch mode
npm test -- --watch

# Single file
npm test -- path/to/file.test.ts

# Pattern match
npm test -- --grep "UserService"

# Coverage
npm test -- --coverage

# Update snapshots
npm test -- -u
```

### CI Configuration

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - run: npm ci
      
      - name: Unit & Integration Tests
        run: npm test -- --coverage
      
      - name: E2E Tests
        run: npx playwright test
      
      - name: Upload Coverage
        uses: codecov/codecov-action@v4
```

---

## Avoiding Flaky Tests

### Common Causes

| Cause | Fix |
|-------|-----|
| Timing issues | Use proper waits, not `setTimeout` |
| Shared state | Isolate tests, reset between |
| Random data | Use deterministic factories |
| Date/time | Mock dates consistently |
| Network | Use MSW, not real requests |
| Parallel conflicts | Ensure test isolation |

### Retry Strategy

```javascript
// playwright.config.ts
export default {
  retries: process.env.CI ? 2 : 0, // Only retry in CI
};
```

```javascript
// vitest.config.ts
export default {
  test: {
    retry: process.env.CI ? 2 : 0,
  },
};
```

---

## Checklist

- [ ] Tests co-located with code (or organized consistently)
- [ ] Clear naming (describes what, not how)
- [ ] Shared helpers for common setup
- [ ] Fixtures for static data, factories for dynamic
- [ ] Coverage thresholds enforced in CI
- [ ] No flaky tests (or quarantined)
- [ ] Fast unit tests (< 10ms each)
- [ ] E2E tests for critical flows
- [ ] Tests run on every PR

---

## See Also

- `../README.md` — Testing overview
- `unit.md` — Unit testing patterns
- `integration.md` — Integration testing
- `e2e.md` — End-to-end testing
- `mocking.md` — Mocking strategies
