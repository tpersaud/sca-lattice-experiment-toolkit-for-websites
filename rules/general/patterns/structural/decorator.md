# Decorator Pattern

Add behavior to objects dynamically without modifying their structure.

---

## Intent

Attach additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing.

## When to Use

- Add behavior without modifying existing code
- Combine behaviors dynamically
- Alternative to class explosion from subclassing
- Cross-cutting concerns (logging, caching, auth)

---

## Structure

```
┌─────────────────┐
│    Component    │
├─────────────────┤
│ + operation()   │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌──────────────┐
│Concrete│ │   Decorator  │
│Component│ ├──────────────┤
└────────┘ │ - component  │
           │ + operation()│
           └──────┬───────┘
                  │
           ┌──────┴──────┐
           ▼             ▼
    ┌──────────┐  ┌──────────┐
    │DecoratorA│  │DecoratorB│
    └──────────┘  └──────────┘
```

---

## Implementation

### Function Decorator

```typescript
// Base function type
type Handler = (request: Request) => Promise<Response>;

// Logging decorator
function withLogging(handler: Handler): Handler {
  return async (request: Request) => {
    console.log(`→ ${request.method} ${request.url}`);
    const start = Date.now();
    
    const response = await handler(request);
    
    console.log(`← ${response.status} (${Date.now() - start}ms)`);
    return response;
  };
}

// Caching decorator
function withCaching(handler: Handler, ttl: number): Handler {
  const cache = new Map<string, { response: Response; expiry: number }>();

  return async (request: Request) => {
    if (request.method !== 'GET') {
      return handler(request);
    }

    const key = request.url;
    const cached = cache.get(key);
    
    if (cached && cached.expiry > Date.now()) {
      return cached.response.clone();
    }

    const response = await handler(request);
    cache.set(key, { response: response.clone(), expiry: Date.now() + ttl });
    
    return response;
  };
}

// Auth decorator
function withAuth(handler: Handler): Handler {
  return async (request: Request) => {
    const token = request.headers.get('Authorization');
    
    if (!token) {
      return new Response('Unauthorized', { status: 401 });
    }

    return handler(request);
  };
}

// Compose decorators
const handler: Handler = async (req) => new Response('OK');
const decoratedHandler = withLogging(withCaching(withAuth(handler), 60000));
```

### Class Decorator (TypeScript)

```typescript
// Method decorator for logging
function Log(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;

  descriptor.value = async function (...args: any[]) {
    console.log(`Calling ${propertyKey} with`, args);
    const result = await original.apply(this, args);
    console.log(`${propertyKey} returned`, result);
    return result;
  };

  return descriptor;
}

// Method decorator for timing
function Timed(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;

  descriptor.value = async function (...args: any[]) {
    const start = Date.now();
    const result = await original.apply(this, args);
    console.log(`${propertyKey} took ${Date.now() - start}ms`);
    return result;
  };

  return descriptor;
}

// Method decorator for memoization
function Memoize(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  const cache = new Map<string, any>();

  descriptor.value = function (...args: any[]) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      return cache.get(key);
    }
    const result = original.apply(this, args);
    cache.set(key, result);
    return result;
  };

  return descriptor;
}

// Usage
class UserService {
  @Log
  @Timed
  async getUser(id: string) {
    // Fetch user
  }

  @Memoize
  calculateExpensiveValue(input: number) {
    // Complex calculation
  }
}
```

### React Higher-Order Component

