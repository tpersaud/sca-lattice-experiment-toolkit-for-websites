# Testing Strategies

Rules for building confidence through automated testing.

---

## Purpose

This folder contains patterns for testing web applications. Good tests give you confidence to ship quickly without breaking things.

## Files

| File | Purpose |
|------|---------|
| `unit.md` | Unit testing with AAA pattern |
| `integration.md` | API and service testing |
| `e2e.md` | End-to-end testing with BDD style |
| `mocking.md` | Mocks, stubs, spies, MSW |
| `organization.md` | File structure, naming, coverage |

---

## Testing Philosophy

### What Testing Buys You

- **Confidence** — Ship without fear
- **Documentation** — Tests show how code works
- **Refactoring safety** — Change internals without breaking behavior
- **Regression prevention** — Bugs don't come back

### What Testing Costs

- **Time** — Writing and maintaining tests
- **Complexity** — Test infrastructure and tooling
- **False confidence** — Bad tests worse than no tests

**Goal:** Maximize confidence per hour invested.

---

## Test Pyramid

```
        /\
       /  \     E2E Tests (Few)
      /----\    Integration Tests (Some)
     /------\   Unit Tests (Many)
    /--------\
```

| Level | Speed | Scope | Quantity | Style |
|-------|-------|-------|----------|-------|
| Unit | Fast (<10ms) | Single function/module | ~70% | AAA |
| Integration | Medium (<1s) | Multiple modules | ~20% | AAA |
| E2E | Slow (seconds) | Full user flows | ~10% | BDD |

---

## Testing Style by Layer

### Unit & Integration: AAA (Arrange-Act-Assert)

Developer-focused, code-centric. What developers understand.

```javascript
test('applies discount to cart total', () => {
  // Arrange
  const cart = new Cart();
  cart.addItem({ price: 100 });
  
  // Act
  cart.applyDiscount('SAVE10');
  
  // Assert
  expect(cart.total).toBe(90);
});
```

### E2E: BDD (Given-When-Then)

Client-readable, plain English. Can show to stakeholders.

```javascript
describe('User purchases a subscription', () => {
  it('should complete checkout with valid payment', async ({ page }) => {
    // Given a logged-in user with items in cart
    await loginAs('customer@example.com');
    await addToCart('Pro Plan');
    
    // When they complete checkout
    await enterPaymentDetails(validCard);
    await submitOrder();
    
    // Then they see confirmation
    await expect(page.locator('h1')).toContainText('Thank you');
  });
});
```

**Why BDD for E2E?** These tests describe user behavior in plain language. Clients and product owners can read them and verify they match requirements.

---

## TDD vs BDD

| Approach | Focus | Driven By | Best For |
|----------|-------|-----------|----------|
| **TDD** | Implementation | Developer | Algorithms, utilities, APIs |
| **BDD** | Behavior | Requirements | User flows, acceptance criteria |

### TDD Workflow

```
1. Write failing test (Red)
2. Write minimal code to pass (Green)
3. Refactor (Refactor)
4. Repeat
```

### BDD Workflow

```
1. Write user story / acceptance criteria
2. Translate to Given-When-Then scenarios
3. Automate scenarios as E2E tests
4. Implement until tests pass
```

### When to Use Each

**Use TDD when:**
- Building utilities, libraries, APIs
- Logic is complex and edge-case heavy
- You want to drive design through tests

**Use BDD when:**
- Defining acceptance criteria with stakeholders
- E2E tests that clients will review
- Behavior is more important than implementation

---

## Framework Recommendations

| Type | Recommended | Alternative |
|------|-------------|-------------|
| Unit/Integration | **Vitest** | Jest |
| E2E | **Playwright** | Cypress |
| Component | Testing Library | Enzyme (legacy) |
| API | Supertest | Vitest + fetch |
| Visual | Playwright | Percy, Chromatic |

### Why Vitest?

- Fast (Vite-powered)
- ESM native
- Jest-compatible API
- Built-in coverage

### Why Playwright?

- Cross-browser (Chromium, Firefox, WebKit)
- Auto-wait (less flaky)
- Excellent debugging
- Trace viewer

---

## What to Test

### Always Test

- Business logic and calculations
- Edge cases (null, empty, boundaries)
- Error handling paths
- User-facing flows (E2E)
- API contracts

### Consider Testing

- Complex UI interactions
- State management
- Integration points
- Performance-critical paths

### Skip Testing

- Third-party library internals
- Simple getters/setters
- Framework boilerplate
- Implementation details (test behavior)

---

## Key Principles

1. **Test behavior, not implementation** — Tests survive refactors
2. **Fast feedback** — Unit tests < 10ms each
3. **Confidence over coverage** — 80% meaningful > 100% hollow
4. **Isolation** — Tests don't depend on each other
5. **Deterministic** — Same input = same result (no flakes)

---

## Quick Start

### 1. Install Vitest

```bash
npm install -D vitest @vitest/coverage-v8
```

### 2. Add Scripts

```json
{
  "scripts": {
    "test": "vitest",
    "test:coverage": "vitest --coverage"
  }
}
```

### 3. Write First Test

```javascript
// src/utils/format.test.js
import { describe, test, expect } from 'vitest';
import { formatCurrency } from './format';

describe('formatCurrency', () => {
  test('formats positive numbers', () => {
    expect(formatCurrency(1234.56)).toBe('$1,234.56');
  });
});
```

### 4. Run

```bash
npm test
```

---

## See Also

- `unit.md` — Unit testing patterns
- `integration.md` — Integration testing
- `e2e.md` — End-to-end with Playwright
- `mocking.md` — Mocking strategies
- `organization.md` — Test organization
