# Micro-Frontends

Apply microservice principles to the frontend — independently deployable, team-owned UI modules composed at runtime.

---

## The Problem

Monolithic frontends become bottlenecks at scale:

```
Monolith:                        Micro-Frontends:
┌────────────────────────┐       ┌────────┐ ┌────────┐ ┌────────┐
│     One Giant App      │       │ Team A │ │ Team B │ │ Team C │
│  All features          │       │ Search │ │ Orders │ │ Profile│
│  One repo              │       │ Deploy │ │ Deploy │ │ Deploy │
│  One build             │  →    │ alone  │ │ alone  │ │ alone  │
│  One deploy            │       └───┬────┘ └───┬────┘ └───┬────┘
│  One team bottleneck   │           │          │          │
└────────────────────────┘       ┌───┴──────────┴──────────┴────┐
                                 │         Shell / Host          │
                                 │   (routing, layout, shared)   │
                                 └──────────────────────────────┘
```

---

## Composition Strategies

### Build-Time Composition

Micro-frontends are npm packages. The shell installs them as dependencies and bundles everything together.

```json
// shell package.json
{
  "dependencies": {
    "@app/search": "^2.1.0",
    "@app/orders": "^1.5.0",
    "@app/profile": "^3.0.0"
  }
}
```

| Pros | Cons |
|------|------|
| Simple bundling, no runtime overhead | Coupled deploys (shell must rebuild) |
| Type-safe imports | Version lock-in |
| Tree-shaking works | Not truly independent |

### Runtime Composition (Module Federation)

Micro-frontends are loaded at runtime from separate builds. Each deploys independently.

```typescript
// Shell — loads remotes at runtime
const SearchApp = lazy(() => import('search/App'));
const OrdersApp = lazy(() => import('orders/App'));

// webpack.config.js (shell)
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    search: 'search@https://search.cdn.com/remoteEntry.js',
    orders: 'orders@https://orders.cdn.com/remoteEntry.js',
  },
  shared: {
    react: { singleton: true },
    'react-dom': { singleton: true },
  },
});

// webpack.config.js (search remote)
new ModuleFederationPlugin({
  name: 'search',
  filename: 'remoteEntry.js',
  exposes: {
    './App': './src/App',
  },
  shared: {
    react: { singleton: true },
    'react-dom': { singleton: true },
  },
});
```

| Pros | Cons |
|------|------|
| Independent deploys | Runtime errors if remote unavailable |
| Version flexibility | Shared dependency management complexity |
| Lazy loading built-in | Build configuration overhead |

### iframe Composition

Each micro-frontend runs in its own iframe. Maximum isolation.

```html
<iframe src="https://search.app.com" title="Search"></iframe>
<iframe src="https://orders.app.com" title="Orders"></iframe>
```

| Pros | Cons |
|------|------|
| Complete isolation (CSS, JS, DOM) | Poor UX (no shared routing, scrolling issues) |
| Framework-agnostic | Communication only via postMessage |
| Security sandbox | Performance overhead |

### Web Components

Micro-frontends expose custom elements. Framework-agnostic by design.

```typescript
// Search team exposes a custom element
class SearchWidget extends HTMLElement {
  connectedCallback() {
    const shadow = this.attachShadow({ mode: 'open' });
    // Render search UI into shadow DOM
  }
}
customElements.define('app-search', SearchWidget);

// Shell uses it
// <app-search query="shoes"></app-search>
```

| Pros | Cons |
|------|------|
| Framework-agnostic | SSR complexity |
| Style isolation (Shadow DOM) | Limited shared state patterns |
| Standard browser API | Bundle duplication if frameworks differ |

---

## Communication Between Micro-Frontends

Micro-frontends must communicate without tight coupling:

### Custom Events (Recommended)

```typescript
// Producer — fires event on window
function publishEvent(type: string, detail: unknown): void {
  window.dispatchEvent(new CustomEvent(type, { detail }));
}

publishEvent('search:result-selected', { productId: '123' });

// Consumer — listens on window
window.addEventListener('search:result-selected', (event: CustomEvent) => {
  navigateToProduct(event.detail.productId);
});
```

### Shared State Bus

```typescript
// Shared event bus (singleton in shell)
class MicroFrontendBus {
  private channels = new Map<string, BroadcastChannel>();

  publish(channel: string, data: unknown): void {
    if (!this.channels.has(channel)) {
      this.channels.set(channel, new BroadcastChannel(channel));
    }
    this.channels.get(channel)!.postMessage(data);
  }

  subscribe(channel: string, handler: (data: unknown) => void): () => void {
    const bc = new BroadcastChannel(channel);
    bc.onmessage = (event) => handler(event.data);
    return () => bc.close();
  }
}
```

### URL / Route Parameters

```
Shell routing:
  /search?q=shoes     → Search micro-frontend
  /orders/123         → Orders micro-frontend
  /profile/settings   → Profile micro-frontend

Communication via URL — simple, bookmarkable, no coupling.
```

---

## Shared Dependencies

The biggest challenge: avoiding bundle duplication while maintaining independence.

| Strategy | Trade-off |
|----------|-----------|
| **Singleton shared** | One version for all (must agree on version) |
| **Externals** | Loaded once by shell, available to all remotes |
| **Independent** | Each bundles its own (larger total size, zero coupling) |
| **Version ranges** | Share if compatible, duplicate if not |

```
Shared (efficient):
  Shell loads React 18.2 once
  All remotes use shell's React
  ⚠️ Must coordinate upgrades

Independent (isolated):
  Search bundles React 18.2 (150KB)
  Orders bundles React 18.2 (150KB)
  Profile bundles React 18.3 (155KB)
  ⚠️ 455KB total React (vs 150KB shared)
```

---

## Decision Matrix

```
Team count < 3 and app is small?
  → Don't use micro-frontends. Monolith is simpler.

Teams need independent deploy cycles?
  → Module Federation (runtime composition)

Teams use different frameworks?
  → Web Components or iframe

Need maximum isolation?
  → iframe (but accept the UX trade-offs)

Need SSR?
  → Build-time composition or server-side includes
```

---

## Trade-offs

| Benefit | Cost |
|---------|------|
| **Independent deploys** | Runtime composition complexity |
| **Team autonomy** | Cross-team coordination for shared deps |
| **Technology diversity** | Bundle size duplication |
| **Fault isolation** | Debugging spans multiple apps |
| **Incremental migration** | Routing and communication overhead |

---

## Benefits

| Benefit | Explanation |
|---------|-------------|
| **Independent deployment** | Ship without coordinating with other teams |
| **Team ownership** | Each team owns their domain end-to-end |
| **Technology flexibility** | Different frameworks per micro-frontend |
| **Incremental migration** | Replace one module at a time (Angular → React) |
| **Fault isolation** | One module crashing doesn't take down the app |
| **Scalable development** | More teams, same velocity |

---

## See Also

- `event-driven.md` — Communication between micro-frontends uses events
- `dependency-injection.md` — Shell provides shared services to remotes
- `clean-architecture.md` — Each micro-frontend can follow clean architecture internally
- `../optimization/lazy-evaluation.md` — Lazy loading of remote modules
