# Backpressure

Strategies for when a producer emits faster than a consumer can process.

---

## The Problem

```
Producer (fast):   ──a─b─c─d─e─f─g─h─i─j──→
                        ↓ ↓ ↓ ↓ ↓ ↓ ↓ ↓
Consumer (slow):   ──a─────b─────c─────d──→
                              ↑
                    What happens to e, f, g, h, i, j?
```

Without a strategy, excess values either:
- **Pile up in memory** (unbounded buffer → crash)
- **Get silently lost** (data corruption)
- **Block the producer** (deadlock risk)

---

## Strategies

### Buffer — Store Excess

Accumulate values until the consumer is ready. Bounded buffers prevent memory exhaustion.

```javascript
// Bounded ring buffer
class RingBuffer {
  constructor(capacity) {
    this.buffer = new Array(capacity);
    this.capacity = capacity;
    this.head = 0;
    this.size = 0;
  }

  push(value) {
    this.buffer[(this.head + this.size) % this.capacity] = value;
    if (this.size < this.capacity) {
      this.size++;
    } else {
      this.head = (this.head + 1) % this.capacity;  // Overwrite oldest
    }
  }

  shift() {
    if (this.size === 0) return undefined;
    const value = this.buffer[this.head];
    this.head = (this.head + 1) % this.capacity;
    this.size--;
    return value;
  }
}

// Usage: buffer last 100 values
const buffer = new RingBuffer(100);
producer.on('data', value => buffer.push(value));
setInterval(() => {
  const value = buffer.shift();
  if (value !== undefined) process(value);
}, 100);
```

| Buffer Type | Overflow Behavior | Risk |
|------------|-------------------|------|
| **Unbounded** | Grows forever | Memory exhaustion |
| **Bounded (drop oldest)** | Ring buffer, overwrite head | Data loss (oldest) |
| **Bounded (drop newest)** | Reject new values when full | Data loss (newest) |
| **Bounded (error)** | Throw/signal when full | Must handle error |

### Throttle — Limit Emission Rate

Allow at most one value per time window. Ignore values during the cooldown.

```javascript
function throttle(source, intervalMs) {
  let lastEmit = 0;
  return createStream(observer => {
    return source.subscribe({
      next(value) {
        const now = Date.now();
        if (now - lastEmit >= intervalMs) {
          lastEmit = now;
          observer.next(value);
        }
        // Values during cooldown are silently dropped
      },
      error(e) { observer.error(e); },
      complete() { observer.complete(); },
    });
  });
}

// Mouse move: at most 1 event per 16ms (~60fps)
const smoothMouse$ = throttle(mouseMove$, 16);
```

### Debounce — Wait for Silence

Emit only after the producer has been quiet for a specified duration. Resets the timer on each new value.

```javascript
function debounce(source, quietMs) {
  return createStream(observer => {
    let timer = null;
    return source.subscribe({
      next(value) {
        clearTimeout(timer);
        timer = setTimeout(() => observer.next(value), quietMs);
      },
      error(e) { observer.error(e); },
      complete() { observer.complete(); },
    });
  });
}

// Search input: wait 300ms after user stops typing
const search$ = debounce(keyup$, 300);
```

### Sample — Take Latest at Intervals

Periodically grab the most recent value, ignoring everything in between.

```javascript
function sample(source, intervalMs) {
  return createStream(observer => {
    let latest = undefined;
    let hasValue = false;

    const sub = source.subscribe({
      next(value) { latest = value; hasValue = true; },
      error(e) { observer.error(e); },
      complete() { observer.complete(); },
    });

    const timer = setInterval(() => {
      if (hasValue) {
        observer.next(latest);
        hasValue = false;
      }
    }, intervalMs);

    return () => { sub.unsubscribe(); clearInterval(timer); };
  });
}

// Stock ticker: sample every 1s regardless of update frequency
const sampled$ = sample(stockPrice$, 1000);
```

### Window / Batch — Group into Chunks

Collect values over a time window or count, emit as a batch.

```javascript
function bufferTime(source, windowMs) {
  return createStream(observer => {
    let batch = [];

    const sub = source.subscribe({
      next(value) { batch.push(value); },
      error(e) { observer.error(e); },
      complete() {
        if (batch.length > 0) observer.next(batch);
        observer.complete();
      },
    });

    const timer = setInterval(() => {
      if (batch.length > 0) {
        observer.next(batch);
        batch = [];
      }
    }, windowMs);

    return () => { sub.unsubscribe(); clearInterval(timer); };
  });
}

// Log aggregation: batch logs every 5 seconds
const batched$ = bufferTime(logs$, 5000);
```

---

## Lossless vs Lossy

| Strategy | Lossless? | Use Case |
|----------|-----------|----------|
| **Buffer (unbounded)** | ✅ Yes | Small bursts, guaranteed processing |
| **Buffer (bounded, error)** | ✅ Until full | Critical data with overflow alerting |
| **Buffer (bounded, drop)** | ❌ No | Recent data more important than old |
| **Throttle** | ❌ No | UI events, rate limiting |
| **Debounce** | ❌ No | Search input, form validation |
| **Sample** | ❌ No | Dashboards, monitoring |
| **Batch/Window** | ✅ Yes | Log aggregation, bulk writes |

---

## Decision Matrix

```
Is every value critical?
  YES → Buffer (bounded with error on overflow) or Batch
  NO  → Is the LATEST value most important?
          YES → Is timing user-driven?
                  YES → Debounce (wait for pause)
                  NO  → Sample (periodic snapshot)
          NO  → Throttle (rate limit)
```

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Memory safety** | Bounded buffers prevent OOM |
| **Responsiveness** | Throttle/debounce keep UI smooth |
| **Efficiency** | Batch reduces processing overhead |
| **Control** | Choose the right trade-off per use case |

---

## See Also

- `streams.md` — Stream fundamentals
- `hot-cold.md` — Hot producers are most prone to backpressure
- `../optimization/debounce-throttle.md` — Debounce/throttle deep dive
- `../memory/memory-leaks.md` — Unbounded buffers as memory leaks
- `../data-structures/stacks-queues.md` — Ring buffer data structure
