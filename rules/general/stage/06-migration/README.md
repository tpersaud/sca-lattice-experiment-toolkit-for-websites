# Stage 6: Migration

Upgrading from legacy to modern — the path forward.

---

## Purpose

Migration is about **safe transformation**. Moving from an old system to a new one without losing users, data, or functionality.

## When to Migrate

- Legacy system is holding you back
- Technology is unsupported
- Security risks are mounting
- Business needs have evolved
- Better solutions exist

## Migration Types

### 1. Big Bang

Replace everything at once.

```
Old System ───────┐
                  │ ← Cutover
New System ───────┘
```

**Pros:** Clean break, no dual maintenance
**Cons:** High risk, no rollback

### 2. Strangler Fig

Gradually replace piece by piece.

```
Old System ████████████████████
           ████████████████
           ██████████
           ████
New System     ████
               ████████
               ████████████
               ████████████████
```

**Pros:** Low risk, incremental
**Cons:** Longer timeline, dual systems

### 3. Parallel Run

Run both systems simultaneously.

```
Old System ████████████████████ → sunset
New System ████████████████████ → primary
```

**Pros:** Verify correctness, easy rollback
**Cons:** Double cost, data sync complexity

---

## Migration Checklist

### Planning

- [ ] Current system fully documented
- [ ] Feature parity list created
- [ ] Data migration plan
- [ ] Rollback plan
- [ ] Timeline and milestones

### Execution

- [ ] New system built and tested
- [ ] Data migration tested
- [ ] Users trained
- [ ] Support ready
- [ ] Monitoring in place

### Cutover

- [ ] Final data sync
- [ ] DNS/routing switch
- [ ] Verification tests
- [ ] User communication
- [ ] Old system in read-only

### Post-Migration

- [ ] Old system decommissioned
- [ ] Old data archived
- [ ] Lessons learned documented

---

## Migration Strategies

See `strategies.md` for detailed patterns.

---

## Risk Mitigation

### Feature Flags

```javascript
if (featureFlags.isEnabled('new-checkout')) {
  return newCheckoutFlow(order);
} else {
  return legacyCheckoutFlow(order);
}
```

### Percentage Rollout

```javascript
const rolloutPercentage = 10; // Start at 10%

if (hash(userId) % 100 < rolloutPercentage) {
  return newSystem(request);
} else {
  return oldSystem(request);
}
```

### Shadow Traffic

```javascript
// Send to both, compare results
const [oldResult, newResult] = await Promise.all([
  oldSystem(request),
  newSystem(request),
]);

compare(oldResult, newResult); // Log differences

return oldResult; // Still serve old
```

---

## Data Migration

### Principles

1. **Never lose data** — Archive everything
2. **Verify integrity** — Checksums, counts
3. **Test thoroughly** — Multiple dry runs
4. **Plan for rollback** — Keep old data intact

### Process

```markdown
1. Schema mapping (old → new)
2. ETL development
3. Dry run with subset
4. Dry run with full data
5. Performance optimization
6. Final migration
7. Verification
8. Archive old data
```

---

## Communication

### Internal

```markdown
## Migration Status Update

**Week of:** Feb 4, 2026
**Phase:** Data migration testing

### Completed
- Schema mapping finalized
- ETL scripts written

### In Progress
- First dry run (50% complete)

### Next Week
- Complete dry run
- Begin performance testing

### Risks
- Data volume larger than expected
- Mitigation: Parallel processing
```

### External (Users)

```markdown
## Upcoming Migration

We're upgrading to a new and improved system!

**What's changing:**
- Faster performance
- New features: [list]
- Modern interface

**What's NOT changing:**
- Your data (fully migrated)
- Your workflows
- Your account

**Timeline:**
- [Date]: Migration begins
- [Date]: Brief maintenance window
- [Date]: New system live
```

---

## See Also

- `strategies.md` — Detailed migration patterns
- `../00-sandbox/` — Where migrated system starts
