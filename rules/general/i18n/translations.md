# Translation Management

Patterns for managing translation files and workflows.

---

## File Structure

### JSON Format (Recommended)

```
locales/
├── en.json        # English (source)
├── es.json        # Spanish
├── fr.json        # French
├── de.json        # German
├── ar.json        # Arabic
└── zh-Hans.json   # Chinese (Simplified)
```

### Flat vs Nested Keys

**Flat (Recommended):**

```json
{
  "common.save": "Save",
  "common.cancel": "Cancel",
  "user.profile.title": "Your Profile",
  "user.profile.email": "Email Address"
}
```

**Nested:**

```json
{
  "common": {
    "save": "Save",
    "cancel": "Cancel"
  },
  "user": {
    "profile": {
      "title": "Your Profile",
      "email": "Email Address"
    }
  }
}
```

Flat keys are easier to search and manage in translation tools.

---

## Key Naming Conventions

### Structure

```
{namespace}.{feature}.{element}
```

### Examples

```json
{
  "nav.home": "Home",
  "nav.settings": "Settings",
  
  "auth.login.title": "Sign In",
  "auth.login.email": "Email",
  "auth.login.password": "Password",
  "auth.login.submit": "Sign In",
  "auth.login.error.invalid": "Invalid email or password",
  
  "user.profile.title": "Profile",
  "user.profile.name": "Full Name",
  
  "order.status.pending": "Pending",
  "order.status.shipped": "Shipped",
  "order.status.delivered": "Delivered"
}
```

### Naming Rules

- **Lowercase** with dots as separators
- **Descriptive** — Clear what the string is for
- **Consistent** — Same pattern across app
- **No abbreviations** — `button` not `btn`

---

## ICU MessageFormat

Standard format for complex messages.

### Variables

```json
{
  "greeting": "Hello, {name}!"
}
```

```javascript
formatMessage({ id: 'greeting' }, { name: 'John' });
// "Hello, John!"
```

### Pluralization

```json
{
  "items.count": "{count, plural, one {# item} other {# items}}"
}
```

```javascript
formatMessage({ id: 'items.count' }, { count: 1 });  // "1 item"
formatMessage({ id: 'items.count' }, { count: 5 });  // "5 items"
```

### Full Plural Categories

Some languages need more categories:

```json
{
  "items.count": "{count, plural, zero {No items} one {# item} two {# items} few {# items} many {# items} other {# items}}"
}
```

| Category | Languages Using It |
|----------|-------------------|
| zero | Arabic, Welsh |
| one | English, Spanish, German |
| two | Arabic, Welsh, Slovenian |
| few | Russian, Polish, Czech |
| many | Russian, Polish, Arabic |
| other | All languages |

### Select (Gender/Variants)

```json
{
  "invite": "{gender, select, male {He invited you} female {She invited you} other {They invited you}}"
}
```

### Rich Text

```json
{
  "terms": "By signing up, you agree to our <link>Terms of Service</link>."
}
```

```tsx
<FormattedMessage
  id="terms"
  values={{
    link: (chunks) => <a href="/terms">{chunks}</a>
  }}
/>
```

---

## Translation Workflow

### Source of Truth

```
1. Developer adds key to en.json (source)
2. Translation tool syncs source
3. Translators translate in tool
4. CI pulls translations back to repo
```

### Translation Tools

| Tool | Best For |
|------|----------|
| Crowdin | Open source, GitHub integration |
| Lokalise | Developer experience |
| Phrase | Enterprise, complex workflows |
| Transifex | Large teams |
| POEditor | Simple projects |

### Crowdin Example

```yaml
# crowdin.yml
project_id: "12345"
api_token_env: CROWDIN_TOKEN
base_path: "."

files:
  - source: /locales/en.json
    translation: /locales/%two_letters_code%.json
```

```bash
# Upload source
crowdin upload sources

# Download translations
crowdin download
```

---

## Context for Translators

### Add Descriptions

```json
{
  "save": {
    "message": "Save",
    "description": "Button text for saving a form"
  }
}
```

Or with comments (JSON5 or separate file):

```javascript
// locales/en.js
export default {
  // Button text for saving a document
  "document.save": "Save",
  
  // Shown when no results found in search
  "search.empty": "No results found",
};
```

### Screenshot References

Most translation tools support attaching screenshots to show context.

---

## Missing Translations

### Fallback Strategy

```javascript
const messages = {
  en: enMessages,
  es: esMessages,
  fr: frMessages,
};

// Fallback chain: es-MX → es → en
function getMessages(locale) {
  const [lang, region] = locale.split('-');
  return {
    ...messages.en,           // Base fallback
    ...messages[lang],        // Language
    ...messages[locale],      // Full locale
  };
}
```

### Development Warnings

```javascript
// Show missing translation keys in development
if (process.env.NODE_ENV === 'development') {
  if (!messages[id]) {
    console.warn(`Missing translation: ${id}`);
  }
}
```

---

## Pseudo-Localization

Test i18n without real translations.

### Example

```
"Save" → "[Šåvé]"
"Hello, {name}!" → "[Hélló, {name}! !!!]"
```

### Benefits

- **Find hardcoded strings** — They won't be transformed
- **Test text expansion** — Some languages are 30% longer
- **Verify formatting** — Variables still work
- **Check layout** — UI handles longer strings

### Implementation

```javascript
function pseudoLocalize(text) {
  const map = {
    a: 'á', e: 'é', i: 'í', o: 'ó', u: 'ú',
    A: 'Á', E: 'É', I: 'Í', O: 'Ó', U: 'Ú',
  };
  
  const transformed = text.replace(/[aeiouAEIOU]/g, (c) => map[c] || c);
  const padding = '!'.repeat(Math.ceil(text.length * 0.3));
  
  return `[${transformed} ${padding}]`;
}
```

---

## See Also

- `formatting.md` — Number/date formatting
- `rtl.md` — Right-to-left support
- `frameworks.md` — Framework integrations
