# Observer Pattern

Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified.

---

## Intent

Establish a subscription mechanism to allow multiple objects to listen and react to events happening in another object.

## When to Use

- Changes to one object require changing others
- Object should notify others without knowing who they are
- Decoupled event-driven communication
- Pub/sub systems

---

## Structure

```
┌─────────────────┐
│    Subject      │
├─────────────────┤
│ - observers[]   │
│ + attach()      │
│ + detach()      │
│ + notify()      │
└────────┬────────┘
         │ notifies
         ▼
┌─────────────────┐
│    Observer     │
├─────────────────┤
│ + update()      │
└─────────────────┘
```

---

## Implementation

### Event Emitter

```typescript
type EventHandler<T = unknown> = (data: T) => void;

class EventEmitter {
  private events = new Map<string, Set<EventHandler>>();

  on<T>(event: string, handler: EventHandler<T>): () => void {
    if (!this.events.has(event)) {
      this.events.set(event, new Set());
    }
    this.events.get(event)!.add(handler as EventHandler);

    // Return unsubscribe function
    return () => this.off(event, handler);
  }

  off<T>(event: string, handler: EventHandler<T>): void {
    this.events.get(event)?.delete(handler as EventHandler);
  }

  emit<T>(event: string, data: T): void {
    this.events.get(event)?.forEach((handler) => {
      try {
        handler(data);
      } catch (error) {
        console.error(`Error in event handler for ${event}:`, error);
      }
    });
  }

  once<T>(event: string, handler: EventHandler<T>): () => void {
    const wrapper: EventHandler<T> = (data) => {
      this.off(event, wrapper);
      handler(data);
    };
    return this.on(event, wrapper);
  }
}

// Usage
const emitter = new EventEmitter();

const unsubscribe = emitter.on('user:login', (user: User) => {
  console.log('User logged in:', user.name);
});

emitter.emit('user:login', { id: 1, name: 'John' });
unsubscribe();
```

### Typed Event Emitter

```typescript
interface Events {
  'user:login': { userId: string; timestamp: Date };
  'user:logout': { userId: string };
  'message:received': { from: string; content: string };
  error: Error;
}

class TypedEventEmitter<T extends Record<string, unknown>> {
  private events = new Map<keyof T, Set<(data: unknown) => void>>();

  on<K extends keyof T>(event: K, handler: (data: T[K]) => void): () => void {
    if (!this.events.has(event)) {
      this.events.set(event, new Set());
    }
    this.events.get(event)!.add(handler as (data: unknown) => void);
    return () => this.off(event, handler);
  }

  off<K extends keyof T>(event: K, handler: (data: T[K]) => void): void {
    this.events.get(event)?.delete(handler as (data: unknown) => void);
  }

  emit<K extends keyof T>(event: K, data: T[K]): void {
    this.events.get(event)?.forEach((handler) => handler(data));
  }
}

// Usage - fully typed
const events = new TypedEventEmitter<Events>();

events.on('user:login', ({ userId, timestamp }) => {
  // TypeScript knows the shape
  console.log(`User ${userId} logged in at ${timestamp}`);
});

events.emit('user:login', { userId: '123', timestamp: new Date() });
// events.emit('user:login', { wrong: 'shape' }); // Type error!
```

### State Store (Redux-like)

```typescript
type Reducer<S, A> = (state: S, action: A) => S;
type Listener = () => void;

class Store<S, A> {
  private state: S;
  private listeners = new Set<Listener>();

  constructor(
    private reducer: Reducer<S, A>,
    initialState: S,
  ) {
    this.state = initialState;
  }

  getState(): S {
    return this.state;
  }

  dispatch(action: A): void {
    this.state = this.reducer(this.state, action);
    this.listeners.forEach((listener) => listener());
  }

  subscribe(listener: Listener): () => void {
    this.listeners.add(listener);
    return () => this.listeners.delete(listener);
  }
}

// Usage
interface State {
  count: number;
}

type Action =
  | { type: 'INCREMENT' }
  | { type: 'DECREMENT' }
  | { type: 'SET'; payload: number };

const reducer: Reducer<State, Action> = (state, action) => {
  switch (action.type) {
    case 'INCREMENT':
      return { count: state.count + 1 };
    case 'DECREMENT':
      return { count: state.count - 1 };
    case 'SET':
      return { count: action.payload };
    default:
      return state;
  }
};

const store = new Store(reducer, { count: 0 });

const unsubscribe = store.subscribe(() => {
  console.log('State changed:', store.getState());
});

store.dispatch({ type: 'INCREMENT' }); // State changed: { count: 1 }
store.dispatch({ type: 'SET', payload: 10 }); // State changed: { count: 10 }
```

