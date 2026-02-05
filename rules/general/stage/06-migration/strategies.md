# Migration — Strategies

Detailed patterns for system migration.

---

## Strangler Fig Pattern

Gradually replace old system with new.

### How It Works

```
┌─────────────────────────────────────────┐
│              Load Balancer              │
└─────────────────┬───────────────────────┘
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
┌───────────────┐   ┌───────────────┐
│  Old System   │   │  New System   │
│  /users/*     │   │  /orders/*    │
│  /products/*  │   │  /checkout/*  │
└───────────────┘   └───────────────┘
```

### Implementation

1. **Proxy all traffic** through a single entry point
2. **Route by feature** to old or new system
3. **Migrate features one by one**
4. **Remove old routes** as features complete

```javascript
// Routing proxy
app.use('/orders/*', proxy(newSystemUrl));
app.use('/checkout/*', proxy(newSystemUrl));
app.use('/*', proxy(oldSystemUrl)); // Everything else to old
```

### Best For

- Large systems
- Long timelines acceptable
- Risk-averse organizations
- Complex domains

---

## Branch by Abstraction

Replace components behind an interface.

### How It Works

```
┌──────────────┐
│   Consumer   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Abstraction │  ← Interface stays the same
└──────┬───────┘
       │
   ┌───┴───┐
   ▼       ▼
┌─────┐ ┌─────┐
│ Old │ │ New │  ← Implementation changes
└─────┘ └─────┘
```

### Implementation

```typescript
// 1. Create abstraction
interface PaymentProcessor {
  processPayment(order: Order): Promise<Result>;
}

// 2. Implement for old system
class LegacyPaymentProcessor implements PaymentProcessor {
  async processPayment(order: Order) {
    return legacySystem.charge(order);
  }
}

// 3. Implement for new system
class ModernPaymentProcessor implements PaymentProcessor {
  async processPayment(order: Order) {
    return stripeClient.charge(order);
  }
}

// 4. Switch via configuration
const processor = config.useNewPayments
  ? new ModernPaymentProcessor()
  : new LegacyPaymentProcessor();
```

### Best For

- Component-level changes
- Clear interfaces exist
- Need parallel development

---

## Event Interception

Capture events to sync systems.

### How It Works

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│   Old    │ ──► │  Events  │ ──► │   New    │
│  System  │     │  Queue   │     │  System  │
└──────────┘     └──────────┘     └──────────┘
```

### Implementation

```javascript
// Old system publishes events
oldSystem.on('orderCreated', (order) => {
  eventQueue.publish('order.created', order);
});

// New system consumes events
eventQueue.subscribe('order.created', async (order) => {
  await newSystem.syncOrder(order);
});
```

### Best For

- Data synchronization
- Eventual consistency acceptable
- Decoupled systems

---

## Database Migration Strategies

### Dual Write

Write to both databases during transition.

```javascript
async function createOrder(order) {
  // Write to both
  await Promise.all([
    oldDb.orders.insert(order),
    newDb.orders.insert(transformOrder(order)),
  ]);
}
```

### Change Data Capture (CDC)

Replicate changes from old to new.

```javascript
// Tools: Debezium, DMS, etc.
// Captures all changes from old DB
// Applies to new DB in near real-time
```

### Backfill + Forward Sync

1. Backfill historical data
2. Enable forward sync
3. Verify consistency
4. Switch reads to new DB

---

## Feature Flag Strategies

### Percentage Rollout

```javascript
function shouldUseNewSystem(userId) {
  const percentage = featureFlags.get('new_system_percentage');
  return hash(userId) % 100 < percentage;
}

// Gradually increase: 1% → 5% → 10% → 25% → 50% → 100%
```

### User Segment Rollout

```javascript
function shouldUseNewSystem(user) {
  if (user.isBetaTester) return true;
  if (user.isEmployee) return true;
  if (user.tier === 'enterprise') return false; // Last
  return featureFlags.isEnabled('new_system');
}
```

### Geographic Rollout

```javascript
function shouldUseNewSystem(request) {
  const region = geolocate(request.ip);
  const enabledRegions = featureFlags.get('new_system_regions');
  return enabledRegions.includes(region);
}
```

---

## Verification Strategies

### Shadow Testing

```javascript
async function handleRequest(request) {
  const oldResult = await oldSystem.handle(request);
  
  // Don't await - fire and forget
  newSystem.handle(request).then(newResult => {
    if (!deepEqual(oldResult, newResult)) {
      logger.warn('Result mismatch', { request, oldResult, newResult });
    }
  });
  
  return oldResult;
}
```

### Reconciliation

```javascript
async function reconcile() {
  const oldOrders = await oldDb.orders.findAll();
  const newOrders = await newDb.orders.findAll();
  
  const missingInNew = oldOrders.filter(o => !newOrders.find(n => n.id === o.id));
  const missingInOld = newOrders.filter(n => !oldOrders.find(o => o.id === n.id));
  const mismatched = findMismatches(oldOrders, newOrders);
  
  return { missingInNew, missingInOld, mismatched };
}
```

---

## Rollback Planning

Always have a way back:

```markdown
## Rollback Triggers

- Error rate > 5%
- Latency p99 > 2x baseline
- Data integrity issues
- Critical bug discovered

## Rollback Steps

1. Switch routing back to old system
2. Stop writes to new system
3. Verify old system healthy
4. Investigate issues
5. Fix and retry migration
```

---

## See Also

- `README.md` — Migration overview
- `../00-sandbox/` — Where new systems start
