# SEO Rules (2026 Standards)

## Essential Meta Tags

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <!-- Primary Meta -->
  <title>Page Title | Brand Name</title>
  <meta name="description" content="155-160 chars. Compelling summary with keywords.">

  <!-- Canonical (prevents duplicate content) -->
  <link rel="canonical" href="https://example.com/page">

  <!-- Language -->
  <html lang="en">

  <!-- Robots -->
  <meta name="robots" content="index, follow">
</head>
```

### Title Tag Rules

- 50-60 characters max
- Primary keyword first
- Brand name last
- Unique per page

### Meta Description Rules

- 155-160 characters
- Include call-to-action
- Unique per page
- Contains target keywords naturally

---

## Open Graph (Social Sharing)

```html
<meta property="og:type" content="website" />
<meta property="og:url" content="https://example.com/page" />
<meta property="og:title" content="Page Title" />
<meta property="og:description" content="Description for social shares" />
<meta property="og:image" content="https://example.com/og-image.jpg" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:site_name" content="Brand Name" />
```

### OG Image Requirements

- Size: 1200x630px (1.91:1 ratio)
- Format: JPG or PNG
- Under 8MB
- Text readable at small sizes

---

## Twitter Cards

```html
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:site" content="@username" />
<meta name="twitter:title" content="Page Title" />
<meta name="twitter:description" content="Description" />
<meta name="twitter:image" content="https://example.com/twitter-image.jpg" />
```

---

## Structured Data (JSON-LD)

### Organization

```html
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "Company Name",
    "url": "https://example.com",
    "logo": "https://example.com/logo.png",
    "sameAs": [
      "https://twitter.com/company",
      "https://linkedin.com/company/company"
    ]
  }
</script>
```

### WebPage

```html
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "WebPage",
    "name": "Page Title",
    "description": "Page description",
    "url": "https://example.com/page"
  }
</script>
```

### Article/BlogPost

```html
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Article",
    "headline": "Article Title",
    "datePublished": "2026-01-18",
    "dateModified": "2026-01-18",
    "author": {
      "@type": "Person",
      "name": "Author Name"
    },
    "publisher": {
      "@type": "Organization",
      "name": "Company",
      "logo": {
        "@type": "ImageObject",
        "url": "https://example.com/logo.png"
      }
    }
  }
</script>
```

### Product (E-commerce)

```html
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Product",
    "name": "Product Name",
    "image": "https://example.com/product.jpg",
    "description": "Product description",
    "offers": {
      "@type": "Offer",
      "price": "29.99",
      "priceCurrency": "USD",
      "availability": "https://schema.org/InStock"
    }
  }
</script>
```

---

## Technical SEO

### robots.txt

```
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/

Sitemap: https://example.com/sitemap.xml
```

### sitemap.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-01-18</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://example.com/about</loc>
    <lastmod>2026-01-15</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

### HTTPS Required

Google uses HTTPS as a ranking signal.

### Mobile-First Indexing

Google indexes mobile version first. Ensure:

- Same content on mobile and desktop
- Mobile-friendly layout
- Readable without zooming

---

## Content Structure

### Heading Hierarchy

```html
<h1>One per page - main topic</h1>
<h2>Major sections</h2>
<h3>Subsections</h3>
<h4>Details</h4>
```

### Image SEO

```html
<img
  src="product-name-keyword.jpg"
  alt="Descriptive text with keywords"
  width="800"
  height="600"
  loading="lazy"
/>
```

### Internal Linking

- Link to related pages
- Use descriptive anchor text (not "click here")
- Create logical site hierarchy

---

## URL Structure

### Best Practices

```
✅ /products/blue-widget
✅ /blog/how-to-use-widgets

❌ /p?id=123
❌ /products/item_1234_v2_FINAL
```

- Lowercase only
- Hyphens not underscores
- Descriptive keywords
- Short and readable

---

## Core Web Vitals (SEO Ranking Factor)

| Metric | Target  |
| ------ | ------- |
| LCP    | < 2.5s  |
| INP    | < 200ms |
| CLS    | < 0.1   |

See `performance.md` for optimization details.

---

## AI Search Optimization (2026)

### Allow AI Crawlers

```
# robots.txt
User-agent: GPTBot
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: anthropic-ai
Allow: /
```

### Content for AI Snippets

- Clear, concise answers in first paragraph
- Use lists and tables for structured data
- Include FAQ sections

---

## Testing Tools

| Tool                     | Purpose                       |
| ------------------------ | ----------------------------- |
| Google Search Console    | Indexing, errors, performance |
| Google Rich Results Test | Validate structured data      |
| Schema.org Validator     | Check JSON-LD syntax          |
| Screaming Frog           | Site crawl analysis           |
| Ahrefs/SEMrush           | Keyword and backlink analysis |

---

## Checklist

- [ ] Unique title tag per page (50-60 chars)
- [ ] Unique meta description per page (155-160 chars)
- [ ] Canonical URL set
- [ ] Open Graph tags for social sharing
- [ ] JSON-LD structured data (appropriate type)
- [ ] robots.txt configured
- [ ] sitemap.xml submitted to Search Console
- [ ] HTTPS enabled
- [ ] Mobile-friendly
- [ ] Core Web Vitals passing
- [ ] Proper heading hierarchy (one H1)
- [ ] Images have alt text
- [ ] Internal links use descriptive text
