# Immutability

Never modify data — create new copies instead.

---

## Principle

Once created, data never changes. Updates create new values.

```javascript
// ❌ Mutable
const user = { name: 'Alice' };
user.name = 'Bob';  // Mutation!

// ✅ Immutable
const user = { name: 'Alice' };
const updated = { ...user, name: 'Bob' };  // New object
```

---

## JavaScript Techniques

### Objects

```javascript
// Shallow copy with spread
const original = { a: 1, b: 2 };
const updated = { ...original, b: 3 };

// Object.assign
const updated = Object.assign({}, original, { b: 3 });

// Nested update
const user = { name: 'Alice', address: { city: 'NYC' } };
const updated = {
  ...user,
  address: { ...user.address, city: 'LA' }
};
```

### Arrays

```javascript
const arr = [1, 2, 3];

// Add
const added = [...arr, 4];           // [1, 2, 3, 4]
const prepended = [0, ...arr];       // [0, 1, 2, 3]

// Remove
const removed = arr.filter(x => x !== 2);  // [1, 3]
const withoutFirst = arr.slice(1);          // [2, 3]

// Update
const updated = arr.map(x => x === 2 ? 20 : x);  // [1, 20, 3]

// Insert at index
const inserted = [...arr.slice(0, 1), 1.5, ...arr.slice(1)];
```

### Freeze

```javascript
// Shallow freeze
const frozen = Object.freeze({ a: 1, b: { c: 2 } });
frozen.a = 10;      // Silent fail (or error in strict mode)
frozen.b.c = 20;    // ⚠️ Still works! (shallow)

// Deep freeze
function deepFreeze(obj) {
  Object.freeze(obj);
  Object.values(obj).forEach(v => {
    if (typeof v === 'object' && v !== null) {
      deepFreeze(v);
    }
  });
  return obj;
}
```

---

## Immutable Update Patterns

### Redux-Style Reducers

```javascript
function userReducer(state, action) {
  switch (action.type) {
    case 'UPDATE_NAME':
      return { ...state, name: action.payload };
    
    case 'ADD_HOBBY':
      return { ...state, hobbies: [...state.hobbies, action.payload] };
    
    case 'REMOVE_HOBBY':
      return {
        ...state,
        hobbies: state.hobbies.filter(h => h !== action.payload)
      };
    
    default:
      return state;
  }
}
```

### Immer (Structural Sharing)

```javascript
import { produce } from 'immer';

const nextState = produce(state, draft => {
  // Write "mutations" — Immer handles immutability
  draft.user.name = 'Bob';
  draft.items.push({ id: 3 });
  draft.items[0].count++;
});
```

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Predictable** | Data doesn't change unexpectedly |
| **Debuggable** | Time-travel debugging, state history |
| **Concurrent** | No race conditions |
| **Change Detection** | Simple reference comparison |
| **Undo/Redo** | Keep previous states |

---

## Performance

### Concern: Copying is Slow?

```javascript
// Spreading is O(n) but often fast enough
const updated = { ...bigObject, newProp: value };

// For deep structures, use Immer (structural sharing)
// Only changed paths are recreated
```

### Structural Sharing

```
Original:     Updated:
    A             A'
   / \           / \
  B   C         B   C'
 / \   \       / \   \
D   E   F     D   E   F'

Only A, C, F recreated. B, D, E shared.
```

---

## React and Immutability

```javascript
// React relies on reference comparison for re-renders

// ❌ Won't trigger re-render
const [items, setItems] = useState([1, 2, 3]);
items.push(4);  // Mutation!
setItems(items);  // Same reference

// ✅ Triggers re-render
setItems([...items, 4]);  // New reference
```

---

## See Also

- `pure-functions.md` — Pure functions don't mutate
- `../optimization/memoization.md` — Caching with immutable data
