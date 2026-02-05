# Strategy Pattern

Define a family of algorithms, encapsulate each one, and make them interchangeable.

---

## Intent

Let the algorithm vary independently from clients that use it by encapsulating each algorithm in a separate class.

## When to Use

- Multiple algorithms for the same task
- Algorithm selection at runtime
- Avoid conditional statements for algorithm selection
- Algorithm needs to be swapped without changing client

---

## Structure

```
┌─────────────────┐
│     Context     │
├─────────────────┤
│ - strategy      │
│ + setStrategy() │
│ + execute()     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Strategy     │
├─────────────────┤
│ + algorithm()   │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌────────┐
│ StratA │ │ StratB │
└────────┘ └────────┘
```

---

## Implementation

### Validation Strategy

```typescript
interface ValidationStrategy {
  validate(value: string): { valid: boolean; error?: string };
}

class RequiredValidator implements ValidationStrategy {
  validate(value: string) {
    return value.trim().length > 0
      ? { valid: true }
      : { valid: false, error: 'Field is required' };
  }
}

class EmailValidator implements ValidationStrategy {
  validate(value: string) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(value)
      ? { valid: true }
      : { valid: false, error: 'Invalid email address' };
  }
}

class MinLengthValidator implements ValidationStrategy {
  constructor(private minLength: number) {}

  validate(value: string) {
    return value.length >= this.minLength
      ? { valid: true }
      : { valid: false, error: `Minimum ${this.minLength} characters` };
  }
}

class PasswordValidator implements ValidationStrategy {
  validate(value: string) {
    const hasUpper = /[A-Z]/.test(value);
    const hasLower = /[a-z]/.test(value);
    const hasNumber = /\d/.test(value);
    const hasSpecial = /[!@#$%^&*]/.test(value);

    if (value.length < 8) {
      return { valid: false, error: 'Password must be at least 8 characters' };
    }
    if (!hasUpper || !hasLower) {
      return { valid: false, error: 'Password must have upper and lower case' };
    }
    if (!hasNumber) {
      return { valid: false, error: 'Password must have a number' };
    }
    if (!hasSpecial) {
      return { valid: false, error: 'Password must have a special character' };
    }
    return { valid: true };
  }
}

// Context
class FormField {
  private validators: ValidationStrategy[] = [];

  addValidator(validator: ValidationStrategy): this {
    this.validators.push(validator);
    return this;
  }

  validate(value: string): { valid: boolean; errors: string[] } {
    const errors: string[] = [];
    
    for (const validator of this.validators) {
      const result = validator.validate(value);
      if (!result.valid && result.error) {
        errors.push(result.error);
      }
    }

    return { valid: errors.length === 0, errors };
  }
}

// Usage
const emailField = new FormField()
  .addValidator(new RequiredValidator())
  .addValidator(new EmailValidator());

const passwordField = new FormField()
  .addValidator(new RequiredValidator())
  .addValidator(new MinLengthValidator(8))
  .addValidator(new PasswordValidator());

console.log(emailField.validate('')); // { valid: false, errors: ['Field is required'] }
console.log(emailField.validate('invalid')); // { valid: false, errors: ['Invalid email'] }
console.log(emailField.validate('test@example.com')); // { valid: true, errors: [] }
```

### Sorting Strategy

```typescript
interface SortStrategy<T> {
  sort(items: T[]): T[];
}

class AlphabeticalSort implements SortStrategy<string> {
  sort(items: string[]): string[] {
    return [...items].sort((a, b) => a.localeCompare(b));
  }
}

class NumericSort implements SortStrategy<number> {
  sort(items: number[]): number[] {
    return [...items].sort((a, b) => a - b);
  }
}

class DateSort implements SortStrategy<Date> {
  sort(items: Date[]): Date[] {
    return [...items].sort((a, b) => a.getTime() - b.getTime());
  }
}

// Generic object sorting
interface SortableByField<T> {
  field: keyof T;
  direction: 'asc' | 'desc';
}

class FieldSort<T> implements SortStrategy<T> {
  constructor(private config: SortableByField<T>) {}

  sort(items: T[]): T[] {
    const { field, direction } = this.config;
    const multiplier = direction === 'asc' ? 1 : -1;

    return [...items].sort((a, b) => {
      if (a[field] < b[field]) return -1 * multiplier;
      if (a[field] > b[field]) return 1 * multiplier;
      return 0;
    });
  }
}

// Usage
interface User {
  name: string;
  age: number;
  createdAt: Date;
}

const users: User[] = [/* ... */];

const byName = new FieldSort<User>({ field: 'name', direction: 'asc' });
const byAge = new FieldSort<User>({ field: 'age', direction: 'desc' });

console.log(byName.sort(users));
console.log(byAge.sort(users));
```

