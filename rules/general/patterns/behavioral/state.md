# State Pattern

Allow an object to alter its behavior when its internal state changes.

---

## Intent

Let an object change its behavior when its internal state changes, appearing to change its class.

## When to Use

- Object behavior depends on its state
- Complex conditionals based on state
- State transitions need to be explicit
- State-specific behavior should be encapsulated

---

## Structure

```
┌─────────────────┐
│     Context     │
├─────────────────┤
│ - state         │
│ + setState()    │
│ + request()     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│      State      │
├─────────────────┤
│ + handle()      │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌────────┐
│ StateA │ │ StateB │
└────────┘ └────────┘
```

---

## Implementation

### Order State Machine

```typescript
interface OrderState {
  name: string;
  cancel(order: Order): void;
  ship(order: Order): void;
  deliver(order: Order): void;
  refund(order: Order): void;
}

class Order {
  private state: OrderState = new PendingState();

  getStateName(): string {
    return this.state.name;
  }

  setState(state: OrderState): void {
    console.log(`Order: ${this.state.name} → ${state.name}`);
    this.state = state;
  }

  cancel(): void { this.state.cancel(this); }
  ship(): void { this.state.ship(this); }
  deliver(): void { this.state.deliver(this); }
  refund(): void { this.state.refund(this); }
}

class PendingState implements OrderState {
  name = 'Pending';

  cancel(order: Order): void {
    order.setState(new CancelledState());
  }

  ship(order: Order): void {
    order.setState(new ShippedState());
  }

  deliver(order: Order): void {
    throw new Error('Cannot deliver: order not shipped');
  }

  refund(order: Order): void {
    throw new Error('Cannot refund: order not delivered');
  }
}

class ShippedState implements OrderState {
  name = 'Shipped';

  cancel(order: Order): void {
    throw new Error('Cannot cancel: order already shipped');
  }

  ship(order: Order): void {
    throw new Error('Already shipped');
  }

  deliver(order: Order): void {
    order.setState(new DeliveredState());
  }

  refund(order: Order): void {
    throw new Error('Cannot refund: order not delivered');
  }
}

class DeliveredState implements OrderState {
  name = 'Delivered';

  cancel(order: Order): void {
    throw new Error('Cannot cancel: order delivered');
  }

  ship(order: Order): void {
    throw new Error('Already delivered');
  }

  deliver(order: Order): void {
    throw new Error('Already delivered');
  }

  refund(order: Order): void {
    order.setState(new RefundedState());
  }
}

class CancelledState implements OrderState {
  name = 'Cancelled';

  cancel(order: Order): void {
    throw new Error('Already cancelled');
  }

  ship(order: Order): void {
    throw new Error('Cannot ship: order cancelled');
  }

  deliver(order: Order): void {
    throw new Error('Cannot deliver: order cancelled');
  }

  refund(order: Order): void {
    throw new Error('Cannot refund: order cancelled');
  }
}

class RefundedState implements OrderState {
  name = 'Refunded';

  cancel(order: Order): void {
    throw new Error('Cannot cancel: order refunded');
  }

  ship(order: Order): void {
    throw new Error('Cannot ship: order refunded');
  }

  deliver(order: Order): void {
    throw new Error('Cannot deliver: order refunded');
  }

  refund(order: Order): void {
    throw new Error('Already refunded');
  }
}

// Usage
const order = new Order();
console.log(order.getStateName()); // Pending

order.ship();
console.log(order.getStateName()); // Shipped

order.deliver();
console.log(order.getStateName()); // Delivered

order.refund();
console.log(order.getStateName()); // Refunded
```

### Media Player

```typescript
interface PlayerState {
  play(player: MediaPlayer): void;
  pause(player: MediaPlayer): void;
  stop(player: MediaPlayer): void;
}

class MediaPlayer {
  private state: PlayerState = new StoppedState();
  public currentTime = 0;

  setState(state: PlayerState): void {
    this.state = state;
  }

  play(): void { this.state.play(this); }
  pause(): void { this.state.pause(this); }
  stop(): void { this.state.stop(this); }
}

class StoppedState implements PlayerState {
  play(player: MediaPlayer): void {
    console.log('Starting playback');
    player.setState(new PlayingState());
  }

  pause(player: MediaPlayer): void {
    console.log('Already stopped');
  }

  stop(player: MediaPlayer): void {
    console.log('Already stopped');
  }
}

class PlayingState implements PlayerState {
  play(player: MediaPlayer): void {
    console.log('Already playing');
  }

  pause(player: MediaPlayer): void {
    console.log('Pausing');
    player.setState(new PausedState());
  }

  stop(player: MediaPlayer): void {
    console.log('Stopping');
    player.currentTime = 0;
    player.setState(new StoppedState());
  }
}

class PausedState implements PlayerState {
  play(player: MediaPlayer): void {
    console.log('Resuming playback');
    player.setState(new PlayingState());
  }

  pause(player: MediaPlayer): void {
    console.log('Already paused');
  }

  stop(player: MediaPlayer): void {
    console.log('Stopping');
    player.currentTime = 0;
    player.setState(new StoppedState());
  }
}
```

