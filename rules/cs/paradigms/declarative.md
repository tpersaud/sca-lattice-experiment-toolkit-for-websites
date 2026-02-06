# Declarative Programming

Describe **what** you want, not **how** to get it.

---

## Declarative vs Imperative

| Imperative | Declarative |
|-----------|-------------|
| Step-by-step instructions | Describe desired result |
| **How** to do it | **What** to achieve |
| Mutation, loops, control flow | Expressions, transformations, constraints |
| You manage state transitions | Runtime manages execution |

```javascript
const numbers = [1, 2, 3, 4, 5];

// ❌ Imperative — how to filter
const evens = [];
for (let i = 0; i < numbers.length; i++) {
  if (numbers[i] % 2 === 0) {
    evens.push(numbers[i]);
  }
}

// ✅ Declarative — what to keep
const evens = numbers.filter(n => n % 2 === 0);
```

---

## The Spectrum

Programming isn't binary. There's a spectrum from fully imperative to fully declarative:

```
More Imperative ◄──────────────────────────────► More Declarative

Assembly → C → Java → Python → JS (functional) → SQL → HTML → CSS → Regex
  │                      │              │            │      │
  Manual memory    OOP + loops    map/filter/reduce  Pure   Pure
  management                                       query  markup
```

---

## Domain-Specific Languages (DSLs)

The most declarative code uses **DSLs** — languages designed for a specific domain:

| DSL | Domain | Example |
|-----|--------|---------|
| **SQL** | Data queries | `SELECT name FROM users WHERE active = true` |
| **HTML** | Document structure | `<h1>Title</h1>` |
| **CSS** | Styling | `.btn { color: red; }` |
| **Regex** | Pattern matching | `/^[a-z]+@[a-z]+\.[a-z]+$/` |
| **Angular templates** | UI binding | `<p *ngIf="visible">{{ name }}</p>` |
| **JSX** | UI composition | `<Button onClick={save}>Save</Button>` |

---

## Declarative UI

Modern UI frameworks are declarative — you describe the desired UI state, and the framework reconciles it with the actual DOM.

### Angular Templates (v15)

```html
<!-- Declarative: describe what the UI should look like -->
<ul>
  <li *ngFor="let user of users$ | async; trackBy: trackById">
    <span *ngIf="user.active" class="badge">Active</span>
    {{ user.name }}
  </li>
</ul>

<!-- The framework handles:
     - Subscribing to users$ observable
     - Creating/destroying <li> elements as data changes
     - Showing/hiding the badge based on user.active
     - Efficient DOM updates via change detection -->
```

### Angular Templates (v17+)

```html
<!-- New control flow syntax -->
<ul>
  @for (user of users(); track user.id) {
    <li>
      @if (user.active) { <span class="badge">Active</span> }
      {{ user.name }}
    </li>
  }
</ul>
```

### React JSX

```javascript
// Declarative: UI as a function of state
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.active && <span className="badge">Active</span>}
          {user.name}
        </li>
      ))}
    </ul>
  );
}

// The framework handles:
// - Diffing virtual DOM vs actual DOM
// - Minimal DOM mutations
// - Re-rendering only when props/state change
```

### Imperative Equivalent (What You'd Write Without a Framework)

```javascript
// ❌ Imperative DOM manipulation
function renderUsers(users, container) {
  container.innerHTML = '';
  const ul = document.createElement('ul');
  for (const user of users) {
    const li = document.createElement('li');
    if (user.active) {
      const badge = document.createElement('span');
      badge.className = 'badge';
      badge.textContent = 'Active';
      li.appendChild(badge);
    }
    li.appendChild(document.createTextNode(user.name));
    ul.appendChild(li);
  }
  container.appendChild(ul);
}
// You manage every DOM operation manually
```

---

## Referential Transparency

An expression is **referentially transparent** if it can be replaced with its value without changing behavior.

```javascript
// ✅ Referentially transparent
const tax = subtotal * 0.1;
// Can replace `subtotal * 0.1` with the computed value anywhere

// ❌ NOT referentially transparent
const now = Date.now();
// Cannot replace Date.now() with a constant — different each call

// ❌ NOT referentially transparent
let counter = 0;
const next = ++counter;
// Depends on and modifies external state
```

Declarative code strives for referential transparency — the same declaration always produces the same result.

---

## Idempotency

Applying the same declaration **twice** produces the **same result** as applying it once.

```javascript
// ✅ Idempotent — CSS applies the same style regardless of how many times
// .btn { color: red; }
// Applying this rule 1 time or 100 times → button is red

// ✅ Idempotent — declarative state
setState({ name: 'Alice' });
setState({ name: 'Alice' });
// Result is the same — state is { name: 'Alice' }

// ❌ NOT idempotent — imperative mutation
array.push(item);
array.push(item);
// Two items added, not one
```

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Readable** | Code reads like a specification |
| **Maintainable** | Change the "what", runtime adjusts the "how" |
| **Optimizable** | Runtime can choose best execution strategy |
| **Testable** | Deterministic output for given input |
| **Composable** | Declarations combine naturally |

---

## See Also

- `dataflow.md` — Dataflow is a declarative paradigm
- `../functional/pure-functions.md` — Pure functions are declarative building blocks
- `../functional/composition.md` — Composing declarative transformations
