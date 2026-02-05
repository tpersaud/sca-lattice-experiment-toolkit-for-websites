# Proxy Pattern

Provide a surrogate or placeholder for another object to control access.

---

## Intent

Control access to an object by providing a substitute that manages how and when the real object is accessed.

## When to Use

- Lazy initialization (virtual proxy)
- Access control (protection proxy)
- Caching (caching proxy)
- Logging/monitoring (logging proxy)
- Remote object access (remote proxy)

---

## Structure

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ▼
┌─────────────┐      ┌─────────────┐
│   Subject   │◀─────│    Proxy    │
└──────┬──────┘      └──────┬──────┘
       ▲                    │
       │                    │
┌──────┴──────┐             │
│ RealSubject │◀────────────┘
└─────────────┘
```

---

## Implementation

### Lazy Loading Proxy

```typescript
interface Image {
  display(): void;
  getSize(): { width: number; height: number };
}

// Heavy object
class RealImage implements Image {
  private data: ImageData;

  constructor(private filename: string) {
    this.loadFromDisk(); // Expensive operation
  }

  private loadFromDisk(): void {
    console.log(`Loading ${this.filename} from disk...`);
    // Simulate loading
    this.data = { /* ... */ };
  }

  display(): void {
    console.log(`Displaying ${this.filename}`);
  }

  getSize(): { width: number; height: number } {
    return { width: this.data.width, height: this.data.height };
  }
}

// Proxy - delays loading until needed
class ImageProxy implements Image {
  private realImage: RealImage | null = null;

  constructor(private filename: string) {}

  private getRealImage(): RealImage {
    if (!this.realImage) {
      this.realImage = new RealImage(this.filename);
    }
    return this.realImage;
  }

  display(): void {
    this.getRealImage().display();
  }

  getSize(): { width: number; height: number } {
    return this.getRealImage().getSize();
  }
}

// Usage
const images: Image[] = [
  new ImageProxy('photo1.jpg'),
  new ImageProxy('photo2.jpg'),
  new ImageProxy('photo3.jpg'),
];

// Images not loaded yet
images[0].display(); // Now photo1.jpg loads
```

### Caching Proxy

```typescript
interface DataService {
  fetchUser(id: string): Promise<User>;
  fetchUsers(): Promise<User[]>;
}

class ApiDataService implements DataService {
  async fetchUser(id: string): Promise<User> {
    const response = await fetch(`/api/users/${id}`);
    return response.json();
  }

  async fetchUsers(): Promise<User[]> {
    const response = await fetch('/api/users');
    return response.json();
  }
}

class CachingProxy implements DataService {
  private cache = new Map<string, { data: unknown; expiry: number }>();
  private ttl = 60000; // 1 minute

  constructor(private service: DataService) {}

  async fetchUser(id: string): Promise<User> {
    const key = `user:${id}`;
    const cached = this.getFromCache<User>(key);
    
    if (cached) return cached;

    const user = await this.service.fetchUser(id);
    this.setCache(key, user);
    return user;
  }

  async fetchUsers(): Promise<User[]> {
    const key = 'users:all';
    const cached = this.getFromCache<User[]>(key);
    
    if (cached) return cached;

    const users = await this.service.fetchUsers();
    this.setCache(key, users);
    return users;
  }

  private getFromCache<T>(key: string): T | null {
    const entry = this.cache.get(key);
    if (entry && entry.expiry > Date.now()) {
      return entry.data as T;
    }
    this.cache.delete(key);
    return null;
  }

  private setCache(key: string, data: unknown): void {
    this.cache.set(key, { data, expiry: Date.now() + this.ttl });
  }

  invalidate(pattern?: string): void {
    if (!pattern) {
      this.cache.clear();
      return;
    }
    for (const key of this.cache.keys()) {
      if (key.includes(pattern)) {
        this.cache.delete(key);
      }
    }
  }
}

// Usage
const service: DataService = new CachingProxy(new ApiDataService());
const user1 = await service.fetchUser('123'); // API call
const user2 = await service.fetchUser('123'); // From cache
```

### Access Control Proxy

```typescript
interface Document {
  read(): string;
  write(content: string): void;
  delete(): void;
}

