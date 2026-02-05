# Tailwind CSS

Utility-first CSS framework for rapid development.

---

## Philosophy

Write styles directly in HTML using utility classes instead of custom CSS.

```html
<!-- Traditional CSS -->
<button class="btn btn-primary">Click me</button>

<!-- Tailwind -->
<button class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
  Click me
</button>
```

---

## When to Use

### ✅ Good Fit

- **Rapid prototyping** — fast iteration
- **Component-based UI** — React, Vue, Svelte
- **Design systems** — consistent spacing/colors
- **Team alignment** — shared vocabulary

### ❌ Poor Fit

- **Content-heavy sites** — blog posts, documentation
- **Third-party styling** — CMS themes, widgets
- **Small projects** — overkill for simple sites
- **Strong CSS preference** — team knows CSS well

---

## Core Concepts

### Utility Classes

```html
<!-- Spacing -->
<div class="p-4 m-2 px-6 py-3 mt-4 mb-8">

<!-- Colors -->
<div class="bg-blue-500 text-white border-gray-200">

<!-- Typography -->
<p class="text-lg font-bold text-center leading-relaxed">

<!-- Layout -->
<div class="flex items-center justify-between gap-4">

<!-- Sizing -->
<div class="w-full h-64 max-w-lg min-h-screen">
```

### Responsive Prefixes

Mobile-first breakpoints.

```html
<div class="w-full md:w-1/2 lg:w-1/3">
  <!-- Full width → half → third -->
</div>

<div class="flex-col md:flex-row">
  <!-- Stack → row on medium+ -->
</div>
```

| Prefix | Breakpoint |
|--------|------------|
| (none) | All sizes |
| `sm:` | ≥640px |
| `md:` | ≥768px |
| `lg:` | ≥1024px |
| `xl:` | ≥1280px |
| `2xl:` | ≥1536px |

### State Variants

```html
<button class="bg-blue-500 hover:bg-blue-600 focus:ring-2 active:bg-blue-700">

<input class="border focus:border-blue-500 focus:outline-none">

<div class="opacity-50 disabled:opacity-25">
```

### Dark Mode

```html
<div class="bg-white dark:bg-gray-900 text-black dark:text-white">
```

---

## Configuration

```javascript
// tailwind.config.js
module.exports = {
  content: ['./src/**/*.{html,js,jsx,ts,tsx}'],
  theme: {
    extend: {
      colors: {
        brand: {
          50: '#f0f9ff',
          500: '#3b82f6',
          900: '#1e3a8a',
        },
      },
      spacing: {
        '128': '32rem',
      },
      fontFamily: {
        sans: ['Inter', 'sans-serif'],
      },
    },
  },
  plugins: [],
}
```

---

## Extracting Components

### @apply (Use Sparingly)

```css
/* Only for highly reused patterns */
.btn {
  @apply px-4 py-2 rounded font-medium;
}

.btn-primary {
  @apply btn bg-blue-500 text-white hover:bg-blue-600;
}
```

### Component Abstraction (Preferred)

```jsx
// React component — better than @apply
function Button({ variant = 'primary', children }) {
  const base = 'px-4 py-2 rounded font-medium';
  const variants = {
    primary: 'bg-blue-500 text-white hover:bg-blue-600',
    secondary: 'bg-gray-200 text-gray-800 hover:bg-gray-300',
  };
  
  return (
    <button className={`${base} ${variants[variant]}`}>
      {children}
    </button>
  );
}
```

---

## Best Practices

### ✅ Do

- **Use design tokens** — stick to the scale
- **Extract components** — not CSS classes
- **Use arbitrary values sparingly** — `w-[137px]`
- **Leverage IntelliSense** — VS Code extension

### ❌ Don't

- **Over-use @apply** — defeats the purpose
- **Fight the framework** — embrace utilities
- **Mix with custom CSS** — pick one approach
- **Ignore the config** — customize properly

---

## Comparison with Vanilla CSS

| Aspect | Tailwind | Vanilla CSS |
|--------|----------|-------------|
| Learning curve | Utility names | CSS properties |
| Bundle size | Purged, small | Depends on usage |
| Consistency | Built-in scale | Manual discipline |
| Flexibility | Config-bound | Unlimited |
| Debugging | Class inspection | DevTools |

---

## Recommendation

```
Prefer: Vanilla CSS > Tailwind > CSS-in-JS

Use Tailwind when:
- Building component-based UIs
- Team agrees on utility-first
- Rapid iteration needed

Use Vanilla CSS when:
- Simple projects
- Content-heavy sites
- Team prefers traditional CSS
```

---

## See Also

- `architecture.md` — CSS organization
- `css-in-js.md` — Alternative approach
- `variables.md` — CSS custom properties
