# Third-Party Integration

Vendor themes, UI kits, jQuery dependencies, isolation strategies, and upgrade management.

---

## Vendor Theme Integration

### ThemeForest / Premium Templates

```
Common structure of a purchased theme:
theme-package/
├── dist/                    ← Compiled assets
│   ├── css/
│   │   ├── theme.min.css   ← Global theme styles
│   │   └── vendors.min.css ← Bundled vendor CSS
│   └── js/
│       ├── theme.min.js    ← Theme JavaScript (often jQuery)
│       └── vendors.min.js  ← Bundled vendor JS
├── src/                     ← Source files (if provided)
└── angular/                 ← Angular version (if provided)
```

### Integration Strategy

```json
// angular.json — add vendor styles and scripts
{
  "architect": {
    "build": {
      "options": {
        "styles": [
          "node_modules/bootstrap/dist/css/bootstrap.min.css",
          "src/assets/vendor/theme.min.css",
          "src/styles.scss"
        ],
        "scripts": [
          "src/assets/vendor/theme.min.js"
        ]
      }
    }
  }
}
```

### Style Isolation

```scss
// ❌ Global vendor CSS pollutes all components
// All components affected by vendor styles

// ✅ Scope vendor styles to specific containers
.vendor-theme-wrapper {
  @import 'vendor/theme';
  // Vendor styles only apply inside this wrapper
}

// ✅ Use ViewEncapsulation.None only on wrapper components
@Component({
  selector: 'app-themed-section',
  encapsulation: ViewEncapsulation.None,  // Allows vendor styles to pierce
  template: `<div class="vendor-theme-wrapper"><ng-content></ng-content></div>`,
  styleUrls: ['./themed-section.component.scss'],
})
export class ThemedSectionComponent {}
```

---

## Third-Party UI Kits

### Wrapping Non-Angular Components

```typescript
// Wrap a vanilla JS charting library in an Angular component
@Component({
  selector: 'app-chart',
  template: `<div #chartContainer></div>`,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class ChartComponent implements AfterViewInit, OnChanges, OnDestroy {
  @ViewChild('chartContainer') container!: ElementRef;
  @Input() data: ChartData[] = [];
  @Input() options: ChartOptions = {};

  private chartInstance: any;

  constructor(private ngZone: NgZone) {}

  ngAfterViewInit(): void {
    // Initialize outside Angular zone — chart events shouldn't trigger CD
    this.ngZone.runOutsideAngular(() => {
      this.chartInstance = new VendorChart(
        this.container.nativeElement,
        { data: this.data, ...this.options }
      );
    });
  }

  ngOnChanges(changes: SimpleChanges): void {
    if (this.chartInstance && changes['data']) {
      this.ngZone.runOutsideAngular(() => {
        this.chartInstance.update(this.data);
      });
    }
  }

  ngOnDestroy(): void {
    // Clean up to prevent memory leaks
    this.chartInstance?.destroy();
    this.chartInstance = null;
  }
}
```

### Popular Angular UI Libraries

| Library | Type | Notes |
|---------|------|-------|
| **Angular Material** | Official | Material Design, CDK (primitives) |
| **PrimeNG** | Full suite | 80+ components, themes, enterprise |
| **ng-bootstrap** | Bootstrap | Bootstrap without jQuery |
| **NG-ZORRO** | Ant Design | Enterprise-grade, Ant Design system |
| **Nebular** | Eva Design | Authentication, themes, security |
| **Clarity** | VMware | Enterprise, data-heavy UIs |

### Evaluation Checklist

| Criterion | What to Check |
|-----------|---------------|
| **Angular version** | Does it support your Angular version? |
| **Bundle size** | Tree-shakable? Import only what you use? |
| **Maintenance** | Active development? Issue response time? |
| **Accessibility** | WCAG compliance? ARIA support? |
| **Theming** | CSS variables? Custom theme support? |
| **TypeScript** | First-class TypeScript support? |
| **SSR** | Angular Universal compatible? |
| **Testing** | Provides testing utilities? |

---

## jQuery Dependencies

### Detection

```bash
# Check if jQuery is in dependencies
grep -r "jquery" package.json
grep -r "jQuery" src/ --include="*.ts"
grep -r "\$(" src/ --include="*.ts"
grep -r "$(document)" src/ --include="*.ts"

