# Beta — Observability

Monitoring requirements for Beta stage.

---

## Philosophy

Beta observability is about **knowing what's happening**. When users report issues, you need data to investigate.

---

## Required

### Error Tracking

Capture and aggregate errors:

```javascript
// Sentry, Bugsnag, or similar
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
});

// Errors automatically captured
// Or manually:
Sentry.captureException(error);
```

### Application Logging

Structured logs for debugging:

```javascript
import pino from 'pino';

const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
});

// Structured logging
logger.info({ userId, action: 'login' }, 'User logged in');
logger.error({ err, userId }, 'Payment failed');
```

### Basic Metrics

Track key numbers:

```javascript
// Request duration
const start = Date.now();
// ... handle request
const duration = Date.now() - start;
metrics.histogram('http_request_duration', duration, { route, method });

// Business metrics
metrics.increment('user_signups');
metrics.gauge('active_sessions', sessionCount);
```

### Health Checks

```javascript
app.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    timestamp: new Date().toISOString(),
    version: process.env.APP_VERSION,
  });
});

app.get('/health/ready', async (req, res) => {
  const dbOk = await checkDatabase();
  const cacheOk = await checkCache();
  
  if (dbOk && cacheOk) {
    res.json({ status: 'ready' });
  } else {
    res.status(503).json({ status: 'not ready', db: dbOk, cache: cacheOk });
  }
});
```

---

## Alerting (Basic)

Set up alerts for:

- [ ] Error rate spike
- [ ] Server downtime
- [ ] Response time degradation

```yaml
# Example: PagerDuty/Opsgenie rule
- name: High Error Rate
  condition: error_rate > 5%
  duration: 5 minutes
  severity: warning
  notify: [slack-channel]
```

---

## Dashboard (Basic)

Create a simple dashboard showing:

- Request rate
- Error rate
- Response time (p50, p95, p99)
- Active users
- Key business metrics

---

## Quick Checklist

- [ ] Error tracking service configured
- [ ] Structured logging in place
- [ ] Basic metrics collected
- [ ] Health check endpoints
- [ ] Basic alerting configured
- [ ] Simple dashboard created

---

## See Also

- `../../core/05-observability-baseline.md` — Full observability guide
- `../04-prod/observability.md` — Production observability
