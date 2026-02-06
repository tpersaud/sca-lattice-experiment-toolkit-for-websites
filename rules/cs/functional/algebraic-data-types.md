# Algebraic Data Types

Model data with product types (AND) and sum types (OR).

---

## What Are Algebraic Data Types?

Algebraic Data Types (ADTs) are composite types formed by combining other types. The "algebraic" refers to the mathematical operations used to combine them:

- **Product types** — A AND B (tuples, records, objects)
- **Sum types** — A OR B (discriminated unions, tagged unions)

---

## Product Types (AND)

A product type contains **all** of its fields. The number of possible values is the **product** of each field's possibilities.

```typescript
// Product type — has name AND age AND active
type User = {
  name: string; // infinite possibilities
  age: number; // infinite possibilities
  active: boolean; // 2 possibilities
};

// Tuple — has first AND second
type Pair = [string, number];

// The "product" is the combination of ALL fields
// A User must have ALL three fields to be valid
```

### Practical Product Types

```typescript
// API response shape
type ApiConfig = {
  baseUrl: string;
  timeout: number;
  retries: number;
  headers: Record<string, string>;
};

// Component props
type ButtonProps = {
  label: string;
  onClick: () => void;
  disabled: boolean;
  variant: 'primary' | 'secondary';
};
```

---

## Sum Types (OR)

A sum type is **one of** several variants. The number of possible values is the **sum** of each variant's possibilities.

```typescript
// Sum type — is Loading OR Error OR Success
type RemoteData<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'error'; error: string }
  | { status: 'success'; data: T };

// Can ONLY be one variant at a time
// The `status` field is the discriminant (tag)
```

### Discriminated Unions in TypeScript

The **discriminant** is a literal type field shared by all variants:

```typescript
// Action types — discriminated by `type`
type UserAction =
  | { type: 'FETCH_USERS' }
  | { type: 'FETCH_USERS_SUCCESS'; payload: User[] }
  | { type: 'FETCH_USERS_ERROR'; error: string }
  | { type: 'UPDATE_USER'; payload: { id: string; changes: Partial<User> } };

// Shape types — discriminated by `kind`
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'rectangle'; width: number; height: number }
  | { kind: 'triangle'; base: number; height: number };
```

---

## Pattern Matching (Narrowing)

TypeScript narrows the type based on the discriminant:

```typescript
// ✅ Exhaustive switch — compiler ensures all variants handled
function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius ** 2;
    case 'rectangle':
      return shape.width * shape.height; // TS knows width/height exist
    case 'triangle':
      return 0.5 * shape.base * shape.height;
  }
}

// ✅ Exhaustive check helper — compile error if a variant is missed
function assertNever(x: never): never {
  throw new Error(`Unexpected value: ${x}`);
}

function handleAction(action: UserAction): void {
  switch (action.type) {
    case 'FETCH_USERS':
      // start loading
      return;
    case 'FETCH_USERS_SUCCESS':
      // store action.payload (User[])
      return;
    case 'FETCH_USERS_ERROR':
      // store action.error (string)
      return;
    case 'UPDATE_USER':
      // apply action.payload.changes
      return;
    default:
      assertNever(action); // Compile error if new variant added but not handled
  }
}
```

---

## The Result Pattern

A sum type for operations that can succeed or fail:

```typescript
type Result<T, E = string> = { ok: true; value: T } | { ok: false; error: E };

function parseJSON<T>(str: string): Result<T> {
  try {
    return { ok: true, value: JSON.parse(str) };
  } catch (e) {
    return { ok: false, error: (e as Error).message };
  }
}

function divide(a: number, b: number): Result<number> {
  if (b === 0) return { ok: false, error: 'Division by zero' };
  return { ok: true, value: a / b };
}

// Usage — forces you to handle both cases
const result = parseJSON<User>('{"name": "Alice"}');
if (result.ok) {
  console.log(result.value.name); // TS knows .value exists
} else {
  console.log(result.error); // TS knows .error exists
}
```

---

## Modeling UI State with ADTs

### RemoteData Pattern

```typescript
type RemoteData<T, E = string> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'error'; error: E }
  | { status: 'success'; data: T };

// ✅ Forces handling all states — no forgotten loading spinners
function renderUsers(state: RemoteData<User[]>) {
  switch (state.status) {
    case 'idle':
      return null;
    case 'loading':
      return <Spinner />;
    case 'error':
      return <ErrorBanner message={state.error} />;
    case 'success':
      return <UserList users={state.data} />;
  }
}
```

### Form State