# Check if vendor themes require jQuery
grep -r "jQuery" src/assets/vendor/
```

### Isolation Strategy

```typescript
// If you MUST use jQuery (vendor theme requires it):

// 1. Install as dependency
// npm install jquery @types/jquery

// 2. Declare in angular.json scripts (loaded globally)
"scripts": ["node_modules/jquery/dist/jquery.min.js"]

// 3. Create a typed wrapper service
@Injectable({ providedIn: 'root' })
export class JQueryBridgeService {
  private get $(): JQueryStatic {
    return (window as any).jQuery;
  }

  initVendorWidget(element: HTMLElement, options: any): void {
    // Run outside zone — jQuery events shouldn't trigger Angular CD
    this.ngZone.runOutsideAngular(() => {
      this.$(element).vendorPlugin(options);
    });
  }

  destroyVendorWidget(element: HTMLElement): void {
    this.$(element).vendorPlugin('destroy');
  }

  constructor(private ngZone: NgZone) {}
}

// 4. Use ONLY through the wrapper — never use $ directly in components
@Component({ /* ... */ })
export class VendorWidgetComponent implements AfterViewInit, OnDestroy {
  @ViewChild('widget') widgetEl!: ElementRef;

  constructor(private jqBridge: JQueryBridgeService) {}

  ngAfterViewInit(): void {
    this.jqBridge.initVendorWidget(this.widgetEl.nativeElement, {
      /* vendor options */
    });
  }

  ngOnDestroy(): void {
    this.jqBridge.destroyVendorWidget(this.widgetEl.nativeElement);
  }
}
```

### jQuery Removal Plan

```
Priority order for jQuery removal:
1. Identify all jQuery usage points
2. Categorize: vendor-required vs. convenience
3. Replace convenience uses with Angular equivalents:
   - $(element).hide()      → [hidden]="condition" or *ngIf
   - $(element).addClass()  → [ngClass] or [class.name]
   - $.ajax()               → HttpClient
   - $(element).animate()   → @angular/animations
   - $(document).ready()    → ngOnInit / APP_INITIALIZER
4. Wrap remaining vendor-required uses in bridge service
5. When vendor is replaced, remove jQuery entirely
```

---

## Non-Typed Libraries

```typescript
// For libraries without TypeScript types:

// Option 1: Install community types
// npm install @types/library-name --save-dev

// Option 2: Create a declaration file
// src/typings.d.ts
declare module 'untyped-library' {
  export function init(config: any): void;
  export function process(data: any): any;
}

// Option 3: Minimal typing for the parts you use
// src/types/vendor-library.d.ts
declare module 'vendor-chart' {
  interface ChartOptions {
    width?: number;
    height?: number;
    animate?: boolean;
  }

  class Chart {
    constructor(element: HTMLElement, options?: ChartOptions);
    update(data: unknown[]): void;
    destroy(): void;
  }

  export = Chart;
}
```

---

## Upgrade Strategies

### Version Pinning

```json
// package.json — pin exact versions for stability
{
  "dependencies": {
    "primeng": "15.4.1",
    "@angular/material": "15.2.9"
  }
}

// Use package-lock.json (npm) or yarn.lock to lock transitive deps
// Run npm audit regularly to check for vulnerabilities
```

### Staged Upgrades

```
1. Update in a feature branch
2. Run full test suite
3. Check bundle size diff
4. Verify no breaking API changes
5. Test in staging environment
6. Deploy with monitoring
```

### License Compliance

```bash
# Audit licenses
npx license-checker --summary
npx license-checker --failOn "GPL-3.0"

# Common safe licenses: MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC
# Review carefully: GPL, LGPL, AGPL, SSPL
# Avoid in proprietary code: GPL-3.0, AGPL-3.0
```

---

## See Also

- `performance.md` — Bundle impact of third-party libraries
- `security.md` — Auditing dependencies for vulnerabilities
- `best-practices.md` — Wrapping vendor code in Angular patterns
- `linting.md` — ESLint rules for vendor code
