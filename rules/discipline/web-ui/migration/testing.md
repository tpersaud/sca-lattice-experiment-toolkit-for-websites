# Migration Testing

E2E contract testing, parallel test suites, regression strategy, and using automation tests as migration acceptance gates.

→ `general/testing/`, `cs/reactive/testing-streams.md`

---

## Testing Philosophy for Migration

Tests are the **acceptance gate** for migration. A migrated feature is not done until the tests pass against the new implementation. Without tests, migration is guessing.

```
Old System (tested) ──── Migration ────► New System (must pass same tests)
                              │
                      Tests are the bridge
```

---

## Test Strategy by Migration Phase

| Phase                | Test Focus                                 | Tools                      |
| -------------------- | ------------------------------------------ | -------------------------- |
| **Pre-migration**    | Document current behavior via E2E tests    | Playwright, Cypress        |
| **During migration** | Run E2E tests against both implementations | Playwright (same suite)    |
| **Post-migration**   | Verify feature parity, performance         | Playwright + Lighthouse CI |
| **Cleanup**          | Remove dual-system tests, old fixtures     | Standard test maintenance  |

---

## E2E Tests as Acceptance Gate

### Write E2E Tests Before Migrating

If the old system lacks E2E tests, **write them first** against the old system. These tests define "what correct looks like" and become the acceptance criteria for the new system.

```typescript
// tests/e2e/users.spec.ts — framework-agnostic E2E test
import { test, expect } from '@playwright/test';

test.describe('User Management', () => {
  test('should display user list', async ({ page }) => {
    await page.goto('/users');
    await expect(page.getByRole('heading', { name: 'Users' })).toBeVisible();
    await expect(page.getByRole('table')).toBeVisible();
    const rows = page.getByRole('row');
    await expect(rows).toHaveCount(11); // header + 10 users
  });

  test('should create a new user', async ({ page }) => {
    await page.goto('/users/new');
    await page.getByLabel('Name').fill('Alice');
    await page.getByLabel('Email').fill('alice@example.com');
    await page.getByRole('button', { name: 'Save' }).click();
    await expect(page.getByText('User created')).toBeVisible();
  });

  test('should filter users by role', async ({ page }) => {
    await page.goto('/users');
    await page.getByRole('combobox', { name: 'Role' }).selectOption('admin');
    const rows = page.getByRole('row');
    // Verify all visible users have admin role
    for (const row of await rows.all()) {
      if (await row.getByText('admin').isVisible()) continue;
      if (await row.getByText('Name').isVisible()) continue; // header
      throw new Error('Non-admin user visible after filter');
    }
  });
});
```

**Key:** Use accessibility-based selectors (`getByRole`, `getByLabel`, `getByText`) — not CSS selectors that change between frameworks.

### Run Against Both Systems

```typescript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  projects: [
    {
      name: 'angular-legacy',
      use: { baseURL: 'http://localhost:4200' },
    },
    {
      name: 'react-new',
      use: { baseURL: 'http://localhost:5173' },
    },
  ],
});
```

```bash
# Run against old system
npx playwright test --project=angular-legacy

# Run against new system
npx playwright test --project=react-new

# Run against both (CI)
npx playwright test
```

**Both must pass.** Any test that passes against the old system but fails against the new system is a migration bug.

---

## Contract Testing

### API Contract Tests

Ensure both implementations make the same API calls with the same contracts:

```typescript
// tests/contracts/users-api.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Users API Contract', () => {
  test('GET /api/users returns expected shape', async ({ request }) => {
    const response = await request.get('/api/users');
    expect(response.status()).toBe(200);

    const users = await response.json();
    expect(users).toBeInstanceOf(Array);
    expect(users[0]).toMatchObject({
      id: expect.any(String),
      name: expect.any(String),
      email: expect.any(String),
      role: expect.stringMatching(/^(admin|editor|viewer)$/),
    });
  });

  test('POST /api/users creates user', async ({ request }) => {
    const response = await request.post('/api/users', {
      data: { name: 'Test', email: 'test@example.com', role: 'viewer' },
    });
    expect(response.status()).toBe(201);
    const user = await response.json();
    expect(user.name).toBe('Test');
  });
});
```

### Visual Regression (Pixel-Perfect Fidelity)

