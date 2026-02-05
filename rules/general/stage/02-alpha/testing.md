# Alpha — Testing

Testing requirements for Alpha stage.

---

## Philosophy

Alpha testing expands coverage to **error paths** and **edge cases**. The happy path should be solid; now harden the rest.

---

## Required (MVP +)

### Everything from MVP

- [ ] Manual testing
- [ ] Smoke tests
- [ ] Critical path tests

### Error Path Testing

- [ ] Invalid input handling
- [ ] API error responses
- [ ] Network failure handling

```javascript
test('shows error when API fails', async () => {
  server.use(
    rest.get('/api/users', (req, res, ctx) => {
      return res(ctx.status(500));
    })
  );
  
  render(<UserList />);
  
  expect(await screen.findByText(/error loading/i)).toBeInTheDocument();
});
```

### Unit Test Coverage

- [ ] Core business logic: 70%+ coverage
- [ ] Utility functions: 90%+ coverage
- [ ] Edge cases covered

### Integration Tests

- [ ] All critical user flows
- [ ] API endpoints tested
- [ ] Database operations verified

---

## Alpha Testing Pyramid

```
        /\
       /  \
      / E2E\        ← 1-3 tests
     /------\
    /  INT   \      ← 5-10 tests
   /----------\
  /   UNIT     \    ← 20-50 tests
 /--------------\
```

---

## Test Types to Add

### Boundary Tests

```javascript
test('handles maximum input length', () => {
  const input = 'a'.repeat(1000);
  expect(() => validate(input)).toThrow('Too long');
});

test('handles empty input', () => {
  expect(() => validate('')).toThrow('Required');
});
```

### Error State Tests

```javascript
test('displays validation errors', async () => {
  render(<LoginForm />);
  
  await user.click(screen.getByRole('button', { name: /login/i }));
  
  expect(screen.getByText(/email is required/i)).toBeInTheDocument();
});
```

### Loading State Tests

```javascript
test('shows loading spinner during fetch', async () => {
  render(<Dashboard />);
  
  expect(screen.getByRole('progressbar')).toBeInTheDocument();
  
  await waitForElementToBeRemoved(() => screen.queryByRole('progressbar'));
});
```

---

## Quick Checklist

- [ ] All MVP testing ✓
- [ ] Error paths tested
- [ ] Boundary conditions covered
- [ ] Core logic 70%+ coverage
- [ ] All API endpoints tested

---

## See Also

- `../01-mvp/testing.md` — MVP testing
- `../03-beta/testing.md` — Beta testing
