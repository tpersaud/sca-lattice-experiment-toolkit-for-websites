# Facade Pattern

Provide a simplified interface to a complex subsystem.

---

## Intent

Define a higher-level interface that makes a subsystem easier to use by hiding complexity.

## When to Use

- Simplify a complex library or framework
- Reduce dependencies on subsystem internals
- Layer your system with entry points
- Provide a unified API for multiple services

---

## Structure

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Facade    │
└──────┬──────┘
       │
   ┌───┼───┐
   ▼   ▼   ▼
┌───┐ ┌───┐ ┌───┐
│ A │ │ B │ │ C │  ← Complex subsystem
└───┘ └───┘ └───┘
```

---

## Implementation

### API Client Facade

```typescript
// Complex subsystems
class AuthService {
  async getToken(credentials: Credentials): Promise<string> { /* ... */ }
  async refreshToken(token: string): Promise<string> { /* ... */ }
  async validateToken(token: string): Promise<boolean> { /* ... */ }
}

class HttpClient {
  async get(url: string, headers: Record<string, string>): Promise<Response> { /* ... */ }
  async post(url: string, body: unknown, headers: Record<string, string>): Promise<Response> { /* ... */ }
}

class ResponseParser {
  parseJSON<T>(response: Response): Promise<T> { /* ... */ }
  parseError(response: Response): Promise<ApiError> { /* ... */ }
}

class RetryPolicy {
  shouldRetry(error: Error, attempt: number): boolean { /* ... */ }
  getDelay(attempt: number): number { /* ... */ }
}

// Facade - simple interface for complex operations
class ApiClient {
  private auth = new AuthService();
  private http = new HttpClient();
  private parser = new ResponseParser();
  private retry = new RetryPolicy();
  private token: string | null = null;

  async login(email: string, password: string): Promise<void> {
    this.token = await this.auth.getToken({ email, password });
  }

  async get<T>(endpoint: string): Promise<T> {
    return this.request('GET', endpoint);
  }

  async post<T>(endpoint: string, data: unknown): Promise<T> {
    return this.request('POST', endpoint, data);
  }

  private async request<T>(
    method: string,
    endpoint: string,
    body?: unknown,
    attempt = 0
  ): Promise<T> {
    try {
      await this.ensureValidToken();
      
      const headers = {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
      };

      const response = method === 'GET'
        ? await this.http.get(endpoint, headers)
        : await this.http.post(endpoint, body, headers);

      if (!response.ok) {
        throw await this.parser.parseError(response);
      }

      return this.parser.parseJSON<T>(response);
    } catch (error) {
      if (this.retry.shouldRetry(error as Error, attempt)) {
        await this.delay(this.retry.getDelay(attempt));
        return this.request(method, endpoint, body, attempt + 1);
      }
      throw error;
    }
  }

  private async ensureValidToken(): Promise<void> {
    if (!this.token || !await this.auth.validateToken(this.token)) {
      this.token = await this.auth.refreshToken(this.token!);
    }
  }

  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

// Usage - simple!
const api = new ApiClient();
await api.login('user@example.com', 'password');
const users = await api.get<User[]>('/users');
```

### E-Commerce Facade

```typescript
// Complex subsystems
class Inventory { checkStock(productId: string): Promise<number> { /* ... */ } }
class Payment { charge(amount: number, card: Card): Promise<PaymentResult> { /* ... */ } }
class Shipping { calculate(address: Address, items: Item[]): Promise<ShippingRate> { /* ... */ } }
class Notification { send(email: string, template: string, data: unknown): Promise<void> { /* ... */ } }
class Analytics { track(event: string, data: unknown): void { /* ... */ } }

// Facade
class OrderFacade {
  constructor(
    private inventory: Inventory,
    private payment: Payment,
    private shipping: Shipping,
    private notification: Notification,
    private analytics: Analytics
  ) {}

