# Locale-Aware Formatting

Using the Intl API for numbers, dates, and currencies.

---

## The Intl API

Browser-native internationalization. No libraries needed.

```javascript
// Available in all modern browsers
Intl.NumberFormat
Intl.DateTimeFormat
Intl.RelativeTimeFormat
Intl.ListFormat
Intl.PluralRules
Intl.Collator
```

---

## Numbers

### Basic Formatting

```javascript
const num = 1234567.89;

new Intl.NumberFormat('en-US').format(num);  // "1,234,567.89"
new Intl.NumberFormat('de-DE').format(num);  // "1.234.567,89"
new Intl.NumberFormat('fr-FR').format(num);  // "1 234 567,89"
new Intl.NumberFormat('ar-SA').format(num);  // "١٬٢٣٤٬٥٦٧٫٨٩"
```

### Percentages

```javascript
const pct = 0.1234;

new Intl.NumberFormat('en-US', {
  style: 'percent',
  maximumFractionDigits: 1,
}).format(pct);  // "12.3%"
```

### Compact Notation

```javascript
const big = 1234567;

new Intl.NumberFormat('en-US', {
  notation: 'compact',
}).format(big);  // "1.2M"

new Intl.NumberFormat('de-DE', {
  notation: 'compact',
}).format(big);  // "1,2 Mio."
```

### Units

```javascript
new Intl.NumberFormat('en-US', {
  style: 'unit',
  unit: 'kilometer',
}).format(100);  // "100 km"

new Intl.NumberFormat('en-US', {
  style: 'unit',
  unit: 'kilometer-per-hour',
  unitDisplay: 'long',
}).format(100);  // "100 kilometers per hour"
```

---

## Currency

### Basic Formatting

```javascript
const amount = 1234.56;

new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
}).format(amount);  // "$1,234.56"

new Intl.NumberFormat('de-DE', {
  style: 'currency',
  currency: 'EUR',
}).format(amount);  // "1.234,56 €"

new Intl.NumberFormat('ja-JP', {
  style: 'currency',
  currency: 'JPY',
}).format(amount);  // "￥1,235" (no decimals for JPY)
```

### Currency Display Options

```javascript
new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
  currencyDisplay: 'symbol',      // "$1,234.56"
}).format(amount);

new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
  currencyDisplay: 'code',        // "USD 1,234.56"
}).format(amount);

new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
  currencyDisplay: 'name',        // "1,234.56 US dollars"
}).format(amount);
```

### Negative Currency

```javascript
new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
  currencySign: 'accounting',
}).format(-1234.56);  // "($1,234.56)" instead of "-$1,234.56"
```

---

## Dates and Times

### Date Formatting

```javascript
const date = new Date('2024-12-31T15:30:00');

new Intl.DateTimeFormat('en-US').format(date);  // "12/31/2024"
new Intl.DateTimeFormat('en-GB').format(date);  // "31/12/2024"
new Intl.DateTimeFormat('de-DE').format(date);  // "31.12.2024"
new Intl.DateTimeFormat('ja-JP').format(date);  // "2024/12/31"
```

### Date Style Presets

```javascript
const date = new Date('2024-12-31');

// Short
new Intl.DateTimeFormat('en-US', { dateStyle: 'short' }).format(date);
// "12/31/24"

// Medium
new Intl.DateTimeFormat('en-US', { dateStyle: 'medium' }).format(date);
// "Dec 31, 2024"

// Long
new Intl.DateTimeFormat('en-US', { dateStyle: 'long' }).format(date);
// "December 31, 2024"

// Full
new Intl.DateTimeFormat('en-US', { dateStyle: 'full' }).format(date);
// "Tuesday, December 31, 2024"
```

### Time Formatting

```javascript
const date = new Date('2024-12-31T15:30:00');

new Intl.DateTimeFormat('en-US', {
  timeStyle: 'short',
}).format(date);  // "3:30 PM"

new Intl.DateTimeFormat('en-GB', {
  timeStyle: 'short',
}).format(date);  // "15:30"

new Intl.DateTimeFormat('en-US', {
  dateStyle: 'medium',
  timeStyle: 'short',
}).format(date);  // "Dec 31, 2024, 3:30 PM"
```

### Custom Format

```javascript
new Intl.DateTimeFormat('en-US', {
  weekday: 'long',
  year: 'numeric',
  month: 'long',
  day: 'numeric',
  hour: 'numeric',
  minute: '2-digit',
  timeZoneName: 'short',
}).format(date);
// "Tuesday, December 31, 2024 at 3:30 PM CST"
```

