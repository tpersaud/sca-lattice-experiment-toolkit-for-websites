# Command Pattern

Encapsulate a request as an object, allowing parameterization, queuing, and undo/redo.

---

## Intent

Turn requests into stand-alone objects that contain all information about the request, enabling parameterization, delayed execution, queuing, and undo operations.

## When to Use

- Parameterize objects with operations
- Queue or schedule operations
- Support undo/redo
- Log operations for replay
- Transaction-based operations

---

## Structure

```
┌─────────────┐      ┌─────────────┐
│   Invoker   │ ────▶│   Command   │
└─────────────┘      ├─────────────┤
                     │ + execute() │
                     │ + undo()    │
                     └──────┬──────┘
                            │
                     ┌──────┴──────┐
                     ▼             ▼
              ┌──────────┐  ┌──────────┐
              │CommandA  │  │CommandB  │
              └────┬─────┘  └────┬─────┘
                   │             │
                   ▼             ▼
              ┌──────────┐  ┌──────────┐
              │ReceiverA │  │ReceiverB │
              └──────────┘  └──────────┘
```

---

## Implementation

### Text Editor with Undo/Redo

```typescript
interface Command {
  execute(): void;
  undo(): void;
}

class TextEditor {
  private content = '';
  private history: Command[] = [];
  private redoStack: Command[] = [];

  getContent(): string {
    return this.content;
  }

  setContent(content: string): void {
    this.content = content;
  }

  executeCommand(command: Command): void {
    command.execute();
    this.history.push(command);
    this.redoStack = []; // Clear redo stack on new command
  }

  undo(): void {
    const command = this.history.pop();
    if (command) {
      command.undo();
      this.redoStack.push(command);
    }
  }

  redo(): void {
    const command = this.redoStack.pop();
    if (command) {
      command.execute();
      this.history.push(command);
    }
  }
}

// Concrete commands
class InsertTextCommand implements Command {
  private previousContent: string = '';

  constructor(
    private editor: TextEditor,
    private position: number,
    private text: string
  ) {}

  execute(): void {
    this.previousContent = this.editor.getContent();
    const content = this.editor.getContent();
    const newContent = content.slice(0, this.position) + this.text + content.slice(this.position);
    this.editor.setContent(newContent);
  }

  undo(): void {
    this.editor.setContent(this.previousContent);
  }
}

class DeleteTextCommand implements Command {
  private deletedText: string = '';
  private previousContent: string = '';

  constructor(
    private editor: TextEditor,
    private start: number,
    private end: number
  ) {}

  execute(): void {
    this.previousContent = this.editor.getContent();
    const content = this.editor.getContent();
    this.deletedText = content.slice(this.start, this.end);
    const newContent = content.slice(0, this.start) + content.slice(this.end);
    this.editor.setContent(newContent);
  }

  undo(): void {
    this.editor.setContent(this.previousContent);
  }
}

class ReplaceTextCommand implements Command {
  private previousContent: string = '';

  constructor(
    private editor: TextEditor,
    private search: string,
    private replacement: string
  ) {}

  execute(): void {
    this.previousContent = this.editor.getContent();
    const newContent = this.editor.getContent().replace(this.search, this.replacement);
    this.editor.setContent(newContent);
  }

  undo(): void {
    this.editor.setContent(this.previousContent);
  }
}

// Usage
const editor = new TextEditor();

editor.executeCommand(new InsertTextCommand(editor, 0, 'Hello'));
console.log(editor.getContent()); // "Hello"

editor.executeCommand(new InsertTextCommand(editor, 5, ' World'));
console.log(editor.getContent()); // "Hello World"

editor.undo();
console.log(editor.getContent()); // "Hello"

editor.redo();
console.log(editor.getContent()); // "Hello World"
```

### Task Queue

```typescript
interface AsyncCommand {
  execute(): Promise<void>;
  getName(): string;
}

class TaskQueue {
  private queue: AsyncCommand[] = [];
  private isProcessing = false;

  add(command: AsyncCommand): void {
    this.queue.push(command);
    this.process();
  }

  private async process(): Promise<void> {
    if (this.isProcessing || this.queue.length === 0) return;

    this.isProcessing = true;

    while (this.queue.length > 0) {
      const command = this.queue.shift()!;
      console.log(`Executing: ${command.getName()}`);
      
      try {
        await command.execute();
        console.log(`Completed: ${command.getName()}`);
      } catch (error) {
        console.error(`Failed: ${command.getName()}`, error);
      }
    }

    this.isProcessing = false;
  }
}

// Concrete commands
class SendEmailCommand implements AsyncCommand {
  constructor(private to: string, private subject: string) {}

  getName(): string {
    return `SendEmail(${this.to})`;
  }

  async execute(): Promise<void> {
    await emailService.send(this.to, this.subject);
  }
}

class GenerateReportCommand implements AsyncCommand {
  constructor(private reportType: string) {}

  getName(): string {
    return `GenerateReport(${this.reportType})`;
  }

  async execute(): Promise<void> {
    await reportService.generate(this.reportType);
  }
}

// Usage
const queue = new TaskQueue();
queue.add(new SendEmailCommand('user@example.com', 'Welcome'));
queue.add(new GenerateReportCommand('monthly'));
```

