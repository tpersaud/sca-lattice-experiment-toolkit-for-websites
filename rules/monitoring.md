# Monitoring Rules (2026 Standards)

## Monitoring Layers

| Layer              | What to Monitor                    | Tools                     |
| ------------------ | ---------------------------------- | ------------------------- |
| **Uptime**         | Is the site accessible?            | UptimeRobot, Pingdom      |
| **Performance**    | Core Web Vitals, response times    | Lighthouse CI, SpeedCurve |
| **Errors**         | JavaScript errors, failed requests | Sentry, LogRocket         |
| **Business**       | Conversions, user flows            | Analytics, Mixpanel       |
| **Infrastructure** | Server health, resources           | Datadog, New Relic        |

---

## Uptime Monitoring

### Basic Setup

```yaml
# UptimeRobot or similar
monitors:
  - name: 'Production Site'
    url: 'https://example.com'
    type: HTTP
    interval: 5min
    alerts:
      - email: team@example.com
      - slack: '#alerts'

  - name: 'API Health'
    url: 'https://api.example.com/health'
    type: HTTP
    expected_status: 200
    interval: 1min
```

### Health Check Endpoint

```javascript
// /api/health
app.get('/health', async (req, res) => {
  try {
    // Check critical dependencies
    await db.ping();
    await cache.ping();

    res.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      version: process.env.APP_VERSION,
    });
  } catch (error) {
    res.status(503).json({
      status: 'unhealthy',
      error: error.message,
    });
  }
});
```

---

## Error Tracking (Sentry)

### Setup

```javascript
import * as Sentry from '@sentry/browser';

Sentry.init({
  dsn: 'https://xxx@sentry.io/xxx',
  environment: import.meta.env.MODE,
  release: import.meta.env.VITE_APP_VERSION,

  // Sample rate for performance (1.0 = 100%)
  tracesSampleRate: 0.1,

  // Filter out noise
  ignoreErrors: [
    'ResizeObserver loop limit exceeded',
    'Non-Error promise rejection',
  ],

  beforeSend(event) {
    // Don't send in development
    if (import.meta.env.DEV) return null;
    return event;
  },
});
```

### Capturing Errors

```javascript
// Automatic: unhandled errors and rejections

// Manual capture with context
try {
  await riskyOperation();
} catch (error) {
  Sentry.captureException(error, {
    tags: {
      feature: 'checkout',
      step: 'payment',
    },
    extra: {
      orderId: order.id,
      userId: user.id,
    },
  });
}

// Capture message
Sentry.captureMessage('User abandoned checkout', 'warning');
```

### User Context

```javascript
// After login
Sentry.setUser({
  id: user.id,
  email: user.email,
  subscription: user.plan,
});

// After logout
Sentry.setUser(null);
```

---

## Performance Monitoring

### Core Web Vitals

```javascript
import { onCLS, onINP, onLCP, onFCP, onTTFB } from 'web-vitals';

function sendMetric({ name, value, rating }) {
  // Send to analytics or monitoring service
  fetch('/api/metrics', {
    method: 'POST',
    body: JSON.stringify({
      metric: name,
      value: Math.round(value),
      rating, // 'good', 'needs-improvement', 'poor'
      url: window.location.pathname,
      timestamp: Date.now(),
    }),
    keepalive: true,
  });
}

onCLS(sendMetric);
onINP(sendMetric);
onLCP(sendMetric);
onFCP(sendMetric);
onTTFB(sendMetric);
```

### Thresholds

| Metric | Good    | Needs Improvement | Poor    |
| ------ | ------- | ----------------- | ------- |
| LCP    | < 2.5s  | 2.5s - 4s         | > 4s    |
| INP    | < 200ms | 200ms - 500ms     | > 500ms |
| CLS    | < 0.1   | 0.1 - 0.25        | > 0.25  |

---

## Logging

### Structured Logging

```javascript
const logger = {
  info: (message, data = {}) => log('info', message, data),
  warn: (message, data = {}) => log('warn', message, data),
  error: (message, data = {}) => log('error', message, data),
};

function log(level, message, data) {
  const entry = {
    level,
    message,
    timestamp: new Date().toISOString(),
    ...data,
  };

  if (import.meta.env.DEV) {
    console[level](message, data);
  } else {
    // Send to logging service
    navigator.sendBeacon('/api/logs', JSON.stringify(entry));
  }
}

// Usage
logger.info('User signed up', { userId: user.id, source: 'google' });
logger.error('Payment failed', { orderId, error: error.message });
```

### Log Levels