```typescript
type FormState =
  | { step: 'input'; values: FormValues }
  | { step: 'validating'; values: FormValues }
  | { step: 'submitting'; values: FormValues }
  | { step: 'submitted'; response: ApiResponse }
  | { step: 'error'; values: FormValues; error: string };

// Each step has EXACTLY the data it needs — nothing more
```

---

## Practical: Framework Connections

| Framework Concept        | ADT Usage                                |
| ------------------------ | ---------------------------------------- |
| **NgRx/Redux actions**   | Sum types discriminated by `type`        |
| **NgRx/Redux state**     | Product types for store slices           |
| **Angular route data**   | Sum types for resolved vs error states   |
| **React useReducer**     | Action sum types + state product types   |
| **API responses**        | Result/RemoteData sum types              |
| **TypeScript narrowing** | Pattern matching via discriminant checks |

---

## Product vs Sum: When to Use

| Use Case        | Type    | Why                  |
| --------------- | ------- | -------------------- |
| Config objects  | Product | Need ALL fields      |
| Component props | Product | Need ALL props       |
| Action types    | Sum     | ONE action at a time |
| API state       | Sum     | ONE state at a time  |
| Error handling  | Sum     | Success OR failure   |
| Navigation      | Sum     | ONE route at a time  |

---

## Boolean Algebra ↔ Type Algebra

The "algebraic" in ADTs is literal — types follow the same laws as Boolean algebra and arithmetic. Every logical gate has a type-level interpretation.

### Identity Elements

```typescript
// Unit type — identity for Product (like 1 in multiplication, TRUE in AND)
// A × Unit ≡ A
type WithUnit = { name: string } & {}; // Still just { name: string }

// Never type — identity for Sum (like 0 in addition, FALSE in OR)
// A + Never ≡ A
type WithNever = string | never; // Still just string

// Never is also the annihilator for Product (like 0 in multiplication)
// A × Never ≡ Never
type Impossible = { name: string } & never; // never
```

### Correspondence Table

| Boolean Gate | Symbol   | Type Algebra    | TypeScript                  | Cardinality               |
| ------------ | -------- | --------------- | --------------------------- | ------------------------- |
| **AND**      | A ∧ B    | Product (A × B) | `A & B` or `{ a: A; b: B }` | \|A\| × \|B\|             |
| **OR**       | A ∨ B    | Sum (A + B)     | `A \| B`                    | \|A\| + \|B\|             |
| **NOT**      | ¬A       | Complement      | `Exclude<U, A>`             | \|U\| − \|A\|             |
| **XOR**      | A ⊕ B    | Exclusive Sum   | Conditional type (below)    | \|A\| + \|B\| − 2×\|A∩B\| |
| **NAND**     | ¬(A ∧ B) | Negated Product | Conditional type (below)    | \|U\| − \|A×B\|           |
| **NOR**      | ¬(A ∨ B) | Negated Sum     | Conditional type (below)    | \|U\| − (\|A\|+\|B\|)     |
| **XNOR**     | ¬(A ⊕ B) | Equivalence     | Conditional type (below)    | \|A∩B\| + \|U−A−B\|       |
| **TRUE**     | ⊤        | Unit / Top      | `unknown`                   | ∞                         |
| **FALSE**    | ⊥        | Bottom / Empty  | `never`                     | 0                         |

### AND — Product Type

```typescript
// A AND B — must have ALL properties
type AND<A, B> = A & B;

type Printable = { toString(): string };
type Serializable = { toJSON(): string };
type PrintableAndSerializable = AND<Printable, Serializable>;
// Must implement BOTH toString() AND toJSON()
```

### OR — Sum Type (Inclusive)

```typescript
// A OR B — at least one (inclusive or)
type OR<A, B> = A | B;

type StringOrNumber = OR<string, number>;
// Can be string, number, or (if intersection exists) both
```

### NOT — Complement Type

```typescript
// NOT A — everything in universe U except A
// TypeScript: Exclude removes members of a union

type NOT<U, A> = Exclude<U, A>;

type Direction = 'north' | 'south' | 'east' | 'west';
type NotNorth = NOT<Direction, 'north'>;
// 'south' | 'east' | 'west'

// For object types, Omit removes properties (structural NOT)
type WithoutId = Omit<User, 'id'>;
```

### XOR — Exclusive Or

```typescript
// XOR: A or B, but NOT both
// In types: properties from A without B, OR properties from B without A

type XOR<A, B> =
  | (A & { [K in keyof B]?: never })
  | (B & { [K in keyof A]?: never });

// Practical: a component accepts EITHER `userId` OR `email`, never both
type UserLookup = XOR<{ userId: string }, { email: string }>;

// ✅ Valid
const byId: UserLookup = { userId: '123' };
const byEmail: UserLookup = { email: 'a@b.com' };

// ❌ Type error — cannot provide both
// const both: UserLookup = { userId: '123', email: 'a@b.com' };

// ❌ Type error — must provide at least one
// const neither: UserLookup = {};
```

