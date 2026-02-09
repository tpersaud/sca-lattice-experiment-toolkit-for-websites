# React — Testing

Vitest, React Testing Library, hook testing, component testing, integration testing, and accessibility testing.

→ `cs/reactive/testing-streams.md`

---

## Test Stack

| Tool                             | Purpose                                                    |
| -------------------------------- | ---------------------------------------------------------- |
| **Vitest**                       | Test runner + assertions (replaces Jest for Vite projects) |
| **React Testing Library (RTL)**  | Component rendering + DOM queries                          |
| **@testing-library/user-event**  | Simulate realistic user interactions                       |
| **MSW (Mock Service Worker)**    | Mock API responses at network level                        |
| **vitest-axe**                   | Accessibility testing                                      |
| **@testing-library/react-hooks** | Hook testing (or `renderHook` from RTL)                    |

---

## Vitest Setup

### Installation (Non-Interactive)

All test dependencies install without prompts:

```bash
# Core test stack — fully non-interactive
npm install -D vitest @testing-library/react @testing-library/jest-dom \
  @testing-library/user-event jsdom

# Optional: MSW for API mocking
npm install -D msw

# Optional: Accessibility testing
npm install -D vitest-axe

# Optional: Coverage
npm install -D @vitest/coverage-v8
```

> **Agentic note:** Unlike `npx eslint --init` or `npm create vite`, Vitest and RTL installs are non-interactive. No flags needed. Write the config file directly (below) instead of using any init wizard.

### Configuration

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts'],
    css: true,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      exclude: ['**/*.test.*', '**/*.stories.*', '**/test/**'],
    },
  },
});
```

```typescript
// src/test/setup.ts
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterEach } from 'vitest';

afterEach(() => {
  cleanup();
});
```

---

## Vitest Basics

### Structure (AAA Pattern)

```typescript
describe('formatPrice', () => {
  it('formats cents to dollars', () => {
    // Arrange
    const cents = 1999;

    // Act
    const result = formatPrice(cents);

    // Assert
    expect(result).toBe('$19.99');
  });

  it('handles zero', () => {
    expect(formatPrice(0)).toBe('$0.00');
  });
});
```

### Mocking

```typescript
// Mock a module
vi.mock('./api', () => ({
  fetchUsers: vi.fn(),
}));

// Mock return value
import { fetchUsers } from './api';
const mockFetchUsers = vi.mocked(fetchUsers);
mockFetchUsers.mockResolvedValue([{ id: '1', name: 'Alice' }]);

// Spy on existing function
const spy = vi.spyOn(console, 'error').mockImplementation(() => {});
// ... test ...
expect(spy).toHaveBeenCalledWith('expected error');
spy.mockRestore();

// Mock timers
vi.useFakeTimers();
vi.advanceTimersByTime(1000);
vi.useRealTimers();
```

### Async Testing

```typescript
it('fetches users', async () => {
  const users = await fetchUsers();
  expect(users).toHaveLength(2);
});

it('rejects on error', async () => {
  await expect(fetchBadData()).rejects.toThrow('Not found');
});
```

---

## React Testing Library

### Rendering

```tsx
import { render, screen } from '@testing-library/react';

it('renders user name', () => {
  render(<UserCard name="Alice" email="alice@example.com" />);

  expect(screen.getByText('Alice')).toBeInTheDocument();
  expect(screen.getByText('alice@example.com')).toBeInTheDocument();
});
```

### Queries

| Query      | Use When                | Throws?            |
| ---------- | ----------------------- | ------------------ |
| `getBy*`   | Element exists          | Yes (if not found) |
| `queryBy*` | Element might not exist | No (returns null)  |
| `findBy*`  | Element appears async   | Yes (with timeout) |

| Selector            | Priority    | Example                                   |
| ------------------- | ----------- | ----------------------------------------- |
| `ByRole`            | 1st (best)  | `getByRole('button', { name: 'Submit' })` |
| `ByLabelText`       | 2nd         | `getByLabelText('Email')`                 |
| `ByPlaceholderText` | 3rd         | `getByPlaceholderText('Search...')`       |
| `ByText`            | 4th         | `getByText('Welcome')`                    |
| `ByDisplayValue`    | 5th         | `getByDisplayValue('current value')`      |
| `ByAltText`         | 6th         | `getByAltText('User avatar')`             |
| `ByTitle`           | 7th         | `getByTitle('Close')`                     |
| `ByTestId`          | Last resort | `getByTestId('custom-element')`           |

**Rule:** Prefer queries that reflect how users interact with the UI. `getByRole` and `getByLabelText` are almost always the right choice.

### User Events

```tsx
import userEvent from '@testing-library/user-event';

