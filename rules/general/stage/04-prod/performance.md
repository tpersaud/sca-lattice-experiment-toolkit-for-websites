# Production — Performance

Performance requirements for Production.

---

## Philosophy

Production performance is about **consistent user experience at scale**. Fast for everyone, all the time.

---

## Performance Budgets

### Web Vitals

| Metric | Good | Needs Work | Poor |
|--------|------|------------|------|
| LCP (Largest Contentful Paint) | < 2.5s | < 4s | > 4s |
| FID (First Input Delay) | < 100ms | < 300ms | > 300ms |
| CLS (Cumulative Layout Shift) | < 0.1 | < 0.25 | > 0.25 |
| TTFB (Time to First Byte) | < 200ms | < 500ms | > 500ms |

### API Performance

| Metric | Target |
|--------|--------|
| p50 latency | < 100ms |
| p95 latency | < 500ms |
| p99 latency | < 1s |
| Error rate | < 0.1% |

### Bundle Size

| Asset Type | Budget |
|------------|--------|
| Initial JS | < 200KB |
| Initial CSS | < 50KB |
| Images (above fold) | < 200KB |
| Total page weight | < 1MB |

---

## Frontend Optimization

### Code Splitting

```javascript
// Route-based splitting
const Dashboard = lazy(() => import('./Dashboard'));
const Settings = lazy(() => import('./Settings'));
```

### Asset Optimization

```javascript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          charts: ['recharts'],
        },
      },
    },
  },
});
```

### Image Optimization

- [ ] Modern formats (WebP, AVIF)
- [ ] Responsive images
- [ ] Lazy loading
- [ ] CDN delivery

```html
<img
  src="image.webp"
  srcset="image-400.webp 400w, image-800.webp 800w"
  sizes="(max-width: 600px) 400px, 800px"
  loading="lazy"
  alt="Description"
/>
```

---

## Backend Optimization

### Database

- [ ] Queries indexed
- [ ] N+1 queries eliminated
- [ ] Connection pooling
- [ ] Read replicas (if needed)

```sql
-- Add indexes for common queries
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- Explain analyze slow queries
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 123;
```

### Caching

```javascript
// Multi-layer caching
// L1: In-memory (per instance)
// L2: Redis (shared)
// L3: CDN (edge)

const cached = await cache.get(key);
if (cached) return cached;

const data = await db.query(...);
await cache.set(key, data, { ttl: 300 });
return data;
```

### API Optimization

- [ ] Response compression (gzip, brotli)
- [ ] Pagination for large datasets
- [ ] GraphQL batching (if applicable)
- [ ] HTTP/2 or HTTP/3

---

## Infrastructure

### CDN

- [ ] Static assets on CDN
- [ ] Edge caching
- [ ] Geographic distribution

### Auto-Scaling

```yaml
# Kubernetes HPA example
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

## Performance Monitoring

### Real User Monitoring (RUM)

Track actual user experience:

```javascript
// Web Vitals
import { onLCP, onFID, onCLS } from 'web-vitals';

onLCP(metric => sendToAnalytics('LCP', metric.value));
onFID(metric => sendToAnalytics('FID', metric.value));
onCLS(metric => sendToAnalytics('CLS', metric.value));
```

### Synthetic Monitoring

Regular checks from known locations:

```yaml
# Checkly, Datadog Synthetics, etc.
checks:
  - name: Homepage Load
    url: https://example.com
    frequency: 1m
    locations: [us-east, us-west, eu-west]
    assertions:
      - type: responseTime
        target: 2000
```

---

## Quick Checklist

- [ ] Web Vitals in "Good" range
- [ ] API latency meets targets
- [ ] Bundle sizes within budget
- [ ] Images optimized
- [ ] Database queries optimized
- [ ] Caching implemented
- [ ] CDN configured
- [ ] Auto-scaling enabled
- [ ] RUM and synthetic monitoring

---

## See Also

- `testing.md` — Load testing
- `observability.md` — Performance monitoring
