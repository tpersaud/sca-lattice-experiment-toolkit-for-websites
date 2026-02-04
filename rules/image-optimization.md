# Image Optimization Rules (2026 Standards)

## Format Selection

| Format   | Use Case                                  | Browser Support             |
| -------- | ----------------------------------------- | --------------------------- |
| **AVIF** | Photos, complex images (best compression) | Chrome, Firefox, Safari 16+ |
| **WebP** | Photos, fallback for AVIF                 | All modern browsers         |
| **SVG**  | Icons, logos, illustrations               | All browsers                |
| **PNG**  | Transparency needed, simple graphics      | All browsers                |
| **JPEG** | Legacy fallback only                      | All browsers                |

### Priority Order

1. AVIF (40-50% smaller than WebP)
2. WebP (25-35% smaller than JPEG)
3. JPEG/PNG (fallback)

---

## Responsive Images

### srcset for Resolution Switching

```html
<img
  src="image-800.webp"
  srcset="
    image-400.webp   400w,
    image-800.webp   800w,
    image-1200.webp 1200w,
    image-1600.webp 1600w
  "
  sizes="(max-width: 600px) 100vw, (max-width: 1200px) 50vw, 800px"
  alt="Description"
  width="800"
  height="600"
  loading="lazy"
/>
```

### picture for Format Switching

```html
<picture>
  <source srcset="image.avif" type="image/avif" />
  <source srcset="image.webp" type="image/webp" />
  <img src="image.jpg" alt="Description" width="800" height="600" />
</picture>
```

### Art Direction (Different Crops)

```html
<picture>
  <source media="(max-width: 600px)" srcset="hero-mobile.webp" />
  <source media="(max-width: 1200px)" srcset="hero-tablet.webp" />
  <img src="hero-desktop.webp" alt="Hero" width="1600" height="900" />
</picture>
```

---

## Sizing Rules

### Always Include Dimensions

```html
<!-- Prevents CLS (layout shift) -->
<img src="photo.webp" width="800" height="600" alt="Photo" />
```

### Aspect Ratio CSS

```css
.image-container {
  aspect-ratio: 16 / 9;
  width: 100%;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

### Common Aspect Ratios

| Ratio  | Use Case            |
| ------ | ------------------- |
| 1:1    | Avatars, thumbnails |
| 4:3    | Product images      |
| 16:9   | Videos, hero images |
| 3:2    | Photography         |
| 1.91:1 | Open Graph images   |

---

## Loading Strategies

### Lazy Loading (Below the Fold)

```html
<img src="photo.webp" loading="lazy" alt="Photo" />
```

### Eager Loading (Above the Fold)

```html
<!-- Hero image - load immediately -->
<img src="hero.webp" loading="eager" fetchpriority="high" alt="Hero" />
```

### Preload LCP Image

```html
<link rel="preload" as="image" href="hero.webp" fetchpriority="high" />
```

### Decode Async

```html
<img src="large.webp" decoding="async" alt="Large image" />
```

---

## Compression Guidelines

### Target File Sizes

| Image Type    | Max Size |
| ------------- | -------- |
| Hero/Banner   | 200KB    |
| Product image | 100KB    |
| Thumbnail     | 30KB     |
| Icon          | 5KB      |

### Quality Settings

```bash
# AVIF (cwebp alternative: avifenc)
avifenc --min 20 --max 40 input.png output.avif

# WebP
cwebp -q 80 input.png -o output.webp

# JPEG (mozjpeg)
cjpeg -quality 80 input.png > output.jpg
```

---

## SVG Optimization

### Minify SVGs

```bash
# Using SVGO
svgo input.svg -o output.svg
```

### Inline vs External

```html
<!-- Inline: when CSS/JS interaction needed -->
<svg class="icon" aria-hidden="true">
  <use href="#icon-menu"></use>
</svg>

<!-- External: when caching matters -->
<img src="icon.svg" alt="Menu" width="24" height="24" />
```

### SVG Sprite

```html
<!-- Define once (hidden) -->
<svg style="display: none;">
  <symbol id="icon-menu" viewBox="0 0 24 24">
    <path d="..." />
  </symbol>
  <symbol id="icon-close" viewBox="0 0 24 24">
    <path d="..." />
  </symbol>
</svg>

<!-- Use anywhere -->
<svg class="icon" aria-hidden="true">
  <use href="#icon-menu"></use>
</svg>
```

---

## Background Images

### CSS with Fallbacks

```css
.hero {
  background-image: url('hero.jpg');
  background-image: image-set(
    url('hero.avif') type('image/avif'),
    url('hero.webp') type('image/webp'),
    url('hero.jpg') type('image/jpeg')
  );
  background-size: cover;
  background-position: center;
}
```

### Responsive Background

```css
.hero {
  background-image: url('hero-mobile.webp');
}

@media (min-width: 768px) {
  .hero {
    background-image: url('hero-tablet.webp');
  }
}

@media (min-width: 1200px) {
  .hero {
    background-image: url('hero-desktop.webp');
  }
}
```

---

## Accessibility

### Alt Text Rules

```html
<!-- Informative: describe content -->
<img src="chart.png" alt="Sales increased 25% from Q1 to Q2" />

<!-- Decorative: empty alt -->
<img src="decorative-border.png" alt="" />

<!-- Functional (link/button): describe action -->
<a href="/home"><img src="logo.png" alt="Go to homepage" /></a>

<!-- Complex: use longer description -->
<figure>
  <img
    src="infographic.png"
    alt="Infographic about climate change"
    aria-describedby="infographic-desc"
  />
  <figcaption id="infographic-desc">
    Full description of the infographic content...
  </figcaption>
</figure>
```

---

## Build Tools

### Sharp (Node.js)

```javascript
import sharp from 'sharp';

await sharp('input.jpg')
  .resize(800, 600)
  .webp({ quality: 80 })
  .toFile('output.webp');

await sharp('input.jpg')
  .resize(800, 600)
  .avif({ quality: 50 })
  .toFile('output.avif');
```

### Image CDN Services

- Cloudinary
- Imgix
- Cloudflare Images

Benefits: Auto-format, auto-resize, caching, lazy optimization

---

## Checklist

- [ ] AVIF with WebP fallback for photos
- [ ] SVG for icons and logos
- [ ] All images have width/height attributes
- [ ] LCP image uses fetchpriority="high"
- [ ] Below-fold images use loading="lazy"
- [ ] srcset for responsive images
- [ ] Compressed under target file sizes
- [ ] All images have appropriate alt text
- [ ] SVGs are minified