### Observable Value

```typescript
class Observable<T> {
  private observers = new Set<(value: T) => void>();

  constructor(private value: T) {}

  get(): T {
    return this.value;
  }

  set(value: T): void {
    if (this.value !== value) {
      this.value = value;
      this.notify();
    }
  }

  subscribe(observer: (value: T) => void): () => void {
    this.observers.add(observer);
    observer(this.value); // Emit current value immediately
    return () => this.observers.delete(observer);
  }

  private notify(): void {
    this.observers.forEach((observer) => observer(this.value));
  }
}

// Usage
const count = new Observable(0);

count.subscribe((value) => {
  console.log('Count is now:', value);
});

count.set(1); // Count is now: 1
count.set(2); // Count is now: 2
count.set(2); // No output (value unchanged)
```

### DOM Event Observer

```typescript
class DOMObserver {
  private observers = new Map<string, Set<(event: Event) => void>>();
  private element: HTMLElement;

  constructor(selector: string) {
    this.element = document.querySelector(selector)!;
  }

  on(event: string, handler: (event: Event) => void): () => void {
    if (!this.observers.has(event)) {
      this.observers.set(event, new Set());
      // Attach actual DOM listener once per event type
      this.element.addEventListener(event, (e) => {
        this.observers.get(event)?.forEach((h) => h(e));
      });
    }
    this.observers.get(event)!.add(handler);
    return () => this.observers.get(event)?.delete(handler);
  }
}

// Usage
const button = new DOMObserver('#myButton');

button.on('click', (e) => console.log('Clicked!', e));
button.on('click', (e) => analytics.track('button_click'));
```

### React Hook Pattern

```typescript
// Custom hook that observes external state
function useObservable<T>(observable: Observable<T>): T {
  const [value, setValue] = useState(observable.get());

  useEffect(() => {
    return observable.subscribe(setValue);
  }, [observable]);

  return value;
}

// Usage in component
function Counter() {
  const count = useObservable(countObservable);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => countObservable.set(count + 1)}>+</button>
    </div>
  );
}
```

---

## Trade-offs

### Pros

- **Loose Coupling** — Subject doesn't know observers
- **Open/Closed** — Add observers without changing subject
- **Dynamic** — Subscribe/unsubscribe at runtime
- **Broadcast** — One-to-many communication

### Cons

- **Memory Leaks** — Forgotten subscriptions
- **Order** — Notification order not guaranteed
- **Performance** — Many observers can be slow
- **Debugging** — Hard to trace event flow

---

## Best Practices

```typescript
// ✅ Always unsubscribe
useEffect(() => {
  const unsubscribe = store.subscribe(handler);
  return unsubscribe; // Cleanup
}, []);

// ✅ Use WeakRef for optional observers
class WeakObservable<T> {
  private observers = new Set<WeakRef<(value: T) => void>>();
  // Observers can be garbage collected
}

// ✅ Batch notifications
class BatchedObservable<T> {
  private pending = false;

  private notify(): void {
    if (this.pending) return;
    this.pending = true;
    queueMicrotask(() => {
      this.pending = false;
      this.observers.forEach((o) => o(this.value));
    });
  }
}
```

---

## Related Patterns

- **Mediator** — Centralizes communication
- **Command** — Encapsulates requests
- **State** — State changes trigger notifications

---

## See Also

- `../creational/singleton.md` — Event bus often singleton
- `strategy.md` — Swap notification strategies
- `../../cs/reactive/README.md` — Reactive programming extends Observer with operators + lifecycle