### Form Wizard

```typescript
interface WizardState {
  next(wizard: FormWizard): void;
  previous(wizard: FormWizard): void;
  submit(wizard: FormWizard): void;
  canProceed(): boolean;
}

class FormWizard {
  private state: WizardState;
  public data: Record<string, unknown> = {};

  constructor() {
    this.state = new PersonalInfoState();
  }

  setState(state: WizardState): void {
    this.state = state;
  }

  getCurrentStep(): string {
    return this.state.constructor.name;
  }

  next(): void { this.state.next(this); }
  previous(): void { this.state.previous(this); }
  submit(): void { this.state.submit(this); }
  canProceed(): boolean { return this.state.canProceed(); }
}

class PersonalInfoState implements WizardState {
  next(wizard: FormWizard): void {
    if (this.canProceed()) {
      wizard.setState(new AddressState());
    }
  }

  previous(wizard: FormWizard): void {
    console.log('Already at first step');
  }

  submit(wizard: FormWizard): void {
    throw new Error('Complete all steps first');
  }

  canProceed(): boolean {
    return true; // Validate personal info
  }
}

class AddressState implements WizardState {
  next(wizard: FormWizard): void {
    if (this.canProceed()) {
      wizard.setState(new PaymentState());
    }
  }

  previous(wizard: FormWizard): void {
    wizard.setState(new PersonalInfoState());
  }

  submit(wizard: FormWizard): void {
    throw new Error('Complete all steps first');
  }

  canProceed(): boolean {
    return true; // Validate address
  }
}

class PaymentState implements WizardState {
  next(wizard: FormWizard): void {
    if (this.canProceed()) {
      wizard.setState(new ReviewState());
    }
  }

  previous(wizard: FormWizard): void {
    wizard.setState(new AddressState());
  }

  submit(wizard: FormWizard): void {
    throw new Error('Review your order first');
  }

  canProceed(): boolean {
    return true; // Validate payment
  }
}

class ReviewState implements WizardState {
  next(wizard: FormWizard): void {
    console.log('Already at last step');
  }

  previous(wizard: FormWizard): void {
    wizard.setState(new PaymentState());
  }

  submit(wizard: FormWizard): void {
    console.log('Submitting order...', wizard.data);
    wizard.setState(new CompletedState());
  }

  canProceed(): boolean {
    return false; // No next step
  }
}

class CompletedState implements WizardState {
  next(wizard: FormWizard): void {
    throw new Error('Order completed');
  }

  previous(wizard: FormWizard): void {
    throw new Error('Order completed');
  }

  submit(wizard: FormWizard): void {
    throw new Error('Already submitted');
  }

  canProceed(): boolean {
    return false;
  }
}
```

### Connection State

```typescript
interface ConnectionState {
  connect(conn: Connection): Promise<void>;
  disconnect(conn: Connection): Promise<void>;
  send(conn: Connection, data: unknown): Promise<void>;
}

class Connection {
  private state: ConnectionState = new DisconnectedState();

  setState(state: ConnectionState): void {
    this.state = state;
  }

  async connect(): Promise<void> { await this.state.connect(this); }
  async disconnect(): Promise<void> { await this.state.disconnect(this); }
  async send(data: unknown): Promise<void> { await this.state.send(this, data); }
}

class DisconnectedState implements ConnectionState {
  async connect(conn: Connection): Promise<void> {
    console.log('Connecting...');
    conn.setState(new ConnectingState());
    // Simulate connection
    await new Promise(r => setTimeout(r, 1000));
    conn.setState(new ConnectedState());
    console.log('Connected!');
  }

  async disconnect(conn: Connection): Promise<void> {
    console.log('Already disconnected');
  }

  async send(conn: Connection, data: unknown): Promise<void> {
    throw new Error('Not connected');
  }
}

class ConnectingState implements ConnectionState {
  async connect(conn: Connection): Promise<void> {
    console.log('Already connecting...');
  }

  async disconnect(conn: Connection): Promise<void> {
    conn.setState(new DisconnectedState());
  }

  async send(conn: Connection, data: unknown): Promise<void> {
    throw new Error('Still connecting');
  }
}

class ConnectedState implements ConnectionState {
  async connect(conn: Connection): Promise<void> {
    console.log('Already connected');
  }

  async disconnect(conn: Connection): Promise<void> {
    console.log('Disconnecting...');
    conn.setState(new DisconnectedState());
  }

  async send(conn: Connection, data: unknown): Promise<void> {
    console.log('Sending:', data);
  }
}
```

---

## Trade-offs

### Pros

- **Single Responsibility** — State logic encapsulated
- **Open/Closed** — Add states without changing context
- **Explicit Transitions** — State changes are clear
- **No Conditionals** — Eliminates state-based conditionals

### Cons

- **Class Explosion** — Many small state classes
- **Complexity** — Overkill for simple state
- **Coupling** — States may know about each other

---

## Related Patterns

- **Strategy** — Swap behavior (state = behavior + transitions)
- **Singleton** — States often stateless singletons
- **Flyweight** — Share state objects

---

## See Also

- `strategy.md` — Similar structure, different intent
- `command.md` — State changes via commands
