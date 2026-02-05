# Integration Testing

Patterns for testing how multiple modules work together.

---

## What is Integration Testing?

Integration tests verify that components work correctly together:

- API endpoints with database
- Services with external dependencies
- Multiple modules in a workflow

**Style:** AAA (Arrange-Act-Assert) — Same as unit tests.

---

## API Testing

### Basic Endpoint Test

```javascript
import { describe, test, expect, beforeAll, afterAll } from 'vitest';
import request from 'supertest';
import { app } from '../src/app';
import { db } from '../src/db';

describe('Users API', () => {
  beforeAll(async () => {
    await db.migrate();
  });

  afterAll(async () => {
    await db.close();
  });

  test('GET /users returns list of users', async () => {
    // Arrange
    await db.users.create({ name: 'Test User', email: 'test@example.com' });

    // Act
    const response = await request(app).get('/users');

    // Assert
    expect(response.status).toBe(200);
    expect(response.body).toHaveLength(1);
    expect(response.body[0]).toHaveProperty('email', 'test@example.com');
  });

  test('POST /users creates new user', async () => {
    // Arrange
    const userData = { name: 'New User', email: 'new@example.com' };

    // Act
    const response = await request(app)
      .post('/users')
      .send(userData);

    // Assert
    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty('id');
    expect(response.body.email).toBe('new@example.com');
  });

  test('GET /users/:id returns 404 for non-existent user', async () => {
    const response = await request(app).get('/users/nonexistent');
    
    expect(response.status).toBe(404);
    expect(response.body).toHaveProperty('error');
  });
});
```

---

## Database Testing

### Test Database Setup

```javascript
// tests/setup.js
import { db } from '../src/db';

beforeEach(async () => {
  // Reset to clean state before each test
  await db.migrate();
  await db.seed();
});

afterAll(async () => {
  await db.close();
});
```

### In-Memory Database

For faster tests, use in-memory SQLite:

```javascript
// vitest.config.js
export default {
  test: {
    env: {
      DATABASE_URL: ':memory:',
    },
  },
};
```

### Test Isolation

Each test should be independent:

```javascript
describe('OrderService', () => {
  beforeEach(async () => {
    // Clean slate for each test
    await db.orders.deleteAll();
    await db.users.deleteAll();
  });

  test('creates order for user', async () => {
    const user = await db.users.create({ name: 'Test' });
    
    const order = await OrderService.create({
      userId: user.id,
      items: [{ productId: '1', quantity: 2 }],
    });

    expect(order.userId).toBe(user.id);
    expect(order.items).toHaveLength(1);
  });
});
```

---

## Service Layer Testing

Test business logic with real dependencies (but mocked externals).

```javascript
import { OrderService } from '../src/services/order';
import { PaymentGateway } from '../src/services/payment';

// Mock external payment gateway
vi.mock('../src/services/payment');

describe('OrderService', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  test('processes order and charges payment', async () => {
    // Arrange
    const user = await createTestUser();
    const cart = await createTestCart(user.id, [
      { productId: '1', price: 50, quantity: 2 },
    ]);
    
    PaymentGateway.charge.mockResolvedValue({ success: true, transactionId: 'tx_123' });

    // Act
    const order = await OrderService.checkout(cart.id, {
      cardToken: 'tok_visa',
    });

    // Assert
    expect(order.status).toBe('paid');
    expect(order.total).toBe(100);
    expect(PaymentGateway.charge).toHaveBeenCalledWith({
      amount: 100,
      token: 'tok_visa',
    });
  });

  test('rolls back on payment failure', async () => {
    // Arrange
    const cart = await createTestCart(userId, [{ productId: '1', price: 50 }]);
    PaymentGateway.charge.mockRejectedValue(new Error('Card declined'));

    // Act & Assert
    await expect(
      OrderService.checkout(cart.id, { cardToken: 'tok_declined' })
    ).rejects.toThrow('Payment failed');

    // Verify no order was created
    const orders = await db.orders.findByUser(userId);
    expect(orders).toHaveLength(0);
  });
});
```

---

## Testing External APIs

### MSW (Mock Service Worker)

Best for mocking HTTP requests at the network level.

```javascript
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get('https://api.stripe.com/v1/customers/:id', ({ params }) => {
    return HttpResponse.json({
      id: params.id,
      email: 'customer@example.com',
    });
  }),

  http.post('https://api.stripe.com/v1/charges', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({
      id: 'ch_123',
      amount: body.amount,
      status: 'succeeded',
    });
  }),
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('fetches customer from Stripe', async () => {
  const customer = await stripeClient.getCustomer('cus_123');
  
  expect(customer.email).toBe('customer@example.com');
});
```

### Testing API Errors

```javascript
test('handles Stripe API errors', async () => {
  server.use(
    http.post('https://api.stripe.com/v1/charges', () => {
      return HttpResponse.json(
        { error: { message: 'Card declined' } },
        { status: 402 }
      );
    }),
  );

  await expect(
    stripeClient.charge({ amount: 1000 })
  ).rejects.toThrow('Card declined');
});
```

---

## Contract Testing

Verify API contracts between services.

```javascript
describe('User API Contract', () => {
  test('GET /users/:id matches contract', async () => {
    const response = await request(app).get('/users/1');

    // Verify structure matches contract
    expect(response.body).toMatchObject({
      id: expect.any(String),
      email: expect.stringMatching(/@/),
      name: expect.any(String),
      createdAt: expect.stringMatching(/^\d{4}-\d{2}-\d{2}/),
    });

    // Verify no unexpected fields
    const expectedKeys = ['id', 'email', 'name', 'createdAt'];
    expect(Object.keys(response.body).sort()).toEqual(expectedKeys.sort());
  });
});
```

---

## Test Fixtures

### Factories

Create test data consistently:

```javascript
// tests/factories/user.js
let idCounter = 0;

export function createUserData(overrides = {}) {
  idCounter++;
  return {
    email: `user${idCounter}@example.com`,
    name: 'Test User',
    ...overrides,
  };
}

export async function createTestUser(overrides = {}) {
  const data = createUserData(overrides);
  return db.users.create(data);
}
```

### Fixtures

Static test data:

```javascript
// tests/fixtures/users.js
export const validUser = {
  id: 'usr_123',
  email: 'test@example.com',
  name: 'Test User',
};

export const adminUser = {
  ...validUser,
  id: 'usr_admin',
  role: 'admin',
};
```

---

## Cleanup Strategies

### Transaction Rollback

Wrap each test in a transaction that's rolled back:

```javascript
beforeEach(async () => {
  await db.beginTransaction();
});

afterEach(async () => {
  await db.rollbackTransaction();
});
```

### Truncate Tables

Clear tables between tests:

```javascript
afterEach(async () => {
  await db.raw('TRUNCATE users, orders, products CASCADE');
});
```

### Database Per Test

For parallel tests, use separate databases:

```javascript
beforeAll(async () => {
  const testDb = `test_${process.env.VITEST_WORKER_ID}`;
  await createDatabase(testDb);
  await useDatabase(testDb);
});

afterAll(async () => {
  await dropDatabase(testDb);
});
```

---

## Performance Tips

1. **Use in-memory database** for speed
2. **Minimize seed data** — only what's needed
3. **Run in parallel** if tests are isolated
4. **Share expensive setup** across tests in same file

```javascript
// Expensive setup once per file
let server;

beforeAll(async () => {
  server = await startTestServer();
});

afterAll(async () => {
  await server.close();
});
```

---

## See Also

- `unit.md` — Unit testing patterns
- `e2e.md` — End-to-end testing
- `mocking.md` — Mocking strategies
- `organization.md` — Test organization
