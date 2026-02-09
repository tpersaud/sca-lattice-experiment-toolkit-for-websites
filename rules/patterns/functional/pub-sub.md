# Publish-Subscribe (Pub/Sub) Pattern

Decouple event producers from consumers via asynchronous messaging through a broker or event bus.

→ `patterns/behavioral/observer.md`, `cs/reactive/streams.md`

---

## Intent

Allow components, services, or modules to communicate without direct references to each other. Publishers emit events without knowing who (or if anyone) is listening. Subscribers react to events without knowing who produced them.

---

## Pub/Sub vs Observer

| Aspect | Observer | Pub/Sub |
|--------|----------|---------|
| **Coupling** | Subject knows its observers | Publisher doesn't know subscribers |
| **Broker** | No (direct notification) | Yes (event bus / message broker) |
| **Communication** | Often synchronous | Often asynchronous |
| **Topology** | 1-to-many (subject → observers) | Many-to-many (via broker) |
| **Use case** | Component state → UI updates | Cross-feature communication |

```
Observer:     Subject ──→ Observer A
                    ──→ Observer B

Pub/Sub:      Publisher ──→ [Event Bus] ──→ Subscriber A
              Publisher ──→ [Event Bus] ──→ Subscriber B
```

---

## When to Use

- Cross-feature communication without shared state or prop drilling
- Decoupled modules that shouldn't import each other
- Event-driven architectures (real-time updates, notifications)
- Micro-frontend communication
- Framework-agnostic event passing (Angular ↔ React during migration)

---

## Implementation

### Typed Event Bus

```typescript
type EventMap = Record<string, unknown>;
type EventCallback<T> = (data: T) => void;

class EventBus<Events extends EventMap> {
  private listeners = new Map<keyof Events, Set<EventCallback<any>>>();

  on<K extends keyof Events>(event: K, callback: EventCallback<Events[K]>): () => void {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(callback);

    // Return unsubscribe function
    return () => {
      this.listeners.get(event)?.delete(callback);
    };
  }

  emit<K extends keyof Events>(event: K, data: Events[K]): void {
    this.listeners.get(event)?.forEach(callback => {
      try {
        callback(data);
      } catch (error) {
        console.error(`Error in event handler for "${String(event)}":`, error);
      }
    });
  }

  off<K extends keyof Events>(event: K, callback: EventCallback<Events[K]>): void {
    this.listeners.get(event)?.delete(callback);
  }

  clear(): void {
    this.listeners.clear();
  }
}

// Define your app's event types
interface AppEvents {
  'user:login': { userId: string; timestamp: number };
  'user:logout': void;
  'notification:new': { message: string; severity: 'info' | 'warning' | 'error' };
  'theme:change': 'light' | 'dark';
}

// Single instance (or provided via DI/Context)
export const appEvents = new EventBus<AppEvents>();
```

### Usage

```typescript
// Publisher — doesn't know about subscribers
function loginUser(credentials: Credentials) {
  const user = await authApi.login(credentials);
  appEvents.emit('user:login', { userId: user.id, timestamp: Date.now() });
  return user;
}

// Subscriber A — analytics
const unsubscribe = appEvents.on('user:login', ({ userId }) => {
  analytics.track('login', { userId });
});

// Subscriber B — notification
appEvents.on('user:login', ({ userId }) => {
  notificationService.show(`Welcome back, ${userId}`);
});

// Cleanup
unsubscribe();
```

---

## Framework Examples

### Angular — RxJS Subject as Event Bus

```typescript
// Shared service (injected via DI)
@Injectable({ providedIn: 'root' })
export class EventBusService {
  private events$ = new Subject<AppEvent>();

  emit(event: AppEvent): void {
    this.events$.next(event);
  }

  on<T extends AppEvent['type']>(type: T): Observable<Extract<AppEvent, { type: T }>> {
    return this.events$.pipe(
      filter((event): event is Extract<AppEvent, { type: T }> => event.type === type),
    );
  }
}

// Publisher
this.eventBus.emit({ type: 'user:login', userId: '123' });

// Subscriber
this.eventBus.on('user:login').pipe(
  takeUntilDestroyed(),
).subscribe(event => {
  console.log('User logged in:', event.userId);
});
```

### Angular — NgRx Actions as Pub/Sub

NgRx actions + effects naturally form a pub/sub system:

```typescript
// Publisher: dispatch action (doesn't know who handles it)
this.store.dispatch(UserActions.login({ credentials }));

// Subscriber: effect listens (doesn't know who dispatched)
login$ = createEffect(() => this.actions$.pipe(
  ofType(UserActions.login),
  switchMap(action => this.authService.login(action.credentials)),
));
```