For Level 1 fidelity (pixel-perfect), use screenshot comparison:

```typescript
// tests/visual/dashboard.spec.ts
test('dashboard matches visual baseline', async ({ page }) => {
  await page.goto('/dashboard');
  await page.waitForLoadState('networkidle');
  await expect(page).toHaveScreenshot('dashboard.png', {
    maxDiffPixelRatio: 0.01, // 1% tolerance
  });
});
```

```bash
# Generate baselines from old system
npx playwright test --project=angular-legacy --update-snapshots

# Compare new system against baselines
npx playwright test --project=react-new
```

---

## Unit Test Strategy

### Don't Port Unit Tests 1:1

Angular and React have fundamentally different testing patterns. Porting Angular `TestBed` tests to React `render()` tests is rewriting, not porting.

**Instead:**

1. **Extract business logic tests** — If using shared libraries (`packages/utils`, `packages/validation`), these tests stay unchanged
2. **Write new component tests** — Use React Testing Library patterns for React components
3. **Verify same behaviors** — Use the old test descriptions as a checklist for what the new tests must cover

### Test Checklist per Migrated Feature

```markdown
## Feature: User Management — Test Migration

### Shared (unchanged)

- [x] User validation tests (packages/validation)
- [x] Price calculation tests (packages/utils)
- [x] API contract types (packages/api-contracts)

### Old (Angular) — behaviors to preserve

- [ ] User list renders 10 users per page → Write RTL test
- [ ] Filter by role updates URL params → Write RTL test
- [ ] Create user form validates email → Write RTL test
- [ ] Delete user shows confirmation → Write RTL test

### New (React) — additional tests

- [ ] useUsers hook returns loading/error/data states
- [ ] UserList component handles empty state
- [ ] Pagination hook manages page state
```

---

## Performance Testing

### Before/After Comparison

| Metric                   | Old System | New System | Acceptable?      |
| ------------------------ | ---------- | ---------- | ---------------- |
| LCP                      | X.Xs       | ≤ X.Xs     | Must not regress |
| INP                      | Xms        | ≤ Xms      | Must not regress |
| CLS                      | X.XX       | ≤ X.XX     | Must not regress |
| Initial bundle (gzipped) | Xkb        | ≤ Xkb      | Must not regress |
| Time to interactive      | X.Xs       | ≤ X.Xs     | Must not regress |

### Automated Performance Gate

```bash
# Lighthouse CI in CI/CD
npx lhci autorun --config=lighthouserc.json
```

```json
// lighthouserc.json
{
  "ci": {
    "assert": {
      "assertions": {
        "categories:performance": ["error", { "minScore": 0.9 }],
        "first-contentful-paint": ["error", { "maxNumericValue": 2000 }],
        "largest-contentful-paint": ["error", { "maxNumericValue": 2500 }]
      }
    }
  }
}
```

---

## Regression Strategy

### During Migration

```
1. E2E suite runs against BOTH systems on every PR
2. If test fails against new system → migration bug → fix before merge
3. If test fails against old system → pre-existing bug → fix or document
4. New features get tests in new system only (no backport)
5. Performance CI gate prevents regression
```

### Migration Progress Dashboard

Track test passage rates to measure migration progress:

| Feature   | E2E Tests | Old System | New System | Status      |
| --------- | --------- | ---------- | ---------- | ----------- |
| Dashboard | 12        | ✅ 12/12   | ✅ 12/12   | Migrated    |
| Users     | 8         | ✅ 8/8     | ⚠️ 6/8     | In progress |
| Reports   | 15        | ✅ 15/15   | ❌ 0/15    | Not started |
| Settings  | 5         | ✅ 5/5     | ❌ 0/5     | Not started |
| **Total** | **40**    | **40/40**  | **18/40**  | **45%**     |

---

## Test Infrastructure

### Shared Test Utilities

```typescript
// tests/helpers/auth.ts — works for both systems
export async function loginAsAdmin(page: Page) {
  await page.goto('/login');
  await page.getByLabel('Email').fill('admin@example.com');
  await page.getByLabel('Password').fill('password');
  await page.getByRole('button', { name: 'Log in' }).click();
  await page.waitForURL('/dashboard');
}

// tests/helpers/api.ts — shared API setup
export async function seedTestData(request: APIRequestContext) {
  await request.post('/api/test/seed', {
    data: { users: 10, orders: 50 },
  });
}
```

