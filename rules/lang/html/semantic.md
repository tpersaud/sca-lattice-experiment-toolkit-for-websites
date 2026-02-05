# HTML — Semantic Structure

Elements, landmarks, and document structure.

---

## Applies When

- Building any HTML document
- Creating accessible page structure
- Organizing content hierarchy

---

## Document Outline

### Basic Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Page Title | Site Name</title>
</head>
<body>
  <a href="#main" class="skip-link">Skip to content</a>
  
  <header role="banner">
    <nav role="navigation" aria-label="Main">...</nav>
  </header>
  
  <main id="main" role="main">
    <article>...</article>
  </main>
  
  <aside role="complementary">...</aside>
  
  <footer role="contentinfo">...</footer>
</body>
</html>
```

---

## Landmark Elements

### Semantic Landmarks

| Element | Role | Purpose |
|---------|------|---------|
| `<header>` | banner | Site header (once per page) |
| `<nav>` | navigation | Navigation links |
| `<main>` | main | Primary content (once per page) |
| `<aside>` | complementary | Related but separate content |
| `<footer>` | contentinfo | Site footer |
| `<section>` | region | Thematic grouping (needs heading) |
| `<article>` | article | Self-contained content |

### Usage Rules

```html
<!-- ✅ One main per page -->
<main id="main">...</main>

<!-- ✅ Labeled navigation when multiple -->
<nav aria-label="Main">...</nav>
<nav aria-label="Footer">...</nav>

<!-- ✅ Section needs heading -->
<section aria-labelledby="features-heading">
  <h2 id="features-heading">Features</h2>
  ...
</section>
```

---

## Heading Hierarchy

### One H1 Per Page

```html
<h1>Page Title</h1>
  <h2>Major Section</h2>
    <h3>Subsection</h3>
    <h3>Subsection</h3>
  <h2>Another Major Section</h2>
    <h3>Subsection</h3>
```

### Don't Skip Levels

```html
<!-- ❌ Wrong: skips h2 -->
<h1>Title</h1>
<h3>Section</h3>

<!-- ✅ Correct hierarchy -->
<h1>Title</h1>
<h2>Section</h2>
```

---

## Content Elements

### Text Content

| Element | Use For |
|---------|---------|
| `<p>` | Paragraphs of text |
| `<blockquote>` | Extended quotations |
| `<cite>` | Title of a work |
| `<q>` | Inline quotations |
| `<abbr>` | Abbreviations |
| `<time>` | Dates and times |
| `<address>` | Contact information |
| `<pre>` | Preformatted text |
| `<code>` | Code snippets |

### Example Usage

```html
<p>The meeting is scheduled for 
  <time datetime="2026-02-04T14:00">February 4 at 2pm</time>.
</p>

<blockquote cite="https://example.com/quote">
  <p>This is a quotation.</p>
  <footer>— <cite>Author Name</cite></footer>
</blockquote>

<p>The <abbr title="World Wide Web">WWW</abbr> was invented in 1989.</p>
```

---

## Lists

### Unordered (No Sequence)

```html
<ul>
  <li>Item one</li>
  <li>Item two</li>
</ul>
```

### Ordered (Sequence Matters)

```html
<ol>
  <li>First step</li>
  <li>Second step</li>
</ol>
```

### Description Lists

```html
<dl>
  <dt>Term</dt>
  <dd>Definition of the term</dd>
  
  <dt>Another term</dt>
  <dd>Its definition</dd>
</dl>
```

---

## Interactive Disclosure

### Details/Summary

```html
<details>
  <summary>Click to expand</summary>
  <p>Hidden content revealed when expanded.</p>
</details>

<!-- Open by default -->
<details open>
  <summary>FAQ Question</summary>
  <p>Answer to the question.</p>
</details>
```

### Dialog (Modal)

```html
<dialog id="confirm-dialog">
  <h2>Confirm Action</h2>
  <p>Are you sure?</p>
  <button onclick="this.closest('dialog').close()">Cancel</button>
  <button onclick="confirm()">Confirm</button>
</dialog>

<script>
  document.getElementById('confirm-dialog').showModal();
</script>
```

---

## Tables

### Accessible Table Structure

```html
<table>
  <caption>Monthly Sales Data</caption>
  <thead>
    <tr>
      <th scope="col">Month</th>
      <th scope="col">Revenue</th>
      <th scope="col">Units</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">January</th>
      <td>$10,000</td>
      <td>150</td>
    </tr>
  </tbody>
</table>
```

### Key Attributes

- `<caption>` — Table title (visible)
- `scope="col"` — Column header
- `scope="row"` — Row header

---

## Figures

### Image with Caption

```html
<figure>
  <img src="chart.png" alt="Sales increased 25% in Q4">
  <figcaption>Figure 1: Quarterly sales performance</figcaption>
</figure>
```

### Code with Caption

```html
<figure>
  <pre><code>function hello() { return 'world'; }</code></pre>
  <figcaption>Example: Basic function</figcaption>
</figure>
```

---

## Checklist

- [ ] One `<main>` per page
- [ ] One `<h1>` per page
- [ ] Heading hierarchy doesn't skip levels
- [ ] Landmarks have labels when duplicated
- [ ] Tables have captions and scope attributes
- [ ] Skip link to main content
- [ ] `lang` attribute on `<html>`

---

## See Also

- `forms.md` — Form markup patterns
- `svg.md` — Inline SVG
- `../../discipline/web-ui/accessibility.md` — ARIA and screen readers