### NAND — Not And

```typescript
// NAND: NOT (A AND B) — cannot have both simultaneously
// Useful for mutually exclusive optional properties

type NAND<A, B> =
  | Omit<A & B, keyof B> // A without B's keys
  | Omit<A & B, keyof A> // B without A's keys
  | Record<string, never>; // Neither

// Practical: a modal can't be both `loading` AND `error` at the same time
type ModalState = NAND<
  { loading: true; progress: number },
  { error: true; message: string }
>;
```

### NOR — Not Or

```typescript
// NOR: NOT (A OR B) — neither A nor B
// In types: exclude all properties of both A and B

type NOR<U, A, B> = Exclude<U, A | B>;

type Status = 'idle' | 'loading' | 'success' | 'error';
type NotLoadingOrError = NOR<Status, 'loading', 'error'>;
// 'idle' | 'success'

// Practical: filter out problematic states
type SafeStates = NOR<Status, 'loading', 'error'>;
```

### XNOR — Equivalence (If and Only If)

```typescript
// XNOR: A ↔ B — both present or both absent
// Practical: if you provide `start`, you MUST also provide `end`

type RequireBoth<T, K1 extends keyof T, K2 extends keyof T> =
  | (Required<Pick<T, K1 | K2>> & T) // Both present
  | (Omit<T, K1 | K2> & { [P in K1 | K2]?: never }); // Both absent

type DateRange = RequireBoth<
  { label?: string; start?: Date; end?: Date },
  'start',
  'end'
>;

// ✅ Both present
const range: DateRange = { start: new Date(), end: new Date() };
// ✅ Both absent
const noRange: DateRange = { label: 'N/A' };
// ❌ Only one — type error
// const partial: DateRange = { start: new Date() };
```

### Algebraic Laws (Type Isomorphisms)

Types obey the same laws as arithmetic and Boolean algebra:

```typescript
// Commutativity
// A | B  ≡  B | A          (OR is commutative)
// A & B  ≡  B & A          (AND is commutative)

// Associativity
// (A | B) | C  ≡  A | (B | C)
// (A & B) & C  ≡  A & (B & C)

// Distributivity
// A & (B | C)  ≡  (A & B) | (A & C)

// Identity
// A | never    ≡  A        (never is identity for OR/Sum)
// A & unknown  ≡  A        (unknown is identity for AND/Product)

// Annihilation
// A & never    ≡  never    (never annihilates AND/Product)
// A | unknown  ≡  unknown  (unknown annihilates OR/Sum)

// De Morgan's Laws
// NOT (A AND B)  ≡  (NOT A) OR (NOT B)      — NAND ≡ NOR of complements
// NOT (A OR B)   ≡  (NOT A) AND (NOT B)     — NOR ≡ NAND of complements

// In TypeScript:
// Exclude<U, A & B> ≡ Exclude<U, A> | Exclude<U, B>
// Exclude<U, A | B> ≡ Exclude<U, A> & Exclude<U, B>
```

### Cardinality (Counting Inhabitants)

The number of possible values a type can hold follows algebra:

```typescript
// boolean has 2 inhabitants: true, false
// |boolean| = 2

// Product: |A × B| = |A| × |B|
type Pair = [boolean, boolean];
// |Pair| = 2 × 2 = 4 values: [true,true], [true,false], [false,true], [false,false]

// Sum: |A + B| = |A| + |B|
type BoolOrTriple = boolean | 'a' | 'b' | 'c';
// |BoolOrTriple| = 2 + 3 = 5

// Exponent: |B^A| = |B|^|A| — function types
type BoolToTriple = (b: boolean) => 'a' | 'b' | 'c';
// |BoolToTriple| = 3^2 = 9 possible implementations

// This is why it's called "algebraic" — types follow arithmetic
```

---

## Benefits

| Benefit                | Explanation                                                     |
| ---------------------- | --------------------------------------------------------------- |
| **Type safety**        | Compiler enforces valid combinations                            |
| **Exhaustive checks**  | Can't forget a variant                                          |
| **Self-documenting**   | Types describe all possible states                              |
| **No invalid states**  | Impossible to have loading=true AND error="fail" simultaneously |
| **Refactor-safe**      | Add a variant → compiler shows every place to update            |
| **Mathematical rigor** | Types obey algebraic laws — refactors preserve equivalence      |

---

## See Also

- `../paradigms/declarative.md` — ADTs enable declarative state modeling
- `immutability.md` — ADT values are typically immutable
- `monads.md` — Maybe and Either are ADTs (sum types)
