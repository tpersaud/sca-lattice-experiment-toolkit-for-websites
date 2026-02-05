# TypeScript — Enums

Enum patterns, alternatives, and when to use each.

---

## Applies When

- Defining a fixed set of named constants
- Creating type-safe state values
- Mapping between values and labels

---

## Enum Types

### Numeric Enums

```typescript
enum Direction {
  Up,    // 0
  Down,  // 1
  Left,  // 2
  Right  // 3
}

const move = Direction.Up; // 0
```

### String Enums (Preferred)

```typescript
enum Status {
  Pending = 'pending',
  Active = 'active',
  Completed = 'completed',
  Cancelled = 'cancelled'
}

const status: Status = Status.Pending; // 'pending'
```

### Const Enums

```typescript
const enum HttpMethod {
  GET = 'GET',
  POST = 'POST',
  PUT = 'PUT',
  DELETE = 'DELETE'
}

// Inlined at compile time (no runtime object)
const method = HttpMethod.GET; // Compiles to: const method = 'GET';
```

---

## Problems with Enums

### Numeric Enum Issues

```typescript
enum Status {
  Active,   // 0
  Inactive  // 1
}

// ❌ Allows any number (not type-safe)
const status: Status = 42; // No error!

// ❌ Reverse mapping creates larger bundles
console.log(Status[0]); // 'Active'
```

### Runtime Overhead

Regular enums create runtime objects:

```typescript
// This enum...
enum Color { Red, Green, Blue }

// Compiles to this JavaScript:
var Color;
(function (Color) {
  Color[Color["Red"] = 0] = "Red";
  Color[Color["Green"] = 1] = "Green";
  Color[Color["Blue"] = 2] = "Blue";
})(Color || (Color = {}));
```

---

## Recommended Alternatives

### Union Types (Best for Most Cases)

```typescript
// ✅ Preferred: Union of literals
type Status = 'pending' | 'active' | 'completed' | 'cancelled';

const status: Status = 'pending';
status = 'invalid'; // ❌ Error: not assignable

// Autocomplete works
function setStatus(s: Status) { }
setStatus('act'); // IDE suggests 'active'
```

### Object as Const

```typescript
// ✅ When you need both values and a runtime object
const Status = {
  Pending: 'pending',
  Active: 'active',
  Completed: 'completed',
  Cancelled: 'cancelled'
} as const;

type Status = typeof Status[keyof typeof Status];
// type Status = 'pending' | 'active' | 'completed' | 'cancelled'

// Usage
const status: Status = Status.Pending;
```

### Satisfies for Validation

```typescript
const HttpStatus = {
  OK: 200,
  Created: 201,
  BadRequest: 400,
  NotFound: 404,
  ServerError: 500
} as const satisfies Record<string, number>;

type HttpStatus = typeof HttpStatus[keyof typeof HttpStatus];
// type HttpStatus = 200 | 201 | 400 | 404 | 500
```

---

## When to Use Each

| Pattern | Use When |
|---------|----------|
| **Union types** | Simple set of string literals |
| **Object as const** | Need runtime lookup + type safety |
| **String enum** | Interop with code expecting enums |
| **Const enum** | Performance-critical, no reverse lookup |
| **Numeric enum** | ⚠️ Rarely — only for bitwise flags |

---

## Enum-Like Patterns

### Discriminated Union (State Machines)

```typescript
type State =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: User[] }
  | { status: 'error'; error: string };

function render(state: State) {
  switch (state.status) {
    case 'idle': return 'Ready';
    case 'loading': return 'Loading...';
    case 'success': return `Found ${state.data.length} users`;
    case 'error': return `Error: ${state.error}`;
  }
}
```

### Bitwise Flags (Numeric Enums OK)

```typescript
enum Permission {
  None = 0,
  Read = 1 << 0,    // 1
  Write = 1 << 1,   // 2
  Execute = 1 << 2, // 4
  All = Read | Write | Execute // 7
}

const userPermissions = Permission.Read | Permission.Write;

if (userPermissions & Permission.Write) {
  // User can write
}
```

---

## Migration from Enums

### Before (Enum)

```typescript
enum UserRole {
  Admin = 'admin',
  Editor = 'editor',
  Viewer = 'viewer'
}

function checkRole(role: UserRole) { }
checkRole(UserRole.Admin);
```

### After (Union + Object)

```typescript
const UserRole = {
  Admin: 'admin',
  Editor: 'editor',
  Viewer: 'viewer'
} as const;

type UserRole = typeof UserRole[keyof typeof UserRole];

function checkRole(role: UserRole) { }
checkRole(UserRole.Admin);  // Same API
checkRole('admin');         // Also works
```

---

## Checklist

- [ ] Prefer union types for simple string sets
- [ ] Use `as const` objects when runtime lookup needed
- [ ] Avoid numeric enums (except bitwise flags)
- [ ] Use string enums only for legacy/interop
- [ ] Consider `const enum` for bundle size

---

## See Also

- `advanced-types.md` — Discriminated unions
- `strictness.md` — Strict enum checks
