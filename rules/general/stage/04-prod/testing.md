# Production — Testing

Full testing requirements for Production.

---

## Philosophy

Production testing ensures **confidence at scale**. Every deployment should be safe.

---

## Required (Beta +)

### Everything from Beta

- [ ] All previous testing
- [ ] E2E tests
- [ ] Cross-browser testing
- [ ] Performance testing
- [ ] Load testing

### Comprehensive Load Testing

```javascript
// k6 load test
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '5m', target: 100 },   // Ramp up
    { duration: '10m', target: 100 },  // Sustain
    { duration: '5m', target: 200 },   // Spike
    { duration: '5m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% under 500ms
    http_req_failed: ['rate<0.01'],    // <1% errors
  },
};

export default function () {
  const res = http.get('https://api.example.com/endpoint');
  check(res, { 'status 200': (r) => r.status === 200 });
  sleep(1);
}
```

### Chaos Engineering

Intentionally break things to verify resilience:

```bash
# Chaos Monkey, Gremlin, or similar
- Kill random instances
- Inject network latency
- Simulate database failure
- Fill disk space
```

### Disaster Recovery Testing

- [ ] Backup restoration tested
- [ ] Failover tested
- [ ] Recovery time verified
- [ ] Data integrity confirmed

### Security Testing

- [ ] Automated vulnerability scanning
- [ ] OWASP ZAP in CI
- [ ] Dependency vulnerability checks

---

## Production Testing Pyramid

```
           /\
          /  \
         / E2E\        ← 10-20 tests
        /------\
       /  INT   \      ← 30-50 tests
      /----------\
     /   UNIT     \    ← 100+ tests
    /--------------\
   /   CONTRACT     \  ← API contracts
  /------------------\
```

---

## Coverage Targets

| Type | Target |
|------|--------|
| Unit | 85%+ |
| Integration | All paths |
| E2E | All user journeys |
| Performance | Pass SLOs |
| Load | 2x expected traffic |

---

## Continuous Testing

### Pre-Deployment

```yaml
# CI pipeline
stages:
  - lint
  - unit-tests
  - integration-tests
  - e2e-tests
  - security-scan
  - performance-test
  - deploy-staging
  - smoke-tests
  - deploy-production
```

### Post-Deployment

- [ ] Smoke tests in production
- [ ] Synthetic monitoring
- [ ] Canary analysis

---

## Quick Checklist

- [ ] All Beta testing ✓
- [ ] Load testing at 2x capacity
- [ ] Chaos engineering exercises
- [ ] Disaster recovery tested
- [ ] Security scans automated
- [ ] Coverage targets met

---

## See Also

- `../03-beta/testing.md` — Beta testing
- `performance.md` — Performance requirements
