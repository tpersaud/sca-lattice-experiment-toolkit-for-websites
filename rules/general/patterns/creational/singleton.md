# Singleton Pattern

Ensure a class has only one instance and provide global access to it.

---

## Intent

Restrict instantiation of a class to a single instance and provide a global point of access.

## When to Use

- Exactly one instance needed (config, logging, caches)
- Controlled access to shared resource
- Lazy initialization of expensive resource

## When NOT to Use

- Makes testing difficult (hidden dependencies)
- Violates single responsibility
- Often a sign of poor design
- Consider dependency injection instead

---

## Structure

```
┌─────────────────────────────┐
│         Singleton           │
├─────────────────────────────┤
│ - instance: Singleton       │
├─────────────────────────────┤
│ - constructor()             │
│ + getInstance(): Singleton  │
│ + operation()               │
└─────────────────────────────┘
```

---

## Implementation

### Class-Based Singleton

```typescript
class AppConfig {
  private static instance: AppConfig;
  
  private constructor(
    public readonly apiUrl: string,
    public readonly environment: 'development' | 'production',
    public readonly features: Set<string>
  ) {}

  static getInstance(): AppConfig {
    if (!AppConfig.instance) {
      AppConfig.instance = new AppConfig(
        process.env.API_URL || 'http://localhost:3000',
        (process.env.NODE_ENV as 'development' | 'production') || 'development',
        new Set(process.env.FEATURES?.split(',') || [])
      );
    }
    return AppConfig.instance;
  }

  isFeatureEnabled(feature: string): boolean {
    return this.features.has(feature);
  }
}

// Usage
const config = AppConfig.getInstance();
console.log(config.apiUrl);
```

### Module Singleton (Preferred in JS/TS)

```typescript
// config.ts - Module itself is the singleton
const config = {
  apiUrl: process.env.API_URL || 'http://localhost:3000',
  environment: process.env.NODE_ENV || 'development',
  features: new Set(process.env.FEATURES?.split(',') || []),
  
  isFeatureEnabled(feature: string): boolean {
    return this.features.has(feature);
  },
} as const;

export default config;

// Usage - same instance everywhere
import config from './config';
console.log(config.apiUrl);
```

### Lazy Singleton with Closure

```typescript
function createLogger() {
  let instance: Logger | null = null;

  interface Logger {
    log(level: string, message: string): void;
    info(message: string): void;
    error(message: string): void;
  }

  return function getLogger(): Logger {
    if (!instance) {
      instance = {
        log(level: string, message: string) {
          console.log(`[${level.toUpperCase()}] ${new Date().toISOString()} - ${message}`);
        },
        info(message: string) {
          this.log('info', message);
        },
        error(message: string) {
          this.log('error', message);
        },
      };
    }
    return instance;
  };
}

export const getLogger = createLogger();

// Usage
const logger = getLogger();
logger.info('Application started');
```

### Connection Pool Singleton

```typescript
class ConnectionPool {
  private static instance: ConnectionPool;
  private connections: Connection[] = [];
  private maxConnections = 10;

  private constructor() {}

  static getInstance(): ConnectionPool {
    if (!ConnectionPool.instance) {
      ConnectionPool.instance = new ConnectionPool();
    }
    return ConnectionPool.instance;
  }

  async getConnection(): Promise<Connection> {
    // Return existing connection or create new one
    const available = this.connections.find(c => !c.inUse);
    if (available) {
      available.inUse = true;
      return available;
    }

    if (this.connections.length < this.maxConnections) {
      const connection = await this.createConnection();
      this.connections.push(connection);
      return connection;
    }

    // Wait for available connection
    return this.waitForConnection();
  }

  releaseConnection(connection: Connection): void {
    connection.inUse = false;
  }

  private async createConnection(): Promise<Connection> {
    // Create actual connection
    return { inUse: true, /* ... */ };
  }

  private async waitForConnection(): Promise<Connection> {
    // Wait and retry
    return new Promise((resolve) => {
      const check = setInterval(async () => {
        const conn = this.connections.find(c => !c.inUse);
        if (conn) {
          clearInterval(check);
          conn.inUse = true;
          resolve(conn);
        }
      }, 100);
    });
  }
}

// Usage
const pool = ConnectionPool.getInstance();
const connection = await pool.getConnection();
try {
  // Use connection
} finally {
  pool.releaseConnection(connection);
}
```

### Event Bus Singleton

```typescript
type EventHandler<T = unknown> = (data: T) => void;

class EventBus {
  private static instance: EventBus;
  private handlers = new Map<string, Set<EventHandler>>();

  private constructor() {}

  static getInstance(): EventBus {
    if (!EventBus.instance) {
      EventBus.instance = new EventBus();
    }
    return EventBus.instance;
  }

  on<T>(event: string, handler: EventHandler<T>): () => void {
    if (!this.handlers.has(event)) {
      this.handlers.set(event, new Set());
    }
    this.handlers.get(event)!.add(handler as EventHandler);
    
    // Return unsubscribe function
    return () => this.off(event, handler);
  }

  off<T>(event: string, handler: EventHandler<T>): void {
    this.handlers.get(event)?.delete(handler as EventHandler);
  }

  emit<T>(event: string, data: T): void {
    this.handlers.get(event)?.forEach(handler => handler(data));
  }
}

// Usage
const bus = EventBus.getInstance();
const unsubscribe = bus.on('user:login', (user) => {
  console.log('User logged in:', user);
});

bus.emit('user:login', { id: 1, name: 'John' });
unsubscribe();
```

---

## Testing Singletons

### Problem: Hard to Test

```typescript
// ❌ Hard to test - singleton is hidden dependency
class UserService {
  async getUser(id: string) {
    const config = AppConfig.getInstance(); // Hidden dependency
    return fetch(`${config.apiUrl}/users/${id}`);
  }
}
```

### Solution: Dependency Injection

```typescript
// ✅ Testable - dependency is explicit
class UserService {
  constructor(private config: { apiUrl: string }) {}

  async getUser(id: string) {
    return fetch(`${this.config.apiUrl}/users/${id}`);
  }
}

// Production
const service = new UserService(AppConfig.getInstance());

// Test
const service = new UserService({ apiUrl: 'http://test' });
```

---

## Trade-offs

### Pros

- **Single Instance** — Guaranteed one instance
- **Global Access** — Easy to access from anywhere
- **Lazy Initialization** — Created when first needed
- **Memory** — Only one instance in memory

### Cons

- **Testing** — Hard to mock/stub
- **Hidden Dependencies** — Not explicit in constructor
- **Coupling** — Tight coupling to singleton
- **Concurrency** — Thread safety concerns (less relevant in JS)
- **Code Smell** — Often indicates design issues

---

## Alternatives

| Instead of... | Consider... |
|---------------|-------------|
| Global singleton | Dependency injection |
| Class singleton | Module exports |
| Mutable singleton | Immutable config |

---

## See Also

- `factory.md` — Create instances properly
- `../behavioral/observer.md` — Event-based communication
