# TypeScript — Advanced Types

Union types, discriminated unions, and type guards.

---

## Applies When

- Modeling data that can be multiple types
- Creating type-safe state machines
- Narrowing types at runtime

---

## Union Types

### Basic Union

```typescript
type StringOrNumber = string | number;

function format(value: StringOrNumber): string {
  if (typeof value === 'string') {
    return value.toUpperCase();
  }
  return value.toFixed(2);
}
```

### Literal Unions

```typescript
type Status = 'pending' | 'approved' | 'rejected';
type HttpMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';

function setStatus(status: Status) {
  // Only accepts the three valid strings
}

setStatus('pending');  // ✅
setStatus('unknown');  // ❌ Error
```

---

## Discriminated Unions

### The Pattern

Each variant has a common "discriminant" property with a literal type.

```typescript
type LoadingState = {
  status: 'loading';
};

type SuccessState = {
  status: 'success';
  data: User[];
};

type ErrorState = {
  status: 'error';
  error: string;
};

type State = LoadingState | SuccessState | ErrorState;
```

### Narrowing with Switch

```typescript
function render(state: State): string {
  switch (state.status) {
    case 'loading':
      return 'Loading...';
    case 'success':
      return `Found ${state.data.length} users`; // data is available
    case 'error':
      return `Error: ${state.error}`; // error is available
  }
}
```

### Exhaustiveness Checking

```typescript
function assertNever(x: never): never {
  throw new Error(`Unexpected value: ${x}`);
}

function render(state: State): string {
  switch (state.status) {
    case 'loading':
      return 'Loading...';
    case 'success':
      return `Found ${state.data.length} users`;
    case 'error':
      return `Error: ${state.error}`;
    default:
      return assertNever(state); // ❌ Error if case missed
  }
}
```

---

## Type Guards

### typeof Guard

```typescript
function process(value: string | number) {
  if (typeof value === 'string') {
    // value is string here
    return value.toUpperCase();
  }
  // value is number here
  return value * 2;
}
```

### instanceof Guard

```typescript
class Dog { bark() {} }
class Cat { meow() {} }

function speak(animal: Dog | Cat) {
  if (animal instanceof Dog) {
    animal.bark();
  } else {
    animal.meow();
  }
}
```

### in Operator

```typescript
interface Bird { fly(): void; }
interface Fish { swim(): void; }

function move(animal: Bird | Fish) {
  if ('fly' in animal) {
    animal.fly();
  } else {
    animal.swim();
  }
}
```

### Custom Type Guard

```typescript
interface User { type: 'user'; name: string; }
interface Admin { type: 'admin'; name: string; permissions: string[]; }

function isAdmin(person: User | Admin): person is Admin {
  return person.type === 'admin';
}

function greet(person: User | Admin) {
  if (isAdmin(person)) {
    console.log(`Admin ${person.name} with ${person.permissions.length} permissions`);
  } else {
    console.log(`User ${person.name}`);
  }
}
```

---

## Intersection Types

Combine multiple types into one.

```typescript
interface HasId { id: number; }
interface HasName { name: string; }
interface HasEmail { email: string; }

type User = HasId & HasName & HasEmail;

const user: User = {
  id: 1,
  name: 'Alice',
  email: 'alice@example.com'
};
```

---

## Type Assertions

### As Syntax (Preferred)

```typescript
const input = document.querySelector('#email') as HTMLInputElement;
input.value = 'test@example.com';
```

### When to Use

- When you know more than TypeScript
- After runtime checks that TS can't understand
- **Never** to bypass type errors without good reason

### Const Assertion

```typescript
// Without const assertion
const config = { host: 'localhost', port: 3000 };
// type: { host: string; port: number }

// With const assertion
const config = { host: 'localhost', port: 3000 } as const;
// type: { readonly host: 'localhost'; readonly port: 3000 }
```

---

## Index Signatures

```typescript
interface StringMap {
  [key: string]: string;
}

interface NumberKeyMap {
  [key: number]: User;
}

// Combine with known properties
interface Config {
  name: string;
  [key: string]: string | number; // Additional dynamic keys
}
```

---

## Common Patterns

### Result Type

```typescript
type Result<T, E = Error> = 
  | { success: true; data: T }
  | { success: false; error: E };

function divide(a: number, b: number): Result<number, string> {
  if (b === 0) {
    return { success: false, error: 'Division by zero' };
  }
  return { success: true, data: a / b };
}

const result = divide(10, 2);
if (result.success) {
  console.log(result.data); // number
} else {
  console.log(result.error); // string
}
```

### Builder Pattern with Chaining

```typescript
class QueryBuilder<T> {
  where<K extends keyof T>(key: K, value: T[K]): this {
    // ...
    return this;
  }
  
  orderBy<K extends keyof T>(key: K): this {
    // ...
    return this;
  }
}
```

---

## Checklist

- [ ] Use discriminated unions for state machines
- [ ] Add exhaustiveness checking with `assertNever`
- [ ] Use custom type guards for complex narrowing
- [ ] Prefer type guards over type assertions
- [ ] Use `as const` for literal inference

---

## See Also

- `generics.md` — Generic constraints with unions
- `strictness.md` — Strict null checks and narrowing