| Level   | When to Use                       |
| ------- | --------------------------------- |
| `debug` | Development only, verbose details |
| `info`  | Normal operations, milestones     |
| `warn`  | Potential issues, degraded state  |
| `error` | Failures that need attention      |

---

## Alerting

### Alert Priority

| Priority    | Response Time | Examples                      |
| ----------- | ------------- | ----------------------------- |
| P1 Critical | < 15 min      | Site down, data breach        |
| P2 High     | < 1 hour      | Payment failures, auth broken |
| P3 Medium   | < 4 hours     | Elevated error rates          |
| P4 Low      | < 24 hours    | Performance degradation       |

### Alert Fatigue Prevention

- Group related alerts
- Set appropriate thresholds (not too sensitive)
- Use rate limiting (max 1 alert per 5 min)
- Auto-resolve when issue clears

### Alert Channels

```yaml
alerts:
  critical:
    - pagerduty: on-call
    - slack: '#incidents'
    - sms: ['+1234567890']

  high:
    - slack: '#alerts'
    - email: engineering@example.com

  medium:
    - slack: '#monitoring'

  low:
    - email: weekly-digest
```

---

## Dashboard Essentials

### Key Metrics to Display

```
┌─────────────────────────────────────────────────┐
│ UPTIME: 99.9%     ERROR RATE: 0.1%    P95: 200ms│
├─────────────────────────────────────────────────┤
│                                                 │
│  [Request Rate Graph]    [Error Rate Graph]     │
│                                                 │
├─────────────────────────────────────────────────┤
│ LCP: 1.8s ✓    INP: 150ms ✓    CLS: 0.05 ✓     │
├─────────────────────────────────────────────────┤
│ Active Users: 1,234    Conversions: 56          │
└─────────────────────────────────────────────────┘
```

### SLI/SLO Definitions

| Service Level Indicator | Target (SLO)        |
| ----------------------- | ------------------- |
| Availability            | 99.9% uptime        |
| Latency                 | P95 < 500ms         |
| Error Rate              | < 0.1% of requests  |
| Core Web Vitals         | 75% in "good" range |

---

## Incident Response

### Severity Levels

| Level | Definition           | Example          |
| ----- | -------------------- | ---------------- |
| SEV1  | Complete outage      | Site unreachable |
| SEV2  | Major feature broken | Can't checkout   |
| SEV3  | Minor feature broken | Search slow      |
| SEV4  | Cosmetic issue       | Styling bug      |

### Incident Workflow

```
1. DETECT   → Alert triggered
2. TRIAGE   → Assess severity
3. NOTIFY   → Inform stakeholders
4. MITIGATE → Stop the bleeding
5. RESOLVE  → Fix root cause
6. REVIEW   → Post-mortem
```

### Post-Mortem Template

```markdown
# Incident Post-Mortem

**Date:** 2026-01-18
**Duration:** 45 minutes
**Severity:** SEV2

## Summary

Brief description of what happened.

## Timeline

- 14:00 - Alert triggered
- 14:05 - On-call acknowledged
- 14:15 - Root cause identified
- 14:30 - Fix deployed
- 14:45 - Confirmed resolved

## Root Cause

Database connection pool exhausted due to connection leak.

## Impact

- 500 users affected
- 12 failed transactions

## Action Items

- [ ] Add connection pool monitoring
- [ ] Implement connection timeout
- [ ] Add runbook for this scenario
```

---

## Status Page

### Public Status Page

```
✓ Website        Operational
✓ API            Operational
✓ Authentication Operational
✓ Payments       Operational
⚠ Search         Degraded Performance

Recent Incidents:
- Jan 18: Brief API latency (Resolved)
```

### Tools

- Statuspage.io
- Instatus
- Cachet (self-hosted)

---

## Synthetic Monitoring

### Scheduled Checks

```javascript
// Run every 5 minutes
const checks = [
  {
    name: 'Homepage loads',
    steps: async (page) => {
      await page.goto('/');
      await expect(page.locator('h1')).toBeVisible();
    },
  },
  {
    name: 'User can log in',
    steps: async (page) => {
      await page.goto('/login');
      await page.fill('[name="email"]', 'test@example.com');
      await page.fill('[name="password"]', 'testpassword');
      await page.click('button[type="submit"]');
      await expect(page).toHaveURL('/dashboard');
    },
  },
];
```

---

## Checklist

- [ ] Uptime monitoring configured
- [ ] Health check endpoint exists
- [ ] Error tracking (Sentry) installed
- [ ] Core Web Vitals tracked
- [ ] Structured logging implemented
- [ ] Alert thresholds configured
- [ ] Alert channels set up
- [ ] Dashboard with key metrics
- [ ] Incident response process documented
- [ ] Status page available
