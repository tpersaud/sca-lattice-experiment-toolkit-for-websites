# JavaScript — Web Workers

Offloading computation to background threads.

---

## Applies When

- Heavy computation blocking the main thread
- Processing large data sets
- Maintaining UI responsiveness during work

---

## Worker Types

| Type | Purpose | Scope |
|------|---------|-------|
| **Web Worker** | General background work | Single page |
| **Shared Worker** | Shared between tabs/windows | Same origin |
| **Service Worker** | Offline, caching, push | Same origin |

---

## Web Worker Basics

### Main Thread

```javascript
// Create worker
const worker = new Worker('./worker.js', { type: 'module' });

// Send data to worker
worker.postMessage({ data: largeArray, operation: 'sort' });

// Receive results
worker.onmessage = (event) => {
  const result = event.data;
  updateUI(result);
};

// Handle errors
worker.onerror = (error) => {
  console.error('Worker error:', error.message);
};

// Terminate when done
worker.terminate();
```

### Worker Script (worker.js)

```javascript
// Receive messages
self.onmessage = (event) => {
  const { data, operation } = event.data;
  
  let result;
  if (operation === 'sort') {
    result = data.sort((a, b) => a - b);
  }
  
  // Send result back
  self.postMessage(result);
};
```

---

## Transferable Objects

### Zero-Copy Transfer

```javascript
// Main thread
const buffer = new ArrayBuffer(1024 * 1024); // 1MB

// Transfer ownership (not copy)
worker.postMessage(buffer, [buffer]);

// buffer is now unusable in main thread (length = 0)
```

### When to Transfer

- Large `ArrayBuffer`
- `ImageBitmap`
- `OffscreenCanvas`
- `MessagePort`

---

## Worker Patterns

### Task Queue

```javascript
// main.js
class WorkerPool {
  constructor(workerUrl, poolSize = navigator.hardwareConcurrency) {
    this.workers = Array.from(
      { length: poolSize },
      () => new Worker(workerUrl, { type: 'module' })
    );
    this.queue = [];
    this.available = [...this.workers];
  }
  
  async execute(data) {
    return new Promise((resolve, reject) => {
      const task = { data, resolve, reject };
      
      if (this.available.length > 0) {
        this.runTask(task);
      } else {
        this.queue.push(task);
      }
    });
  }
  
  runTask(task) {
    const worker = this.available.pop();
    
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
      this.runTask(this.queue.shift());
    } else {
      this.available.push(worker);
    }
  }
}
```

### Progress Reporting

```javascript
// worker.js
self.onmessage = (event) => {
  const items = event.data;
  const results = [];
  
  for (let i = 0; i < items.length; i++) {
    results.push(processItem(items[i]));
    
    // Report progress every 10%
    if (i % Math.floor(items.length / 10) === 0) {
      self.postMessage({
        type: 'progress',
        percent: Math.round((i / items.length) * 100)
      });
    }
  }
  
  self.postMessage({ type: 'complete', results });
};
```

---

## Shared Workers

### Shared Across Tabs

```javascript
// Connect to shared worker
const worker = new SharedWorker('./shared-worker.js');

// Use port for communication
worker.port.onmessage = (e) => {
  console.log('Received:', e.data);
};

worker.port.postMessage('Hello from tab');
```

### Shared Worker Script

```javascript
// shared-worker.js
const connections = [];

self.onconnect = (e) => {
  const port = e.ports[0];
  connections.push(port);
  
  port.onmessage = (event) => {
    // Broadcast to all connections
    connections.forEach(p => {
      p.postMessage(event.data);
    });
  };
};
```

---

## When NOT to Use Workers

- Simple DOM manipulation (workers can't access DOM)
- Small, fast operations (overhead not worth it)
- Operations that need synchronous result

---

## Feature Detection

```javascript
if (typeof Worker !== 'undefined') {
  // Workers supported
  const worker = new Worker('./worker.js');
} else {
  // Fallback to main thread
  processOnMainThread(data);
}
```

---

## Checklist

- [ ] Use workers for operations > 50ms
- [ ] Transfer large buffers, don't copy
- [ ] Report progress for long operations
- [ ] Handle worker errors gracefully
- [ ] Terminate workers when done
- [ ] Feature detect before using

---

## See Also

- `async.md` — Async patterns on main thread
- `../../discipline/web-ui/performance.md` — INP optimization
