# Testing Standards (2026)

## Testing Pyramid

```
        /\
       /  \     E2E Tests (Few)
      /----\    Integration Tests (Some)
     /------\   Unit Tests (Many)
    /--------\
```

| Level       | Speed  | Scope                  | Quantity |
| ----------- | ------ | ---------------------- | -------- |
| Unit        | Fast   | Single function/module | 70%      |
| Integration | Medium | Multiple modules       | 20%      |
| E2E         | Slow   | Full user flows        | 10%      |

---

## Unit Testing

### Test File Naming

```
src/
├── utils/
│   ├── format.js
│   └── format.test.js    # Co-located
└── __tests__/
    └── format.test.js    # Or separate folder
```

### Test Structure (AAA Pattern)

```javascript
describe('formatCurrency', () => {
  test('formats positive numbers with dollar sign', () => {
    // Arrange
    const amount = 1234.56;

    // Act
    const result = formatCurrency(amount);

    // Assert
    expect(result).toBe('$1,234.56');
  });

  test('handles zero', () => {
    expect(formatCurrency(0)).toBe('$0.00');
  });

  test('handles negative numbers', () => {
    expect(formatCurrency(-50)).toBe('-$50.00');
  });
});
```

### What to Test

- Pure functions (input → output)
- Edge cases (null, undefined, empty, boundaries)
- Error conditions
- Business logic

### What NOT to Unit Test

- Third-party libraries
- Simple getters/setters
- Framework internals
- Implementation details

---

## Integration Testing

### API Integration

```javascript
describe('UserAPI', () => {
  let api;

  beforeAll(() => {
    api = new ApiClient('https://api.test.com');
  });

  test('creates user and returns ID', async () => {
    const user = await api.post('/users', {
      email: 'test@example.com',
      name: 'Test User',
    });

    expect(user).toHaveProperty('id');
    expect(user.email).toBe('test@example.com');
  });

  test('returns 404 for non-existent user', async () => {
    await expect(api.get('/users/nonexistent')).rejects.toThrow('HTTP 404');
  });
});
```

### Component Integration

```javascript
describe('Cart', () => {
  test('adds item and updates total', () => {
    const cart = new Cart();
    const product = { id: '1', name: 'Widget', price: 29.99 };

    cart.addItem(product, 2);

    expect(cart.items).toHaveLength(1);
    expect(cart.total).toBe(59.98);
  });

  test('applies discount code', () => {
    const cart = new Cart();
    cart.addItem({ id: '1', price: 100 }, 1);

    cart.applyDiscount('SAVE10');

    expect(cart.total).toBe(90);
  });
});
```

---

## End-to-End Testing (Playwright)

### Setup

```javascript
// playwright.config.js
export default {
  testDir: './e2e',
  use: {
    baseURL: 'http://localhost:3000',
    screenshot: 'only-on-failure',
    trace: 'retain-on-failure',
  },
  projects: [
    { name: 'chromium', use: { browserName: 'chromium' } },
    { name: 'firefox', use: { browserName: 'firefox' } },
    { name: 'webkit', use: { browserName: 'webkit' } },
  ],
};
```

### E2E Test Example

```javascript
import { test, expect } from '@playwright/test';

test.describe('User Authentication', () => {
  test('logs in with valid credentials', async ({ page }) => {
    await page.goto('/login');

    await page.fill('[name="email"]', 'user@example.com');
    await page.fill('[name="password"]', 'password123');
    await page.click('button[type="submit"]');

    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('h1')).toContainText('Welcome');
  });

  test('shows error for invalid credentials', async ({ page }) => {
    await page.goto('/login');

    await page.fill('[name="email"]', 'wrong@example.com');
    await page.fill('[name="password"]', 'wrongpassword');
    await page.click('button[type="submit"]');

    await expect(page.locator('.error')).toBeVisible();
    await expect(page.locator('.error')).toContainText('Invalid');
  });
});
```

### Page Object Model

```javascript
// pages/LoginPage.js
export class LoginPage {
  constructor(page) {
    this.page = page;
    this.emailInput = page.locator('[name="email"]');
    this.passwordInput = page.locator('[name="password"]');
    this.submitButton = page.locator('button[type="submit"]');
    this.errorMessage = page.locator('.error');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email, password) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}

// tests/login.spec.js
import { LoginPage } from '../pages/LoginPage';

test('logs in successfully', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('user@example.com', 'password');
  await expect(page).toHaveURL('/dashboard');
});
```

---

## Accessibility Testing

### Automated (axe-core)

```javascript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('homepage has no accessibility violations', async ({ page }) => {
  await page.goto('/');

  const results = await new AxeBuilder({ page }).analyze();

  expect(results.violations).toEqual([]);
});
```

### Manual Checklist

- [ ] Navigate with keyboard only
- [ ] Test with screen reader
- [ ] Check color contrast
- [ ] Verify focus indicators
- [ ] Test at 200% zoom

---

## Mocking

### Mocking Functions

```javascript
import { vi, describe, test, expect } from 'vitest';

const mockFetch = vi.fn();
global.fetch = mockFetch;

test('handles API response', async () => {
  mockFetch.mockResolvedValueOnce({
    ok: true,
    json: () => Promise.resolve({ id: 1, name: 'Test' }),
  });

  const result = await fetchUser(1);

  expect(mockFetch).toHaveBeenCalledWith('/api/users/1');
  expect(result.name).toBe('Test');
});
```

### Mocking Modules

```javascript
vi.mock('./api-client', () => ({
  ApiClient: vi.fn().mockImplementation(() => ({
    get: vi.fn().mockResolvedValue({ data: [] }),
    post: vi.fn().mockResolvedValue({ success: true }),
  })),
}));
```

---

## Test Coverage

### Configuration

```javascript
// vitest.config.js
export default {
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      exclude: ['node_modules/', 'tests/'],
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

| Metric     | Minimum | Target |
| ---------- | ------- | ------ |
| Statements | 80%     | 90%    |
| Branches   | 75%     | 85%    |
| Functions  | 80%     | 90%    |
| Lines      | 80%     | 90%    |

---

## CI Integration

### GitHub Actions

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run unit tests
        run: npm test -- --coverage

      - name: Run E2E tests
        run: npx playwright test

      - name: Upload coverage
        uses: codecov/codecov-action@v3
```

---

## Test Data

### Fixtures

```javascript
// fixtures/users.js
export const validUser = {
  id: 'usr_123',
  email: 'test@example.com',
  name: 'Test User',
};

export const adminUser = {
  ...validUser,
  role: 'admin',
};
```

### Factories

```javascript
// factories/user.js
let idCounter = 0;

export function createUser(overrides = {}) {
  return {
    id: `usr_${++idCounter}`,
    email: `user${idCounter}@example.com`,
    name: 'Test User',
    createdAt: new Date(),
    ...overrides,
  };
}
```

---

## Checklist

- [ ] Unit tests for all business logic
- [ ] Integration tests for API/database interactions
- [ ] E2E tests for critical user flows
- [ ] Accessibility tests automated
- [ ] Coverage meets thresholds
- [ ] Tests run in CI on every PR
- [ ] Tests are fast (unit < 5s, E2E < 5min)
- [ ] No flaky tests
- [ ] Test data isolated (no shared state)
