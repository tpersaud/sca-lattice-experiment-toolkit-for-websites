# Right-to-Left (RTL) Support

Patterns for supporting RTL languages like Arabic, Hebrew, and Persian.

---

## RTL Languages

| Language | Code | Direction |
|----------|------|-----------|
| Arabic | ar | RTL |
| Hebrew | he | RTL |
| Persian (Farsi) | fa | RTL |
| Urdu | ur | RTL |
| Pashto | ps | RTL |

---

## HTML Direction

### Document Level

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
  <head>
    <meta charset="UTF-8">
    <title>موقعي</title>
  </head>
  <body>
    <!-- Content flows right-to-left -->
  </body>
</html>
```

### Element Level

```html
<!-- Override direction for specific elements -->
<p dir="ltr">This stays left-to-right</p>

<!-- Auto-detect based on content -->
<p dir="auto">مرحبا Hello</p>
```

### Dynamic Direction

```javascript
function setDirection(locale) {
  const rtlLocales = ['ar', 'he', 'fa', 'ur', 'ps'];
  const lang = locale.split('-')[0];
  const dir = rtlLocales.includes(lang) ? 'rtl' : 'ltr';
  
  document.documentElement.lang = locale;
  document.documentElement.dir = dir;
}
```

---

## CSS Logical Properties

Use logical properties instead of physical properties for automatic RTL support.

### Margins and Padding

```css
/* ❌ Physical — doesn't flip for RTL */
.sidebar {
  margin-left: 1rem;
  padding-right: 2rem;
}

/* ✅ Logical — automatically flips */
.sidebar {
  margin-inline-start: 1rem;
  padding-inline-end: 2rem;
}
```

### Property Mapping

| Physical | Logical |
|----------|---------|
| `left` | `inset-inline-start` |
| `right` | `inset-inline-end` |
| `top` | `inset-block-start` |
| `bottom` | `inset-block-end` |
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `padding-left` | `padding-inline-start` |
| `padding-right` | `padding-inline-end` |
| `border-left` | `border-inline-start` |
| `border-right` | `border-inline-end` |
| `text-align: left` | `text-align: start` |
| `text-align: right` | `text-align: end` |

### Positioning

```css
/* ❌ Physical */
.icon {
  position: absolute;
  left: 10px;
}

/* ✅ Logical */
.icon {
  position: absolute;
  inset-inline-start: 10px;
}
```

### Flexbox

```css
.container {
  display: flex;
  /* flex-direction: row automatically respects dir */
}

/* Gap shorthand is already logical */
.container {
  gap: 1rem;
}
```

### Shorthand Properties

```css
/* ❌ Physical shorthand */
.box {
  margin: 10px 20px 10px 30px; /* top right bottom left */
}

/* ✅ Logical shorthand */
.box {
  margin-block: 10px;        /* top and bottom */
  margin-inline: 30px 20px;  /* start and end */
}

/* Or use individual properties */
.box {
  margin-block-start: 10px;
  margin-block-end: 10px;
  margin-inline-start: 30px;
  margin-inline-end: 20px;
}
```

---

## Borders and Corners

### Border Radius

```css
/* ❌ Physical */
.card {
  border-top-left-radius: 8px;
  border-top-right-radius: 8px;
}

/* ✅ Logical */
.card {
  border-start-start-radius: 8px;
  border-start-end-radius: 8px;
}
```

### Border Sides

```css
/* ❌ Physical */
.item {
  border-left: 2px solid blue;
}

/* ✅ Logical */
.item {
  border-inline-start: 2px solid blue;
}
```

---

## Transforms and Animations

### Mirroring Icons

Some icons need to flip for RTL:

```css
/* Icons that should flip */
[dir="rtl"] .icon-arrow,
[dir="rtl"] .icon-chevron,
[dir="rtl"] .icon-back {
  transform: scaleX(-1);
}
```

### Icons That Should NOT Flip

- Checkmarks ✓
- Plus/minus signs + -
- Media controls (play, pause)
- Clock faces
- Logos and branding

### Animation Direction

```css
/* Slide in from start */
@keyframes slideIn {
  from {
    transform: translateX(-100%);
  }
  to {
    transform: translateX(0);
  }
}

/* RTL-aware slide */
[dir="rtl"] .slide-in {
  animation: slideInRtl 0.3s ease-out;
}

@keyframes slideInRtl {
  from {
    transform: translateX(100%);
  }
  to {
    transform: translateX(0);
  }
}
```

---

## Bidirectional Text

### Mixed Content

```html
<!-- Arabic with English product name -->
<p>اشتريت <span dir="ltr">iPhone 15 Pro</span> اليوم</p>
```

### Unicode Control Characters

```javascript
// Left-to-Right Mark
const LRM = '\u200E';

// Right-to-Left Mark
const RLM = '\u200F';

// Use to fix bidirectional issues
const text = `${RLM}${arabicText}${LRM}${englishText}`;
```

### CSS Isolation

```css
.isolated {
  unicode-bidi: isolate;
}

.override-rtl {
  unicode-bidi: bidi-override;
  direction: rtl;
}
```

---

## Component Patterns

### Navigation

```css
.nav {
  display: flex;
  gap: 1rem;
  /* Flexbox respects dir automatically */
}

.nav-icon {
  margin-inline-end: 0.5rem;
}
```

### Forms

```css
.form-group {
  display: flex;
  flex-direction: column;
}

.form-label {
  text-align: start;
  margin-block-end: 0.5rem;
}

.form-input {
  padding-inline-start: 0.75rem;
}

/* Icon inside input */
.input-with-icon {
  position: relative;
}

.input-icon {
  position: absolute;
  inset-inline-start: 0.75rem;
  inset-block-start: 50%;
  transform: translateY(-50%);
}

.input-with-icon input {
  padding-inline-start: 2.5rem;
}
```

### Tables

```css
.table {
  text-align: start;
}

.table th:first-child,
.table td:first-child {
  padding-inline-start: 1rem;
}

.table th:last-child,
.table td:last-child {
  padding-inline-end: 1rem;
}
```

---

## Testing RTL

### Browser DevTools

```javascript
// Toggle RTL in console
document.documentElement.dir = 'rtl';
document.documentElement.lang = 'ar';
```

### Storybook

```javascript
// .storybook/preview.js
export const globalTypes = {
  direction: {
    name: 'Direction',
    defaultValue: 'ltr',
    toolbar: {
      items: ['ltr', 'rtl'],
    },
  },
};

export const decorators = [
  (Story, context) => (
    <div dir={context.globals.direction}>
      <Story />
    </div>
  ),
];
```

### Checklist

- [ ] Text alignment flips correctly
- [ ] Icons that should mirror do mirror
- [ ] Icons that shouldn't mirror don't
- [ ] Forms work correctly
- [ ] Navigation order is correct
- [ ] Animations flow the right direction
- [ ] Numbers display correctly
- [ ] Mixed content (LTR in RTL) works

---

## See Also

- `translations.md` — Translation files
- `formatting.md` — Intl API formatting
- `frameworks.md` — Framework RTL support
- `../../lang/css/` — CSS patterns
