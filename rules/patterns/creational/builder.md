# Builder Pattern

Construct complex objects step by step.

---

## Intent

Separate the construction of a complex object from its representation, allowing the same construction process to create different representations.

## When to Use

- Object has many optional parameters
- Construction involves multiple steps
- You want fluent/chainable API
- Same construction process for different representations

---

## Structure

```
┌─────────────┐      ┌─────────────┐
│   Director  │ ────▶│   Builder   │
└─────────────┘      └──────┬──────┘
                            │
                     ┌──────┴──────┐
                     ▼             ▼
              ┌──────────┐  ┌──────────┐
              │ Builder1 │  │ Builder2 │
              └────┬─────┘  └────┬─────┘
                   │             │
                   ▼             ▼
              ┌─────────┐  ┌─────────┐
              │Product1 │  │Product2 │
              └─────────┘  └─────────┘
```

---

## Implementation

### Fluent Builder

```typescript
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user' | 'guest';
  settings: {
    theme: 'light' | 'dark';
    notifications: boolean;
    language: string;
  };
}

class UserBuilder {
  private user: Partial<User> = {
    role: 'user',
    settings: {
      theme: 'light',
      notifications: true,
      language: 'en',
    },
  };

  setId(id: string): this {
    this.user.id = id;
    return this;
  }

  setName(name: string): this {
    this.user.name = name;
    return this;
  }

  setEmail(email: string): this {
    this.user.email = email;
    return this;
  }

  setRole(role: User['role']): this {
    this.user.role = role;
    return this;
  }

  setTheme(theme: User['settings']['theme']): this {
    this.user.settings!.theme = theme;
    return this;
  }

  setNotifications(enabled: boolean): this {
    this.user.settings!.notifications = enabled;
    return this;
  }

  setLanguage(language: string): this {
    this.user.settings!.language = language;
    return this;
  }

  build(): User {
    if (!this.user.id || !this.user.name || !this.user.email) {
      throw new Error('User requires id, name, and email');
    }
    return this.user as User;
  }
}

// Usage
const user = new UserBuilder()
  .setId('123')
  .setName('John Doe')
  .setEmail('john@example.com')
  .setRole('admin')
  .setTheme('dark')
  .build();
```

### Query Builder

```typescript
class QueryBuilder {
  private query: {
    select: string[];
    from: string;
    where: string[];
    orderBy: string[];
    limit?: number;
    offset?: number;
  } = {
    select: [],
    from: '',
    where: [],
    orderBy: [],
  };

  select(...fields: string[]): this {
    this.query.select.push(...fields);
    return this;
  }

  from(table: string): this {
    this.query.from = table;
    return this;
  }

  where(condition: string): this {
    this.query.where.push(condition);
    return this;
  }

  orderBy(field: string, direction: 'ASC' | 'DESC' = 'ASC'): this {
    this.query.orderBy.push(`${field} ${direction}`);
    return this;
  }

  limit(count: number): this {
    this.query.limit = count;
    return this;
  }

  offset(count: number): this {
    this.query.offset = count;
    return this;
  }

  build(): string {
    const parts: string[] = [];

    parts.push(`SELECT ${this.query.select.join(', ') || '*'}`);
    parts.push(`FROM ${this.query.from}`);

    if (this.query.where.length) {
      parts.push(`WHERE ${this.query.where.join(' AND ')}`);
    }

    if (this.query.orderBy.length) {
      parts.push(`ORDER BY ${this.query.orderBy.join(', ')}`);
    }

    if (this.query.limit !== undefined) {
      parts.push(`LIMIT ${this.query.limit}`);
    }

    if (this.query.offset !== undefined) {
      parts.push(`OFFSET ${this.query.offset}`);
    }

    return parts.join(' ');
  }
}

// Usage
const query = new QueryBuilder()
  .select('id', 'name', 'email')
  .from('users')
  .where('active = true')
  .where('role = "admin"')
  .orderBy('created_at', 'DESC')
  .limit(10)
  .build();

// SELECT id, name, email FROM users WHERE active = true AND role = "admin" ORDER BY created_at DESC LIMIT 10
```

