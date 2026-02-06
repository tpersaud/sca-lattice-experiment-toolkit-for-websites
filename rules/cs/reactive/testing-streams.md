# Testing Streams

Deterministic testing of asynchronous streams using virtual time and marble diagrams.

---

## The Problem

Streams are asynchronous and time-dependent. Real-time testing is:

- **Non-deterministic** — timing varies between runs
- **Slow** — waiting for real delays, intervals, timeouts
- **Fragile** — race conditions cause flaky tests

**Solution:** Replace real time with **virtual time** — a controllable, deterministic clock.

---

## Virtual Time / Test Schedulers

A test scheduler replaces the real clock. You advance time manually, making async behavior synchronous and predictable.

```javascript
// Conceptual test scheduler
class TestScheduler {
  constructor() {
    this.clock = 0;
    this.queue = [];  // Scheduled actions sorted by time
  }

  schedule(action, delay) {
    this.queue.push({ time: this.clock + delay, action });
    this.queue.sort((a, b) => a.time - b.time);
  }

  advanceTo(time) {
    while (this.queue.length > 0 && this.queue[0].time <= time) {
      const { time: t, action } = this.queue.shift();
      this.clock = t;
      action();
    }
    this.clock = time;
  }

  flush() {
    while (this.queue.length > 0) {
      const { time, action } = this.queue.shift();
      this.clock = time;
      action();
    }
  }
}

// Usage in tests
const scheduler = new TestScheduler();
const emissions = [];

// Schedule emissions at virtual time points
scheduler.schedule(() => emissions.push('a'), 10);
scheduler.schedule(() => emissions.push('b'), 20);
scheduler.schedule(() => emissions.push('c'), 30);

// Nothing happened yet
expect(emissions).toEqual([]);

// Advance to virtual time 20
scheduler.advanceTo(20);
expect(emissions).toEqual(['a', 'b']);

// Flush remaining
scheduler.flush();
expect(emissions).toEqual(['a', 'b', 'c']);
```

### Why Virtual Time Matters

| Real Time | Virtual Time |
|-----------|-------------|
| `setTimeout(fn, 5000)` takes 5 seconds | Advances instantly to t=5000 |
| `interval(1000)` waits between ticks | All ticks computed synchronously |
| Race conditions between assertions and emissions | Deterministic: advance, then assert |
| Flaky CI tests | 100% reproducible |

---

## Marble Diagram Testing

Marble diagrams aren't just visualization — they're a **test assertion format**. Define expected input and output streams as ASCII strings.

### Marble Syntax (Review)

```
─     one time frame of silence
a-z   value emission
|     complete
#     error
()    synchronous grouping
^     subscription start
!     subscription end (unsubscribe)
```

### Writing Marble Tests

```javascript
// Test: map operator doubles values
// Input:    --a--b--c--|     where a=1, b=2, c=3
// Expected: --x--y--z--|     where x=2, y=4, z=6

function marbleTest(operator, input, expected, inputValues, expectedValues) {
  const scheduler = new TestScheduler();

  const source$ = scheduler.createStream(input, inputValues);
  const result$ = source$.pipe(operator);

  scheduler.expectStream(result$).toBe(expected, expectedValues);
  scheduler.flush();  // Run all virtual time
}

// Usage
marbleTest(
  map(x => x * 2),
  '--a--b--c--|',           // input marble
  '--x--y--z--|',           // expected marble
  { a: 1, b: 2, c: 3 },   // input values
  { x: 2, y: 4, z: 6 }    // expected values
);
```

### Testing Filter

```javascript
// Input:    --a--b--c--d--|   where a=1, b=2, c=3, d=4
// Expected: -----b-----d--|   where b=2, d=4

marbleTest(
  filter(x => x % 2 === 0),
  '--a--b--c--d--|',
  '-----b-----d--|',
  { a: 1, b: 2, c: 3, d: 4 },
  { b: 2, d: 4 }
);
```

### Testing Flattening (switchMap)

```javascript
// Outer:    --a------b--|
// Inner(a): --1--2--3|
// Inner(b): --4--5|
// Expected: ----1--2-4--5|
// (a's inner starts, b arrives → a's inner canceled, b's inner starts)

// Marble test captures the timing and cancellation behavior precisely
```

---

## Hot vs Cold Testing

### Cold Stream Test

Each subscriber gets an independent execution. The test creates the stream inline.

```javascript
// Cold: stream starts when test subscribes
const input$ = scheduler.createColdStream('--a--b--c--|', values);
// Timeline starts at subscription point

// Cold marble: no ^ needed — starts at frame 0
```

### Hot Stream Test

The stream is already running. Subscribers join at a specific point.

```javascript
// Hot: stream is already emitting
const input$ = scheduler.createHotStream('--a--b--^--c--d--|', values);
//                                                 ^ subscription starts here
// Subscriber only sees: --c--d--|

// Hot marble: ^ marks when the subscriber joins the already-running stream
```

---

## Subscription Lifecycle Testing

Verify exactly when subscriptions start and stop — critical for detecting leaks.

```javascript
// Test that take(2) unsubscribes after 2 values
const source =  '--a--b--c--d--|';
const expected = '--a--b--|';       // Completes after 2
const sub =      '^-------!';       // Subscribe at 0, unsubscribe at 7

// The sub marble asserts subscription timing:
// ^ at frame 0: subscribed
// ! at frame 7: unsubscribed (after take(2) completes)
```

### Leak Detection Pattern

```javascript
// Verify that shared streams clean up when last subscriber leaves
const source =   '--a--b--c--d--e--|';
const sub1 =     '^----!';              // Subscriber 1: frames 0-4
const sub2 =     '---^----!';           // Subscriber 2: frames 3-7
const refCount = '^-------!';           // Source active frames 0-7

// Source should unsubscribe at frame 7 when last subscriber leaves
// If source stays active after frame 7 → leak detected
```

---

## Testing Error Scenarios

```javascript
// Test: retry re-subscribes on error
const source =   '--a--#';              // Errors after 'a'
const retried =  '--a----a--b--c--|';   // Re-subscribes, succeeds second time
// retry(1) → first attempt errors, second attempt succeeds

// Test: catchError provides fallback
const source =   '--a--b--#';
const expected = '--a--b--f--|';        // f = fallback value
// catchError(() => of(fallback))
```

---

## Best Practices

| Practice | Why |
|----------|-----|
| **Always use virtual time** | Deterministic, fast, no flakes |
| **Test marble inputs AND outputs** | Verify transformation logic precisely |
| **Assert subscription timing** | Catch leak-prone patterns |
| **Test error paths** | Errors are part of the stream contract |
| **Test hot and cold separately** | Different subscription semantics |
| **Keep marbles short** | Long marbles are hard to read — extract helper functions |

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Deterministic** | No timing-dependent failures |
| **Fast** | Virtual time is instant |
| **Precise** | Marble notation captures exact timing |
| **Visual** | ASCII diagrams are readable specifications |
| **Complete** | Test values, errors, completion, and subscription lifecycle |

---

## See Also

- `streams.md` — Stream lifecycle (what we're testing)
- `operators.md` — Operators to test with marbles
- `hot-cold.md` — Hot vs cold subscription semantics
- `../complexity/time-complexity.md` — Deterministic execution
- `../functional/pure-functions.md` — Pure operators are easy to test
