# Pure Functions

Functions with no side effects and deterministic output.

---

## Definition

A pure function:
1. **Same input → Same output** (deterministic)
2. **No side effects** (no external state changes)

---

## Examples

### Pure Functions

```javascript
// ✅ Pure — same input always gives same output
function add(a, b) {
  return a + b;
}

function double(arr) {
  return arr.map(x => x * 2);
}

function formatName(first, last) {
  return `${first} ${last}`;
}
```

### Impure Functions

```javascript
// ❌ Uses external state
let count = 0;
function increment() {
  return ++count;  // Depends on/modifies external state
}

// ❌ Mutates input
function addItem(arr, item) {
  arr.push(item);  // Modifies argument
  return arr;
}

// ❌ Side effects
function saveUser(user) {
  database.save(user);  // External effect
  return user;
}

// ❌ Non-deterministic
function getTimestamp() {
  return Date.now();  // Different each call
}
```

---

## Making Functions Pure

### Avoid Mutation

```javascript
// ❌ Impure — mutates input
function addItem(arr, item) {
  arr.push(item);
  return arr;
}

// ✅ Pure — returns new array
function addItem(arr, item) {
  return [...arr, item];
}
```

### Avoid External State

```javascript
// ❌ Impure — depends on external config
const config = { taxRate: 0.1 };
function calculateTax(amount) {
  return amount * config.taxRate;
}

// ✅ Pure — all dependencies as parameters
function calculateTax(amount, taxRate) {
  return amount * taxRate;
}
```

### Isolate Side Effects

```javascript
// ❌ Side effects mixed with logic
function processOrder(order) {
  const total = calculateTotal(order);
  database.save(order);  // Side effect!
  sendEmail(order.email);  // Side effect!
  return total;
}

// ✅ Pure logic, side effects at edges
function calculateTotal(order) {  // Pure
  return order.items.reduce((sum, item) => sum + item.price, 0);
}

async function processOrder(order) {  // Orchestration
  const total = calculateTotal(order);
  await database.save({ ...order, total });
  await sendEmail(order.email);
  return total;
}
```

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Testable** | No mocking needed, just input/output |
| **Predictable** | Same input = same output |
| **Cacheable** | Results can be memoized |
| **Parallelizable** | No shared state concerns |
| **Debuggable** | Easy to reason about |

---

## Testing Pure Functions

```javascript
// Pure functions are trivial to test
describe('calculateTax', () => {
  it('calculates 10% tax', () => {
    expect(calculateTax(100, 0.1)).toBe(10);
  });
  
  it('handles zero', () => {
    expect(calculateTax(0, 0.1)).toBe(0);
  });
});

// No mocking, no setup, no teardown!
```

---

## See Also

- `immutability.md` — Avoiding mutation
- `composition.md` — Combining pure functions