### Timezone Handling

```javascript
const date = new Date('2024-12-31T15:30:00Z');

new Intl.DateTimeFormat('en-US', {
  timeStyle: 'long',
  timeZone: 'America/New_York',
}).format(date);  // "10:30:00 AM EST"

new Intl.DateTimeFormat('en-US', {
  timeStyle: 'long',
  timeZone: 'Europe/London',
}).format(date);  // "3:30:00 PM GMT"
```

---

## Relative Time

### Basic Usage

```javascript
const rtf = new Intl.RelativeTimeFormat('en', { numeric: 'auto' });

rtf.format(-1, 'day');     // "yesterday"
rtf.format(0, 'day');      // "today"
rtf.format(1, 'day');      // "tomorrow"
rtf.format(-3, 'week');    // "3 weeks ago"
rtf.format(2, 'month');    // "in 2 months"
```

### Always Numeric

```javascript
const rtf = new Intl.RelativeTimeFormat('en', { numeric: 'always' });

rtf.format(-1, 'day');     // "1 day ago" (not "yesterday")
rtf.format(1, 'day');      // "in 1 day" (not "tomorrow")
```

### Helper Function

```javascript
function formatRelativeTime(date, locale = 'en') {
  const rtf = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' });
  const now = new Date();
  const diffMs = date - now;
  const diffSec = Math.round(diffMs / 1000);
  const diffMin = Math.round(diffSec / 60);
  const diffHour = Math.round(diffMin / 60);
  const diffDay = Math.round(diffHour / 24);
  const diffWeek = Math.round(diffDay / 7);
  const diffMonth = Math.round(diffDay / 30);
  const diffYear = Math.round(diffDay / 365);

  if (Math.abs(diffSec) < 60) return rtf.format(diffSec, 'second');
  if (Math.abs(diffMin) < 60) return rtf.format(diffMin, 'minute');
  if (Math.abs(diffHour) < 24) return rtf.format(diffHour, 'hour');
  if (Math.abs(diffDay) < 7) return rtf.format(diffDay, 'day');
  if (Math.abs(diffWeek) < 4) return rtf.format(diffWeek, 'week');
  if (Math.abs(diffMonth) < 12) return rtf.format(diffMonth, 'month');
  return rtf.format(diffYear, 'year');
}
```

---

## Lists

### Conjunction (And)

```javascript
const items = ['Apple', 'Banana', 'Orange'];

new Intl.ListFormat('en', { type: 'conjunction' }).format(items);
// "Apple, Banana, and Orange"

new Intl.ListFormat('de', { type: 'conjunction' }).format(items);
// "Apple, Banana und Orange"
```

### Disjunction (Or)

```javascript
new Intl.ListFormat('en', { type: 'disjunction' }).format(items);
// "Apple, Banana, or Orange"
```

### Unit

```javascript
new Intl.ListFormat('en', { type: 'unit' }).format(['3 feet', '7 inches']);
// "3 feet, 7 inches"
```

---

## Sorting (Collation)

### Locale-Aware Sorting

```javascript
const words = ['réservé', 'reserve', 'Resume', 'résumé'];

// Default (code point)
words.sort();
// ['Resume', 'reserve', 'réservé', 'résumé']

// Locale-aware
const collator = new Intl.Collator('fr');
words.sort(collator.compare);
// ['reserve', 'réservé', 'Resume', 'résumé']
```

### Case-Insensitive

```javascript
const collator = new Intl.Collator('en', { sensitivity: 'base' });
words.sort(collator.compare);
```

---

## Best Practices

### Create Formatters Once

```javascript
// ❌ Bad — creates new formatter each call
function formatPrice(amount) {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
  }).format(amount);
}

// ✅ Good — reuse formatter
const priceFormatter = new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
});

function formatPrice(amount) {
  return priceFormatter.format(amount);
}
```

### Centralize Formatters

```javascript
// lib/formatters.js
export function createFormatters(locale) {
  return {
    number: new Intl.NumberFormat(locale),
    currency: new Intl.NumberFormat(locale, {
      style: 'currency',
      currency: getCurrencyForLocale(locale),
    }),
    date: new Intl.DateTimeFormat(locale, { dateStyle: 'medium' }),
    time: new Intl.DateTimeFormat(locale, { timeStyle: 'short' }),
    relativeTime: new Intl.RelativeTimeFormat(locale, { numeric: 'auto' }),
  };
}
```

---

## See Also

- `translations.md` — Translation management
- `rtl.md` — Right-to-left support
- `frameworks.md` — Framework integrations