### HTTP Request Builder

```typescript
interface RequestConfig {
  method: 'GET' | 'POST' | 'PUT' | 'DELETE';
  url: string;
  headers: Record<string, string>;
  body?: unknown;
  timeout?: number;
}

class RequestBuilder {
  private config: Partial<RequestConfig> = {
    method: 'GET',
    headers: {},
  };

  get(url: string): this {
    this.config.method = 'GET';
    this.config.url = url;
    return this;
  }

  post(url: string): this {
    this.config.method = 'POST';
    this.config.url = url;
    return this;
  }

  put(url: string): this {
    this.config.method = 'PUT';
    this.config.url = url;
    return this;
  }

  delete(url: string): this {
    this.config.method = 'DELETE';
    this.config.url = url;
    return this;
  }

  header(key: string, value: string): this {
    this.config.headers![key] = value;
    return this;
  }

  auth(token: string): this {
    return this.header('Authorization', `Bearer ${token}`);
  }

  json(data: unknown): this {
    this.config.body = data;
    return this.header('Content-Type', 'application/json');
  }

  timeout(ms: number): this {
    this.config.timeout = ms;
    return this;
  }

  async send<T>(): Promise<T> {
    const { url, method, headers, body, timeout } = this.config as RequestConfig;
    
    const controller = new AbortController();
    if (timeout) {
      setTimeout(() => controller.abort(), timeout);
    }

    const response = await fetch(url, {
      method,
      headers,
      body: body ? JSON.stringify(body) : undefined,
      signal: controller.signal,
    });

    return response.json();
  }
}

// Usage
const user = await new RequestBuilder()
  .post('https://api.example.com/users')
  .auth(token)
  .json({ name: 'John', email: 'john@example.com' })
  .timeout(5000)
  .send<User>();
```

### HTML Element Builder

```typescript
class ElementBuilder {
  private element: {
    tag: string;
    attributes: Record<string, string>;
    classes: string[];
    children: string[];
    text?: string;
  };

  constructor(tag: string) {
    this.element = {
      tag,
      attributes: {},
      classes: [],
      children: [],
    };
  }

  id(id: string): this {
    this.element.attributes.id = id;
    return this;
  }

  class(...classes: string[]): this {
    this.element.classes.push(...classes);
    return this;
  }

  attr(key: string, value: string): this {
    this.element.attributes[key] = value;
    return this;
  }

  text(content: string): this {
    this.element.text = content;
    return this;
  }

  child(html: string): this {
    this.element.children.push(html);
    return this;
  }

  build(): string {
    const { tag, attributes, classes, children, text } = this.element;

    const attrs: string[] = [];
    
    if (classes.length) {
      attrs.push(`class="${classes.join(' ')}"`);
    }
    
    for (const [key, value] of Object.entries(attributes)) {
      attrs.push(`${key}="${value}"`);
    }

    const attrStr = attrs.length ? ' ' + attrs.join(' ') : '';
    const content = text || children.join('');

    return `<${tag}${attrStr}>${content}</${tag}>`;
  }
}

// Usage
const div = new ElementBuilder('div')
  .id('container')
  .class('flex', 'items-center', 'gap-4')
  .child(new ElementBuilder('span').text('Hello').build())
  .child(new ElementBuilder('button').class('btn').text('Click').build())
  .build();
```

---

## Trade-offs

### Pros

- **Readability** — Clear, fluent API
- **Flexibility** — Optional parameters without overloads
- **Immutability** — Build immutable objects
- **Validation** — Validate at build time

### Cons

- **Verbosity** — More code than simple constructors
- **Mutable Builder** — Builder state can be confusing
- **Overhead** — Extra object allocations

---

## Related Patterns

- **Factory** — Create objects in one step
- **Prototype** — Clone instead of build
- **Composite** — Build tree structures

---

## See Also

- `factory.md` — Simpler creation
- `../structural/composite.md` — Tree structures
