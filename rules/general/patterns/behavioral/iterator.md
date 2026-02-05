# Iterator Pattern

Provide a way to access elements of a collection sequentially without exposing its underlying representation.

---

## Intent

Access elements of an aggregate object sequentially without exposing its internal structure.

## When to Use

- Traverse a collection without exposing internals
- Support multiple traversal methods
- Provide uniform interface for different collections
- Lazy evaluation of elements

---

## Structure

```
┌─────────────────┐      ┌─────────────────┐
│   Collection    │ ────▶│    Iterator     │
├─────────────────┤      ├─────────────────┤
│ + iterator()    │      │ + next()        │
└─────────────────┘      │ + hasNext()     │
                         └─────────────────┘
```

---

## Implementation

### Basic Iterator

```typescript
interface Iterator<T> {
  next(): { value: T; done: boolean } | { value: undefined; done: true };
  hasNext(): boolean;
}

interface Iterable<T> {
  iterator(): Iterator<T>;
}

class ArrayIterator<T> implements Iterator<T> {
  private index = 0;

  constructor(private items: T[]) {}

  next() {
    if (this.hasNext()) {
      return { value: this.items[this.index++], done: false as const };
    }
    return { value: undefined, done: true as const };
  }

  hasNext(): boolean {
    return this.index < this.items.length;
  }
}

class Collection<T> implements Iterable<T> {
  constructor(private items: T[]) {}

  iterator(): Iterator<T> {
    return new ArrayIterator(this.items);
  }
}

// Usage
const collection = new Collection([1, 2, 3, 4, 5]);
const iterator = collection.iterator();

while (iterator.hasNext()) {
  const { value } = iterator.next();
  console.log(value);
}
```

### JavaScript Iterator Protocol

```typescript
// Implement Symbol.iterator for for...of support
class Range {
  constructor(
    private start: number,
    private end: number,
    private step = 1
  ) {}

  *[Symbol.iterator](): Generator<number> {
    for (let i = this.start; i <= this.end; i += this.step) {
      yield i;
    }
  }
}

// Usage
const range = new Range(1, 10, 2);
for (const num of range) {
  console.log(num); // 1, 3, 5, 7, 9
}

// Works with spread, Array.from, etc.
const arr = [...range]; // [1, 3, 5, 7, 9]
```

### Tree Iterator

```typescript
interface TreeNode<T> {
  value: T;
  children: TreeNode<T>[];
}

// Depth-first iterator
function* depthFirst<T>(root: TreeNode<T>): Generator<T> {
  yield root.value;
  for (const child of root.children) {
    yield* depthFirst(child);
  }
}

// Breadth-first iterator
function* breadthFirst<T>(root: TreeNode<T>): Generator<T> {
  const queue: TreeNode<T>[] = [root];
  
  while (queue.length > 0) {
    const node = queue.shift()!;
    yield node.value;
    queue.push(...node.children);
  }
}

// Usage
const tree: TreeNode<string> = {
  value: 'root',
  children: [
    { value: 'a', children: [{ value: 'a1', children: [] }] },
    { value: 'b', children: [{ value: 'b1', children: [] }] },
  ],
};

console.log([...depthFirst(tree)]);   // ['root', 'a', 'a1', 'b', 'b1']
console.log([...breadthFirst(tree)]); // ['root', 'a', 'b', 'a1', 'b1']
```

### Paginated Iterator

```typescript
interface Page<T> {
  items: T[];
  hasMore: boolean;
  cursor?: string;
}

async function* paginate<T>(
  fetchPage: (cursor?: string) => Promise<Page<T>>
): AsyncGenerator<T> {
  let cursor: string | undefined;
  let hasMore = true;

  while (hasMore) {
    const page = await fetchPage(cursor);
    
    for (const item of page.items) {
      yield item;
    }

    hasMore = page.hasMore;
    cursor = page.cursor;
  }
}

// Usage
const users = paginate<User>(async (cursor) => {
  const response = await fetch(`/api/users?cursor=${cursor || ''}`);
  return response.json();
});

for await (const user of users) {
  console.log(user.name);
}
```

