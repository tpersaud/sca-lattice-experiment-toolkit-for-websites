# MVC, MVP, MVVM

Three UI architecture patterns that separate concerns between data, presentation, and user interaction.

---

## MVC (Model-View-Controller)

Trygve Reenskaug (1979, Smalltalk). The original UI separation pattern.

```
┌─────────┐  user action  ┌────────────┐
│  View   │ ─────────────→│ Controller │
│ (UI)    │               │ (logic)    │
└────┬────┘               └─────┬──────┘
     │                          │
     │  observes                │ updates
     │                          ▼
     │                    ┌──────────┐
     └───────────────────→│  Model   │
         reads            │ (data)   │
                          └──────────┘
```

### Roles

| Component | Responsibility |
|-----------|---------------|
| **Model** | Data + business logic. Notifies observers when state changes. |
| **View** | Renders the model. Observes model for changes. |
| **Controller** | Handles user input. Translates input into model operations. |

### Characteristics

- **Bidirectional** — View observes Model directly
- **Multiple Views** — Many views can observe the same model
- **Controller per View** — Each view typically has its own controller
- **Model is independent** — Knows nothing about View or Controller

```typescript
// Model — pure data + business logic
class TodoModel {
  private items: Todo[] = [];
  private listeners = new Set<() => void>();

  addItem(text: string): void {
    this.items.push({ id: Date.now(), text, done: false });
    this.notify();
  }

  toggleItem(id: number): void {
    const item = this.items.find(i => i.id === id);
    if (item) item.done = !item.done;
    this.notify();
  }

  getItems(): ReadonlyArray<Todo> { return this.items; }

  subscribe(fn: () => void): () => void {
    this.listeners.add(fn);
    return () => this.listeners.delete(fn);
  }

  private notify(): void {
    this.listeners.forEach(fn => fn());
  }
}

// Controller — handles user input
class TodoController {
  constructor(private model: TodoModel) {}

  handleAddClick(text: string): void {
    if (text.trim()) this.model.addItem(text.trim());
  }

  handleToggle(id: number): void {
    this.model.toggleItem(id);
  }
}

// View — renders model, delegates input to controller
class TodoView {
  constructor(private model: TodoModel, private controller: TodoController) {
    model.subscribe(() => this.render());
  }

  render(): void {
    const items = this.model.getItems();
    // Render items to DOM...
  }
}
```

---

## MVP (Model-View-Presenter)

Evolved from MVC. The **Presenter** replaces the Controller and mediates ALL communication — the View never touches the Model directly.

```
┌─────────┐  user action  ┌───────────┐  updates  ┌─────────┐
│  View   │ ─────────────→│ Presenter │ ─────────→│  Model  │
│ (passive│ ←─────────────│ (mediator)│ ←─────────│ (data)  │
│  UI)    │  update view   └───────────┘  notify   └─────────┘
└─────────┘
```

### Key Difference from MVC

| | MVC | MVP |
|-|-----|-----|
| **View ↔ Model** | View observes Model directly | View never touches Model |
| **View role** | Active (reads Model) | Passive (Presenter pushes data) |
| **Testability** | Must mock View | Mock View interface easily |

```typescript
// View interface — Presenter codes against this
interface TodoViewInterface {
  displayItems(items: TodoViewModel[]): void;
  showError(message: string): void;
  clearInput(): void;
}

// Presenter — all logic here, View is a dumb display
class TodoPresenter {
  constructor(
    private view: TodoViewInterface,
    private model: TodoModel
  ) {
    model.subscribe(() => this.updateView());
  }

  handleAddClick(text: string): void {
    if (!text.trim()) {
      this.view.showError('Text cannot be empty');
      return;
    }
    this.model.addItem(text.trim());
    this.view.clearInput();
  }

  private updateView(): void {
    const viewModels = this.model.getItems().map(item => ({
      id: item.id,
      text: item.text,
      displayClass: item.done ? 'completed' : 'active',
    }));
    this.view.displayItems(viewModels);
  }
}
```