### MSW for Component-Level Tests

```typescript
// tests/mocks/handlers.ts — same handlers for Angular and React tests
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([
      { id: '1', name: 'Alice', email: 'alice@example.com', role: 'admin' },
      { id: '2', name: 'Bob', email: 'bob@example.com', role: 'viewer' },
    ]);
  }),
];
```

---

## QA Automation as Shared Contract

Migration is one of the few scenarios where **all roles must formally agree** on what "correct" means before, during, and after the transition. QA automation becomes the shared contract between dev, QA, BA, and business.

### The Problem

Without a shared contract:

- **Dev** thinks migration is done when the code compiles
- **QA** finds behaviors that don't match the old system
- **BA** discovers missing edge cases nobody documented
- **Business** sees a different UI and assumes functionality is broken

### BDD as the Shared Language

Gherkin feature files are readable by all roles. They become the **migration specification** — not just tests.

```gherkin
# tests/features/user-management.feature
Feature: User Management
  As an admin
  I want to manage users
  So that I can control access to the system

  Scenario: Display paginated user list
    Given I am logged in as an admin
    When I navigate to the users page
    Then I should see a list of 10 users
    And I should see pagination controls
    And the total user count should be displayed

  Scenario: Filter users by role
    Given I am logged in as an admin
    And I am on the users page
    When I select "Admin" from the role filter
    Then I should only see users with the "Admin" role
    And the URL should reflect the active filter

  Scenario: Create a new user with validation
    Given I am logged in as an admin
    When I navigate to the create user page
    And I submit the form without filling required fields
    Then I should see validation errors for name and email
    When I fill in a valid name and email
    And I select a role
    And I submit the form
    Then the user should be created
    And I should see a success message
    And the new user should appear in the list
```

### Role Responsibilities

| Role         | Responsibility                                               | Artifact                  |
| ------------ | ------------------------------------------------------------ | ------------------------- |
| **BA**       | Write Gherkin scenarios describing expected behavior         | `.feature` files          |
| **QA**       | Automate scenarios with Playwright step definitions          | Step implementation code  |
| **Dev**      | Ensure both implementations pass the scenarios               | Code changes              |
| **Business** | Review and approve Gherkin scenarios before migration starts | Sign-off on feature files |

### Workflow

```
1. BA writes .feature files describing current system behavior
2. Business reviews and approves scenarios (this IS the spec)
3. QA automates scenarios against OLD system (must pass)
4. Dev migrates feature to new framework
5. QA runs same scenarios against NEW system
6. Both must pass → feature is migrated
7. Business reviews migrated feature (demo)
8. Sign-off → move to next feature
```

### Cucumber + Playwright Integration

```typescript
// tests/steps/user-management.steps.ts
import { Given, When, Then } from '@cucumber/cucumber';
import { expect } from '@playwright/test';

Given('I am logged in as an admin', async function () {
  await this.page.goto('/login');
  await this.page.getByLabel('Email').fill('admin@example.com');
  await this.page.getByLabel('Password').fill('password');
  await this.page.getByRole('button', { name: 'Log in' }).click();
  await this.page.waitForURL('/dashboard');
});

When('I navigate to the users page', async function () {
  await this.page.goto('/users');
});

Then('I should see a list of {int} users', async function (count: number) {
  const rows = this.page.getByRole('row');
  // +1 for header row
  await expect(rows).toHaveCount(count + 1);
});

Then('I should see pagination controls', async function () {
  await expect(
    this.page.getByRole('navigation', { name: /pagination/i }),
  ).toBeVisible();
});
```

### QA Sign-Off per Feature

```markdown
## QA Migration Sign-Off: User Management

### Signed off by: [QA name] | Date: [date]

### Acceptance criteria

- [x] All Gherkin scenarios pass against new system
- [x] No new accessibility violations (axe-core)
- [x] Performance within budget (LCP ≤ 2.5s)
- [x] Cross-browser verified (Chrome, Firefox, Safari)
- [x] Responsive breakpoints verified (mobile, tablet, desktop)

### Behavioral differences accepted

- [ ] (none — or list approved differences)

### Notes

- [any observations, edge cases discovered, etc.]
```

