# Internationalization (i18n)

Rules for building multilingual applications.

---

## Purpose

This folder contains patterns for internationalizing web applications. i18n enables your app to support multiple languages and locales.

## Files

| File              | Purpose                                  |
| ----------------- | ---------------------------------------- |
| `translations.md` | Translation files, keys, pluralization   |
| `formatting.md`   | Numbers, dates, currencies with Intl API |
| `rtl.md`          | Right-to-left layout support             |
| `frameworks.md`   | Framework-specific i18n libraries        |

## Do You Need i18n?

**Not every project needs internationalization.** Be honest about your requirements.

### Skip i18n If

- **Single market forever** — US-only SaaS, local business app
- **Internal tool** — Known users, single locale
- **MVP/prototype** — Validating idea, not scaling yet
- **Technical product** — Developer tools where English is standard

### Implement i18n If

- **Multiple markets planned** — Even if launching with one
- **Global user base** — International customers expected
- **Enterprise sales** — Localization often required for contracts
- **Consumer app** — Broad audience across regions
- **Legal/compliance** — Some regions require local language

### The "Maybe Later" Trap

Adding i18n later is expensive:

- Every hardcoded string must be found and extracted
- Component structure may need changes
- Testing burden increases significantly

**If you're uncertain:** Set up minimal i18n infrastructure (externalized strings) but don't invest in translations until needed. This keeps the door open without over-engineering.

---

## Key Concepts

### Locale

A locale identifies language + region:

```
en-US    → English (United States)
en-GB    → English (United Kingdom)
es-MX    → Spanish (Mexico)
zh-Hans  → Chinese (Simplified)
ar-SA    → Arabic (Saudi Arabia)
```

### Translation Keys

Externalized strings with identifiers:

```json
{
  "greeting": "Hello, {name}!",
  "items.count": "{count, plural, one {# item} other {# items}}"
}
```

### Formatting

Locale-aware formatting for:

- **Numbers** — `1,234.56` vs `1.234,56`
- **Dates** — `12/31/2024` vs `31/12/2024`
- **Currencies** — `$1,234` vs `1.234 €`

---

## Key Principles

1. **Externalize all strings** — No hardcoded user-facing text
2. **Use ICU MessageFormat** — Standard for pluralization
3. **Intl API first** — Browser-native formatting
4. **CSS logical properties** — LTR/RTL agnostic
5. **Test with pseudo-localization** — Catch issues early

---

## Quick Start

### 1. Set Up Translation Files

```
locales/
├── en.json
├── es.json
├── fr.json
└── ar.json
```

### 2. Use Intl API for Formatting

```javascript
const formatter = new Intl.NumberFormat('de-DE', {
  style: 'currency',
  currency: 'EUR',
});
formatter.format(1234.56); // "1.234,56 €"
```

### 3. Use CSS Logical Properties

```css
/* Instead of margin-left, use: */
.sidebar {
  margin-inline-start: 1rem;
}
```

### 4. Add Framework Integration

```tsx
// React with react-intl
<FormattedMessage id="greeting" values={{ name: user.name }} />
```

---

## See Also

- `../../discipline/web-ui/` — UI patterns
- `../../lang/css/` — CSS patterns for RTL
- `../../general/core/` — Core principles
