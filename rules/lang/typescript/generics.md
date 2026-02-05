# TypeScript — Generics

Generic types, constraints, and utility types.

---

## Applies When

- Creating reusable functions or classes
- Working with collections of any type
- Building type-safe abstractions

---

## Basic Generics

### Generic Function

```typescript
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

const num = first([1, 2, 3]);       // number | undefined
const str = first(['a', 'b', 'c']); // string | undefined
```

### Generic Interface

```typescript
interface Response<T> {
  data: T;
  status: number;
  message: string;
}

const userResponse: Response<User> = {
  data: { id: 1, name: 'Alice' },
  status: 200,
  message: 'OK'
};
```

### Generic Class

```typescript
class Stack<T> {
  private items: T[] = [];
  
  push(item: T): void {
    this.items.push(item);
  }
  
  pop(): T | undefined {
    return this.items.pop();
  }
}

const numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push('two'); // ❌ Error
```

---

## Generic Constraints

### Extend Interface

```typescript
interface HasId {
  id: number;
}

function findById<T extends HasId>(items: T[], id: number): T | undefined {
  return items.find(item => item.id === id);
}

// Works with any type that has 'id'
findById([{ id: 1, name: 'A' }], 1);
findById([{ id: 1 }], 1);
findById([{ name: 'A' }], 1); // ❌ Error: missing 'id'
```

### Multiple Constraints

```typescript
interface HasId { id: number; }
interface HasName { name: string; }

function display<T extends HasId & HasName>(item: T): string {
  return `${item.id}: ${item.name}`;
}
```

### Key Constraints

```typescript
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: 'Alice' };
getProperty(user, 'name');    // string
getProperty(user, 'age');     // ❌ Error: 'age' not in User
```

---

## Built-in Utility Types

### Partial<T>

Make all properties optional.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

function updateUser(id: number, updates: Partial<User>) {
  // updates can have any subset of User properties
}

updateUser(1, { name: 'Bob' }); // ✅ Only updating name
```

### Required<T>

Make all properties required.

```typescript
interface Config {
  host?: string;
  port?: number;
}

const fullConfig: Required<Config> = {
  host: 'localhost',
  port: 3000
}; // Both required now
```

### Pick<T, K>

Select specific properties.

```typescript
type UserPreview = Pick<User, 'id' | 'name'>;
// { id: number; name: string }
```

### Omit<T, K>

Exclude specific properties.

```typescript
type UserWithoutEmail = Omit<User, 'email'>;
// { id: number; name: string }
```

### Record<K, V>

Create object type with specific keys and value type.

```typescript
type UserRoles = Record<string, 'admin' | 'user' | 'guest'>;

const roles: UserRoles = {
  alice: 'admin',
  bob: 'user'
};
```

### Readonly<T>

Make all properties readonly.

```typescript
const config: Readonly<Config> = { host: 'localhost' };
config.host = 'other'; // ❌ Error: cannot assign to readonly
```

---

## Advanced Patterns

### Conditional Types

```typescript
type NonNullable<T> = T extends null | undefined ? never : T;

type A = NonNullable<string | null>; // string
```

### Mapped Types

```typescript
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};

type NullableUser = Nullable<User>;
// { id: number | null; name: string | null; email: string | null }
```

### Template Literal Types

```typescript
type EventName = 'click' | 'focus' | 'blur';
type Handler = `on${Capitalize<EventName>}`;
// 'onClick' | 'onFocus' | 'onBlur'
```

---

## Common Patterns

### Factory Function

```typescript
function createEntity<T extends { id: number }>(data: Omit<T, 'id'>): T {
  return { ...data, id: generateId() } as T;
}
```

### Type-Safe Event Emitter

```typescript
type EventMap = {
  userCreated: User;
  orderPlaced: Order;
};

class Emitter<T extends Record<string, unknown>> {
  on<K extends keyof T>(event: K, handler: (data: T[K]) => void): void {
    // ...
  }
  
  emit<K extends keyof T>(event: K, data: T[K]): void {
    // ...
  }
}

const emitter = new Emitter<EventMap>();
emitter.on('userCreated', (user) => { /* user is User */ });
```

---

## Checklist

- [ ] Use generics for reusable type-safe functions
- [ ] Add constraints when types need specific properties
- [ ] Use utility types (`Partial`, `Pick`, `Omit`) over manual types
- [ ] Prefer inference over explicit type parameters when possible

---

## See Also

- `strictness.md` — Strict mode configuration
- `advanced-types.md` — Union types, type guards
