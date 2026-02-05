# Unit Testing

Patterns for testing individual functions and modules in isolation.

---

## AAA Pattern

**Arrange-Act-Assert** — The standard structure for unit tests.

```javascript
import { describe, test, expect } from 'vitest';

describe('calculateTotal', () => {
  test('sums item prices with tax', () => {
    // Arrange
    const items = [
      { price: 10 },
      { price: 20 },
    ];
    const taxRate = 0.1;

    // Act
    const total = calculateTotal(items, taxRate);

    // Assert
    expect(total).toBe(33); // 30 + 3 tax
  });
});
```

### Keep It Simple

For simple cases, inline is fine:

```javascript
test('adds two numbers', () => {
  expect(add(2, 3)).toBe(5);
});
```

---

## Testing Pure Functions

Pure functions are easiest to test — same input always gives same output.

```javascript
// Function
function slugify(text) {
  return text
    .toLowerCase()
    .trim()
    .replace(/\s+/g, '-')
    .replace(/[^\w-]/g, '');
}

// Tests
describe('slugify', () => {
  test('converts to lowercase', () => {
    expect(slugify('Hello World')).toBe('hello-world');
  });

  test('trims whitespace', () => {
    expect(slugify('  spaced  ')).toBe('spaced');
  });

  test('replaces spaces with hyphens', () => {
    expect(slugify('hello world')).toBe('hello-world');
  });

  test('removes special characters', () => {
    expect(slugify('hello@world!')).toBe('helloworld');
  });

  test('handles empty string', () => {
    expect(slugify('')).toBe('');
  });
});
```

---

## Edge Cases

Always test boundaries and unusual inputs.

```javascript
describe('divide', () => {
  test('divides two numbers', () => {
    expect(divide(10, 2)).toBe(5);
  });

  test('handles zero dividend', () => {
    expect(divide(0, 5)).toBe(0);
  });

  test('throws on division by zero', () => {
    expect(() => divide(10, 0)).toThrow('Division by zero');
  });

  test('handles negative numbers', () => {
    expect(divide(-10, 2)).toBe(-5);
  });

  test('handles decimals', () => {
    expect(divide(1, 3)).toBeCloseTo(0.333, 2);
  });
});
```

### Common Edge Cases

| Type | Test Cases |
|------|------------|
| Numbers | 0, negative, decimals, MAX_SAFE_INTEGER |
| Strings | empty, whitespace, unicode, very long |
| Arrays | empty, single item, duplicates |
| Objects | empty, missing keys, null values |
| Dates | past, future, edge of month/year |

---

## Testing Classes

```javascript
describe('Cart', () => {
  let cart;

  beforeEach(() => {
    cart = new Cart();
  });

  test('starts empty', () => {
    expect(cart.items).toHaveLength(0);
    expect(cart.total).toBe(0);
  });

  test('adds item', () => {
    cart.addItem({ id: '1', name: 'Widget', price: 10 });
    
    expect(cart.items).toHaveLength(1);
    expect(cart.total).toBe(10);
  });

  test('removes item', () => {
    cart.addItem({ id: '1', price: 10 });
    cart.removeItem('1');
    
    expect(cart.items).toHaveLength(0);
  });

  test('applies discount', () => {
    cart.addItem({ id: '1', price: 100 });
    cart.applyDiscount('SAVE10');
    
    expect(cart.total).toBe(90);
  });
});
```

---

## Testing Async Functions

```javascript
describe('fetchUser', () => {
  test('returns user data', async () => {
    const user = await fetchUser('123');
    
    expect(user).toHaveProperty('id', '123');
    expect(user).toHaveProperty('name');
  });

  test('throws for non-existent user', async () => {
    await expect(fetchUser('invalid')).rejects.toThrow('User not found');
  });
});
```

### Testing Promises

```javascript
// async/await (preferred)
test('resolves with data', async () => {
  const result = await asyncOperation();
  expect(result).toBe('done');
});

// .resolves matcher
test('resolves with data', () => {
  return expect(asyncOperation()).resolves.toBe('done');
});

// .rejects matcher
test('rejects with error', () => {
  return expect(failingOperation()).rejects.toThrow('Error');
});
```