class RealDocument implements Document {
  constructor(private content: string) {}

  read(): string {
    return this.content;
  }

  write(content: string): void {
    this.content = content;
  }

  delete(): void {
    this.content = '';
  }
}

type Role = 'viewer' | 'editor' | 'admin';

class ProtectedDocumentProxy implements Document {
  constructor(
    private document: Document,
    private userRole: Role
  ) {}

  read(): string {
    // Everyone can read
    return this.document.read();
  }

  write(content: string): void {
    if (this.userRole === 'viewer') {
      throw new Error('Access denied: viewers cannot write');
    }
    this.document.write(content);
  }

  delete(): void {
    if (this.userRole !== 'admin') {
      throw new Error('Access denied: only admins can delete');
    }
    this.document.delete();
  }
}

// Usage
const doc = new RealDocument('Hello World');
const viewerDoc = new ProtectedDocumentProxy(doc, 'viewer');
const editorDoc = new ProtectedDocumentProxy(doc, 'editor');

viewerDoc.read();     // OK
viewerDoc.write('x'); // Error: Access denied
editorDoc.write('x'); // OK
editorDoc.delete();   // Error: Access denied
```

### Logging Proxy

```typescript
interface UserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<void>;
  delete(id: string): Promise<void>;
}

class LoggingProxy implements UserRepository {
  constructor(
    private repository: UserRepository,
    private logger: Logger
  ) {}

  async findById(id: string): Promise<User | null> {
    this.logger.info(`Finding user by id: ${id}`);
    const start = Date.now();
    
    try {
      const user = await this.repository.findById(id);
      this.logger.info(`Found user ${id} in ${Date.now() - start}ms`);
      return user;
    } catch (error) {
      this.logger.error(`Error finding user ${id}`, error);
      throw error;
    }
  }

  async save(user: User): Promise<void> {
    this.logger.info(`Saving user: ${user.id}`);
    const start = Date.now();
    
    try {
      await this.repository.save(user);
      this.logger.info(`Saved user ${user.id} in ${Date.now() - start}ms`);
    } catch (error) {
      this.logger.error(`Error saving user ${user.id}`, error);
      throw error;
    }
  }

  async delete(id: string): Promise<void> {
    this.logger.warn(`Deleting user: ${id}`);
    await this.repository.delete(id);
    this.logger.info(`Deleted user: ${id}`);
  }
}
```

### JavaScript Proxy Object

```typescript
// Built-in Proxy for reactive data
function reactive<T extends object>(target: T): T {
  const handlers: Set<() => void> = new Set();

  return new Proxy(target, {
    get(obj, prop) {
      // Track access
      return Reflect.get(obj, prop);
    },

    set(obj, prop, value) {
      const result = Reflect.set(obj, prop, value);
      // Trigger reactivity
      handlers.forEach(handler => handler());
      return result;
    },
  });
}

// Validation proxy
function validated<T extends object>(
  target: T,
  validators: Partial<Record<keyof T, (value: unknown) => boolean>>
): T {
  return new Proxy(target, {
    set(obj, prop, value) {
      const validator = validators[prop as keyof T];
      if (validator && !validator(value)) {
        throw new Error(`Invalid value for ${String(prop)}`);
      }
      return Reflect.set(obj, prop, value);
    },
  });
}

// Usage
const user = validated(
  { name: '', age: 0 },
  {
    name: (v) => typeof v === 'string' && v.length > 0,
    age: (v) => typeof v === 'number' && v >= 0,
  }
);

user.name = 'John'; // OK
user.age = -1;      // Error: Invalid value for age
```

---

## Trade-offs

### Pros

- **Lazy Loading** — Defer expensive operations
- **Access Control** — Enforce security rules
- **Caching** — Improve performance
- **Logging** — Add monitoring without modifying original
- **Transparent** — Same interface as real object

### Cons

- **Overhead** — Extra layer of indirection
- **Complexity** — More classes to maintain
- **Debugging** — Can hide real object behavior

---

## Related Patterns

- **Decorator** — Adds behavior, Proxy controls access
- **Adapter** — Changes interface
- **Facade** — Simplifies interface

---

## See Also

- `decorator.md` — Similar structure, different purpose
- `adapter.md` — Interface conversion
