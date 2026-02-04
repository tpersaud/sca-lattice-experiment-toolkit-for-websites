# Performance Rules (2026 Core Web Vitals)

## Core Web Vitals Targets

| Metric                              | Target  | What It Measures                      |
| ----------------------------------- | ------- | ------------------------------------- |
| **LCP** (Largest Contentful Paint)  | < 2.5s  | Loading performance                   |
| **INP** (Interaction to Next Paint) | < 200ms | Responsiveness (replaced FID in 2024) |
| **CLS** (Cumulative Layout Shift)   | < 0.1   | Visual stability                      |

---

## LCP Optimization (Loading)

### Prioritize Hero Content

```html
<!-- Preload LCP image -->
<link rel="preload" as="image" href="hero.webp" fetchpriority="high" />

<!-- LCP image with priority -->
<img src="hero.webp" alt="Hero" fetchpriority="high" loading="eager" />
```

### Critical CSS (Inline Above-the-Fold)

```html
<head>
  <style>
    /* Critical styles for initial render */
    .header {
      ...;
    }
    .hero {
      ...;
    }
  </style>
  <!-- Defer non-critical CSS -->
  <link
    rel="preload"
    href="main.css"
    as="style"
    onload="this.onload=null;this.rel='stylesheet'"
  />
</head>
```

### Font Loading

```css
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap; /* Prevent FOIT */
}
```

```html
<!-- Preload critical fonts -->
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin />
```

---

## INP Optimization (Responsiveness)

### Break Up Long Tasks

```javascript
// ❌ Blocks main thread
function processLargeArray(items) {
  items.forEach((item) => heavyOperation(item));
}

// ✅ Yields to main thread
async function processLargeArray(items) {
  for (const item of items) {
    heavyOperation(item);
    // Yield every 50ms
    if (performance.now() % 50 < 1) {
      await new Promise((resolve) => setTimeout(resolve, 0));
    }
  }
}
```

### Use requestIdleCallback

```javascript
// Non-critical work
requestIdleCallback(() => {
  analytics.track('page_view');
});
```

### Debounce Input Handlers

```javascript
function debounce(fn, delay = 150) {
  let timeout;
  return (...args) => {
    clearTimeout(timeout);
    timeout = setTimeout(() => fn(...args), delay);
  };
}

input.addEventListener('input', debounce(handleSearch));
```

### Web Workers for Heavy Computation

```javascript
// main.js
const worker = new Worker('worker.js');
worker.postMessage(largeData);
worker.onmessage = (e) => updateUI(e.data);

// worker.js
self.onmessage = (e) => {
  const result = heavyComputation(e.data);
  self.postMessage(result);
};
```

---

## CLS Optimization (Stability)

### Always Set Dimensions

```html
<!-- ✅ Prevents layout shift -->
<img src="photo.jpg" width="800" height="600" alt="Photo" />

<!-- ✅ Or use aspect-ratio -->
<img src="photo.jpg" style="aspect-ratio: 4/3; width: 100%;" alt="Photo" />
```

### Reserve Space for Dynamic Content

```css
/* Skeleton for lazy-loaded content */
.card-placeholder {
  min-height: 200px;
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}
```

### Fonts: Size-Adjust Fallback

```css
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap;
  size-adjust: 105%; /* Match fallback metrics */
}
```

### No Layout-Triggering JS

```javascript
// ❌ Forces layout recalculation
const height = element.offsetHeight;
element.style.height = height + 10 + 'px';

// ✅ Batch reads and writes
const height = element.offsetHeight;
requestAnimationFrame(() => {
  element.style.height = height + 10 + 'px';
});
```

---

## Resource Loading

### Lazy Load Below-the-Fold

```html
<img src="photo.jpg" loading="lazy" alt="Photo" />
<iframe src="video.html" loading="lazy"></iframe>
```

### Preconnect to Origins

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://api.example.com" />
```

### Defer Non-Critical Scripts

```html
<!-- Defer parsing until HTML is parsed -->
<script src="app.js" defer></script>

<!-- Load async, execute when ready -->
<script src="analytics.js" async></script>
```

---

## Bundle Optimization

### Code Splitting

```javascript
// Dynamic import for routes
const ProductPage = () => import('./pages/product.js');

// Load on interaction
button.addEventListener('click', async () => {
  const { heavyFeature } = await import('./heavy-feature.js');
  heavyFeature();
});
```

### Tree Shaking

```javascript
// ❌ Imports entire library
import _ from 'lodash';

// ✅ Import only what's needed
import { debounce } from 'lodash-es';
```

---

## Caching Strategy

### Cache-Control Headers

```
# Static assets (1 year)
Cache-Control: public, max-age=31536000, immutable

# HTML (no cache, always revalidate)
Cache-Control: no-cache, must-revalidate

# API responses (short cache)
Cache-Control: private, max-age=60
```

### Service Worker (PWA)

```javascript
// Cache static assets
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open('v1').then((cache) => {
      return cache.addAll(['/app.js', '/styles.css', '/offline.html']);
    })
  );
});
```

---

## Testing Tools

| Tool                        | Purpose                     |
| --------------------------- | --------------------------- |
| Lighthouse                  | Overall performance audit   |
| WebPageTest                 | Detailed waterfall analysis |
| Chrome DevTools Performance | Runtime profiling           |
| web.dev/measure             | Core Web Vitals check       |
| PageSpeed Insights          | Field + lab data            |

---

## Checklist

- [ ] LCP < 2.5s (test on 3G throttled)
- [ ] INP < 200ms (test with CPU throttling)
- [ ] CLS < 0.1 (check for layout shifts)
- [ ] All images have dimensions
- [ ] Hero image preloaded with fetchpriority="high"
- [ ] Fonts use font-display: swap
- [ ] Below-fold images use loading="lazy"
- [ ] No render-blocking scripts
- [ ] Critical CSS inlined
