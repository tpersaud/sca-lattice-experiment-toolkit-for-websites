# Factory Pattern

Create objects without specifying their exact class.

---

## Intent

Define an interface for creating objects, but let subclasses or factory functions decide which class to instantiate.

## When to Use

- Object creation logic is complex
- You need to decouple creation from usage
- The exact type depends on runtime conditions
- You want to centralize object creation

---

## Structure

```
┌─────────────────┐
│     Client      │
└────────┬────────┘
         │ uses
         ▼
┌─────────────────┐      creates      ┌─────────────────┐
│     Factory     │ ─────────────────▶│     Product     │
└─────────────────┘                   └─────────────────┘
                                             ▲
                                    ┌────────┴────────┐
                                    │                 │
                              ┌─────┴─────┐     ┌─────┴─────┐
                              │ ProductA  │     │ ProductB  │
                              └───────────┘     └───────────┘
```

---

## Implementation

### Simple Factory Function

```typescript
// Product interface
interface Button {
  render(): string;
  onClick(handler: () => void): void;
}

// Concrete products
class PrimaryButton implements Button {
  render() { return '<button class="primary">Click</button>'; }
  onClick(handler: () => void) { /* ... */ }
}

class SecondaryButton implements Button {
  render() { return '<button class="secondary">Click</button>'; }
  onClick(handler: () => void) { /* ... */ }
}

// Factory function
function createButton(type: 'primary' | 'secondary'): Button {
  switch (type) {
    case 'primary':
      return new PrimaryButton();
    case 'secondary':
      return new SecondaryButton();
    default:
      throw new Error(`Unknown button type: ${type}`);
  }
}

// Usage
const button = createButton('primary');
console.log(button.render());
```

### Factory with Registry

```typescript
type ButtonType = 'primary' | 'secondary' | 'danger';

class ButtonFactory {
  private static registry = new Map<ButtonType, new () => Button>();

  static register(type: ButtonType, ctor: new () => Button) {
    this.registry.set(type, ctor);
  }

  static create(type: ButtonType): Button {
    const Constructor = this.registry.get(type);
    if (!Constructor) {
      throw new Error(`Unknown button type: ${type}`);
    }
    return new Constructor();
  }
}

// Register products
ButtonFactory.register('primary', PrimaryButton);
ButtonFactory.register('secondary', SecondaryButton);

// Usage
const button = ButtonFactory.create('primary');
```

### Factory with Configuration

```typescript
interface ButtonConfig {
  type: 'primary' | 'secondary';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
}

function createButton(config: ButtonConfig): Button {
  const { type, size = 'medium', disabled = false } = config;
  
  const button = type === 'primary' 
    ? new PrimaryButton() 
    : new SecondaryButton();
  
  button.setSize(size);
  button.setDisabled(disabled);
  
  return button;
}

// Usage
const button = createButton({ 
  type: 'primary', 
  size: 'large' 
});
```

---

## Real-World Examples

### React Component Factory

```typescript
interface ComponentProps {
  type: 'text' | 'number' | 'email' | 'password';
  name: string;
  label: string;
}

function createInput({ type, name, label }: ComponentProps) {
  const commonProps = { name, 'aria-label': label };
  
  switch (type) {
    case 'text':
      return <input type="text" {...commonProps} />;
    case 'number':
      return <input type="number" {...commonProps} inputMode="numeric" />;
    case 'email':
      return <input type="email" {...commonProps} autoComplete="email" />;
    case 'password':
      return <input type="password" {...commonProps} autoComplete="current-password" />;
  }
}
```

### API Client Factory

```typescript
interface ApiClient {
  get(url: string): Promise<Response>;
  post(url: string, data: unknown): Promise<Response>;
}

function createApiClient(baseUrl: string, token?: string): ApiClient {
  const headers: HeadersInit = {
    'Content-Type': 'application/json',
  };
  
  if (token) {
    headers['Authorization'] = `Bearer ${token}`;
  }

  return {
    get: (url) => fetch(`${baseUrl}${url}`, { headers }),
    post: (url, data) => fetch(`${baseUrl}${url}`, {
      method: 'POST',
      headers,
      body: JSON.stringify(data),
    }),
  };
}

// Usage
const api = createApiClient('https://api.example.com', authToken);
const users = await api.get('/users');
```

### Logger Factory

```typescript
type LogLevel = 'debug' | 'info' | 'warn' | 'error';

interface Logger {
  debug(message: string): void;
  info(message: string): void;
  warn(message: string): void;
  error(message: string): void;
}

function createLogger(namespace: string, minLevel: LogLevel = 'info'): Logger {
  const levels: LogLevel[] = ['debug', 'info', 'warn', 'error'];
  const minIndex = levels.indexOf(minLevel);

  const shouldLog = (level: LogLevel) => levels.indexOf(level) >= minIndex;

  return {
    debug: (msg) => shouldLog('debug') && console.debug(`[${namespace}]`, msg),
    info: (msg) => shouldLog('info') && console.info(`[${namespace}]`, msg),
    warn: (msg) => shouldLog('warn') && console.warn(`[${namespace}]`, msg),
    error: (msg) => shouldLog('error') && console.error(`[${namespace}]`, msg),
  };
}

// Usage
const logger = createLogger('UserService', 'info');
logger.info('User created');
```

---

## Trade-offs

### Pros

- **Decoupling** — Client doesn't know concrete classes
- **Single Responsibility** — Creation logic in one place
- **Open/Closed** — Add new products without modifying client
- **Testability** — Easy to mock factories

### Cons

- **Indirection** — Extra layer of abstraction
- **Complexity** — Simple cases don't need factories
- **Type Safety** — Runtime type decisions vs compile-time

---

## Related Patterns

- **Abstract Factory** — Families of related objects
- **Builder** — Complex object construction
- **Prototype** — Clone instead of create new
- **Dependency Injection** — Often uses factories

---

## See Also

- `abstract-factory.md` — When you need related product families
- `builder.md` — When construction is complex
