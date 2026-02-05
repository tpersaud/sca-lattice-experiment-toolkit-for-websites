# Adapter Pattern

Convert an interface into another interface clients expect.

---

## Intent

Allow classes with incompatible interfaces to work together by wrapping one interface around another.

## When to Use

- Integrating legacy code with new systems
- Using third-party libraries with different interfaces
- Creating unified APIs for multiple services
- Bridging incompatible types

---

## Structure

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   Client    │ ────▶│   Target    │◀─────│   Adapter   │
└─────────────┘      └─────────────┘      └──────┬──────┘
                                                 │
                                                 ▼
                                          ┌─────────────┐
                                          │   Adaptee   │
                                          └─────────────┘
```

---

## Implementation

### API Adapter

```typescript
// Legacy API (Adaptee)
interface LegacyUserApi {
  fetchUser(userId: number): Promise<{
    user_id: number;
    first_name: string;
    last_name: string;
    email_address: string;
  }>;
}

// Modern interface (Target)
interface UserService {
  getUser(id: string): Promise<{
    id: string;
    name: string;
    email: string;
  }>;
}

// Adapter
class LegacyUserAdapter implements UserService {
  constructor(private legacyApi: LegacyUserApi) {}

  async getUser(id: string): Promise<{ id: string; name: string; email: string }> {
    const legacyUser = await this.legacyApi.fetchUser(parseInt(id, 10));
    
    return {
      id: String(legacyUser.user_id),
      name: `${legacyUser.first_name} ${legacyUser.last_name}`,
      email: legacyUser.email_address,
    };
  }
}

// Usage
const legacyApi: LegacyUserApi = new LegacyUserService();
const userService: UserService = new LegacyUserAdapter(legacyApi);
const user = await userService.getUser('123');
```

### Storage Adapter

```typescript
// Target interface
interface Storage {
  get(key: string): Promise<string | null>;
  set(key: string, value: string, ttl?: number): Promise<void>;
  delete(key: string): Promise<void>;
}

// Redis adaptee
class RedisClient {
  async GET(key: string): Promise<string | null> { /* ... */ }
  async SET(key: string, value: string): Promise<void> { /* ... */ }
  async SETEX(key: string, seconds: number, value: string): Promise<void> { /* ... */ }
  async DEL(key: string): Promise<void> { /* ... */ }
}

// Redis adapter
class RedisStorageAdapter implements Storage {
  constructor(private redis: RedisClient) {}

  async get(key: string): Promise<string | null> {
    return this.redis.GET(key);
  }

  async set(key: string, value: string, ttl?: number): Promise<void> {
    if (ttl) {
      await this.redis.SETEX(key, ttl, value);
    } else {
      await this.redis.SET(key, value);
    }
  }

  async delete(key: string): Promise<void> {
    await this.redis.DEL(key);
  }
}

// LocalStorage adapter (for browser)
class LocalStorageAdapter implements Storage {
  async get(key: string): Promise<string | null> {
    return localStorage.getItem(key);
  }

  async set(key: string, value: string, ttl?: number): Promise<void> {
    if (ttl) {
      const item = { value, expiry: Date.now() + ttl * 1000 };
      localStorage.setItem(key, JSON.stringify(item));
    } else {
      localStorage.setItem(key, value);
    }
  }

  async delete(key: string): Promise<void> {
    localStorage.removeItem(key);
  }
}

// Usage - swap implementations without changing client code
const storage: Storage = isServer
  ? new RedisStorageAdapter(new RedisClient())
  : new LocalStorageAdapter();
```

### Logger Adapter

```typescript
// Target interface
interface Logger {
  debug(message: string, context?: Record<string, unknown>): void;
  info(message: string, context?: Record<string, unknown>): void;
  warn(message: string, context?: Record<string, unknown>): void;
  error(message: string, context?: Record<string, unknown>): void;
}

// Winston adaptee
import winston from 'winston';

class WinstonAdapter implements Logger {
  private logger: winston.Logger;

  constructor() {
    this.logger = winston.createLogger({
      transports: [new winston.transports.Console()],
    });
  }

  debug(message: string, context?: Record<string, unknown>) {
    this.logger.debug(message, context);
  }

  info(message: string, context?: Record<string, unknown>) {
    this.logger.info(message, context);
  }

  warn(message: string, context?: Record<string, unknown>) {
    this.logger.warn(message, context);
  }

  error(message: string, context?: Record<string, unknown>) {
    this.logger.error(message, context);
  }
}

// Pino adaptee
import pino from 'pino';

class PinoAdapter implements Logger {
  private logger = pino();

  debug(message: string, context?: Record<string, unknown>) {
    this.logger.debug(context, message);
  }

  info(message: string, context?: Record<string, unknown>) {
    this.logger.info(context, message);
  }

  warn(message: string, context?: Record<string, unknown>) {
    this.logger.warn(context, message);
  }

  error(message: string, context?: Record<string, unknown>) {
    this.logger.error(context, message);
  }
}
```

### Payment Gateway Adapter

```typescript
interface PaymentGateway {
  charge(amount: number, currency: string, token: string): Promise<{
    success: boolean;
    transactionId: string;
  }>;
  refund(transactionId: string, amount?: number): Promise<boolean>;
}

// Stripe adapter
class StripeAdapter implements PaymentGateway {
  constructor(private stripe: Stripe) {}

  async charge(amount: number, currency: string, token: string) {
    const charge = await this.stripe.charges.create({
      amount: amount * 100, // Stripe uses cents
      currency,
      source: token,
    });
    
    return {
      success: charge.status === 'succeeded',
      transactionId: charge.id,
    };
  }

  async refund(transactionId: string, amount?: number) {
    const refund = await this.stripe.refunds.create({
      charge: transactionId,
      amount: amount ? amount * 100 : undefined,
    });
    return refund.status === 'succeeded';
  }
}

// PayPal adapter
class PayPalAdapter implements PaymentGateway {
  constructor(private paypal: PayPalClient) {}

  async charge(amount: number, currency: string, token: string) {
    const result = await this.paypal.execute({
      intent: 'CAPTURE',
      purchase_units: [{ amount: { value: amount.toString(), currency_code: currency } }],
      payer: { payment_method: token },
    });
    
    return {
      success: result.status === 'COMPLETED',
      transactionId: result.id,
    };
  }

  async refund(transactionId: string, amount?: number) {
    const result = await this.paypal.refund(transactionId, amount);
    return result.status === 'COMPLETED';
  }
}
```

### Function Adapter

```typescript
// Adapt callback-based API to Promise
function promisify<T>(
  fn: (callback: (err: Error | null, result: T) => void) => void
): () => Promise<T> {
  return () => new Promise((resolve, reject) => {
    fn((err, result) => {
      if (err) reject(err);
      else resolve(result);
    });
  });
}

// Usage
import fs from 'fs';

const readFile = promisify<string>((cb) => fs.readFile('file.txt', 'utf8', cb));
const content = await readFile();
```

---

## Trade-offs

### Pros

- **Decoupling** — Client doesn't depend on adaptee
- **Reusability** — Use existing code with new interfaces
- **Single Responsibility** — Conversion logic isolated
- **Open/Closed** — Add new adapters without changing client

### Cons

- **Complexity** — Extra layer of indirection
- **Overhead** — Data transformation costs
- **Leaky Abstractions** — Some features may not map cleanly

---

## Related Patterns

- **Facade** — Simplifies, doesn't convert
- **Decorator** — Adds behavior, same interface
- **Proxy** — Same interface, controls access

---

## See Also

- `facade.md` — Simplify complex subsystems
- `decorator.md` — Add behavior dynamically
