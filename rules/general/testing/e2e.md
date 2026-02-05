# End-to-End Testing

Patterns for testing complete user flows with Playwright.

---

## BDD Style for E2E

E2E tests use **Given-When-Then** (BDD) style because:

- **Client-readable** — Stakeholders can review and verify
- **Behavior-focused** — Describes what users do, not how code works
- **Documentation** — Tests serve as living specifications

```javascript
import { test, expect } from '@playwright/test';

test.describe('User completes purchase', () => {
  test('should checkout with valid payment', async ({ page }) => {
    // Given a logged-in user with items in cart
    await page.goto('/login');
    await page.fill('[name="email"]', 'customer@example.com');
    await page.fill('[name="password"]', 'password123');
    await page.click('button[type="submit"]');
    await page.goto('/products');
    await page.click('[data-testid="add-to-cart"]');

    // When they complete checkout
    await page.goto('/checkout');
    await page.fill('[name="cardNumber"]', '4242424242424242');
    await page.fill('[name="expiry"]', '12/25');
    await page.fill('[name="cvc"]', '123');
    await page.click('button:has-text("Pay Now")');

    // Then they see confirmation
    await expect(page).toHaveURL(/\/confirmation/);
    await expect(page.locator('h1')).toContainText('Thank you');
  });
});
```

---

## Playwright Setup

### Installation

```bash
npm init playwright@latest
```

### Configuration

```javascript
// playwright.config.js
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },

  projects: [
    { name: 'chromium', use: { browserName: 'chromium' } },
    { name: 'firefox', use: { browserName: 'firefox' } },
    { name: 'webkit', use: { browserName: 'webkit' } },
  ],

  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

---

## Page Object Model

Encapsulate page interactions for reusability and maintainability.

### Page Objects

```javascript
// e2e/pages/LoginPage.js
export class LoginPage {
  constructor(page) {
    this.page = page;
    this.emailInput = page.locator('[name="email"]');
    this.passwordInput = page.locator('[name="password"]');
    this.submitButton = page.locator('button[type="submit"]');
    this.errorMessage = page.locator('[data-testid="error"]');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email, password) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }

  async expectError(message) {
    await expect(this.errorMessage).toContainText(message);
  }
}
```

```javascript
// e2e/pages/DashboardPage.js
export class DashboardPage {
  constructor(page) {
    this.page = page;
    this.heading = page.locator('h1');
    this.userMenu = page.locator('[data-testid="user-menu"]');
  }

  async expectLoaded() {
    await expect(this.heading).toContainText('Dashboard');
  }

  async logout() {
    await this.userMenu.click();
    await this.page.click('text=Logout');
  }
}
```

### Using Page Objects

```javascript
// e2e/tests/auth.spec.js
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';

test.describe('Authentication', () => {
  test('user logs in successfully', async ({ page }) => {
    // Given the login page is loaded
    const loginPage = new LoginPage(page);
    await loginPage.goto();

    // When user enters valid credentials
    await loginPage.login('user@example.com', 'password123');

    // Then they see the dashboard
    const dashboard = new DashboardPage(page);
    await dashboard.expectLoaded();
  });

  test('shows error for invalid credentials', async ({ page }) => {
    // Given the login page
    const loginPage = new LoginPage(page);
    await loginPage.goto();

    // When user enters wrong password
    await loginPage.login('user@example.com', 'wrongpassword');

    // Then they see an error
    await loginPage.expectError('Invalid email or password');
  });
});
```

---

## Selector Strategies

### Priority Order

1. **data-testid** — Most reliable, explicit for testing
2. **Role** — Accessible, semantic
3. **Text** — User-visible, but fragile to changes
4. **CSS** — Last resort

### data-testid (Recommended)

```html
<button data-testid="submit-order">Place Order</button>
```

```javascript
await page.click('[data-testid="submit-order"]');
```

### Role Selectors

```javascript
await page.getByRole('button', { name: 'Submit' }).click();
await page.getByRole('textbox', { name: 'Email' }).fill('test@example.com');
await page.getByRole('link', { name: 'Home' }).click();
```

### Text Selectors

```javascript
await page.click('text=Sign In');
await page.locator('text=Welcome').isVisible();
```

### Chaining

```javascript
await page
  .locator('[data-testid="cart"]')
  .locator('[data-testid="item"]')
  .first()
  .click();