it('handles form submission', async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();

  render(<LoginForm onSubmit={onSubmit} />);

  await user.type(screen.getByLabelText('Email'), 'alice@example.com');
  await user.type(screen.getByLabelText('Password'), 'password123');
  await user.click(screen.getByRole('button', { name: 'Log In' }));

  expect(onSubmit).toHaveBeenCalledWith({
    email: 'alice@example.com',
    password: 'password123',
  });
});
```

### Async Waiting

```tsx
import { render, screen, waitFor } from '@testing-library/react';

it('loads and displays users', async () => {
  render(<UserList />);

  // Wait for element to appear
  expect(await screen.findByText('Alice')).toBeInTheDocument();

  // Or wait for condition
  await waitFor(() => {
    expect(screen.getByText('Alice')).toBeInTheDocument();
  });

  // Assert element is gone
  await waitFor(() => {
    expect(screen.queryByText('Loading...')).not.toBeInTheDocument();
  });
});
```

### within (Scoped Queries)

```tsx
it('renders correct items in each section', () => {
  render(<Dashboard />);

  const sidebar = within(screen.getByRole('navigation'));
  expect(sidebar.getByText('Home')).toBeInTheDocument();

  const main = within(screen.getByRole('main'));
  expect(main.getByText('Welcome')).toBeInTheDocument();
});
```

---

## Component Testing

### Props and Rendering

```tsx
it('renders with required props', () => {
  render(<UserCard name="Alice" email="alice@example.com" />);
  expect(screen.getByText('Alice')).toBeInTheDocument();
});

it('renders optional avatar', () => {
  render(<UserCard name="Alice" email="a@b.com" avatar="/alice.jpg" />);
  expect(screen.getByAltText('Alice')).toHaveAttribute('src', '/alice.jpg');
});

it('handles missing optional props', () => {
  render(<UserCard name="Alice" email="a@b.com" />);
  expect(screen.queryByRole('img')).not.toBeInTheDocument();
});
```

### Interactions

```tsx
it('toggles expanded state', async () => {
  const user = userEvent.setup();
  render(<UserCard name="Alice" email="alice@example.com" />);

  // Initially collapsed
  expect(screen.queryByText('alice@example.com')).not.toBeInTheDocument();

  // Click to expand
  await user.click(screen.getByRole('button', { name: 'More' }));
  expect(screen.getByText('alice@example.com')).toBeInTheDocument();

  // Click to collapse
  await user.click(screen.getByRole('button', { name: 'Less' }));
  expect(screen.queryByText('alice@example.com')).not.toBeInTheDocument();
});
```

### Conditional Rendering

```tsx
it('shows login when not authenticated', () => {
  render(<Header user={null} />);
  expect(screen.getByRole('link', { name: 'Log In' })).toBeInTheDocument();
  expect(screen.queryByText('Log Out')).not.toBeInTheDocument();
});

it('shows user menu when authenticated', () => {
  render(<Header user={{ name: 'Alice' }} />);
  expect(screen.getByText('Alice')).toBeInTheDocument();
  expect(screen.getByRole('button', { name: 'Log Out' })).toBeInTheDocument();
});
```

### Lists

```tsx
it('renders all items', () => {
  const items = [
    { id: '1', name: 'Item A' },
    { id: '2', name: 'Item B' },
    { id: '3', name: 'Item C' },
  ];
  render(<ItemList items={items} />);
  expect(screen.getAllByRole('listitem')).toHaveLength(3);
});

