# Angular Templates

Template syntax, structural directives, pipes, content projection, and the new control flow.

---

## Structural Directives (v15 Primary)

### *ngIf

```html
<!-- Simple condition -->
<div *ngIf="isVisible">Content</div>

<!-- With else -->
<div *ngIf="user; else loading">
  <h1>{{ user.name }}</h1>
</div>
<ng-template #loading>
  <app-spinner></app-spinner>
</ng-template>

<!-- With alias (async pipe) -->
<div *ngIf="user$ | async as user">
  <h1>{{ user.name }}</h1>
  <p>{{ user.email }}</p>
</div>

<!-- With both then and else -->
<ng-container *ngIf="isLoggedIn; then authenticated; else guest"></ng-container>
<ng-template #authenticated><app-dashboard></app-dashboard></ng-template>
<ng-template #guest><app-login></app-login></ng-template>
```

### *ngFor

```html
<!-- Basic iteration -->
<li *ngFor="let item of items">{{ item.name }}</li>

<!-- With index and local variables -->
<li *ngFor="let item of items; let i = index; let first = first; let last = last; let even = even; let odd = odd"
    [class.first]="first"
    [class.last]="last"
    [class.even]="even">
  {{ i + 1 }}. {{ item.name }}
</li>

<!-- With trackBy (ALWAYS use for performance) -->
<li *ngFor="let user of users; trackBy: trackById">
  {{ user.name }}
</li>

// Component:
trackById(index: number, user: User): string {
  return user.id;  // Unique, stable identifier
}
```

### *ngSwitch

```html
<div [ngSwitch]="status">
  <app-idle *ngSwitchCase="'idle'"></app-idle>
  <app-loading *ngSwitchCase="'loading'"></app-loading>
  <app-success *ngSwitchCase="'success'"></app-success>
  <app-error *ngSwitchCase="'error'"></app-error>
  <app-unknown *ngSwitchDefault></app-unknown>
</div>
```

---

## `[v17+]` Built-in Control Flow

### @if

```html
@if (user) {
  <h1>{{ user.name }}</h1>
} @else if (loading) {
  <app-spinner />
} @else {
  <p>No user found</p>
}

<!-- With alias -->
@if (user$ | async; as user) {
  <h1>{{ user.name }}</h1>
}
```

### @for

```html
@for (item of items; track item.id) {
  <li>{{ item.name }}</li>
} @empty {
  <li>No items found</li>
}

<!-- track is REQUIRED in @for (unlike trackBy which was optional in *ngFor) -->
<!-- track accepts an expression, not a function -->
```

### @switch

```html
@switch (status) {
  @case ('idle') { <app-idle /> }
  @case ('loading') { <app-spinner /> }
  @case ('success') { <app-data [data]="data" /> }
  @case ('error') { <app-error [message]="error" /> }
  @default { <p>Unknown state</p> }
}
```

### @defer (Lazy Loading Templates) `[v17+]`

```html
<!-- Load heavy component only when visible in viewport -->
@defer (on viewport) {
  <app-heavy-chart [data]="chartData" />
} @placeholder {
  <div class="chart-placeholder">Chart loading area</div>
} @loading (minimum 500ms) {
  <app-spinner />
} @error {
  <p>Failed to load chart</p>
}

<!-- Trigger conditions -->
@defer (on idle) { ... }           <!-- When browser is idle -->
@defer (on viewport) { ... }      <!-- When scrolled into view -->
@defer (on interaction) { ... }   <!-- On click/focus/input -->
@defer (on hover) { ... }         <!-- On mouse hover -->
@defer (on timer(2000)) { ... }   <!-- After 2 seconds -->
@defer (when condition) { ... }   <!-- When expression is true -->
@defer (prefetch on idle) { ... } <!-- Prefetch JS on idle, render later -->
```

---

## Attribute Directives

### ngClass

```html
<!-- String -->
<div [ngClass]="'active bold'">...</div>

<!-- Array -->
<div [ngClass]="['active', 'bold']">...</div>

<!-- Object (most common) -->
<div [ngClass]="{
  'active': isActive,
  'disabled': isDisabled,
  'highlighted': isHighlighted
}">...</div>

<!-- Direct class binding (simpler for single class) -->
<div [class.active]="isActive">...</div>
```

### ngStyle

```html
<!-- Object -->
<div [ngStyle]="{
  'color': textColor,
  'font-size.px': fontSize,
  'background-color': isActive ? 'green' : 'gray'
}">...</div>

<!-- Direct style binding (simpler for single style) -->
<div [style.color]="textColor"
     [style.font-size.px]="fontSize">...</div>
```

---

## Pipes

### Built-in Pipes