### Filter/Map Iterators

```typescript
function* filter<T>(
  iterable: Iterable<T>,
  predicate: (item: T) => boolean
): Generator<T> {
  for (const item of iterable) {
    if (predicate(item)) {
      yield item;
    }
  }
}

function* map<T, U>(
  iterable: Iterable<T>,
  transform: (item: T) => U
): Generator<U> {
  for (const item of iterable) {
    yield transform(item);
  }
}

function* take<T>(iterable: Iterable<T>, count: number): Generator<T> {
  let taken = 0;
  for (const item of iterable) {
    if (taken >= count) break;
    yield item;
    taken++;
  }
}

function* skip<T>(iterable: Iterable<T>, count: number): Generator<T> {
  let skipped = 0;
  for (const item of iterable) {
    if (skipped < count) {
      skipped++;
      continue;
    }
    yield item;
  }
}

// Compose iterators
const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

const result = [...take(
  map(
    filter(numbers, n => n % 2 === 0),
    n => n * n
  ),
  3
)]; // [4, 16, 36]
```

### Lazy Evaluation

```typescript
class LazySequence<T> {
  constructor(private generator: () => Generator<T>) {}

  filter(predicate: (item: T) => boolean): LazySequence<T> {
    const gen = this.generator;
    return new LazySequence(function* () {
      for (const item of gen()) {
        if (predicate(item)) yield item;
      }
    });
  }

  map<U>(transform: (item: T) => U): LazySequence<U> {
    const gen = this.generator;
    return new LazySequence(function* () {
      for (const item of gen()) {
        yield transform(item);
      }
    });
  }

  take(count: number): LazySequence<T> {
    const gen = this.generator;
    return new LazySequence(function* () {
      let taken = 0;
      for (const item of gen()) {
        if (taken >= count) break;
        yield item;
        taken++;
      }
    });
  }

  toArray(): T[] {
    return [...this.generator()];
  }

  *[Symbol.iterator](): Generator<T> {
    yield* this.generator();
  }
}

// Infinite sequence
function* naturals(): Generator<number> {
  let n = 1;
  while (true) {
    yield n++;
  }
}

// Usage - nothing computed until toArray()
const result = new LazySequence(naturals)
  .filter(n => n % 2 === 0)  // Even numbers
  .map(n => n * n)           // Squared
  .take(5)                   // First 5
  .toArray();                // [4, 16, 36, 64, 100]
```

### Circular Iterator

```typescript
function* circular<T>(items: T[]): Generator<T> {
  let index = 0;
  while (true) {
    yield items[index];
    index = (index + 1) % items.length;
  }
}

// Usage - round-robin load balancer
const servers = ['server1', 'server2', 'server3'];
const serverIterator = circular(servers);

function getNextServer(): string {
  return serverIterator.next().value;
}

console.log(getNextServer()); // server1
console.log(getNextServer()); // server2
console.log(getNextServer()); // server3
console.log(getNextServer()); // server1 (wraps around)
```

---

## Trade-offs

### Pros

- **Single Responsibility** — Traversal logic separate from collection
- **Open/Closed** — Add new iterators without changing collection
- **Lazy** — Compute values on demand
- **Uniform** — Same interface for different collections

### Cons

- **Overhead** — Simple arrays don't need iterators
- **State** — Iterators maintain position state
- **One-way** — Standard iterators go forward only

---

## Built-in Iterables

```typescript
// Arrays
for (const item of [1, 2, 3]) { }

// Strings
for (const char of 'hello') { }

// Maps
for (const [key, value] of new Map()) { }

// Sets
for (const item of new Set()) { }

// Generators
function* gen() { yield 1; yield 2; }
for (const item of gen()) { }
```

---

## Related Patterns

- **Composite** — Iterate over tree structures
- **Visitor** — Operations on elements during iteration
- **Factory** — Create appropriate iterator

---

## See Also

- `../structural/composite.md` — Tree traversal
- `observer.md` — Push vs pull models