  async placeOrder(order: Order): Promise<OrderResult> {
    // 1. Check inventory
    for (const item of order.items) {
      const stock = await this.inventory.checkStock(item.productId);
      if (stock < item.quantity) {
        throw new Error(`Insufficient stock for ${item.productId}`);
      }
    }

    // 2. Calculate shipping
    const shippingRate = await this.shipping.calculate(order.address, order.items);

    // 3. Process payment
    const total = order.subtotal + shippingRate.cost;
    const paymentResult = await this.payment.charge(total, order.card);
    
    if (!paymentResult.success) {
      throw new Error('Payment failed');
    }

    // 4. Send confirmation
    await this.notification.send(order.email, 'order-confirmation', {
      orderId: paymentResult.transactionId,
      items: order.items,
      total,
    });

    // 5. Track analytics
    this.analytics.track('order_placed', {
      orderId: paymentResult.transactionId,
      total,
      items: order.items.length,
    });

    return {
      orderId: paymentResult.transactionId,
      total,
      estimatedDelivery: shippingRate.estimatedDelivery,
    };
  }
}

// Usage
const orderService = new OrderFacade(/* ... */);
const result = await orderService.placeOrder(order);
```

### Media Player Facade

```typescript
// Complex subsystems
class AudioDecoder { decode(file: File): AudioBuffer { /* ... */ } }
class VideoDecoder { decode(file: File): VideoBuffer { /* ... */ } }
class AudioRenderer { play(buffer: AudioBuffer): void { /* ... */ } }
class VideoRenderer { render(buffer: VideoBuffer, canvas: HTMLCanvasElement): void { /* ... */ } }
class SubtitleParser { parse(file: File): Subtitle[] { /* ... */ } }
class SubtitleRenderer { render(subtitle: Subtitle, overlay: HTMLElement): void { /* ... */ } }

// Facade
class MediaPlayer {
  private audioDecoder = new AudioDecoder();
  private videoDecoder = new VideoDecoder();
  private audioRenderer = new AudioRenderer();
  private videoRenderer = new VideoRenderer();
  private subtitleParser = new SubtitleParser();
  private subtitleRenderer = new SubtitleRenderer();

  private currentTime = 0;
  private subtitles: Subtitle[] = [];

  async load(videoFile: File, subtitleFile?: File): Promise<void> {
    const [audioBuffer, videoBuffer] = await Promise.all([
      this.audioDecoder.decode(videoFile),
      this.videoDecoder.decode(videoFile),
    ]);

    if (subtitleFile) {
      this.subtitles = this.subtitleParser.parse(subtitleFile);
    }
  }

  play(canvas: HTMLCanvasElement, overlay: HTMLElement): void {
    // Simplified - handles all complexity internally
  }

  pause(): void { /* ... */ }
  seek(time: number): void { /* ... */ }
  setVolume(level: number): void { /* ... */ }
}

// Usage
const player = new MediaPlayer();
await player.load(videoFile, subtitleFile);
player.play(canvas, overlay);
```

### Database Facade

```typescript
// Complex query building
class Database {
  private connection: Connection;
  private queryBuilder: QueryBuilder;
  private transactionManager: TransactionManager;
  private migrationRunner: MigrationRunner;

  constructor(config: DatabaseConfig) {
    // Initialize complex subsystems
  }

  // Simple CRUD facade
  async findOne<T>(table: string, id: string): Promise<T | null> {
    return this.queryBuilder
      .select('*')
      .from(table)
      .where('id', id)
      .first();
  }

  async findMany<T>(table: string, conditions: Conditions): Promise<T[]> {
    let query = this.queryBuilder.select('*').from(table);
    
    for (const [key, value] of Object.entries(conditions)) {
      query = query.where(key, value);
    }
    
    return query.execute();
  }

  async create<T>(table: string, data: Partial<T>): Promise<T> {
    return this.queryBuilder
      .insert(table)
      .values(data)
      .returning('*')
      .first();
  }

  async update<T>(table: string, id: string, data: Partial<T>): Promise<T> {
    return this.queryBuilder
      .update(table)
      .set(data)
      .where('id', id)
      .returning('*')
      .first();
  }

  async delete(table: string, id: string): Promise<void> {
    await this.queryBuilder
      .delete(table)
      .where('id', id)
      .execute();
  }

  async transaction<T>(fn: (db: Database) => Promise<T>): Promise<T> {
    return this.transactionManager.run(fn);
  }
}

// Usage
const db = new Database(config);
const user = await db.findOne('users', '123');
const newUser = await db.create('users', { name: 'John', email: 'john@example.com' });
```

---

## Trade-offs

### Pros

- **Simplicity** — Easy-to-use interface
- **Decoupling** — Clients don't need subsystem knowledge
- **Flexibility** — Change internals without affecting clients
- **Testing** — Mock facade instead of complex subsystems

### Cons

- **God Object Risk** — Facade can become too large
- **Feature Loss** — May hide useful subsystem features
- **Maintenance** — Another layer to maintain

---

## Related Patterns

- **Adapter** — Converts interface
- **Mediator** — Centralizes communication
- **Singleton** — Facade often single instance

---

## See Also

- `adapter.md` — When you need interface conversion
- `../behavioral/mediator.md` — For complex object interactions
