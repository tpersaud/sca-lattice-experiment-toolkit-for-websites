# Stylelint — Core Configuration

CSS linting and best practices.

---

## Applies When

- Any project with CSS
- SCSS/Sass/Less stylesheets
- CSS-in-JS (with plugins)

---

## Installation

```bash
npm install --save-dev stylelint stylelint-config-standard
```

### For SCSS

```bash
npm install --save-dev stylelint-config-standard-scss
```

---

## Configuration

### Basic CSS

```json
// .stylelintrc.json
{
  "extends": ["stylelint-config-standard"],
  "rules": {
    "selector-class-pattern": null
  }
}
```

### SCSS

```json
// .stylelintrc.json
{
  "extends": ["stylelint-config-standard-scss"],
  "rules": {
    "selector-class-pattern": null,
    "scss/at-rule-no-unknown": true
  }
}
```

### With Prettier

```bash
npm install --save-dev stylelint-config-prettier-scss
```

```json
// .stylelintrc.json
{
  "extends": [
    "stylelint-config-standard-scss",
    "stylelint-config-prettier-scss"
  ]
}
```

---

## Recommended Rules

### Property Order

```bash
npm install --save-dev stylelint-order
```

```json
{
  "plugins": ["stylelint-order"],
  "rules": {
    "order/properties-alphabetical-order": true
  }
}
```

### No Unknown

```json
{
  "rules": {
    "property-no-unknown": true,
    "selector-pseudo-class-no-unknown": true,
    "selector-pseudo-element-no-unknown": true,
    "at-rule-no-unknown": true
  }
}
```

### Best Practices

```json
{
  "rules": {
    "declaration-no-important": true,
    "selector-max-id": 0,
    "selector-max-specificity": "0,3,3",
    "max-nesting-depth": 3,
    "no-descending-specificity": true
  }
}
```

---

## BEM Pattern

For BEM methodology:

```json
{
  "rules": {
    "selector-class-pattern": [
      "^[a-z][a-z0-9]*(-[a-z0-9]+)*(__[a-z0-9]+(-[a-z0-9]+)*)?(--[a-z0-9]+(-[a-z0-9]+)*)?$",
      {
        "message": "Expected class selector to match BEM pattern"
      }
    ]
  }
}
```

---

## Ignore Files

```gitignore
# .stylelintignore
dist/
build/
node_modules/
coverage/
*.min.css
```

---

## Scripts

```json
// package.json
{
  "scripts": {
    "lint:css": "stylelint \"**/*.{css,scss}\"",
    "lint:css:fix": "stylelint \"**/*.{css,scss}\" --fix"
  }
}
```

---

## Editor Integration

### VS Code

```json
// .vscode/settings.json
{
  "css.validate": false,
  "scss.validate": false,
  "stylelint.validate": ["css", "scss"]
}
```

### Extensions

```json
// .vscode/extensions.json
{
  "recommendations": [
    "stylelint.vscode-stylelint"
  ]
}
```

---

## Pre-Commit Integration

```json
// package.json
{
  "lint-staged": {
    "*.{css,scss}": [
      "stylelint --fix",
      "prettier --write"
    ]
  }
}
```

---

## CI Integration

```yaml
# .github/workflows/ci.yml
- name: Lint CSS
  run: npm run lint:css
```

---

## Common Rules Explained

### `declaration-no-important`

```css
/* ❌ Blocked */
.button {
  color: red !important;
}

/* ✅ Fix specificity instead */
.button.button--primary {
  color: red;
}
```

### `selector-max-id`

```css
/* ❌ Blocked (ID selectors) */
#header {
  color: red;
}

/* ✅ Use classes */
.header {
  color: red;
}
```

### `max-nesting-depth`

```scss
/* ❌ Too deep */
.a {
  .b {
    .c {
      .d {
        color: red;
      }
    }
  }
}

/* ✅ Flatten */
.a__d {
  color: red;
}
```

---

## CSS-in-JS

### Styled Components

```bash
npm install --save-dev postcss-styled-syntax
```

```json
{
  "customSyntax": "postcss-styled-syntax"
}
```

### Tailwind CSS

```bash
npm install --save-dev stylelint-config-tailwindcss
```

```json
{
  "extends": [
    "stylelint-config-standard",
    "stylelint-config-tailwindcss"
  ]
}
```

---

## Checklist

- [ ] Stylelint installed
- [ ] Standard config extended
- [ ] BEM pattern configured (if using)
- [ ] No `!important` rule enabled
- [ ] Prettier conflict resolved
- [ ] Editor integration set up
- [ ] Pre-commit hook configured
- [ ] CI script added

---

## See Also

- `../prettier/core.md` — CSS formatting
- `../../../lang/css/architecture.md` — CSS methodology
- `../../../general/git/local/hooks.md` — Pre-commit setup
