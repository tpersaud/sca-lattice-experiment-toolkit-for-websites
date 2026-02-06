# State Machines

Explicit modeling of states, transitions, and events — eliminating impossible states by construction.

---

## Finite State Machine (FSM)

A system with a **finite** number of states, where transitions between states are triggered by events.

```
Components:
  - States: finite set of possible conditions
  - Events: inputs that trigger transitions
  - Transitions: state + event → new state
  - Initial state: where the machine starts
  - Final states (optional): terminal conditions
```

### State Transition Table

| Current State | Event | Next State |
|--------------|-------|------------|
| `idle` | `FETCH` | `loading` |
| `loading` | `SUCCESS` | `success` |
| `loading` | `FAILURE` | `error` |
| `success` | `FETCH` | `loading` |
| `error` | `RETRY` | `loading` |
| `error` | `DISMISS` | `idle` |

### State Transition Diagram

```
                 FETCH              SUCCESS
  ┌──────┐ ──────────→ ┌─────────┐ ──────────→ ┌─────────┐
  │ idle │              │ loading │              │ success │
  └──────┘ ←────────── └─────────┘              └─────────┘
     ↑      DISMISS         │                        │
     │                      │ FAILURE                 │ FETCH
     │                      ▼                         │
     │                 ┌─────────┐                    │
     └──────────────── │  error  │ ←──────────────────┘
           DISMISS     └─────────┘
                            │
                            │ RETRY
                            ▼
                       ┌─────────┐
                       │ loading │
                       └─────────┘
```

---

## Implementation

### Transition Map

```typescript
type State = 'idle' | 'loading' | 'success' | 'error';
type Event = 'FETCH' | 'SUCCESS' | 'FAILURE' | 'RETRY' | 'DISMISS';

const transitions: Record<State, Partial<Record<Event, State>>> = {
  idle:    { FETCH: 'loading' },
  loading: { SUCCESS: 'success', FAILURE: 'error' },
  success: { FETCH: 'loading' },
  error:   { RETRY: 'loading', DISMISS: 'idle' },
};

function transition(current: State, event: Event): State {
  const next = transitions[current]?.[event];
  if (!next) {
    console.warn(`No transition: ${current} + ${event}`);
    return current;  // Stay in current state
  }
  return next;
}

// Usage
let state: State = 'idle';
state = transition(state, 'FETCH');    // 'loading'
state = transition(state, 'SUCCESS');  // 'success'
state = transition(state, 'DISMISS');  // 'success' (no transition — stays)
```

### Machine Class

```typescript
class StateMachine<S extends string, E extends string> {
  private state: S;
  private listeners = new Set<(state: S) => void>();

  constructor(
    private transitions: Record<string, Partial<Record<string, S>>>,
    initialState: S
  ) {
    this.state = initialState;
  }

  getState(): S { return this.state; }

  send(event: E): S {
    const next = this.transitions[this.state]?.[event];
    if (next && next !== this.state) {
      this.state = next;
      this.listeners.forEach(fn => fn(this.state));
    }
    return this.state;
  }

  subscribe(fn: (state: S) => void): () => void {
    this.listeners.add(fn);
    return () => this.listeners.delete(fn);
  }
}

const fetchMachine = new StateMachine<State, Event>(transitions, 'idle');
fetchMachine.subscribe(s => console.log('State:', s));
fetchMachine.send('FETCH');   // State: loading
fetchMachine.send('SUCCESS'); // State: success
```

---

## Statecharts (Harel, 1987)

Statecharts extend FSMs with features needed for complex real-world systems:

### Hierarchical (Nested) States

```
┌─── authenticated ───────────────────┐
│                                     │
│  ┌──────────┐     ┌─────────────┐  │
│  │ dashboard │ ──→ │   settings  │  │
│  └──────────┘ ←── └─────────────┘  │
│                                     │
└─────────────────────────────────────┘
         │
         │ LOGOUT
         ▼
    ┌──────────┐
    │  login   │
    └──────────┘
```

LOGOUT from ANY sub-state of `authenticated` goes to `login` — no need to define it per sub-state.

### Parallel (Orthogonal) Regions

Two independent state machines running simultaneously:

```
┌─── form ────────────────────────────────────┐
│                                             │
│  ┌─ validation ──┐   ┌─ submission ───────┐ │
│  │ valid         │   │ idle               │ │
│  │ invalid       │   │ submitting         │ │
│  │ pristine      │   │ submitted          │ │
│  └───────────────┘   └────────────────────┘ │
│                                             │
└─────────────────────────────────────────────┘
```

Validation and submission are independent concerns — their states compose.

### Guards and Actions

```typescript
const transitions = {
  idle: {
    SUBMIT: {
      target: 'submitting',
      guard: (context) => context.form.isValid,     // Only if valid
      action: (context) => { context.attempts++; },  // Side effect
    }
  },
  submitting: {
    SUCCESS: {
      target: 'success',
      action: (context, event) => { context.data = event.payload; },
    },
    FAILURE: {
      target: 'error',
      guard: (context) => context.attempts < 3,  // Max retries
    }
  }
};
```

---

## UI State Modeling

### The Boolean Explosion Problem

```typescript
// ❌ Booleans create impossible states
interface FetchState {
  isLoading: boolean;
  isError: boolean;
  isSuccess: boolean;
  data: Data | null;
  error: Error | null;
}
// Can isLoading AND isError both be true? What does that mean?
// 2^3 = 8 boolean combinations, most are nonsensical

// ✅ Sum type = state machine (impossible states are impossible)
type FetchState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: Data }
  | { status: 'error'; error: Error };
// Exactly 4 states. data only exists in success. error only in error.
```

### Common UI State Machines

```typescript
// Form wizard
type WizardState = 'personal' | 'address' | 'payment' | 'review' | 'complete';
type WizardEvent = 'NEXT' | 'BACK' | 'SUBMIT';

// Auth flow
type AuthState = 'anonymous' | 'authenticating' | 'authenticated' | 'expired';
type AuthEvent = 'LOGIN' | 'SUCCESS' | 'FAILURE' | 'EXPIRE' | 'REFRESH';

// Modal
type ModalState = 'closed' | 'opening' | 'open' | 'closing';
type ModalEvent = 'OPEN' | 'OPENED' | 'CLOSE' | 'CLOSED';
```

---

## Enums + Switch: A Degenerate FSM

Most developers already write state machines — they just don't realize it:

```typescript
// This IS a state machine, just poorly expressed
function reducer(state, action) {
  switch (action.type) {
    case 'FETCH':
      return { status: 'loading' };
    case 'SUCCESS':
      return { status: 'success', data: action.payload };
    case 'FAILURE':
      return { status: 'error', error: action.error };
  }
}
// Problems:
// 1. No guard: can FETCH while already loading
// 2. No explicit transitions: any action from any state
// 3. No visualization: can't generate a diagram
```

A proper state machine **constrains** which events are valid in which states — the switch statement doesn't.

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Impossible states eliminated** | Type system enforces valid combinations |
| **Explicit transitions** | Every state change is documented and intentional |
| **Visualizable** | Generate diagrams from the transition table |
| **Testable** | Test each transition independently |
| **Debuggable** | Current state + event log = complete history |

---

## See Also

- `../functional/algebraic-data-types.md` — Sum types model states (each variant = one state)
- `flux.md` — Reducers are degenerate state machines
- `event-driven.md` — Events trigger state transitions
- `../../patterns/behavioral/state.md` — State pattern (OOP version)