```html
<!-- Date -->
{{ today | date:'shortDate' }}           <!-- 1/1/25 -->
{{ today | date:'medium' }}              <!-- Jan 1, 2025, 12:00:00 AM -->
{{ today | date:'yyyy-MM-dd HH:mm' }}   <!-- 2025-01-01 00:00 -->

<!-- Currency -->
{{ price | currency }}                   <!-- $99.99 -->
{{ price | currency:'EUR':'symbol' }}    <!-- €99.99 -->

<!-- Number -->
{{ value | number:'1.2-2' }}             <!-- 3.14 (min 1 int, 2-2 fraction) -->
{{ value | percent:'1.0-0' }}            <!-- 14% -->

<!-- String -->
{{ name | uppercase }}
{{ name | lowercase }}
{{ name | titlecase }}
{{ text | slice:0:100 }}

<!-- Array -->
{{ items | slice:0:5 }}
{{ items | keyvalue }}

<!-- Async -->
{{ observable$ | async }}

<!-- JSON (debugging) -->
<pre>{{ object | json }}</pre>
```

### Custom Pipes

```typescript
// Pure pipe — runs only when input reference changes (default, preferred)
@Pipe({ name: 'truncate', pure: true })
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 100, trail = '...'): string {
    if (!value || value.length <= limit) return value;
    return value.substring(0, limit) + trail;
  }
}
// Usage: {{ longText | truncate:50:'…' }}

// Pure pipe with multiple inputs
@Pipe({ name: 'filter', pure: true })
export class FilterPipe implements PipeTransform {
  transform<T>(items: T[], field: keyof T, value: unknown): T[] {
    if (!items || !field) return items;
    return items.filter(item => item[field] === value);
  }
}
// Usage: {{ users | filter:'role':'admin' }}
```

### Pure vs Impure Pipes

```typescript
// ✅ Pure (default) — Angular caches result, re-evaluates only on reference change
@Pipe({ name: 'sort', pure: true })

// ⚠️ Impure — re-evaluates on EVERY change detection cycle
@Pipe({ name: 'sort', pure: false })
// Use sparingly — can cause performance issues
// Consider using a component method or computed signal instead
```

---

## Content Projection

### Single Slot

```typescript
// Card component
@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <ng-content></ng-content>
    </div>
  `
})
export class CardComponent {}

// Usage
// <app-card>
//   <h2>Title</h2>
//   <p>Any content here</p>
// </app-card>
```

### Multi-Slot (Named Projection)

```typescript
@Component({
  selector: 'app-dialog',
  template: `
    <div class="dialog">
      <header>
        <ng-content select="[dialog-title]"></ng-content>
      </header>
      <main>
        <ng-content></ng-content>
      </main>
      <footer>
        <ng-content select="[dialog-actions]"></ng-content>
      </footer>
    </div>
  `
})
export class DialogComponent {}

// Usage
// <app-dialog>
//   <h2 dialog-title>Confirm Delete</h2>
//   <p>Are you sure you want to delete this item?</p>
//   <div dialog-actions>
//     <button (click)="cancel()">Cancel</button>
//     <button (click)="confirm()">Delete</button>
//   </div>
// </app-dialog>
```

### Conditional Projection

```typescript
@Component({
  selector: 'app-expandable',
  template: `
    <div class="header" (click)="toggle()">
      <ng-content select="[header]"></ng-content>
    </div>
    <div class="body" *ngIf="expanded">
      <ng-content select="[body]"></ng-content>
    </div>
  `
})
export class ExpandableComponent {
  expanded = false;
  toggle(): void { this.expanded = !this.expanded; }
}
```

---

## ng-template and ng-container

### ng-template — Reusable Template Fragment

```html
<!-- Define a template -->
<ng-template #userTpl let-user let-showEmail="showEmail">
  <div class="user-card">
    <h3>{{ user.name }}</h3>
    <p *ngIf="showEmail">{{ user.email }}</p>
  </div>
</ng-template>

<!-- Render it -->
<ng-container *ngTemplateOutlet="userTpl; context: { $implicit: currentUser, showEmail: true }">
</ng-container>
```

### ng-container — Grouping Without DOM Element

```html
<!-- ❌ Adds unwanted <div> to DOM -->
<div *ngIf="condition">
  <span *ngFor="let item of items">{{ item }}</span>
</div>

<!-- ✅ No extra DOM element -->
<ng-container *ngIf="condition">
  <span *ngFor="let item of items">{{ item }}</span>
</ng-container>
```

---

## Dynamic Components (v15)

```typescript
@Component({
  template: `<ng-container #host></ng-container>`
})
export class DynamicLoaderComponent {
  @ViewChild('host', { read: ViewContainerRef }) host!: ViewContainerRef;

  loadComponent(componentType: Type<any>, data: any): void {
    this.host.clear();
    const ref = this.host.createComponent(componentType);
    ref.instance.data = data;
  }
}

// [v17+] Prefer @defer for lazy-loaded components instead
```

---

## See Also

- `best-practices.md` — Avoid logic in templates
- `performance.md` — trackBy, OnPush, pure pipes
- `rxjs.md` — async pipe patterns
- `../../../cs/paradigms/declarative.md` — Templates as declarative UI
