# Beta — Testing

Testing requirements for Beta stage.

---

## Philosophy

Beta testing focuses on **user scenarios** and **real-world conditions**. If it can happen in production, test it now.

---

## Required (Alpha +)

### Everything from Alpha

- [ ] All MVP testing
- [ ] Error path testing
- [ ] Unit coverage 70%+
- [ ] Integration tests

### End-to-End Tests

Full user journeys:

```javascript
// Playwright or Cypress
test('complete user journey', async ({ page }) => {
  // Sign up
  await page.goto('/signup');
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'SecurePass123!');
  await page.click('button[type="submit"]');
  
  // Create project
  await page.click('text=New Project');
  await page.fill('[name="name"]', 'My Project');
  await page.click('text=Create');
  
  // Verify
  await expect(page.locator('h1')).toContainText('My Project');
});
```

### Cross-Browser Testing

- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Safari
- [ ] Mobile Chrome

### Performance Testing

```javascript
// Lighthouse CI
test('meets performance budget', async () => {
  const results = await lighthouse(url);
  
  expect(results.performance).toBeGreaterThan(80);
  expect(results.accessibility).toBeGreaterThan(90);
});
```

### Load Testing (Basic)

```bash
# k6 or artillery
k6 run --vus 50 --duration 30s load-test.js
```

---

## Beta Testing Pyramid

```
        /\
       /  \
      / E2E\        ← 5-10 tests (user journeys)
     /------\
    /  INT   \      ← 10-20 tests
   /----------\
  /   UNIT     \    ← 50-100 tests
 /--------------\
```

---

## Coverage Targets

| Type | Target |
|------|--------|
| Unit | 80%+ |
| Integration | All critical paths |
| E2E | Complete user journeys |
| Performance | Meets budget |

---

## Quick Checklist

- [ ] All Alpha testing ✓
- [ ] E2E tests for user journeys
- [ ] Cross-browser testing
- [ ] Mobile testing
- [ ] Performance testing
- [ ] Basic load testing
- [ ] Accessibility testing

---

## See Also

- `../02-alpha/testing.md` — Alpha testing
- `../04-prod/testing.md` — Production testing
