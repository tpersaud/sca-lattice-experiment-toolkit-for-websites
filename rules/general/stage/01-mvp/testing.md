# MVP — Testing

Minimum testing requirements for MVP stage.

---

## Philosophy

MVP testing is about **confidence in the happy path**. You need to know the core flow works, not that every edge case is covered.

---

## Required

### Manual Testing

- [ ] Walk through core user flow
- [ ] Verify happy path works end-to-end
- [ ] Check on target device/browser

### Smoke Tests

At minimum, one automated test that proves the app runs:

```javascript
// Basic smoke test
test('app renders without crashing', () => {
  render(<App />);
  expect(screen.getByText(/welcome/i)).toBeInTheDocument();
});
```

### Critical Path Coverage

If there's one flow that MUST work, test it:

```javascript
// If it's an e-commerce MVP
test('user can add item to cart and checkout', async () => {
  // Add to cart
  await user.click(screen.getByText('Add to Cart'));
  expect(screen.getByText('1 item')).toBeInTheDocument();
  
  // Checkout
  await user.click(screen.getByText('Checkout'));
  expect(screen.getByText('Order confirmed')).toBeInTheDocument();
});
```

---

## Not Required (Yet)

These can wait for Alpha/Beta:

- Full unit test coverage
- Integration tests
- E2E test suite
- Performance testing
- Load testing
- Accessibility testing

---

## Quick Checklist

- [ ] Manual testing of happy path documented
- [ ] At least one automated smoke test
- [ ] Critical flow has test coverage
- [ ] Tests run before deployment

---

## MVP Testing Pyramid

```
        /\
       /  \
      / E2E\        ← 0-1 test (optional)
     /------\
    /  INT   \      ← 1-3 tests (critical paths)
   /----------\
  /   UNIT     \    ← 5-10 tests (core logic)
 /--------------\
```

### Unit (5-10 tests)

- Core business logic
- Utility functions
- Data transformations

### Integration (1-3 tests)

- Critical user flows
- API endpoints

### E2E (0-1 test)

- Single happy path (optional for MVP)

---

## What to Test First

1. **Revenue-critical** — If this breaks, you lose money
2. **User-critical** — If this breaks, users can't use the product
3. **Complex logic** — If this has bugs, they're hard to spot

---

## Example: MVP Test Suite

```javascript
// 5 unit tests
describe('calculatePrice', () => {
  test('calculates base price');
  test('applies discount');
  test('handles zero quantity');
});

describe('validateEmail', () => {
  test('accepts valid email');
  test('rejects invalid email');
});

// 1 integration test
describe('checkout flow', () => {
  test('completes purchase successfully');
});

// 1 smoke test
describe('app', () => {
  test('renders without crashing');
});
```

Total: ~7 tests. That's enough for MVP.

---

## See Also

- `../03-beta/testing.md` — Beta testing requirements
- `../../cs/testing/` — Full testing strategies (future)