```typescript
// HOC for authentication
function withAuth<P extends object>(Component: React.ComponentType<P>) {
  return function AuthenticatedComponent(props: P) {
    const { user, loading } = useAuth();

    if (loading) return <Spinner />;
    if (!user) return <Redirect to="/login" />;

    return <Component {...props} />;
  };
}

// HOC for error boundary
function withErrorBoundary<P extends object>(
  Component: React.ComponentType<P>,
  fallback: React.ReactNode
) {
  return class ErrorBoundary extends React.Component<P, { hasError: boolean }> {
    state = { hasError: false };

    static getDerivedStateFromError() {
      return { hasError: true };
    }

    render() {
      if (this.state.hasError) return fallback;
      return <Component {...this.props} />;
    }
  };
}

// HOC for loading state
function withLoading<P extends { loading?: boolean }>(
  Component: React.ComponentType<P>
) {
  return function LoadingComponent(props: P) {
    if (props.loading) return <Spinner />;
    return <Component {...props} />;
  };
}

// Compose HOCs
const EnhancedDashboard = withAuth(
  withErrorBoundary(
    withLoading(Dashboard),
    <ErrorMessage />
  )
);
```

### Service Decorator

```typescript
interface DataService {
  fetch(id: string): Promise<Data>;
  save(data: Data): Promise<void>;
}

// Base implementation
class ApiDataService implements DataService {
  async fetch(id: string) {
    return api.get(`/data/${id}`);
  }

  async save(data: Data) {
    await api.post('/data', data);
  }
}

// Caching decorator
class CachedDataService implements DataService {
  private cache = new Map<string, Data>();

  constructor(private service: DataService) {}

  async fetch(id: string) {
    if (this.cache.has(id)) {
      return this.cache.get(id)!;
    }
    const data = await this.service.fetch(id);
    this.cache.set(id, data);
    return data;
  }

  async save(data: Data) {
    await this.service.save(data);
    this.cache.set(data.id, data);
  }
}

// Retry decorator
class RetryDataService implements DataService {
  constructor(
    private service: DataService,
    private maxRetries = 3
  ) {}

  async fetch(id: string) {
    return this.withRetry(() => this.service.fetch(id));
  }

  async save(data: Data) {
    return this.withRetry(() => this.service.save(data));
  }

  private async withRetry<T>(fn: () => Promise<T>): Promise<T> {
    let lastError: Error;
    for (let i = 0; i < this.maxRetries; i++) {
      try {
        return await fn();
      } catch (error) {
        lastError = error as Error;
        await this.delay(Math.pow(2, i) * 100);
      }
    }
    throw lastError!;
  }

  private delay(ms: number) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

// Compose decorators
const service: DataService = new RetryDataService(
  new CachedDataService(
    new ApiDataService()
  ),
  3
);
```

### Middleware Pattern

```typescript
type Next = () => Promise<void>;
type Middleware = (ctx: Context, next: Next) => Promise<void>;

// Compose middleware (decorators)
function compose(middlewares: Middleware[]): Middleware {
  return async (ctx: Context, next: Next) => {
    let index = -1;

    async function dispatch(i: number): Promise<void> {
      if (i <= index) throw new Error('next() called multiple times');
      index = i;

      const fn = i === middlewares.length ? next : middlewares[i];
      if (!fn) return;

      await fn(ctx, () => dispatch(i + 1));
    }

    await dispatch(0);
  };
}

// Usage
const app = compose([
  // Logging
  async (ctx, next) => {
    console.log('→', ctx.request.url);
    await next();
    console.log('←', ctx.response.status);
  },
  // Timing
  async (ctx, next) => {
    const start = Date.now();
    await next();
    ctx.response.headers.set('X-Response-Time', `${Date.now() - start}ms`);
  },
  // Handler
  async (ctx) => {
    ctx.response.body = 'Hello World';
  },
]);
```

---

## Trade-offs

### Pros

- **Flexibility** — Add/remove behavior at runtime
- **Single Responsibility** — Each decorator does one thing
- **Open/Closed** — Extend without modifying
- **Composable** — Stack multiple decorators

### Cons

- **Complexity** — Many small objects
- **Order Matters** — Decorator order affects behavior
- **Identity** — Decorated object !== original
- **Debugging** — Call stack can be deep

---

## Related Patterns

- **Adapter** — Changes interface
- **Proxy** — Controls access, same interface
- **Composite** — Tree structure
- **Strategy** — Swap algorithms

---

## See Also

- `proxy.md` — Similar structure, different intent
- `adapter.md` — Interface conversion
