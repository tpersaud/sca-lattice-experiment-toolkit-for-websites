# React — Props and State

Prop patterns, children, render props, controlled vs uncontrolled, lifting state, and derived state.

→ `cs/functional/pure-functions.md`, `patterns/structural/composite.md`

---

## Props

### Destructuring (Preferred)

```tsx
// ✅ Destructure in parameter
function UserCard({ name, email, avatar }: UserCardProps) {
  return (
    <div>
      <img src={avatar} alt={name} />
      <h3>{name}</h3>
      <p>{email}</p>
    </div>
  );
}

// ❌ Accessing via props object
function UserCard(props: UserCardProps) {
  return <h3>{props.name}</h3>;
}
```

### Default Values

```tsx
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
  children: React.ReactNode;
}

// Use default parameters
function Button({ variant = 'primary', size = 'md', children }: ButtonProps) {
  return <button className={`btn btn--${variant} btn--${size}`}>{children}</button>;
}
```

### Spreading Props

```tsx
// Forward remaining props to underlying element
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label: string;
}

function Input({ label, ...rest }: InputProps) {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} {...rest} />
    </>
  );
}

// Usage — all native input props work
<Input label="Email" type="email" required placeholder="you@example.com" />
```

### Discriminated Union Props

```tsx
// Props that depend on a variant
type AlertProps =
  | { variant: 'info'; message: string }
  | { variant: 'action'; message: string; onConfirm: () => void }
  | { variant: 'error'; message: string; error: Error; onRetry: () => void };

function Alert(props: AlertProps) {
  switch (props.variant) {
    case 'info':
      return <div className="alert--info">{props.message}</div>;
    case 'action':
      return (
        <div className="alert--action">
          {props.message}
          <button onClick={props.onConfirm}>Confirm</button>
        </div>
      );
    case 'error':
      return (
        <div className="alert--error">
          {props.message}: {props.error.message}
          <button onClick={props.onRetry}>Retry</button>
        </div>
      );
  }
}
```

→ `cs/functional/algebraic-data-types.md` — Discriminated unions model variant state.

---

## Children Patterns

### `React.ReactNode`

The most common children type — accepts anything renderable.

```tsx
interface CardProps {
  children: React.ReactNode;
}

function Card({ children }: CardProps) {
  return <div className="card">{children}</div>;
}

<Card>
  <h2>Title</h2>
  <p>Content</p>
</Card>
```

### Render Props

Pass a function as a child (or prop) to share logic.

```tsx
interface MouseTrackerProps {
  children: (position: { x: number; y: number }) => React.ReactNode;
}

function MouseTracker({ children }: MouseTrackerProps) {
  const [pos, setPos] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handler = (e: MouseEvent) => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', handler);
    return () => window.removeEventListener('mousemove', handler);
  }, []);

  return <>{children(pos)}</>;
}

// Usage
<MouseTracker>
  {({ x, y }) => <div>Mouse: {x}, {y}</div>}
</MouseTracker>
```

> **Note:** Render props are largely superseded by custom hooks. Prefer hooks for new code. Render props are still useful when you need to share logic that involves rendering (e.g., headless UI libraries).

### Slot Pattern

Named children via explicit props:

```tsx
interface PageLayoutProps {
  header: React.ReactNode;
  sidebar: React.ReactNode;
  children: React.ReactNode;
}

function PageLayout({ header, sidebar, children }: PageLayoutProps) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

<PageLayout
  header={<NavBar />}
  sidebar={<SideMenu />}
>
  <DashboardContent />
</PageLayout>
```

---

## Controlled vs Uncontrolled

### Controlled Component

React state is the source of truth. The component reflects state and calls back on change.

```tsx
function ControlledInput() {
  const [value, setValue] = useState('');

  return (
    <input
      value={value}
      onChange={(e) => setValue(e.target.value)}
    />
  );
}
```

### Uncontrolled Component

DOM is the source of truth. Use refs to read values.

```tsx
function UncontrolledInput() {
  const inputRef = useRef<HTMLInputElement>(null);

  function handleSubmit() {
    console.log(inputRef.current?.value);
  }

  return (
    <>
      <input ref={inputRef} defaultValue="" />
      <button onClick={handleSubmit}>Submit</button>
    </>
  );
}
```

### When to Use Which

| Scenario | Approach |
|----------|----------|
| Form validation on every keystroke | Controlled |
| Simple form, read on submit | Uncontrolled |
| Conditional disabling based on input | Controlled |
| Integration with third-party DOM libs | Uncontrolled |
| File inputs | Uncontrolled (always) |

**Default to controlled** unless you have a reason not to.

---

## Local State

### `useState` for Simple Values

```tsx
const [isOpen, setIsOpen] = useState(false);
const [count, setCount] = useState(0);
const [user, setUser] = useState<User | null>(null);
```

### `useReducer` for Complex State

