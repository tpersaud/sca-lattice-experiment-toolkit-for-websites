# Middleware / Pipeline Pattern

Chain of handlers that process requests or events sequentially, where each handler can transform, short-circuit, or pass through.

→ `cs/functional/composition.md`, `cs/functional/higher-order-functions.md`

---

## Intent

Decouple cross-cutting concerns (auth, logging, error handling, validation) from core logic by composing a pipeline of handlers that execute in order.

---

## When to Use

- Request/response processing with multiple concerns (auth, logging, rate limiting)
- Data transformation pipelines (ETL, form processing)
- Event processing chains (filter → transform → dispatch)
- Any chain where each step may transform or short-circuit

---

## Structure

```
Request → Handler A → Handler B → Handler C → Response
              │            │            │
              ▼            ▼            ▼
         (transform)  (validate)   (process)
              │            │
              └── short-circuit (e.g., 401 Unauthorized)
```

Each handler:
1. Receives the request/data
2. Optionally transforms it
3. Calls `next()` to pass to the next handler, **or** short-circuits by returning directly

---

## Implementation

### Generic Middleware Chain

```typescript
type Middleware<T> = (context: T, next: () => Promise<void>) => Promise<void>;

function compose<T>(middlewares: Middleware<T>[]): (context: T) => Promise<void> {
  return async (context: T) => {
    let index = -1;

    async function dispatch(i: number): Promise<void> {
      if (i <= index) throw new Error('next() called multiple times');
      index = i;

      if (i >= middlewares.length) return;

      const middleware = middlewares[i];
      await middleware(context, () => dispatch(i + 1));
    }

    await dispatch(0);
  };
}

// Usage
interface RequestContext {
  url: string;
  headers: Record<string, string>;
  body?: unknown;
  response?: unknown;
}

const pipeline = compose<RequestContext>([
  // Logging middleware
  async (ctx, next) => {
    console.log(`→ ${ctx.url}`);
    const start = Date.now();
    await next();
    console.log(`← ${ctx.url} (${Date.now() - start}ms)`);
  },

  // Auth middleware
  async (ctx, next) => {
    if (!ctx.headers['authorization']) {
      ctx.response = { status: 401, message: 'Unauthorized' };
      return; // Short-circuit — don't call next()
    }
    await next();
  },

  // Handler
  async (ctx) => {
    ctx.response = { status: 200, data: 'Hello' };
  },
]);
```

### Simple Pipeline (No Short-Circuit)

```typescript
type Transform<T> = (value: T) => T;

function pipe<T>(...fns: Transform<T>[]): Transform<T> {
  return (value: T) => fns.reduce((acc, fn) => fn(acc), value);
}

// Usage
const processUser = pipe(
  trimWhitespace,
  normalizeEmail,
  validateAge,
  hashPassword,
);

const result = processUser(rawUserInput);
```

→ `cs/functional/composition.md` — `pipe` is left-to-right function composition.

---

## Framework Examples

### Express Middleware (Node.js)

```typescript
// Each middleware calls next() or responds
app.use(cors());                    // CORS headers
app.use(express.json());            // Parse JSON body
app.use(authenticate);              // Check auth token
app.use(rateLimit({ max: 100 }));   // Rate limiting
app.use('/api', apiRouter);         // Route handler

// Custom middleware
function authenticate(req: Request, res: Response, next: NextFunction) {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'No token' }); // Short-circuit

  try {
    req.user = verifyToken(token);
    next(); // Pass to next middleware
  } catch {
    res.status(401).json({ error: 'Invalid token' }); // Short-circuit
  }
}
```

### Angular HTTP Interceptors

```typescript
// Angular 15: Class-based interceptor
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    const authReq = req.clone({
      headers: req.headers.set('Authorization', `Bearer ${this.token}`),
    });
    return next.handle(authReq); // Pass to next interceptor
  }
}

// Angular 16+: Functional interceptor
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const authReq = req.clone({
    headers: req.headers.set('Authorization', `Bearer ${getToken()}`),
  });
  return next(authReq);
};

// Interceptors are registered in order — forms a middleware chain
// Request:  Auth → Logging → Cache → HTTP
// Response: HTTP → Cache → Logging → Auth (reverse)
```

### Redux Middleware

```typescript
// Redux middleware: (store) => (next) => (action) => result
const loggerMiddleware: Middleware = (store) => (next) => (action) => {
  console.log('Dispatching:', action.type);
  const result = next(action); // Pass to next middleware / reducer
  console.log('Next state:', store.getState());
  return result;
};

// Applied in order
const store = configureStore({
  reducer: rootReducer,
  middleware: (getDefault) =>
    getDefault().concat(loggerMiddleware, analyticsMiddleware),
});

// Dispatch flows: logger → analytics → thunk → reducer
```

### RxJS pipe()

```typescript
// RxJS operators form a middleware pipeline for data streams
const result$ = source$.pipe(
  filter(value => value > 0),          // Filter out negatives
  map(value => value * 2),             // Transform
  debounceTime(300),                   // Throttle
  switchMap(value => fetchData(value)), // Async transform (cancels previous)
  catchError(err => of(fallback)),     // Error handling
);
```

---

## Comparison Across Frameworks

| Framework | Middleware Mechanism | Next Function | Short-Circuit |
|-----------|---------------------|---------------|---------------|
| **Express** | `app.use(fn)` | `next()` | `res.send()` without `next()` |
| **Angular** | HTTP Interceptors | `next.handle(req)` | Return Observable directly |
| **Redux** | `Middleware` type | `next(action)` | Don't call `next()` |
| **RxJS** | `pipe(operators)` | Implicit (operator chain) | `EMPTY` / `throwError` |
| **React** | Custom (no built-in) | Manual composition | Return early |

---

## Trade-offs

### Pros
- **Separation of concerns** — each handler has one job
- **Composable** — add/remove handlers without changing others
- **Testable** — test each handler in isolation
- **Reusable** — same middleware across different routes/pipelines

### Cons
- **Execution order matters** — subtle bugs if order is wrong
- **Debugging complexity** — stack traces span multiple handlers
- **Hidden control flow** — short-circuiting can be hard to trace
- **Overhead** — unnecessary for simple linear logic

---

## When NOT to Use

- Simple sequential logic (just call functions)
- Two or fewer steps (overhead not justified)
- Order doesn't matter (use parallel execution instead)
- No cross-cutting concerns to separate

---

## Related Patterns

- **Chain of Responsibility** (GoF) — similar concept, OOP-focused
- **Decorator** — wraps single function; middleware wraps pipeline
- **Strategy** — swaps algorithm; middleware chains algorithms
- **Observer** — notify multiple listeners; middleware is sequential, not broadcast

---

## See Also

- `../../cs/functional/composition.md` — Function composition (pipe/compose)
- `../../cs/functional/higher-order-functions.md` — Functions returning functions
- `../behavioral/strategy.md` — Swappable algorithms
- `../../discipline/web-ui/angular/services.md` — Angular interceptors
- `../../discipline/web-ui/react/redux.md` — Redux middleware