it('renders empty state', () => {
  render(<ItemList items={[]} />);
  expect(screen.getByText('No items found')).toBeInTheDocument();
});
```

---

## Hook Testing

### renderHook

```tsx
import { renderHook, act } from '@testing-library/react';

it('increments counter', () => {
  const { result } = renderHook(() => useCounter());

  expect(result.current.count).toBe(0);

  act(() => {
    result.current.increment();
  });

  expect(result.current.count).toBe(1);
});
```

### Custom Hook with Dependencies

```tsx
it('debounces value', async () => {
  vi.useFakeTimers();

  const { result, rerender } = renderHook(
    ({ value }) => useDebounce(value, 300),
    { initialProps: { value: 'hello' } },
  );

  expect(result.current).toBe('hello');

  rerender({ value: 'hello world' });
  expect(result.current).toBe('hello'); // Not yet debounced

  act(() => {
    vi.advanceTimersByTime(300);
  });
  expect(result.current).toBe('hello world'); // Now debounced

  vi.useRealTimers();
});
```

### Hook with Context

```tsx
function wrapper({ children }: { children: React.ReactNode }) {
  return (
    <AuthProvider>
      <QueryClientProvider client={new QueryClient()}>
        {children}
      </QueryClientProvider>
    </AuthProvider>
  );
}

it('returns current user', () => {
  const { result } = renderHook(() => useAuth(), { wrapper });
  expect(result.current.user).toBeNull();
});
```

---

## State Testing

### Context

```tsx
it('provides and consumes theme', async () => {
  const user = userEvent.setup();

  function TestComponent() {
    const { theme, toggleTheme } = useTheme();
    return (
      <>
        <span data-testid="theme">{theme}</span>
        <button onClick={toggleTheme}>Toggle</button>
      </>
    );
  }

  render(
    <ThemeProvider>
      <TestComponent />
    </ThemeProvider>,
  );

  expect(screen.getByTestId('theme')).toHaveTextContent('light');
  await user.click(screen.getByRole('button', { name: 'Toggle' }));
  expect(screen.getByTestId('theme')).toHaveTextContent('dark');
});
```

### Redux Store

```tsx
import { configureStore } from '@reduxjs/toolkit';
import { Provider } from 'react-redux';

function renderWithStore(
  ui: React.ReactElement,
  {
    preloadedState,
    store = configureStore({ reducer: rootReducer, preloadedState }),
  } = {},
) {
  return render(ui, {
    wrapper: ({ children }) => <Provider store={store}>{children}</Provider>,
  });
}

it('displays users from store', () => {
  renderWithStore(<UserList />, {
    preloadedState: {
      users: { items: [{ id: '1', name: 'Alice' }], loading: false },
    },
  });

  expect(screen.getByText('Alice')).toBeInTheDocument();
});
```

---

## Data Fetching Testing (MSW)

### Setup

```typescript
// src/test/mocks/handlers.ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([
      { id: '1', name: 'Alice' },
      { id: '2', name: 'Bob' },
    ]);
  }),

  http.post('/api/users', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: '3', ...body }, { status: 201 });
  }),

  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ id: params.id, name: 'Alice' });
  }),
];

// src/test/mocks/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);

// src/test/setup.ts
import { server } from './mocks/server';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Testing API Integration

```tsx
it('loads and displays users', async () => {
  render(
    <QueryClientProvider client={new QueryClient()}>
      <UserList />
    </QueryClientProvider>,
  );

  expect(screen.getByText('Loading...')).toBeInTheDocument();
  expect(await screen.findByText('Alice')).toBeInTheDocument();
  expect(screen.getByText('Bob')).toBeInTheDocument();
});
```

### Override Handlers Per Test

```tsx
it('handles API error', async () => {
  server.use(
    http.get('/api/users', () => {
      return new HttpResponse(null, { status: 500 });
    }),
  );

  render(
    <QueryClientProvider
      client={
        new QueryClient({ defaultOptions: { queries: { retry: false } } })
      }
    >
      <UserList />
    </QueryClientProvider>,
  );

  expect(await screen.findByText(/error/i)).toBeInTheDocument();
});
```

---

## Router Testing

