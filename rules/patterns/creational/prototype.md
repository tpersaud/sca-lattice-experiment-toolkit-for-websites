# Prototype Pattern

Create new objects by cloning existing ones.

---

## Intent

Specify the kinds of objects to create using a prototypical instance, and create new objects by copying this prototype.

## When to Use

- Object creation is expensive
- Objects have many shared properties with slight variations
- You need deep copies of complex objects
- Runtime configuration of object instances

---

## Structure

```
┌─────────────────┐
│    Prototype    │
├─────────────────┤
│ + clone()       │
└────────┬────────┘
         │
   ┌─────┴─────┐
   ▼           ▼
┌─────────┐ ┌─────────┐
│ Proto1  │ │ Proto2  │
└─────────┘ └─────────┘
```

---

## Implementation

### Basic Clone

```typescript
interface Prototype<T> {
  clone(): T;
}

class Document implements Prototype<Document> {
  constructor(
    public title: string,
    public content: string,
    public metadata: { author: string; created: Date }
  ) {}

  clone(): Document {
    return new Document(
      this.title,
      this.content,
      { ...this.metadata, created: new Date() }
    );
  }
}

// Usage
const template = new Document(
  'Report Template',
  'Introduction...',
  { author: 'System', created: new Date() }
);

const report1 = template.clone();
report1.title = 'Q1 Report';

const report2 = template.clone();
report2.title = 'Q2 Report';
```

### Deep Clone Utility

```typescript
function deepClone<T>(obj: T): T {
  // Handle primitives
  if (obj === null || typeof obj !== 'object') {
    return obj;
  }

  // Handle Date
  if (obj instanceof Date) {
    return new Date(obj.getTime()) as T;
  }

  // Handle Array
  if (Array.isArray(obj)) {
    return obj.map(item => deepClone(item)) as T;
  }

  // Handle Map
  if (obj instanceof Map) {
    return new Map(
      Array.from(obj.entries()).map(([k, v]) => [deepClone(k), deepClone(v)])
    ) as T;
  }

  // Handle Set
  if (obj instanceof Set) {
    return new Set(Array.from(obj).map(item => deepClone(item))) as T;
  }

  // Handle Object
  const cloned = Object.create(Object.getPrototypeOf(obj));
  for (const key of Object.keys(obj)) {
    cloned[key] = deepClone((obj as Record<string, unknown>)[key]);
  }
  return cloned;
}

// Usage
const original = {
  name: 'John',
  settings: { theme: 'dark', notifications: true },
  history: [1, 2, 3],
};

const clone = deepClone(original);
clone.settings.theme = 'light'; // Doesn't affect original
```

### Structured Clone (Modern)

```typescript
// Built-in deep clone (Node 17+, modern browsers)
const clone = structuredClone(original);

// With transfer (move, not copy)
const buffer = new ArrayBuffer(1024);
const clone = structuredClone({ data: buffer }, { transfer: [buffer] });
```

### Prototype Registry

```typescript
interface Shape {
  type: string;
  x: number;
  y: number;
  clone(): Shape;
}

class Circle implements Shape {
  type = 'circle';
  constructor(public x: number, public y: number, public radius: number) {}
  
  clone(): Circle {
    return new Circle(this.x, this.y, this.radius);
  }
}

class Rectangle implements Shape {
  type = 'rectangle';
  constructor(
    public x: number,
    public y: number,
    public width: number,
    public height: number
  ) {}
  
  clone(): Rectangle {
    return new Rectangle(this.x, this.y, this.width, this.height);
  }
}

// Prototype registry
class ShapeRegistry {
  private prototypes = new Map<string, Shape>();

  register(key: string, prototype: Shape): void {
    this.prototypes.set(key, prototype);
  }

  create(key: string): Shape {
    const prototype = this.prototypes.get(key);
    if (!prototype) {
      throw new Error(`Unknown shape: ${key}`);
    }
    return prototype.clone();
  }
}

// Usage
const registry = new ShapeRegistry();
registry.register('small-circle', new Circle(0, 0, 10));
registry.register('large-circle', new Circle(0, 0, 100));
registry.register('square', new Rectangle(0, 0, 50, 50));

const shape1 = registry.create('small-circle');
const shape2 = registry.create('square');
```

### State Snapshots

```typescript
interface State {
  data: Record<string, unknown>;
  timestamp: Date;
}

class StateManager {
  private history: State[] = [];
  private current: State = { data: {}, timestamp: new Date() };

  getState(): Readonly<State> {
    return this.current;
  }

  setState(updates: Partial<State['data']>): void {
    // Save snapshot before change
    this.history.push(structuredClone(this.current));
    
    this.current = {
      data: { ...this.current.data, ...updates },
      timestamp: new Date(),
    };
  }

  undo(): boolean {
    const previous = this.history.pop();
    if (previous) {
      this.current = previous;
      return true;
    }
    return false;
  }

  getSnapshot(): State {
    return structuredClone(this.current);
  }
}

// Usage
const manager = new StateManager();
manager.setState({ count: 1 });
manager.setState({ count: 2 });

const snapshot = manager.getSnapshot();
manager.undo();
console.log(manager.getState().data.count); // 1
```

### Form State Clone

```typescript
interface FormState {
  values: Record<string, unknown>;
  errors: Record<string, string>;
  touched: Record<string, boolean>;
  dirty: boolean;
}

class Form {
  private initial: FormState;
  private state: FormState;

  constructor(initialValues: Record<string, unknown>) {
    this.initial = {
      values: initialValues,
      errors: {},
      touched: {},
      dirty: false,
    };
    this.state = structuredClone(this.initial);
  }

  setValue(field: string, value: unknown): void {
    this.state.values[field] = value;
    this.state.touched[field] = true;
    this.state.dirty = true;
  }

  reset(): void {
    this.state = structuredClone(this.initial);
  }

  getState(): FormState {
    return structuredClone(this.state);
  }
}

// Usage
const form = new Form({ name: '', email: '' });
form.setValue('name', 'John');
console.log(form.getState().dirty); // true
form.reset();
console.log(form.getState().dirty); // false
```

---

## JS/TS Clone Methods

| Method | Depth | Handles |
|--------|-------|---------|
| `{ ...obj }` | Shallow | Objects |
| `[...arr]` | Shallow | Arrays |
| `Object.assign()` | Shallow | Objects |
| `JSON.parse(JSON.stringify())` | Deep | JSON-safe only |
| `structuredClone()` | Deep | Most types |
| Custom `clone()` | Deep | Everything |

### Limitations

```typescript
// JSON clone - loses functions, dates, undefined
const obj = { fn: () => {}, date: new Date(), undef: undefined };
JSON.parse(JSON.stringify(obj)); // { date: "2024-..." }

// Spread - shallow only
const nested = { a: { b: 1 } };
const clone = { ...nested };
clone.a.b = 2; // Also changes nested.a.b!

// structuredClone - best general purpose
const clone = structuredClone(nested);
clone.a.b = 2; // nested.a.b unchanged
```

---

## Trade-offs

### Pros

- **Performance** — Faster than creating from scratch
- **Flexibility** — Clone and modify vs create new
- **Encapsulation** — Clone logic in object itself
- **Immutability** — Easy to create immutable copies

### Cons

- **Deep Clone Complexity** — Circular references, special types
- **Memory** — Each clone uses memory
- **Identity** — Clones are different objects

---

## Related Patterns

- **Factory** — Create new vs clone existing
- **Memento** — Store state for restoration
- **Builder** — Complex construction

---

## See Also

- `factory.md` — Alternative creation approach
- `../behavioral/command.md` — Undo/redo with clones