```

---

## Waiting and Assertions

### Auto-Wait

Playwright auto-waits for elements. Usually no explicit waits needed.

```javascript
// Playwright waits for button to be visible and enabled
await page.click('button');

// Waits for element to appear
await expect(page.locator('.success')).toBeVisible();
```

### Explicit Waits (When Needed)

```javascript
// Wait for navigation
await page.waitForURL('/dashboard');

// Wait for network idle
await page.waitForLoadState('networkidle');

// Wait for specific request
await page.waitForResponse('**/api/users');

// Wait for element state
await page.locator('.spinner').waitFor({ state: 'hidden' });
```

### Assertions

```javascript
// Visibility
await expect(page.locator('.modal')).toBeVisible();
await expect(page.locator('.modal')).toBeHidden();

// Text
await expect(page.locator('h1')).toHaveText('Welcome');
await expect(page.locator('h1')).toContainText('Welcome');

// Attributes
await expect(page.locator('input')).toHaveValue('test@example.com');
await expect(page.locator('input')).toBeDisabled();

// URL
await expect(page).toHaveURL('/dashboard');
await expect(page).toHaveURL(/\/dashboard/);

// Count
await expect(page.locator('.item')).toHaveCount(3);
```

---

## Test Data and State

### Authentication Fixture

```javascript
// e2e/fixtures.js
import { test as base } from '@playwright/test';

export const test = base.extend({
  authenticatedPage: async ({ page }, use) => {
    // Login before test
    await page.goto('/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'password123');
    await page.click('button[type="submit"]');
    await page.waitForURL('/dashboard');
    
    await use(page);
    
    // Cleanup after test
    await page.goto('/logout');
  },
});

// Usage
import { test } from './fixtures';

test('authenticated user can view profile', async ({ authenticatedPage }) => {
  await authenticatedPage.goto('/profile');
  await expect(authenticatedPage.locator('h1')).toHaveText('Profile');
});
```

### Storage State (Faster Auth)

```javascript
// Save auth state
await page.context().storageState({ path: 'auth.json' });

// Reuse auth state
const context = await browser.newContext({ storageState: 'auth.json' });
```

---

## Visual Regression Testing

```javascript
test('homepage matches snapshot', async ({ page }) => {
  await page.goto('/');
  
  await expect(page).toHaveScreenshot('homepage.png');
});

test('component matches snapshot', async ({ page }) => {
  await page.goto('/components');
  
  await expect(page.locator('.card')).toHaveScreenshot('card.png');
});
```

### Update Snapshots

```bash
npx playwright test --update-snapshots
```

---

## Accessibility Testing

```javascript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('homepage has no accessibility violations', async ({ page }) => {
  await page.goto('/');

  const results = await new AxeBuilder({ page }).analyze();

  expect(results.violations).toEqual([]);
});

test('form has no accessibility violations', async ({ page }) => {
  await page.goto('/contact');

  const results = await new AxeBuilder({ page })
    .include('form')
    .analyze();

  expect(results.violations).toEqual([]);
});
```

---

## Mobile Testing

```javascript
import { devices } from '@playwright/test';

// In config
projects: [
  { name: 'Desktop Chrome', use: { browserName: 'chromium' } },
  { name: 'Mobile Safari', use: { ...devices['iPhone 13'] } },
  { name: 'Tablet', use: { ...devices['iPad Pro 11'] } },
],
```

```javascript
// In test
test('mobile menu opens', async ({ page, isMobile }) => {
  await page.goto('/');
  
  if (isMobile) {
    await page.click('[data-testid="menu-toggle"]');
    await expect(page.locator('nav')).toBeVisible();
  }
});
```

---

## CI Configuration

### GitHub Actions

```yaml
name: E2E Tests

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
      
      - name: Install dependencies
        run: npm ci
      
      - name: Install Playwright browsers
        run: npx playwright install --with-deps
      
      - name: Run E2E tests
        run: npx playwright test
      
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

---

## Debugging

### Headed Mode

```bash
npx playwright test --headed
```

### Debug Mode

```bash
npx playwright test --debug
```

### Trace Viewer

```bash
npx playwright show-trace trace.zip
```

### Pause in Test

```javascript
test('debug this', async ({ page }) => {
  await page.goto('/');
  await page.pause(); // Opens inspector
  await page.click('button');
});
```

---

## See Also

- `../README.md` — Testing overview
- `unit.md` — Unit testing
- `integration.md` — Integration testing
- `organization.md` — Test organization
