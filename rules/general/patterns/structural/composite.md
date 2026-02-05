# Composite Pattern

Compose objects into tree structures to represent part-whole hierarchies.

---

## Intent

Let clients treat individual objects and compositions of objects uniformly through a common interface.

## When to Use

- Represent part-whole hierarchies (trees)
- Clients should ignore difference between compositions and individual objects
- Recursive structures (menus, file systems, UI components)

---

## Structure

```
┌─────────────────┐
│    Component    │
├─────────────────┤
│ + operation()   │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐ ┌────────────┐
│  Leaf  │ │ Composite  │
└────────┘ ├────────────┤
           │ - children │
           │ + add()    │
           │ + remove() │
           └────────────┘
```

---

## Implementation

### File System

```typescript
interface FileSystemNode {
  name: string;
  getSize(): number;
  print(indent?: string): void;
}

// Leaf
class File implements FileSystemNode {
  constructor(
    public name: string,
    private size: number
  ) {}

  getSize(): number {
    return this.size;
  }

  print(indent = ''): void {
    console.log(`${indent}📄 ${this.name} (${this.size} bytes)`);
  }
}

// Composite
class Directory implements FileSystemNode {
  private children: FileSystemNode[] = [];

  constructor(public name: string) {}

  add(node: FileSystemNode): this {
    this.children.push(node);
    return this;
  }

  remove(node: FileSystemNode): void {
    const index = this.children.indexOf(node);
    if (index !== -1) {
      this.children.splice(index, 1);
    }
  }

  getSize(): number {
    return this.children.reduce((sum, child) => sum + child.getSize(), 0);
  }

  print(indent = ''): void {
    console.log(`${indent}📁 ${this.name}/`);
    for (const child of this.children) {
      child.print(indent + '  ');
    }
  }
}

// Usage
const root = new Directory('project')
  .add(new File('package.json', 1024))
  .add(new File('README.md', 2048))
  .add(new Directory('src')
    .add(new File('index.ts', 512))
    .add(new File('app.ts', 1024))
    .add(new Directory('components')
      .add(new File('Button.tsx', 256))
      .add(new File('Input.tsx', 384))
    )
  );

root.print();
// 📁 project/
//   📄 package.json (1024 bytes)
//   📄 README.md (2048 bytes)
//   📁 src/
//     📄 index.ts (512 bytes)
//     📄 app.ts (1024 bytes)
//     📁 components/
//       📄 Button.tsx (256 bytes)
//       📄 Input.tsx (384 bytes)

console.log(`Total: ${root.getSize()} bytes`);
```

### Menu System

```typescript
interface MenuItem {
  name: string;
  render(): string;
  onClick?(): void;
}

// Leaf
class MenuAction implements MenuItem {
  constructor(
    public name: string,
    private action: () => void
  ) {}

  render(): string {
    return `<button>${this.name}</button>`;
  }

  onClick(): void {
    this.action();
  }
}

// Composite
class SubMenu implements MenuItem {
  private items: MenuItem[] = [];

  constructor(public name: string) {}

  add(item: MenuItem): this {
    this.items.push(item);
    return this;
  }

  render(): string {
    const children = this.items.map(item => item.render()).join('');
    return `
      <div class="submenu">
        <span>${this.name}</span>
        <div class="submenu-content">${children}</div>
      </div>
    `;
  }
}

// Usage
const menu = new SubMenu('Main Menu')
  .add(new MenuAction('New', () => console.log('New')))
  .add(new MenuAction('Open', () => console.log('Open')))
  .add(new SubMenu('Recent')
    .add(new MenuAction('file1.txt', () => {}))
    .add(new MenuAction('file2.txt', () => {}))
  )
  .add(new SubMenu('Export')
    .add(new MenuAction('PDF', () => {}))
    .add(new MenuAction('PNG', () => {}))
    .add(new SubMenu('Video')
      .add(new MenuAction('MP4', () => {}))
      .add(new MenuAction('WebM', () => {}))
    )
  );

console.log(menu.render());
```

### UI Component Tree

