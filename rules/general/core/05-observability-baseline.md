# Observability Baseline

Logging, error tracking, performance metrics, and monitoring patterns.

---

## Applies When

- Any application in production
- Any application with users
- Any application with external dependencies

## Ignore When

- Local development only (but still good practice)

---

## Three Pillars

| Pillar | Purpose | Tools |
|--------|---------|-------|
| **Logs** | What happened | Structured logging |
| **Metrics** | How much/how fast | Counters, timers |
| **Traces** | Request flow | Correlation IDs |

---

## Structured Logging

### Log Format

```javascript
function log(level, message, context = {}) {
  const entry = {
    timestamp: new Date().toISOString(),
    level,
    message,
    ...context,
    // Always include
    environment: process.env.NODE_ENV,
    version: process.env.APP_VERSION,
  };
  
  console.log(JSON.stringify(entry));
}
```

### Log Levels

| Level | Use For |
|-------|---------|
| `error` | Failures requiring attention |
| `warn` | Potential issues, degraded state |
| `info` | Important business events |
| `debug` | Development troubleshooting |

### What to Log

```javascript
// ✅ Log business events
log('info', 'Order placed', { orderId, userId, total });

// ✅ Log errors with context
log('error', 'Payment failed', { orderId, errorCode, attempt });

// ❌ Don't log sensitive data
log('info', 'User login', { password }); // NEVER
```

---

## Error Tracking

### Client-Side Setup (Sentry)

```javascript
import * as Sentry from '@sentry/browser';

Sentry.init({
  dsn: 'https://xxx@sentry.io/xxx',
  environment: import.meta.env.MODE,
  release: import.meta.env.VITE_APP_VERSION,
  
  // Sample rate for performance
  tracesSampleRate: 0.1, // 10% of transactions
  
  // Filter noise
  ignoreErrors: [
    'ResizeObserver loop limit exceeded',
    'Non-Error promise rejection',
  ],
  
  beforeSend(event) {
    if (import.meta.env.DEV) return null;
    return event;
  },
});
```

### Manual Error Capture

```javascript
try {
  await riskyOperation();
} catch (error) {
  Sentry.captureException(error, {
    tags: { feature: 'checkout' },
    extra: { orderId, step: 'payment' },
  });
  throw error;
}
```

### Error Context

Always include:
- User ID (anonymized if needed)
- Current URL/route
- Feature/component name
- Relevant IDs (order, session, etc.)

---

## Performance Metrics

### Core Web Vitals

```javascript
import { onLCP, onINP, onCLS } from 'web-vitals';

function sendMetric(metric) {
  navigator.sendBeacon('/api/metrics', JSON.stringify({
    name: metric.name,
    value: metric.value,
    id: metric.id,
    url: location.href,
  }));
}

onLCP(sendMetric);
onINP(sendMetric);
onCLS(sendMetric);
```

### Custom Metrics

```javascript
// Measure critical operations
const start = performance.now();
await loadDashboard();
const duration = performance.now() - start;

log('info', 'Dashboard loaded', { 
  metric: 'dashboard_load_time',
  value: duration,
  unit: 'ms'
});
```

---

## Correlation IDs

### Generate at Entry Point

```javascript
// Middleware
function correlationMiddleware(req, res, next) {
  req.correlationId = req.headers['x-correlation-id'] || crypto.randomUUID();
  res.setHeader('x-correlation-id', req.correlationId);
  next();
}
```

### Include in All Logs

```javascript
function logWithCorrelation(level, message, context = {}) {
  log(level, message, {
    ...context,
    correlationId: getCurrentCorrelationId(),
  });
}
```

### Pass to External Services

```javascript
await fetch('/api/orders', {
  headers: {
    'x-correlation-id': correlationId,
  },
});
```

---

## Health Checks

### Health Endpoint

```javascript
app.get('/health', async (req, res) => {
  try {
    await db.ping();
    await cache.ping();
    
    res.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      version: process.env.APP_VERSION,
      checks: {
        database: 'ok',
        cache: 'ok',
      }
    });
  } catch (error) {
    res.status(503).json({
      status: 'unhealthy',
      error: error.message,
    });
  }
});
```

### Readiness vs Liveness

| Check | Purpose | Fail Action |
|-------|---------|-------------|
| **Liveness** | Is process alive? | Restart container |
| **Readiness** | Can handle traffic? | Remove from load balancer |

---

## Uptime Monitoring

### External Monitoring

```yaml
monitors:
  - name: 'Production Site'
    url: 'https://example.com'
    interval: 5min
    alerts: [email, slack]
    
  - name: 'API Health'
    url: 'https://api.example.com/health'
    interval: 1min
    expected_status: 200
```

---

## Privacy-First Analytics

### Consent Required

```javascript
function initAnalytics() {
  const consent = getConsent();
  if (!consent?.analytics) return;
  loadAnalyticsScript();
}
```

### Privacy-Friendly Options

| Service | Privacy | Features |
|---------|---------|----------|
| Plausible | High (no cookies) | Simple, GDPR-compliant |
| Fathom | High (no cookies) | Privacy-focused |
| Umami | High (self-hosted) | Open source |

---

## Checklist

- [ ] Structured JSON logging
- [ ] Error tracking configured (Sentry or similar)
- [ ] Core Web Vitals monitored
- [ ] Correlation IDs in all requests
- [ ] Health check endpoint implemented
- [ ] Uptime monitoring configured
- [ ] Sensitive data never logged
- [ ] Analytics respects user consent

---

## Depends On

- `03-error-model.md` — Error classification for logging

## See Also

- `../../discipline/web-ui/performance.md` — Core Web Vitals details