---

## Behavior Testing Across Different UIs

The migration may result in a **completely different UI layout** — different component library, different visual design, different DOM structure — while requiring **identical functional behavior**. This is the core testing challenge.

### The Principle

> **Test what the user does, not what the DOM looks like.**

Two builds. Different UIs. Same behavior. The test layer must abstract over the UI differences.

```
┌─────────────────────────────────────────────────┐
│           Shared Test Specs (Gherkin)            │
│  "When I filter by role, only matching users     │
│   should appear"                                 │
├────────────────────┬────────────────────────────┤
│  Page Objects:     │  Page Objects:              │
│  Angular (old UI)  │  React (new UI)             │
│                    │                             │
│  Material table    │  shadcn/ui DataTable        │
│  mat-select        │  Radix Select              │
│  mat-paginator     │  Custom pagination         │
└────────────────────┴────────────────────────────┘
```

### Page Object Model (POM) — The Abstraction Layer

Define a **behavioral interface** that both UIs implement. Test specs call the interface; POMs provide the selectors.

```typescript
// tests/pages/users.page.ts — behavioral interface
export interface UsersPage {
  goto(): Promise<void>;
  getUserCount(): Promise<number>;
  getUserNames(): Promise<string[]>;
  filterByRole(role: string): Promise<void>;
  clickCreateUser(): Promise<void>;
  getActiveFilters(): Promise<string[]>;
  isLoaded(): Promise<boolean>;
}
```

```typescript
// tests/pages/angular/users.page.ts — Angular implementation
import { Page } from '@playwright/test';
import type { UsersPage } from '../users.page';

export class AngularUsersPage implements UsersPage {
  constructor(private page: Page) {}

  async goto() {
    await this.page.goto('/users');
    await this.page.waitForSelector('app-users-list');
  }

  async getUserCount() {
    // Angular Material table uses mat-row
    return await this.page.locator('mat-row').count();
  }

  async filterByRole(role: string) {
    // Angular Material select
    await this.page.locator('mat-select[formControlName="role"]').click();
    await this.page.locator('mat-option').filter({ hasText: role }).click();
  }

  async getUserNames() {
    return await this.page.locator('mat-cell.name-column').allTextContents();
  }

  async clickCreateUser() {
    await this.page.getByRole('button', { name: 'Add User' }).click();
  }

  async getActiveFilters() {
    return await this.page.locator('mat-chip').allTextContents();
  }

  async isLoaded() {
    return await this.page.locator('app-users-list').isVisible();
  }
}
```

```typescript
// tests/pages/react/users.page.ts — React implementation
import { Page } from '@playwright/test';
import type { UsersPage } from '../users.page';

export class ReactUsersPage implements UsersPage {
  constructor(private page: Page) {}

  async goto() {
    await this.page.goto('/users');
    await this.page.waitForSelector('[data-testid="users-list"]');
  }

  async getUserCount() {
    // React uses standard table rows (shadcn/ui DataTable)
    return await this.page.locator('tbody tr').count();
  }

  async filterByRole(role: string) {
    // Radix Select trigger
    await this.page.getByRole('combobox', { name: 'Role' }).click();
    await this.page.getByRole('option', { name: role }).click();
  }

  async getUserNames() {
    return await this.page.locator('td[data-column="name"]').allTextContents();
  }

  async clickCreateUser() {
    await this.page.getByRole('button', { name: 'Create User' }).click();
  }

  async getActiveFilters() {
    return await this.page
      .locator('[data-testid="active-filter"]')
      .allTextContents();
  }

  async isLoaded() {
    return await this.page.locator('[data-testid="users-list"]').isVisible();
  }
}
```

### Test Spec Uses the Interface