### Transaction with Rollback

```typescript
interface TransactionCommand {
  execute(): Promise<void>;
  rollback(): Promise<void>;
  getName(): string;
}

class Transaction {
  private commands: TransactionCommand[] = [];
  private executed: TransactionCommand[] = [];

  add(command: TransactionCommand): this {
    this.commands.push(command);
    return this;
  }

  async commit(): Promise<void> {
    try {
      for (const command of this.commands) {
        await command.execute();
        this.executed.push(command);
      }
    } catch (error) {
      await this.rollback();
      throw error;
    }
  }

  private async rollback(): Promise<void> {
    // Rollback in reverse order
    for (const command of this.executed.reverse()) {
      try {
        await command.rollback();
      } catch (rollbackError) {
        console.error(`Rollback failed for ${command.getName()}`, rollbackError);
      }
    }
  }
}

// Concrete commands
class DebitAccountCommand implements TransactionCommand {
  constructor(private accountId: string, private amount: number) {}

  getName() { return `Debit(${this.accountId}, ${this.amount})`; }

  async execute(): Promise<void> {
    await accountService.debit(this.accountId, this.amount);
  }

  async rollback(): Promise<void> {
    await accountService.credit(this.accountId, this.amount);
  }
}

class CreditAccountCommand implements TransactionCommand {
  constructor(private accountId: string, private amount: number) {}

  getName() { return `Credit(${this.accountId}, ${this.amount})`; }

  async execute(): Promise<void> {
    await accountService.credit(this.accountId, this.amount);
  }

  async rollback(): Promise<void> {
    await accountService.debit(this.accountId, this.amount);
  }
}

// Usage - money transfer
const transfer = new Transaction()
  .add(new DebitAccountCommand('account-1', 100))
  .add(new CreditAccountCommand('account-2', 100));

await transfer.commit();
```

### Macro Command

```typescript
class MacroCommand implements Command {
  private commands: Command[] = [];

  add(command: Command): this {
    this.commands.push(command);
    return this;
  }

  execute(): void {
    for (const command of this.commands) {
      command.execute();
    }
  }

  undo(): void {
    // Undo in reverse order
    for (const command of [...this.commands].reverse()) {
      command.undo();
    }
  }
}

// Usage
const formatDocument = new MacroCommand()
  .add(new SelectAllCommand(editor))
  .add(new SetFontCommand(editor, 'Arial'))
  .add(new SetFontSizeCommand(editor, 12))
  .add(new SetMarginCommand(editor, 1));

editor.executeCommand(formatDocument);
editor.undo(); // Undoes all formatting
```

### Button/Menu Commands

```typescript
interface UICommand {
  execute(): void;
  canExecute(): boolean;
  label: string;
  shortcut?: string;
}

class SaveCommand implements UICommand {
  label = 'Save';
  shortcut = 'Ctrl+S';

  constructor(private document: Document) {}

  execute(): void {
    this.document.save();
  }

  canExecute(): boolean {
    return this.document.isDirty();
  }
}

class CopyCommand implements UICommand {
  label = 'Copy';
  shortcut = 'Ctrl+C';

  constructor(private editor: Editor) {}

  execute(): void {
    const selected = this.editor.getSelection();
    clipboard.write(selected);
  }

  canExecute(): boolean {
    return this.editor.hasSelection();
  }
}

// Menu/Toolbar binds to commands
class MenuItem {
  constructor(private command: UICommand) {}

  render(): string {
    const disabled = !this.command.canExecute() ? 'disabled' : '';
    return `<button ${disabled}>${this.command.label}</button>`;
  }

  click(): void {
    if (this.command.canExecute()) {
      this.command.execute();
    }
  }
}
```

---

## Trade-offs

### Pros

- **Decoupling** — Invoker doesn't know receiver
- **Undo/Redo** — Built-in support
- **Queuing** — Commands can be queued
- **Logging** — Commands can be logged/replayed
- **Composition** — Macro commands

### Cons

- **Complexity** — Many small classes
- **Memory** — Storing command history
- **State** — Commands may capture large state

---

## Related Patterns

- **Memento** — Store state for undo
- **Strategy** — Swap algorithms (command swaps operations)
- **Chain of Responsibility** — Pass request along chain

---

## See Also

- `strategy.md` — Similar encapsulation
- `observer.md` — Commands can trigger events
