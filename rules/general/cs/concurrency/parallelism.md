# Parallelism in JavaScript

True multi-threaded execution with Web Workers.

---

## Concurrency vs Parallelism

| Concurrency | Parallelism |
|-------------|-------------|
| Multiple tasks in progress | Multiple tasks at same instant |
| Single thread, interleaved | Multiple threads |
| Event loop, async/await | Web Workers |

---

## Web Workers

Run JavaScript in background thread.

### Main Thread

```javascript
// Create worker
const worker = new Worker('worker.js');

// Send data
worker.postMessage({ type: 'PROCESS', data: largeArray });

// Receive results
worker.onmessage = (event) => {
  console.log('Result:', event.data);
};

// Handle errors
worker.onerror = (error) => {
  console.error('Worker error:', error);
};

// Terminate
worker.terminate();
```

### Worker Thread (worker.js)

```javascript
self.onmessage = (event) => {
  const { type, data } = event.data;
  
  if (type === 'PROCESS') {
    const result = heavyComputation(data);
    self.postMessage(result);
  }
};

function heavyComputation(arr) {
  return arr.map(x => x * x).reduce((a, b) => a + b, 0);
}
```

---

## Transferable Objects

Move data instead of copy (much faster for large data).

```javascript
// Main thread
const buffer = new ArrayBuffer(1024 * 1024);  // 1MB

// Transfer ownership (buffer becomes unusable in main)
worker.postMessage(buffer, [buffer]);
console.log(buffer.byteLength);  // 0 — transferred!

// Worker
self.onmessage = (e) => {
  const buffer = e.data;  // Now owned by worker
  // Process...
  self.postMessage(buffer, [buffer]);  // Transfer back
};
```

---

## SharedArrayBuffer

Shared memory between threads.

```javascript
// Main thread
const shared = new SharedArrayBuffer(1024);
const view = new Int32Array(shared);

worker.postMessage(shared);

// Worker
self.onmessage = (e) => {
  const view = new Int32Array(e.data);
  Atomics.add(view, 0, 1);  // Thread-safe increment
};

// Synchronization
Atomics.wait(view, 0, expectedValue);  // Block until change
Atomics.notify(view, 0, 1);            // Wake waiting threads
```

---

## Worker Pool

Reuse workers for multiple tasks.

```javascript
class WorkerPool {
  constructor(workerScript, poolSize = navigator.hardwareConcurrency) {
    this.workers = Array.from({ length: poolSize }, 
      () => new Worker(workerScript));
    this.queue = [];
    this.available = [...this.workers];
  }

  async execute(data) {
    return new Promise((resolve, reject) => {
      const task = { data, resolve, reject };
      
      if (this.available.length > 0) {
        this.runTask(this.available.pop(), task);
      } else {
        this.queue.push(task);
      }
    });
  }

  runTask(worker, task) {
    worker.onmessage = (e) => {
      task.resolve(e.data);
      this.releaseWorker(worker);
    };
    worker.onerror = (e) => {
      task.reject(e);
      this.releaseWorker(worker);
    };
    worker.postMessage(task.data);
  }

  releaseWorker(worker) {
    if (this.queue.length > 0) {
      this.runTask(worker, this.queue.shift());
    } else {
      this.available.push(worker);
    }
  }

  terminate() {
    this.workers.forEach(w => w.terminate());
  }
}

// Usage
const pool = new WorkerPool('compute.js', 4);
const results = await Promise.all(
  items.map(item => pool.execute(item))
);
```

---

## Use Cases

| Use Case | Solution |
|----------|----------|
| Heavy computation | Web Worker |
| Image processing | Web Worker + OffscreenCanvas |
| Data parsing | Web Worker |
| Real-time updates | SharedArrayBuffer |
| Background sync | Service Worker |

---

## Limitations

- No DOM access in workers
- Limited API availability
- Communication overhead
- Complexity

---

## See Also

- `event-loop.md` — Single-threaded async
- `async-patterns.md` — Async without workers