```typescript
// tests/specs/users.spec.ts
import { test, expect } from '@playwright/test';
import type { UsersPage } from '../pages/users.page';
import { AngularUsersPage } from '../pages/angular/users.page';
import { ReactUsersPage } from '../pages/react/users.page';

// Factory — returns the right POM based on project
function getUsersPage(page: Page, projectName: string): UsersPage {
  return projectName === 'angular'
    ? new AngularUsersPage(page)
    : new ReactUsersPage(page);
}

test.describe('User Management', () => {
  let usersPage: UsersPage;

  test.beforeEach(async ({ page }, testInfo) => {
    usersPage = getUsersPage(page, testInfo.project.name);
    await usersPage.goto();
  });

  test('should display users', async () => {
    const count = await usersPage.getUserCount();
    expect(count).toBe(10);
  });

  test('should filter by role', async () => {
    await usersPage.filterByRole('Admin');
    const names = await usersPage.getUserNames();
    expect(names.length).toBeGreaterThan(0);
    // Behavior verified — regardless of whether it's mat-select or Radix Select
  });
});
```

### Selector Strategy by Fidelity Level

| Fidelity                        | Selector Approach                             | POM Needed?            |
| ------------------------------- | --------------------------------------------- | ---------------------- |
| **Pixel-perfect** (Level 1)     | Same selectors (UI is identical)              | Single POM             |
| **Functional parity** (Level 2) | Role-based selectors (`getByRole`) often work | Single POM (try first) |
| **Different UI** (Level 2-3)    | Selectors differ between builds               | **Dual POM required**  |
| **Full redesign** (Level 4)     | Workflows differ — separate test suites       | No shared POM          |

### When Role-Based Selectors Are Enough

If both UIs use semantic HTML and ARIA roles correctly, you may not need dual POMs:

```typescript
// This works for BOTH Angular Material and shadcn/ui
// if both implement accessible role="combobox" for select
await page.getByRole('combobox', { name: 'Role' }).click();
await page.getByRole('option', { name: 'Admin' }).click();
```

**Try role-based selectors first.** Only introduce dual POMs when role-based selectors can't bridge the UI differences (e.g., different component names in `getByRole`, completely different interaction patterns).

### Decision Flow

```
Can you use getByRole / getByLabel / getByText for this interaction?
│
├── Yes (same ARIA roles in both UIs) → Single test, no POM split needed
│
└── No (different DOM structure, different interaction pattern)
    │
    └── Create behavioral interface + dual POM implementations
```

### CI Configuration for Dual-Build Testing

```yaml
# .github/workflows/migration-tests.yml
jobs:
  e2e-angular:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build --workspace=apps/angular-app
      - run: npm run serve --workspace=apps/angular-app &
      - run: npx playwright test --project=angular

  e2e-react:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build --workspace=apps/react-app
      - run: npm run serve --workspace=apps/react-app &
      - run: npx playwright test --project=react

  compare-results:
    needs: [e2e-angular, e2e-react]
    runs-on: ubuntu-latest
    steps:
      - name: Verify parity
        run: |
          # Both jobs must pass — if angular passes but react fails,
          # that's a migration bug
          echo "Both builds passed — behavioral parity confirmed"
```

---

## Checklist

### Pre-Migration

- [ ] E2E tests written for all critical user journeys (against old system)
- [ ] Performance baselines captured (Lighthouse, Core Web Vitals)
- [ ] API contract tests defined
- [ ] Visual baselines captured (if pixel-perfect fidelity)
- [ ] Test infrastructure set up (Playwright, MSW, shared helpers)
- [ ] Gherkin feature files written by BA and approved by business
- [ ] Gherkin scenarios automated and passing against old system
- [ ] Page Object strategy decided (single POM vs dual POM per fidelity level)

### During Migration (per feature)

- [ ] E2E tests pass against new implementation
- [ ] Unit tests written for new React components/hooks
- [ ] Shared library tests still pass
- [ ] Performance within budget
- [ ] Visual regression within tolerance (if applicable)
- [ ] Gherkin scenarios pass against both old and new builds
- [ ] QA sign-off completed for migrated feature
- [ ] Business demo and approval

### Post-Migration

- [ ] All E2E tests pass against new system only
- [ ] Old system project removed from Playwright config
- [ ] Performance baselines updated for new system
- [ ] Test coverage meets target (≥ 80%)
- [ ] CI pipeline simplified (single system)

---

## See Also

- `fidelity.md` — Testing requirements by fidelity level
- `strategies.md` — How testing fits each migration strategy
- `risk-assessment.md` — Testing as risk mitigation
- `parallel-development.md` — Test management during dual development
- `../../general/testing/` — General testing strategy
- `../../cs/reactive/testing-streams.md` — Testing reactive patterns