```tsx
interface FormState {
  values: Record<string, string>;
  errors: Record<string, string>;
  isSubmitting: boolean;
}

type FormAction =
  | { type: 'SET_FIELD'; field: string; value: string }
  | { type: 'SET_ERROR'; field: string; error: string }
  | { type: 'SUBMIT' }
  | { type: 'SUBMIT_SUCCESS' }
  | { type: 'SUBMIT_FAILURE'; errors: Record<string, string> };

function formReducer(state: FormState, action: FormAction): FormState {
  switch (action.type) {
    case 'SET_FIELD':
      return {
        ...state,
        values: { ...state.values, [action.field]: action.value },
        errors: { ...state.errors, [action.field]: '' },
      };
    case 'SET_ERROR':
      return {
        ...state,
        errors: { ...state.errors, [action.field]: action.error },
      };
    case 'SUBMIT':
      return { ...state, isSubmitting: true };
    case 'SUBMIT_SUCCESS':
      return { ...state, isSubmitting: false, errors: {} };
    case 'SUBMIT_FAILURE':
      return { ...state, isSubmitting: false, errors: action.errors };
  }
}
```

→ `cs/architecture/state-machines.md` — useReducer models explicit state transitions.

---

## Lifting State Up

When siblings need shared state, lift it to their closest common parent.

```tsx
// ❌ Duplicated state
function TemperatureInput() {
  const [temp, setTemp] = useState(''); // Each has its own
  return <input value={temp} onChange={e => setTemp(e.target.value)} />;
}

// ✅ Lifted state
function TemperatureCalculator() {
  const [celsius, setCelsius] = useState('');

  const fahrenheit = celsius ? String((parseFloat(celsius) * 9) / 5 + 32) : '';

  return (
    <>
      <TemperatureInput label="Celsius" value={celsius} onChange={setCelsius} />
      <TemperatureInput label="Fahrenheit" value={fahrenheit} onChange={(f) => {
        setCelsius(String((parseFloat(f) - 32) * 5 / 9));
      }} />
    </>
  );
}
```

### State Colocation Principle

Keep state as close to where it's used as possible:

```
Component using state → useState in that component (best)
Siblings share state  → Lift to parent
Distant components    → Context or external store
```

**Don't lift prematurely.** Start local, lift only when needed.

---

## Derived State

### Compute During Render (Preferred)

```tsx
// ✅ Derive during render — no extra state
function FilteredList({ items, filter }: Props) {
  const filtered = items.filter(item => item.name.includes(filter));
  return <ul>{filtered.map(item => <li key={item.id}>{item.name}</li>)}</ul>;
}
```

### `useMemo` for Expensive Derivations

```tsx
// ✅ Memoize only when computation is expensive
function FilteredList({ items, filter }: Props) {
  const filtered = useMemo(
    () => items.filter(item => item.name.includes(filter)),
    [items, filter],
  );
  return <ul>{filtered.map(item => <li key={item.id}>{item.name}</li>)}</ul>;
}
```

### ❌ Never Sync State with useEffect

```tsx
// ❌ Anti-pattern: syncing derived state via effect
const [items, setItems] = useState<Item[]>([]);
const [filteredItems, setFilteredItems] = useState<Item[]>([]);

useEffect(() => {
  setFilteredItems(items.filter(i => i.active));
}, [items]);
// This causes an unnecessary extra render cycle.

// ✅ Just derive it
const filteredItems = items.filter(i => i.active);
```

---

## Immutable Updates

React detects state changes by **reference comparison**. Mutating objects/arrays won't trigger re-renders.

### Arrays

```tsx
// Add
setItems([...items, newItem]);

// Remove
setItems(items.filter(item => item.id !== targetId));

// Update one
setItems(items.map(item =>
  item.id === targetId ? { ...item, name: 'Updated' } : item
));
```

### Objects

```tsx
// Shallow update
setUser({ ...user, name: 'New Name' });

// Nested update
setUser({
  ...user,
  address: {
    ...user.address,
    city: 'New City',
  },
});
```

### Immer (for Deep Nesting)

```tsx
import { produce } from 'immer';

setUser(produce(draft => {
  draft.address.city = 'New City';
  draft.preferences.theme = 'dark';
}));
```

→ `cs/functional/immutability.md` — Why immutable updates matter.

---

## Decision Matrix

| Question | Answer |
|----------|--------|
| Only this component uses the state? | `useState` / `useReducer` locally |
| Siblings need the state? | Lift to common parent |
| Deeply nested children need it? | Context |
| Multiple components across features? | External store (Zustand, Redux) |
| Server data? | TanStack Query / SWR |
| Complex transitions? | `useReducer` |
| Derived from other state? | Compute during render / `useMemo` |

---

## Checklist

- [ ] Props destructured in parameters
- [ ] Default values via default parameters (not `defaultProps`)
- [ ] Discriminated unions for variant props
- [ ] Controlled components by default
- [ ] State colocated (as local as possible)
- [ ] Derived state computed during render (not synced via useEffect)
- [ ] Immutable state updates (spread, map, filter — not push, splice)
- [ ] `useReducer` for complex state transitions

---

## See Also

- `hooks.md` — Hook details (useState, useReducer, useMemo)
- `state-management.md` — When to reach for external stores
- `../../cs/functional/pure-functions.md` — Pure component rendering
- `../../cs/functional/immutability.md` — Immutable data patterns
- `../../cs/functional/algebraic-data-types.md` — Discriminated unions
- `../../cs/architecture/state-machines.md` — State transitions with useReducer
