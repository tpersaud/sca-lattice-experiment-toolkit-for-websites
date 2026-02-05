# Production — Observability

Full monitoring requirements for Production.

---

## Philosophy

Production observability provides **complete visibility**. You should know about problems before users do.

---

## The Three Pillars

### 1. Logs

Structured, searchable, retained:

```javascript
logger.info({
  event: 'order_completed',
  orderId,
  userId,
  amount,
  duration: Date.now() - startTime,
});
```

**Requirements:**
- [ ] Centralized logging (ELK, Datadog, etc.)
- [ ] Structured JSON format
- [ ] Correlation IDs across services
- [ ] 30+ day retention

### 2. Metrics

Numbers over time:

```javascript
// Request metrics
metrics.histogram('http_request_duration_seconds', duration, {
  method: req.method,
  route: req.route.path,
  status: res.statusCode,
});

// Business metrics
metrics.counter('orders_total', { status: 'completed' });
metrics.gauge('inventory_level', currentStock, { product: productId });
```

**Requirements:**
- [ ] RED metrics (Rate, Errors, Duration)
- [ ] USE metrics (Utilization, Saturation, Errors)
- [ ] Business metrics
- [ ] 1+ year retention

### 3. Traces

Request flow across services:

```javascript
const span = tracer.startSpan('process_order');
try {
  span.setTag('order_id', orderId);
  await processPayment(orderId);
  await updateInventory(orderId);
  await sendConfirmation(orderId);
} finally {
  span.finish();
}
```

**Requirements:**
- [ ] Distributed tracing (Jaeger, Zipkin, etc.)
- [ ] Trace sampling configured
- [ ] Service map visualization
- [ ] 7+ day retention

---

## Alerting

### Alert Levels

| Level | Response | Examples |
|-------|----------|----------|
| Page | Wake someone up | Service down, data loss |
| Urgent | Respond within 1 hour | High error rate |
| Warning | Respond within 4 hours | Degraded performance |
| Info | Review next business day | Anomaly detected |

### Alert Rules

```yaml
alerts:
  - name: Service Down
    condition: up == 0
    for: 1m
    severity: page
    
  - name: High Error Rate
    condition: error_rate > 5%
    for: 5m
    severity: urgent
    
  - name: Slow Response
    condition: latency_p95 > 1s
    for: 10m
    severity: warning
```

### Runbooks

Every alert should have a runbook:

```markdown
## Alert: High Error Rate

### Symptoms
- Error rate > 5% for 5+ minutes

### Likely Causes
1. Downstream service failure
2. Database connection issues
3. Bad deployment

### Resolution Steps
1. Check error logs for patterns
2. Check dependent service status
3. Check recent deployments
4. If bad deploy: rollback

### Escalation
If not resolved in 30 minutes, page on-call lead
```

---

## Dashboards

### Service Dashboard

- Request rate
- Error rate
- Latency percentiles
- Saturation (CPU, memory, connections)

### Business Dashboard

- Active users
- Orders/transactions
- Revenue (if applicable)
- Key conversion metrics

### Infrastructure Dashboard

- Server health
- Database metrics
- Cache hit rates
- Queue depths

---

## SLO Monitoring

Track SLOs in real-time:

```yaml
slos:
  - name: API Availability
    target: 99.9%
    window: 30d
    indicator: successful_requests / total_requests
    
  - name: API Latency
    target: 95%
    window: 30d
    indicator: requests_under_500ms / total_requests
```

---

## Quick Checklist

- [ ] All Beta observability ✓
- [ ] Centralized logging
- [ ] Metrics with dashboards
- [ ] Distributed tracing
- [ ] Alerting with runbooks
- [ ] SLO monitoring
- [ ] On-call rotation

---

## See Also

- `../03-beta/observability.md` — Beta observability
- `../../core/05-observability-baseline.md` — Fundamentals
