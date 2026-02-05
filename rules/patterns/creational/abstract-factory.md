# Abstract Factory Pattern

Create families of related objects without specifying concrete classes.

---

## Intent

Provide an interface for creating families of related or dependent objects without specifying their concrete classes.

## When to Use

- System should be independent of how products are created
- System needs to work with multiple families of products
- Related products must be used together
- You want to provide a library of products showing only interfaces

---

## Structure

```
┌─────────────────────┐
│   AbstractFactory   │
├─────────────────────┤
│ createProductA()    │
│ createProductB()    │
└──────────┬──────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌─────────┐ ┌─────────┐
│Factory1 │ │Factory2 │
└────┬────┘ └────┬────┘
     │           │
     ▼           ▼
ProductA1    ProductA2
ProductB1    ProductB2
```

---

## Implementation

### Theme System

```typescript
// Abstract products
interface Button {
  render(): string;
}

interface Input {
  render(): string;
}

interface Card {
  render(): string;
}

// Abstract factory
interface UIFactory {
  createButton(): Button;
  createInput(): Input;
  createCard(): Card;
}

// Light theme products
class LightButton implements Button {
  render() { return '<button class="bg-white text-black">Click</button>'; }
}

class LightInput implements Input {
  render() { return '<input class="bg-gray-100 border-gray-300" />'; }
}

class LightCard implements Card {
  render() { return '<div class="bg-white shadow-md">...</div>'; }
}

// Dark theme products
class DarkButton implements Button {
  render() { return '<button class="bg-gray-800 text-white">Click</button>'; }
}

class DarkInput implements Input {
  render() { return '<input class="bg-gray-900 border-gray-700" />'; }
}

class DarkCard implements Card {
  render() { return '<div class="bg-gray-800 shadow-lg">...</div>'; }
}

// Concrete factories
class LightThemeFactory implements UIFactory {
  createButton() { return new LightButton(); }
  createInput() { return new LightInput(); }
  createCard() { return new LightCard(); }
}

class DarkThemeFactory implements UIFactory {
  createButton() { return new DarkButton(); }
  createInput() { return new DarkInput(); }
  createCard() { return new DarkCard(); }
}

// Usage
function createUI(factory: UIFactory) {
  return {
    button: factory.createButton(),
    input: factory.createInput(),
    card: factory.createCard(),
  };
}

const theme = isDarkMode ? new DarkThemeFactory() : new LightThemeFactory();
const ui = createUI(theme);
```

### Platform Adapters

```typescript
// Abstract products
interface Storage {
  get(key: string): Promise<string | null>;
  set(key: string, value: string): Promise<void>;
}

interface Analytics {
  track(event: string, data?: Record<string, unknown>): void;
}

interface Notifications {
  show(title: string, body: string): void;
}

// Abstract factory
interface PlatformFactory {
  createStorage(): Storage;
  createAnalytics(): Analytics;
  createNotifications(): Notifications;
}

// Web implementations
class WebStorage implements Storage {
  async get(key: string) { return localStorage.getItem(key); }
  async set(key: string, value: string) { localStorage.setItem(key, value); }
}

class WebAnalytics implements Analytics {
  track(event: string, data?: Record<string, unknown>) {
    window.gtag?.('event', event, data);
  }
}

class WebNotifications implements Notifications {
  show(title: string, body: string) {
    new Notification(title, { body });
  }
}

// Mobile implementations (React Native example)
class MobileStorage implements Storage {
  async get(key: string) { return AsyncStorage.getItem(key); }
  async set(key: string, value: string) { await AsyncStorage.setItem(key, value); }
}

class MobileAnalytics implements Analytics {
  track(event: string, data?: Record<string, unknown>) {
    Analytics.logEvent(event, data);
  }
}

class MobileNotifications implements Notifications {
  show(title: string, body: string) {
    PushNotification.localNotification({ title, message: body });
  }
}

// Concrete factories
class WebPlatformFactory implements PlatformFactory {
  createStorage() { return new WebStorage(); }
  createAnalytics() { return new WebAnalytics(); }
  createNotifications() { return new WebNotifications(); }
}

class MobilePlatformFactory implements PlatformFactory {
  createStorage() { return new MobileStorage(); }
  createAnalytics() { return new MobileAnalytics(); }
  createNotifications() { return new MobileNotifications(); }
}

// Usage
const platform = isWeb ? new WebPlatformFactory() : new MobilePlatformFactory();
const storage = platform.createStorage();
const analytics = platform.createAnalytics();
```

### Database Adapters

```typescript
interface Connection {
  connect(): Promise<void>;
  disconnect(): Promise<void>;
}

interface QueryBuilder {
  select(fields: string[]): this;
  from(table: string): this;
  where(condition: string): this;
  execute(): Promise<unknown[]>;
}

interface DatabaseFactory {
  createConnection(config: unknown): Connection;
  createQueryBuilder(): QueryBuilder;
}

class PostgresFactory implements DatabaseFactory {
  createConnection(config: unknown) { return new PostgresConnection(config); }
  createQueryBuilder() { return new PostgresQueryBuilder(); }
}

class MongoFactory implements DatabaseFactory {
  createConnection(config: unknown) { return new MongoConnection(config); }
  createQueryBuilder() { return new MongoQueryBuilder(); }
}

// Usage - swap databases without changing application code
const dbFactory: DatabaseFactory = config.database === 'postgres'
  ? new PostgresFactory()
  : new MongoFactory();

const connection = dbFactory.createConnection(config);
const query = dbFactory.createQueryBuilder();
```

---

## Real-World Examples

### Cross-Platform UI Libraries

```typescript
// Material Design vs iOS Human Interface Guidelines
interface DesignSystemFactory {
  createButton(): Button;
  createSwitch(): Switch;
  createDialog(): Dialog;
}

class MaterialFactory implements DesignSystemFactory { /* ... */ }
class CupertinoFactory implements DesignSystemFactory { /* ... */ }
```

### Document Generation

```typescript
interface DocumentFactory {
  createHeader(): Header;
  createParagraph(): Paragraph;
  createTable(): Table;
}

class PDFFactory implements DocumentFactory { /* ... */ }
class HTMLFactory implements DocumentFactory { /* ... */ }
class MarkdownFactory implements DocumentFactory { /* ... */ }
```

---

## Trade-offs

### Pros

- **Isolation** — Concrete classes isolated from client
- **Consistency** — Products from same family work together
- **Exchangeability** — Swap entire product families easily
- **Single Responsibility** — Product creation in dedicated classes

### Cons

- **Complexity** — Many interfaces and classes
- **Rigidity** — Adding new products requires changing all factories
- **Overkill** — Simple cases don't need this abstraction

---

## Related Patterns

- **Factory Method** — Single product vs family
- **Builder** — Complex construction
- **Prototype** — Clone configured instances
- **Singleton** — Factories often singletons

---

## See Also

- `factory.md` — Simpler single-product factory
- `../behavioral/strategy.md` — Swap algorithms at runtime