---

## Testing React Components

Use Testing Library — test behavior, not implementation.

```javascript
import { render, screen, fireEvent } from '@testing-library/react';
import { Counter } from './Counter';

describe('Counter', () => {
  test('renders initial count', () => {
    render(<Counter initialCount={5} />);
    
    expect(screen.getByText('Count: 5')).toBeInTheDocument();
  });

  test('increments on button click', () => {
    render(<Counter initialCount={0} />);
    
    fireEvent.click(screen.getByRole('button', { name: /increment/i }));
    
    expect(screen.getByText('Count: 1')).toBeInTheDocument();
  });

  test('calls onChange when count changes', () => {
    const onChange = vi.fn();
    render(<Counter initialCount={0} onChange={onChange} />);
    
    fireEvent.click(screen.getByRole('button', { name: /increment/i }));
    
    expect(onChange).toHaveBeenCalledWith(1);
  });
});
```

### Query Priority

Use queries that reflect user behavior:

1. `getByRole` — Accessible role (button, textbox)
2. `getByLabelText` — Form labels
3. `getByPlaceholderText` — Placeholders
4. `getByText` — Visible text
5. `getByTestId` — Last resort

---

## Testing Vue Components

```javascript
import { mount } from '@vue/test-utils';
import Counter from './Counter.vue';

describe('Counter', () => {
  test('renders initial count', () => {
    const wrapper = mount(Counter, {
      props: { initialCount: 5 },
    });
    
    expect(wrapper.text()).toContain('Count: 5');
  });

  test('increments on button click', async () => {
    const wrapper = mount(Counter, {
      props: { initialCount: 0 },
    });
    
    await wrapper.find('button').trigger('click');
    
    expect(wrapper.text()).toContain('Count: 1');
  });
});
```

---

## Snapshot Testing

Use sparingly — for stable output like serialized data or error messages.

```javascript
test('renders user card', () => {
  const { container } = render(<UserCard user={mockUser} />);
  expect(container).toMatchSnapshot();
});

test('formats error message', () => {
  const error = formatError({ code: 'NOT_FOUND', id: '123' });
  expect(error).toMatchInlineSnapshot(`"Resource 123 not found"`);
});
```

### When to Use Snapshots

✅ **Good for:**
- Serialized data structures
- Error messages
- CLI output
- Small, stable components

❌ **Bad for:**
- Large component trees
- Frequently changing UI
- Dynamic content

---

## Common Assertions

```javascript
// Equality
expect(value).toBe(expected);           // Strict equality
expect(value).toEqual(expected);        // Deep equality
expect(value).toBeCloseTo(0.3, 5);      // Floating point

// Truthiness
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();
expect(value).toBeDefined();

// Numbers
expect(value).toBeGreaterThan(3);
expect(value).toBeLessThanOrEqual(5);

// Strings
expect(value).toMatch(/pattern/);
expect(value).toContain('substring');

// Arrays
expect(array).toContain(item);
expect(array).toHaveLength(3);
expect(array).toEqual(expect.arrayContaining([1, 2]));

// Objects
expect(obj).toHaveProperty('key');
expect(obj).toHaveProperty('key', 'value');
expect(obj).toMatchObject({ key: 'value' });

// Exceptions
expect(() => fn()).toThrow();
expect(() => fn()).toThrow('message');
expect(() => fn()).toThrow(ErrorClass);

// Functions
expect(mockFn).toHaveBeenCalled();
expect(mockFn).toHaveBeenCalledWith(arg1, arg2);
expect(mockFn).toHaveBeenCalledTimes(3);
```

---

## Test Organization

```javascript
describe('UserService', () => {
  // Group related tests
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

### Naming Conventions

```javascript
// Describe what it does
test('formats currency with dollar sign', () => {});

// Or use "should" style
test('should format currency with dollar sign', () => {});

// Be specific about conditions
test('returns empty array when no items match filter', () => {});
```

---

## See Also

- `../README.md` — Testing overview
- `integration.md` — Integration testing
- `mocking.md` — Mocking patterns
- `organization.md` — File structure
