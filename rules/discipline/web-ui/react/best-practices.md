# React — Best Practices

Coding standards, naming conventions, component design principles, and common anti-patterns.

---

## Component Design

### Functional Components Only

```tsx
// ✅ Functional component with hooks
function UserCard({ name, email }: UserCardProps) {
  const [expanded, setExpanded] = useState(false);
  return (
    <div className="user-card">
      <h3>{name}</h3>
      {expanded && <p>{email}</p>}
      <button onClick={() => setExpanded(!expanded)}>
        {expanded ? 'Less' : 'More'}
      </button>
    </div>
  );
}

// ❌ Class components — legacy only
class UserCard extends Component { /* ... */ }
```

### Single Responsibility

Each component should do **one thing**. If a component handles data fetching, transformation, and rendering — split it.

```tsx
// ❌ God component
function UserDashboard() {
  const [users, setUsers] = useState([]);
  const [filter, setFilter] = useState('');
  // fetching, filtering, sorting, rendering all here...
}

// ✅ Split concerns
function UserDashboard() {
  return (
    <UserProvider>
      <UserFilter />
      <UserList />
    </UserProvider>
  );
}
```

### Component Size

- **< 100 lines** — ideal
- **100–200 lines** — acceptable, consider splitting
- **> 200 lines** — split into sub-components or extract hooks

---

## Naming Conventions

### Files

| Type | Convention | Example |
|------|-----------|---------|
| Component | PascalCase | `UserCard.tsx` |
| Hook | camelCase with `use` prefix | `useAuth.ts` |
| Utility | camelCase | `formatDate.ts` |
| Type/Interface | PascalCase | `UserCardProps.ts` or co-located |
| Test | Same name + `.test` | `UserCard.test.tsx` |
| Style | Same name + `.module` | `UserCard.module.css` |
| Constants | SCREAMING_SNAKE or camelCase | `API_ENDPOINTS.ts` |

### Components

```tsx
// PascalCase for components
function NavigationBar() { /* ... */ }

// camelCase for instances and variables
const userCard = <UserCard name="Alice" />;

// camelCase for event handlers, prefixed with "handle" or "on"
function handleClick() { /* ... */ }
<Button onClick={handleClick} />

// Props: "on" prefix for callback props
interface ButtonProps {
  onClick: () => void;
  onHover?: () => void;
}
```

### Hooks

```tsx
// Always prefix with "use"
function useAuth() { /* ... */ }
function useWindowSize() { /* ... */ }
function useFetchUsers() { /* ... */ }

// Return descriptive values
const { user, isLoading, error } = useAuth();
const [width, height] = useWindowSize();
```

---

## Component Patterns

### Props Interface

```tsx
// Define props with interface (preferred) or type
interface UserCardProps {
  name: string;
  email: string;
  avatar?: string;
  onSelect?: (id: string) => void;
}

// Destructure in parameter
function UserCard({ name, email, avatar, onSelect }: UserCardProps) {
  // ...
}
```

### Default Props

```tsx
// Use default parameter values (not defaultProps)
function Button({ variant = 'primary', size = 'md' }: ButtonProps) {
  // ...
}

// ❌ Deprecated pattern
Button.defaultProps = { variant: 'primary' };
```

### Children Pattern

```tsx
interface CardProps {
  title: string;
  children: React.ReactNode;
}

function Card({ title, children }: CardProps) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div className="card__body">{children}</div>
    </div>
  );
}

// Usage
<Card title="Profile">
  <UserAvatar />
  <UserDetails />
</Card>
```

### Compound Components

```tsx
function Tabs({ children }: { children: React.ReactNode }) {
  const [activeIndex, setActiveIndex] = useState(0);
  return (
    <TabsContext.Provider value={{ activeIndex, setActiveIndex }}>
      {children}
    </TabsContext.Provider>
  );
}

Tabs.List = function TabList({ children }: { children: React.ReactNode }) {
  return <div role="tablist">{children}</div>;
};

Tabs.Panel = function TabPanel({ index, children }: TabPanelProps) {
  const { activeIndex } = useContext(TabsContext);
  return activeIndex === index ? <div role="tabpanel">{children}</div> : null;
};

// Usage — declarative API
<Tabs>
  <Tabs.List>
    <Tabs.Tab index={0}>Profile</Tabs.Tab>
    <Tabs.Tab index={1}>Settings</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel index={0}><Profile /></Tabs.Panel>
  <Tabs.Panel index={1}><Settings /></Tabs.Panel>
</Tabs>
```

---

## Anti-Patterns

### ❌ Prop Drilling

Passing props through many layers of components.

