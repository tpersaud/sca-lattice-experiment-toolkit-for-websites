# Stage 4: Production (GA)

General Availability — serving all users reliably.

---

## Purpose

Production is **the real thing**. Your product is live, serving real users, and generating real value.

**Also known as:** GA (General Availability)

## When You're at Production

- Beta is successful
- Ready for all users
- Operations are solid
- Team is confident

## Production Characteristics

### Audience

- Everyone
- General public
- All customers

### Expectations

- Always available
- Fast and reliable
- Secure
- Well-supported

### Focus

- Reliability
- Performance
- Security
- User satisfaction

---

## Production Checklist

### Reliability

- [ ] 99.9%+ uptime target
- [ ] Automatic failover
- [ ] Disaster recovery plan
- [ ] Rollback capability

### Performance

- [ ] Response times meet SLA
- [ ] Load tested for 2x expected traffic
- [ ] CDN configured
- [ ] Database optimized

### Security

- [ ] Security audit complete
- [ ] Penetration testing done
- [ ] Compliance requirements met
- [ ] Incident response plan

### Operations

- [ ] 24/7 monitoring
- [ ] On-call rotation
- [ ] Runbooks documented
- [ ] Escalation paths clear

### Accessibility

- [ ] WCAG 2.1 AA compliant
- [ ] ARIA landmarks and labels
- [ ] Keyboard navigation complete
- [ ] Screen reader tested
- [ ] Color contrast verified
- [ ] Focus management correct

### Support

- [ ] Help documentation
- [ ] Support channels
- [ ] Bug report process
- [ ] SLA defined

---

## Production Metrics

### SLIs (Service Level Indicators)

| Metric       | Description                   |
| ------------ | ----------------------------- |
| Availability | % of time service is up       |
| Latency      | Response time (p50, p95, p99) |
| Error Rate   | % of requests that fail       |
| Throughput   | Requests per second           |

### SLOs (Service Level Objectives)

| SLI           | Target  |
| ------------- | ------- |
| Availability  | 99.9%   |
| Latency (p95) | < 200ms |
| Error Rate    | < 0.1%  |

### SLAs (Service Level Agreements)

Contractual commitments with consequences:

```markdown
## Uptime SLA

- 99.9% monthly uptime guaranteed
- Credits for downtime exceeding SLA
- Excludes scheduled maintenance
```

---

## Production Operations

### Deployment

- [ ] Blue-green or canary deployments
- [ ] Automated rollback
- [ ] Feature flags for gradual rollout

### Monitoring

- [ ] Real-time dashboards
- [ ] Alerting with escalation
- [ ] Log aggregation
- [ ] Distributed tracing

### Incident Response

```markdown
## Incident Severity Levels

| Level | Description       | Response Time     |
| ----- | ----------------- | ----------------- |
| P1    | Service down      | 15 minutes        |
| P2    | Major degradation | 1 hour            |
| P3    | Minor issue       | 4 hours           |
| P4    | Low impact        | Next business day |
```

---

## Maintaining Production

### Regular Tasks

- [ ] Weekly dependency updates
- [ ] Monthly security reviews
- [ ] Quarterly load testing
- [ ] Annual disaster recovery drill

### Continuous Improvement

- Collect user feedback
- Monitor performance trends
- Address technical debt
- Plan enhancements

---

## Transitioning to Legacy

Consider moving to Legacy when:

- [ ] Replacement is available
- [ ] User base declining
- [ ] Technology is outdated
- [ ] Maintenance cost exceeds value

---

## See Also

- `accessibility.md` — WCAG 2.1 AA compliance
- `security.md` — Production security
- `testing.md` — Production testing
- `observability.md` — Production monitoring
- `performance.md` — Performance requirements
- `../05-legacy/` — Next stage
