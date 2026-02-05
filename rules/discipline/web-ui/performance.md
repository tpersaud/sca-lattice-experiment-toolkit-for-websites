# Performance Rules

Core Web Vitals (LCP, INP, CLS), loading strategies, and image optimization.

---

## Applies When

- Building any user-facing web page
- Optimizing load times
- Improving responsiveness

## Ignore When

- Internal tools where performance is not critical (but still good practice)

---

## Core Web Vitals Targets

| Metric | Target | What It Measures |
|--------|--------|------------------|
| **LCP** (Largest Contentful Paint) | < 2.5s | Loading performance |
| **INP** (Interaction to Next Paint) | < 200ms | Responsiveness |
| **CLS** (Cumulative Layout Shift) | < 0.1 | Visual stability |

---

## LCP Optimization (Loading)

### Prioritize Hero Content

```html
<!-- Preload LCP image -->
<link rel="preload" as="image" href="hero.webp" fetchpriority="high">

<!-- LCP image with priority -->
<img src="hero.webp" alt="Hero" fetchpriority="high" loading="eager">
```

### Critical CSS (Inline Above-the-Fold)

```html
<head>
  <style>
    /* Critical styles for initial render */
    .header { ... }
    .hero { ... }
  </style>
  <!-- Defer non-critical CSS -->
  <link rel="preload" href="main.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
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
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>
```

---

## INP Optimization (Responsiveness)

### Break Up Long Tasks

```javascript
// ✅ Yields to main thread
async function processLargeArray(items) {
  for (const item of items) {
    heavyOperation(item);
    if (performance.now() % 50 < 1) {
      await new Promise(resolve => setTimeout(resolve, 0));
    }
  }
}
```

### Use requestIdleCallback

```javascript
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
<!-- Prevents layout shift -->
<img src="photo.jpg" width="800" height="600" alt="Photo">

<!-- Or use aspect-ratio -->
<img src="photo.jpg" style="aspect-ratio: 4/3; width: 100%;" alt="Photo">
```

### Reserve Space for Dynamic Content

```css
.card-placeholder {
  min-height: 200px;
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}
```

### No Layout-Triggering JS

```javascript
// ✅ Batch reads and writes
const height = element.offsetHeight;
requestAnimationFrame(() => {
  element.style.height = height + 10 + 'px';
});
```

---

## Image Optimization

### Format Selection

| Format | Use Case | Browser Support |
|--------|----------|-----------------|
| **AVIF** | Photos (best compression) | Chrome, Firefox, Safari 16+ |
| **WebP** | Photos, fallback for AVIF | All modern browsers |
| **SVG** | Icons, logos | All browsers |
| **PNG** | Transparency needed | All browsers |

### Responsive Images

```html
<img
  src="image-800.webp"
  srcset="
    image-400.webp 400w,
    image-800.webp 800w,
    image-1200.webp 1200w
  "
  sizes="(max-width: 600px) 100vw, (max-width: 1200px) 50vw, 800px"
  alt="Description"
  width="800"
  height="600"
  loading="lazy"
>
```

### Picture for Format Switching

```html
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description" width="800" height="600">
</picture>
```

### Target File Sizes

| Image Type | Max Size |
|------------|----------|
| Hero/Banner | 200KB |
| Product image | 100KB |
| Thumbnail | 30KB |
| Icon | 5KB |

---

## Resource Loading

### Lazy Load Below-the-Fold

```html
<img src="photo.webp" loading="lazy" alt="Photo">
<iframe src="video.html" loading="lazy"></iframe>
```

### Preconnect to Origins

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://api.example.com">
```

### Defer Non-Critical Scripts

```html
<script src="app.js" defer></script>
<script src="analytics.js" async></script>
```

---

## Testing Tools

| Tool | Purpose |
|------|---------|
| Lighthouse | Overall performance audit |
| WebPageTest | Detailed waterfall analysis |
| Chrome DevTools Performance | Runtime profiling |
| PageSpeed Insights | Field + lab data |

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
- [ ] AVIF/WebP with fallbacks
- [ ] Images under target file sizes

---

## Depends On

- `../../general/core/00-precedence.md` — Override rules

## See Also

- `html.md` — Image markup
- `seo.md` — Core Web Vitals as ranking factor