### React — Custom Event Hook

```tsx
import { useEffect, useCallback } from 'react';

// Hook to subscribe to events
function useEventBus<K extends keyof AppEvents>(
  event: K,
  handler: (data: AppEvents[K]) => void,
): void {
  useEffect(() => {
    const unsubscribe = appEvents.on(event, handler);
    return unsubscribe; // Cleanup on unmount
  }, [event, handler]);
}

// Hook to publish events
function useEventEmitter() {
  return useCallback(<K extends keyof AppEvents>(event: K, data: AppEvents[K]) => {
    appEvents.emit(event, data);
  }, []);
}

// Usage — Subscriber component
function NotificationListener() {
  useEventBus('notification:new', useCallback((notification) => {
    toast.show(notification.message, notification.severity);
  }, []));

  return null; // Headless component
}

// Usage — Publisher component
function LogoutButton() {
  const emit = useEventEmitter();

  function handleLogout() {
    authService.logout();
    emit('user:logout', undefined);
  }

  return <button onClick={handleLogout}>Log Out</button>;
}
```

### React — useSyncExternalStore

For subscribing React components to external event sources:

```tsx
function useExternalEvents<K extends keyof AppEvents>(event: K): AppEvents[K] | null {
  const [latest, setLatest] = useState<AppEvents[K] | null>(null);

  useSyncExternalStore(
    (callback) => appEvents.on(event, (data) => {
      setLatest(data);
      callback();
    }),
    () => latest,
  );

  return latest;
}
```

### Window Custom Events (Cross-Framework)

For micro-frontend or Angular ↔ React communication:

```typescript
// Publisher (any framework)
window.dispatchEvent(new CustomEvent('app:theme-change', {
  detail: { theme: 'dark' },
}));

// Subscriber (any framework)
window.addEventListener('app:theme-change', (event: CustomEvent) => {
  applyTheme(event.detail.theme);
});
```

---

## Comparison Across Frameworks

| Framework | Pub/Sub Mechanism | Typing | Lifecycle |
|-----------|------------------|--------|-----------|
| **Vanilla JS** | Custom EventBus class | Manual | Manual cleanup |
| **Angular** | RxJS Subject service | Observable types | `takeUntilDestroyed()` |
| **Angular (NgRx)** | Actions + Effects | Action types | Effect lifecycle |
| **React** | Custom hooks + EventBus | Generic types | `useEffect` cleanup |
| **Cross-framework** | `window.CustomEvent` | CustomEvent detail | `removeEventListener` |

---

## Trade-offs

### Pros
- **Decoupling** — publishers and subscribers don't know about each other
- **Extensibility** — add new subscribers without modifying publishers
- **Cross-cutting** — analytics, logging, notifications as subscribers
- **Migration** — Angular and React can communicate via shared event bus

### Cons
- **Implicit flow** — harder to trace "who triggers what"
- **Memory leaks** — forgotten subscriptions accumulate
- **Ordering** — no guaranteed subscriber execution order
- **Debugging** — event flow not visible in component tree
- **Overuse** — can become spaghetti if every component communicates via events

---

## When NOT to Use

- **Parent → child communication** — use props
- **Child → parent communication** — use callback props
- **Sibling communication** — lift state up first
- **Shared state** — use Context, Zustand, or Redux
- **Server data** — use TanStack Query
- **Simple cases** — direct function calls are clearer

**Rule:** Pub/Sub is a last resort for communication. Exhaust simpler patterns first (props, context, shared state). Use Pub/Sub when modules genuinely shouldn't know about each other.

---

## Related Patterns

- **Observer** — direct notification (no broker). See `../behavioral/observer.md`
- **Mediator** — centralized coordinator (broker knows the logic, not just routing)
- **Command** — encapsulated actions. See `../behavioral/command.md`
- **Event Sourcing** — persist events as source of truth (goes beyond Pub/Sub)

---

## See Also

- `../behavioral/observer.md` — Observer pattern (synchronous, direct)
- `../../cs/reactive/streams.md` — Reactive streams theory
- `../../cs/reactive/hot-cold.md` — Hot observables as event buses
- `../../discipline/web-ui/angular/rxjs.md` — RxJS Subjects as event buses
- `../../discipline/web-ui/react/state-management.md` — When to use events vs state
- `../../discipline/web-ui/react/hooks.md` — useSyncExternalStore
