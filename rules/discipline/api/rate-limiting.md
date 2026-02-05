# Rate Limiting

Protecting APIs from abuse with throttling and quotas.

---

## Why Rate Limit?

- **Prevent abuse** — Stop bad actors
- **Ensure fairness** — Share resources among users
- **Protect infrastructure** — Avoid overload
- **Cost control** — Limit expensive operations

---

## Rate Limiting Strategies

### 1. Fixed Window

Count requests in fixed time intervals.

```
Window: 1 minute
Limit: 100 requests

00:00-00:59 → 100 requests allowed
01:00-01:59 → 100 requests allowed (counter resets)
```

**Pros:** Simple  
**Cons:** Burst at window boundaries

### 2. Sliding Window

Smoother limiting using weighted counts.

```javascript
const slidingWindowLimit = (userId, limit, windowMs) => {
  const now = Date.now();
  const windowStart = now - windowMs;
  
  // Count requests in current window
  const count = requests.filter((r) => 
    r.userId === userId && r.timestamp > windowStart
  ).length;
  
  return count < limit;
};
```

### 3. Token Bucket (Recommended)

Tokens regenerate over time, allowing bursts.

```javascript
class TokenBucket {
  constructor(capacity, refillRate) {
    this.capacity = capacity;
    this.tokens = capacity;
    this.refillRate = refillRate; // tokens per second
    this.lastRefill = Date.now();
  }

  consume(tokens = 1) {
    this.refill();
    
    if (this.tokens >= tokens) {
      this.tokens -= tokens;
      return true;
    }
    return false;
  }

  refill() {
    const now = Date.now();
    const elapsed = (now - this.lastRefill) / 1000;
    this.tokens = Math.min(this.capacity, this.tokens + elapsed * this.refillRate);
    this.lastRefill = now;
  }
}
```

### 4. Leaky Bucket

Process requests at a constant rate.

```javascript
// Requests queue up and process at fixed rate
const leakyBucket = {
  queue: [],
  processRate: 10, // per second
  
  add(request) {
    if (this.queue.length >= 100) {
      return false; // Queue full
    }
    this.queue.push(request);
    return true;
  },
};
```

---

## Implementation

### Express Middleware

```javascript
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
  standardHeaders: true, // Return rate limit info in headers
  legacyHeaders: false,
  message: {
    error: 'Too many requests',
    retryAfter: 900,
  },
});

app.use('/api', limiter);
```

### Redis-Based (Distributed)

```javascript
import { RateLimiterRedis } from 'rate-limiter-flexible';
import Redis from 'ioredis';

const redis = new Redis();

const rateLimiter = new RateLimiterRedis({
  storeClient: redis,
  keyPrefix: 'rl',
  points: 100, // requests
  duration: 60, // per 60 seconds
});

const middleware = async (req, res, next) => {
  try {
    const key = req.user?.id || req.ip;
    await rateLimiter.consume(key);
    next();
  } catch (error) {
    res.status(429).json({
      error: 'Too many requests',
      retryAfter: Math.ceil(error.msBeforeNext / 1000),
    });
  }
};
```

---

## Response Headers

```http
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1704067200
```

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1704067200

{
  "error": "Rate limit exceeded",
  "message": "Too many requests. Please retry after 60 seconds.",
  "retryAfter": 60
}
```

---

## Tiered Limits

Different limits for different users:

| Tier | Requests/min | Burst |
|------|--------------|-------|
| Anonymous | 20 | 5 |
| Free | 100 | 20 |
| Pro | 1000 | 100 |
| Enterprise | 10000 | 1000 |

```javascript
const getLimits = (user) => {
  const tiers = {
    anonymous: { points: 20, duration: 60 },
    free: { points: 100, duration: 60 },
    pro: { points: 1000, duration: 60 },
    enterprise: { points: 10000, duration: 60 },
  };
  
  return tiers[user?.tier || 'anonymous'];
};
```

---

## Endpoint-Specific Limits

```javascript
// Stricter limit for expensive operations
const searchLimiter = rateLimit({
  windowMs: 60 * 1000,
  max: 10,
});

// Normal limit for reads
const readLimiter = rateLimit({
  windowMs: 60 * 1000,
  max: 100,
});

app.get('/api/search', searchLimiter, searchHandler);
app.get('/api/users', readLimiter, usersHandler);
```

---

## Client-Side Handling

### Exponential Backoff

```javascript
async function fetchWithRetry(url, options, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    const response = await fetch(url, options);
    
    if (response.status === 429) {
      const retryAfter = response.headers.get('Retry-After') || Math.pow(2, i);
      await sleep(retryAfter * 1000);
      continue;
    }
    
    return response;
  }
  
  throw new Error('Max retries exceeded');
}
```

### Queue Requests

```javascript
class RequestQueue {
  constructor(requestsPerSecond) {
    this.queue = [];
    this.interval = 1000 / requestsPerSecond;
    this.processing = false;
  }

  async add(fn) {
    return new Promise((resolve, reject) => {
      this.queue.push({ fn, resolve, reject });
      this.process();
    });
  }

  async process() {
    if (this.processing || this.queue.length === 0) return;
    
    this.processing = true;
    const { fn, resolve, reject } = this.queue.shift();
    
    try {
      resolve(await fn());
    } catch (error) {
      reject(error);
    }
    
    setTimeout(() => {
      this.processing = false;
      this.process();
    }, this.interval);
  }
}
```

---

## See Also

- `error-handling.md` — 429 error format
- `authentication.md` — Per-user rate limiting