```tsx
// ❌ Drilling "user" through 5 components
<App user={user}>
  <Layout user={user}>
    <Sidebar user={user}>
      <NavItem user={user}>
        <Avatar user={user} />
      </NavItem>
    </Sidebar>
  </Layout>
</App>

// ✅ Use Context or composition
<UserContext.Provider value={user}>
  <App>
    <Layout>
      <Sidebar>
        <NavItem>
          <Avatar /> {/* reads from context */}
        </NavItem>
      </Sidebar>
    </Layout>
  </App>
</UserContext.Provider>
```

### ❌ useEffect for Derived State

```tsx
// ❌ Unnecessary effect — causes extra render
const [items, setItems] = useState([]);
const [filteredItems, setFilteredItems] = useState([]);
useEffect(() => {
  setFilteredItems(items.filter(i => i.active));
}, [items]);

// ✅ Derive during render
const filteredItems = useMemo(
  () => items.filter(i => i.active),
  [items],
);
```

### ❌ Mutating State Directly

```tsx
// ❌ Mutation — React won't detect change
const handleAdd = () => {
  items.push(newItem);
  setItems(items);
};

// ✅ Immutable update
const handleAdd = () => {
  setItems([...items, newItem]);
};

// ✅ For objects
const handleUpdate = () => {
  setUser({ ...user, name: 'New Name' });
};
```

### ❌ Index as Key

```tsx
// ❌ Unstable key — causes bugs on reorder/delete
{items.map((item, index) => (
  <Item key={index} data={item} />
))}

// ✅ Stable unique key
{items.map(item => (
  <Item key={item.id} data={item} />
))}
```

### ❌ God Components

Components that do everything: fetch data, manage complex state, render large UIs. Split into container/presentational or extract hooks.

### ❌ Premature Optimization

```tsx
// ❌ Wrapping everything in React.memo/useMemo
const MemoizedButton = React.memo(Button); // Only if re-renders are measured as a problem

// ✅ Measure first, optimize second
// Use React DevTools Profiler to identify actual bottlenecks
```

---

## Accessibility (a11y)

### Semantic HTML First

```tsx
// ❌ div soup
<div onClick={handleClick}>Click me</div>

// ✅ Semantic elements
<button onClick={handleClick}>Click me</button>
```

### ARIA When Needed

```tsx
// Custom components need ARIA
<div
  role="button"
  tabIndex={0}
  aria-pressed={isActive}
  onClick={handleClick}
  onKeyDown={(e) => {
    if (e.key === 'Enter' || e.key === ' ') handleClick();
  }}
>
  Toggle
</div>
```

### Focus Management

```tsx
function Dialog({ isOpen, onClose, children }: DialogProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  if (!isOpen) return null;

  return (
    <div role="dialog" aria-modal="true">
      {children}
      <button ref={closeRef} onClick={onClose}>Close</button>
    </div>
  );
}
```

### Required a11y Practices

- [ ] All images have `alt` text
- [ ] All form inputs have associated `<label>`
- [ ] Color is not the only means of conveying information
- [ ] Focus order is logical
- [ ] Custom interactive elements are keyboard accessible
- [ ] ARIA roles used correctly on custom widgets

---

## Internationalization (i18n)

### react-intl or react-i18next

```tsx
// react-i18next example
import { useTranslation } from 'react-i18next';

function Greeting() {
  const { t } = useTranslation();
  return <h1>{t('greeting.hello')}</h1>;
}
```

### Best Practices

- Extract all user-facing strings
- Never concatenate translated strings
- Support RTL layouts if needed
- Use ICU message format for plurals and gender

---

## File Organization

### Co-location

Keep related files together:

```
src/features/users/
├── UserCard.tsx
├── UserCard.test.tsx
├── UserCard.module.css
├── UserCard.stories.tsx     ← Optional (Storybook)
├── useUserData.ts
└── userTypes.ts
```

### Exports

```tsx
// Barrel export from feature index
// src/features/users/index.ts
export { UserCard } from './UserCard';
export { useUserData } from './useUserData';
export type { User, UserCardProps } from './userTypes';
```

---

## Checklist

- [ ] Functional components only (no new class components)
- [ ] Props interface defined for every component
- [ ] No prop drilling beyond 2 levels
- [ ] No useEffect for derived state
- [ ] Immutable state updates
- [ ] Stable keys on lists (no index as key unless static)
- [ ] Semantic HTML used before ARIA
- [ ] Keyboard accessible interactive elements
- [ ] Strings extracted for i18n (if internationalized)
- [ ] Component under 200 lines

---

## See Also

- `hooks.md` — Hook patterns and rules
- `props-and-state.md` — State management patterns
- `architecture.md` — Project structure
- `../../cs/functional/pure-functions.md` — Why immutability matters
- `../../cs/functional/composition.md` — Why composition over inheritance