```tsx
import { MemoryRouter } from 'react-router-dom';

it('navigates to user detail', async () => {
  const user = userEvent.setup();

  render(
    <MemoryRouter initialEntries={['/users']}>
      <Routes>
        <Route path="/users" element={<UserList />} />
        <Route path="/users/:id" element={<UserDetail />} />
      </Routes>
    </MemoryRouter>,
  );

  await user.click(screen.getByText('Alice'));
  expect(await screen.findByText('User Detail: Alice')).toBeInTheDocument();
});

it('redirects unauthenticated users', () => {
  render(
    <MemoryRouter initialEntries={['/dashboard']}>
      <AuthProvider initialUser={null}>
        <Routes>
          <Route path="/login" element={<div>Login Page</div>} />
          <Route element={<AuthGuard />}>
            <Route path="/dashboard" element={<Dashboard />} />
          </Route>
        </Routes>
      </AuthProvider>
    </MemoryRouter>,
  );

  expect(screen.getByText('Login Page')).toBeInTheDocument();
});
```

---

## Snapshot Testing

### When to Use

- Component output that should not change unexpectedly
- **NOT** for rapidly evolving components
- **NOT** as a substitute for behavioral tests

```tsx
it('matches snapshot', () => {
  const { container } = render(<Icon name="check" size={24} />);
  expect(container).toMatchSnapshot();
});

// Inline snapshot (preferred — visible in test file)
it('renders correctly', () => {
  const { container } = render(<Badge variant="success">Active</Badge>);
  expect(container).toMatchInlineSnapshot(`
    <div>
      <span class="badge badge--success">Active</span>
    </div>
  `);
});
```

### When to Avoid Snapshots

- Large component trees (snapshot diffs are unreadable)
- Components with dynamic content (dates, random IDs)
- Components under active development (constant snapshot updates)

---

## Accessibility Testing

### vitest-axe

```tsx
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

it('has no accessibility violations', async () => {
  const { container } = render(<LoginForm />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### Manual A11y Checks in Tests

```tsx
it('form inputs have labels', () => {
  render(<LoginForm />);

  // getByLabelText proves label association
  expect(screen.getByLabelText('Email')).toBeInTheDocument();
  expect(screen.getByLabelText('Password')).toBeInTheDocument();
});

it('button is keyboard accessible', async () => {
  const user = userEvent.setup();
  const onClick = vi.fn();

  render(<CustomButton onClick={onClick}>Click</CustomButton>);

  await user.tab(); // Focus the button
  await user.keyboard('{Enter}');

  expect(onClick).toHaveBeenCalled();
});
```

---

## Test Organization

```
src/features/users/
├── UserCard.tsx
├── UserCard.test.tsx          ← Component tests
├── useUsers.ts
├── useUsers.test.ts           ← Hook tests
├── usersApi.ts
└── __tests__/
    └── users.integration.test.tsx  ← Integration tests (optional)
```

### Coverage Targets

| Stage | Unit        | Integration   | E2E           |
| ----- | ----------- | ------------- | ------------- |
| MVP   | Smoke tests | Critical path | —             |
| Alpha | 70%+        | All paths     | —             |
| Beta  | 80%+        | All paths     | User journeys |
| Prod  | 85%+        | All paths     | Full suite    |

---

## Checklist

- [ ] Vitest + RTL configured with jsdom
- [ ] MSW for API mocking (not manual mocks)
- [ ] Tests query by role/label (not test IDs)
- [ ] User events via `userEvent.setup()` (not `fireEvent`)
- [ ] Async operations use `findBy*` or `waitFor`
- [ ] Hooks tested with `renderHook`
- [ ] Accessibility tested with vitest-axe
- [ ] Coverage targets met for current stage
- [ ] No snapshot tests on large/dynamic components

---

## See Also

- `hooks.md` — Hook testing patterns
- `data-fetching.md` — MSW + TanStack Query testing
- `routing.md` — Router testing with MemoryRouter
- `redux.md` — Redux store testing
- `debugging.md` — Test-driven debugging
- `../../general/testing/unit.md` — AAA pattern, test principles
- `../../cs/reactive/testing-streams.md` — Testing async flows