**Benefit:** Test the Presenter with a mock View — no DOM, no framework.

---

## MVVM (Model-View-ViewModel)

John Gossman (2005, WPF/Silverlight). Introduces **data binding** — the View automatically syncs with the ViewModel.

```
┌─────────┐                ┌─────────────┐             ┌─────────┐
│  View   │ ══data═══════ │  ViewModel  │ ──────────→ │  Model  │
│ (UI +   │   binding     │ (state +    │ ←────────── │ (data)  │
│ template)│ ════════════ │  logic)     │   updates    └─────────┘
└─────────┘                └─────────────┘
```

### Key Difference from MVP

| | MVP | MVVM |
|-|-----|------|
| **View update** | Presenter calls View methods | Data binding (automatic) |
| **View awareness** | Presenter knows View interface | ViewModel doesn't know View exists |
| **Coupling** | Presenter ↔ View interface | ViewModel ↔ nothing (binding does the work) |

```typescript
// ViewModel — exposes state + commands, knows nothing about the View
class TodoViewModel {
  items = signal<TodoItem[]>([]);
  newItemText = signal('');
  itemCount = computed(() => this.items().length);
  hasItems = computed(() => this.items().length > 0);

  addItem(): void {
    const text = this.newItemText().trim();
    if (!text) return;
    this.items.update(items => [
      ...items,
      { id: Date.now(), text, done: false }
    ]);
    this.newItemText.set('');
  }

  toggleItem(id: number): void {
    this.items.update(items =>
      items.map(i => i.id === id ? { ...i, done: !i.done } : i)
    );
  }
}

// View (template) — binds to ViewModel properties
// The framework handles synchronization automatically
// <input [value]="vm.newItemText()" (input)="vm.newItemText.set($event.target.value)">
// <button (click)="vm.addItem()">Add</button>
// <li *ngFor="let item of vm.items()">{{ item.text }}</li>
```

**Benefit:** ViewModel is completely testable without any View or DOM.

---

## Comparison

| Aspect | MVC | MVP | MVVM |
|--------|-----|-----|------|
| **Year** | 1979 | 1990s | 2005 |
| **View role** | Active (observes Model) | Passive (display only) | Template (bound to ViewModel) |
| **Mediator** | Controller | Presenter | Data binding |
| **View ↔ Model** | Direct observation | Never | Never (via ViewModel) |
| **Testability** | Moderate | High (mock View) | High (ViewModel is standalone) |
| **Data flow** | Bidirectional | Bidirectional (via Presenter) | Two-way binding |
| **Complexity** | Low | Medium | Medium |

### Evolution

```
MVC (1979)
 └→ View observes Model directly — hard to test, tangled updates
      └→ MVP (1990s)
          └→ Presenter mediates all — testable, but verbose
               └→ MVVM (2005)
                   └→ Data binding eliminates manual View updates
```

---

## Modern Frameworks Blur the Lines

| Framework | Closest Pattern | Why it's not exact |
|-----------|----------------|-------------------|
| Angular | MVVM | Template binds to component (ViewModel), but services are separate |
| React | MV* | Component = View + Controller, state management varies |
| Vue | MVVM | Template + reactive refs = data binding to ViewModel |
| Svelte | MVVM | Reactive declarations = data binding |

Modern component-based frameworks don't fit neatly into any single pattern. Components combine View and Controller/ViewModel. State management libraries (Redux, NgRx) add a separate pattern (Flux) on top.

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Separation of concerns** | Data, logic, and presentation have clear homes |
| **Testability** | Logic can be tested without UI |
| **Reusability** | Models/ViewModels can serve multiple Views |
| **Team collaboration** | Designers work on Views, developers on logic |

---

## See Also

- `flux.md` — Modern alternative: unidirectional data flow replaces bidirectional
- `event-driven.md` — Events decouple View from Model (Observer in MVC)
- `state-machines.md` — ViewModel state as explicit state machine
- `../../patterns/behavioral/observer.md` — MVC's Model → View notification
