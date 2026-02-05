# JavaScript Event Loop

How JavaScript handles asynchronous operations.

---

## Single-Threaded Model

JavaScript runs on **one thread** but handles async via the event loop.

```
┌─────────────────────────────────────────┐
│            Call Stack                    │
│  (executes synchronous code)            │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│            Event Loop                    │
│  (checks queues when stack is empty)    │
└─────────────────┬───────────────────────┘
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
┌───────────────┐   ┌───────────────┐
│ Microtask Q   │   │ Macrotask Q   │
│ (Promises)    │   │ (setTimeout)  │
└───────────────┘   └───────────────┘
```

---

## Execution Order

1. Execute all synchronous code (call stack)
2. Execute all microtasks (Promises, queueMicrotask)
3. Execute one macrotask (setTimeout, setInterval, I/O)
4. Repeat from step 2

```javascript
console.log('1');  // Sync

setTimeout(() => console.log('2'), 0);  // Macrotask

Promise.resolve().then(() => console.log('3'));  // Microtask

console.log('4');  // Sync

// Output: 1, 4, 3, 2
```

---

## Microtasks vs Macrotasks

### Microtasks (Higher Priority)
- `Promise.then/catch/finally`
- `queueMicrotask()`
- `MutationObserver`

### Macrotasks (Lower Priority)
- `setTimeout` / `setInterval`
- `setImmediate` (Node.js)
- I/O callbacks
- UI rendering

```javascript
setTimeout(() => console.log('timeout'), 0);
queueMicrotask(() => console.log('microtask 1'));
Promise.resolve().then(() => console.log('promise'));
queueMicrotask(() => console.log('microtask 2'));

// Output: microtask 1, promise, microtask 2, timeout
```

---

## Blocking the Event Loop

```javascript
// ❌ Blocks — nothing else can run
function heavyComputation() {
  for (let i = 0; i < 1e9; i++) { }  // Blocks for seconds
}

// ✅ Yield to event loop
async function heavyComputationAsync() {
  for (let i = 0; i < 1e9; i++) {
    if (i % 1e6 === 0) {
      await new Promise(r => setTimeout(r, 0));  // Yield
    }
  }
}

// ✅ Web Workers for true parallelism
const worker = new Worker('heavy.js');
worker.postMessage(data);
worker.onmessage = (e) => console.log(e.data);
```

---

## Node.js Event Loop Phases

```
   ┌───────────────────────────┐
┌─►│           timers          │ ← setTimeout, setInterval
│  └─────────────┬─────────────┘
│  ┌─────────────▼─────────────┐
│  │     pending callbacks     │ ← I/O callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────▼─────────────┐
│  │       idle, prepare       │
│  └─────────────┬─────────────┘
│  ┌─────────────▼─────────────┐
│  │           poll            │ ← incoming connections, data
│  └─────────────┬─────────────┘
│  ┌─────────────▼─────────────┐
│  │           check           │ ← setImmediate
│  └─────────────┬─────────────┘
│  ┌─────────────▼─────────────┐
└──┤      close callbacks      │
   └───────────────────────────┘
```

---

## Common Patterns

### Defer Execution

```javascript
// Run after current stack clears
setTimeout(() => doSomething(), 0);

// Run after microtasks (higher priority than setTimeout)
queueMicrotask(() => doSomething());

// Next tick in Node.js (before I/O)
process.nextTick(() => doSomething());
```

### Batch DOM Updates

```javascript
let pending = false;
const updates = [];

function scheduleUpdate(fn) {
  updates.push(fn);
  if (!pending) {
    pending = true;
    queueMicrotask(() => {
      updates.forEach(fn => fn());
      updates.length = 0;
      pending = false;
    });
  }
}
```

---

## See Also

- `async-patterns.md` — Async/await patterns
- `parallelism.md` — Web Workers