```typescript
interface UIComponent {
  render(): string;
  setStyle(styles: Record<string, string>): void;
}

// Leaf components
class Text implements UIComponent {
  private styles: Record<string, string> = {};

  constructor(private content: string) {}

  render(): string {
    const style = Object.entries(this.styles)
      .map(([k, v]) => `${k}: ${v}`)
      .join('; ');
    return `<span style="${style}">${this.content}</span>`;
  }

  setStyle(styles: Record<string, string>): void {
    this.styles = { ...this.styles, ...styles };
  }
}

class Image implements UIComponent {
  private styles: Record<string, string> = {};

  constructor(private src: string, private alt: string) {}

  render(): string {
    const style = Object.entries(this.styles)
      .map(([k, v]) => `${k}: ${v}`)
      .join('; ');
    return `<img src="${this.src}" alt="${this.alt}" style="${style}" />`;
  }

  setStyle(styles: Record<string, string>): void {
    this.styles = { ...this.styles, ...styles };
  }
}

// Composite
class Container implements UIComponent {
  private children: UIComponent[] = [];
  private styles: Record<string, string> = {};

  add(component: UIComponent): this {
    this.children.push(component);
    return this;
  }

  render(): string {
    const style = Object.entries(this.styles)
      .map(([k, v]) => `${k}: ${v}`)
      .join('; ');
    const children = this.children.map(c => c.render()).join('');
    return `<div style="${style}">${children}</div>`;
  }

  setStyle(styles: Record<string, string>): void {
    this.styles = { ...this.styles, ...styles };
    // Optionally propagate to children
  }
}

// Usage
const card = new Container()
  .add(new Image('/avatar.png', 'User avatar'))
  .add(new Container()
    .add(new Text('John Doe'))
    .add(new Text('Software Engineer'))
  );

card.setStyle({ display: 'flex', padding: '16px' });
console.log(card.render());
```

### Permission Tree

```typescript
interface Permission {
  name: string;
  hasAccess(action: string): boolean;
}

// Leaf
class SinglePermission implements Permission {
  constructor(
    public name: string,
    private actions: Set<string>
  ) {}

  hasAccess(action: string): boolean {
    return this.actions.has(action) || this.actions.has('*');
  }
}

// Composite
class PermissionGroup implements Permission {
  private permissions: Permission[] = [];

  constructor(public name: string) {}

  add(permission: Permission): this {
    this.permissions.push(permission);
    return this;
  }

  hasAccess(action: string): boolean {
    return this.permissions.some(p => p.hasAccess(action));
  }
}

// Usage
const adminPermissions = new PermissionGroup('admin')
  .add(new SinglePermission('users', new Set(['read', 'write', 'delete'])))
  .add(new SinglePermission('posts', new Set(['*'])))
  .add(new PermissionGroup('settings')
    .add(new SinglePermission('general', new Set(['read', 'write'])))
    .add(new SinglePermission('billing', new Set(['read'])))
  );

console.log(adminPermissions.hasAccess('users:read'));    // true
console.log(adminPermissions.hasAccess('posts:delete'));  // true
console.log(adminPermissions.hasAccess('billing:write')); // false
```

### Expression Tree

```typescript
interface Expression {
  evaluate(): number;
  toString(): string;
}

// Leaves
class NumberLiteral implements Expression {
  constructor(private value: number) {}

  evaluate(): number {
    return this.value;
  }

  toString(): string {
    return String(this.value);
  }
}

// Composites
class Addition implements Expression {
  constructor(
    private left: Expression,
    private right: Expression
  ) {}

  evaluate(): number {
    return this.left.evaluate() + this.right.evaluate();
  }

  toString(): string {
    return `(${this.left} + ${this.right})`;
  }
}

class Multiplication implements Expression {
  constructor(
    private left: Expression,
    private right: Expression
  ) {}

  evaluate(): number {
    return this.left.evaluate() * this.right.evaluate();
  }

  toString(): string {
    return `(${this.left} * ${this.right})`;
  }
}

// Usage: (3 + 4) * 2
const expr = new Multiplication(
  new Addition(
    new NumberLiteral(3),
    new NumberLiteral(4)
  ),
  new NumberLiteral(2)
);

console.log(expr.toString());  // ((3 + 4) * 2)
console.log(expr.evaluate());  // 14
```

---

## Trade-offs

### Pros

- **Uniformity** — Treat leaves and composites the same
- **Flexibility** — Easy to add new component types
- **Recursion** — Natural for tree operations
- **Open/Closed** — Add types without changing client

### Cons

- **Type Safety** — Hard to restrict component types
- **Complexity** — Overhead for simple cases
- **Design Challenges** — Common interface constraints

---

## Related Patterns

- **Iterator** — Traverse composite structures
- **Visitor** — Operations on composite elements
- **Decorator** — Add behavior to individual components

---

## See Also

- `decorator.md` — Enhance individual components
- `../behavioral/iterator.md` — Traverse tree structures