### Payment Strategy

```typescript
interface PaymentStrategy {
  pay(amount: number): Promise<PaymentResult>;
  getName(): string;
}

class CreditCardPayment implements PaymentStrategy {
  constructor(private cardNumber: string, private cvv: string) {}

  async pay(amount: number): Promise<PaymentResult> {
    // Process credit card payment
    return { success: true, transactionId: 'cc_123' };
  }

  getName(): string {
    return `Credit Card ending in ${this.cardNumber.slice(-4)}`;
  }
}

class PayPalPayment implements PaymentStrategy {
  constructor(private email: string) {}

  async pay(amount: number): Promise<PaymentResult> {
    // Process PayPal payment
    return { success: true, transactionId: 'pp_456' };
  }

  getName(): string {
    return `PayPal (${this.email})`;
  }
}

class CryptoPayment implements PaymentStrategy {
  constructor(private walletAddress: string, private currency: string) {}

  async pay(amount: number): Promise<PaymentResult> {
    // Process crypto payment
    return { success: true, transactionId: 'crypto_789' };
  }

  getName(): string {
    return `${this.currency} Wallet`;
  }
}

// Context
class Checkout {
  private paymentStrategy: PaymentStrategy | null = null;

  setPaymentMethod(strategy: PaymentStrategy): void {
    this.paymentStrategy = strategy;
  }

  async processPayment(amount: number): Promise<PaymentResult> {
    if (!this.paymentStrategy) {
      throw new Error('No payment method selected');
    }
    return this.paymentStrategy.pay(amount);
  }
}

// Usage
const checkout = new Checkout();
checkout.setPaymentMethod(new CreditCardPayment('4111111111111111', '123'));
await checkout.processPayment(99.99);
```

### Compression Strategy

```typescript
interface CompressionStrategy {
  compress(data: Buffer): Promise<Buffer>;
  decompress(data: Buffer): Promise<Buffer>;
  getExtension(): string;
}

class GzipCompression implements CompressionStrategy {
  async compress(data: Buffer): Promise<Buffer> {
    return zlib.gzipSync(data);
  }

  async decompress(data: Buffer): Promise<Buffer> {
    return zlib.gunzipSync(data);
  }

  getExtension(): string {
    return '.gz';
  }
}

class BrotliCompression implements CompressionStrategy {
  async compress(data: Buffer): Promise<Buffer> {
    return zlib.brotliCompressSync(data);
  }

  async decompress(data: Buffer): Promise<Buffer> {
    return zlib.brotliDecompressSync(data);
  }

  getExtension(): string {
    return '.br';
  }
}

// Context
class FileCompressor {
  constructor(private strategy: CompressionStrategy) {}

  setStrategy(strategy: CompressionStrategy): void {
    this.strategy = strategy;
  }

  async compressFile(inputPath: string): Promise<string> {
    const data = await fs.readFile(inputPath);
    const compressed = await this.strategy.compress(data);
    const outputPath = inputPath + this.strategy.getExtension();
    await fs.writeFile(outputPath, compressed);
    return outputPath;
  }
}
```

### Function-Based Strategy

```typescript
// Strategies as functions (simpler for simple cases)
type Formatter = (value: number) => string;

const formatters: Record<string, Formatter> = {
  currency: (v) => `$${v.toFixed(2)}`,
  percent: (v) => `${(v * 100).toFixed(1)}%`,
  compact: (v) => v >= 1000 ? `${(v / 1000).toFixed(1)}k` : String(v),
  scientific: (v) => v.toExponential(2),
};

function format(value: number, type: keyof typeof formatters): string {
  return formatters[type](value);
}

// Usage
console.log(format(1234.56, 'currency')); // $1234.56
console.log(format(0.15, 'percent'));     // 15.0%
console.log(format(5000, 'compact'));     // 5.0k
```

---

## Trade-offs

### Pros

- **Open/Closed** — Add strategies without changing context
- **Testability** — Test strategies independently
- **Flexibility** — Swap at runtime
- **Single Responsibility** — Each strategy does one thing

### Cons

- **Overhead** — Extra classes/objects
- **Client Awareness** — Client must know strategies exist
- **Communication** — Strategies may need shared state

---

## Strategy vs Other Patterns

| Pattern | Purpose |
|---------|---------|
| Strategy | Swap algorithms |
| State | Behavior based on internal state |
| Command | Encapsulate operations |
| Template Method | Fixed structure, variable steps |

---

## See Also

- `state.md` — State-driven behavior changes
- `command.md` — Encapsulate operations
- `../structural/decorator.md` — Add behavior dynamically
