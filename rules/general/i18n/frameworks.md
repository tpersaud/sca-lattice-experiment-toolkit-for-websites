# Framework i18n Integration

Internationalization libraries for popular frameworks.

---

## React

### react-intl (FormatJS)

Industry standard, ICU MessageFormat support.

```bash
npm install react-intl
```

```tsx
// app/providers.tsx
import { IntlProvider } from 'react-intl';
import messages from '../locales/en.json';

export function Providers({ children }: { children: React.ReactNode }) {
  const locale = 'en';
  
  return (
    <IntlProvider locale={locale} messages={messages}>
      {children}
    </IntlProvider>
  );
}
```

```tsx
// components/Greeting.tsx
import { FormattedMessage, useIntl } from 'react-intl';

function Greeting({ name }: { name: string }) {
  const intl = useIntl();
  
  // Component-based
  return (
    <h1>
      <FormattedMessage id="greeting" values={{ name }} />
    </h1>
  );
  
  // Or imperative
  const message = intl.formatMessage({ id: 'greeting' }, { name });
  return <h1>{message}</h1>;
}
```

```tsx
// Formatting
import { FormattedNumber, FormattedDate } from 'react-intl';

<FormattedNumber value={1234.56} style="currency" currency="USD" />
// "$1,234.56"

<FormattedDate value={new Date()} dateStyle="long" />
// "December 31, 2024"
```

### react-i18next

Popular alternative, simpler API.

```bash
npm install react-i18next i18next
```

```typescript
// i18n.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import en from './locales/en.json';
import es from './locales/es.json';

i18n.use(initReactI18next).init({
  resources: {
    en: { translation: en },
    es: { translation: es },
  },
  lng: 'en',
  fallbackLng: 'en',
  interpolation: {
    escapeValue: false,
  },
});

export default i18n;
```

```tsx
// components/Greeting.tsx
import { useTranslation } from 'react-i18next';

function Greeting({ name }: { name: string }) {
  const { t } = useTranslation();
  
  return <h1>{t('greeting', { name })}</h1>;
}
```

---

## Next.js

### next-intl (Recommended)

Built for App Router, type-safe.

```bash
npm install next-intl
```

```typescript
// i18n.ts
import { getRequestConfig } from 'next-intl/server';

export default getRequestConfig(async ({ locale }) => ({
  messages: (await import(`./locales/${locale}.json`)).default,
}));
```

```typescript
// middleware.ts
import createMiddleware from 'next-intl/middleware';

export default createMiddleware({
  locales: ['en', 'es', 'fr'],
  defaultLocale: 'en',
});

export const config = {
  matcher: ['/((?!api|_next|.*\\..*).*)'],
};
```

```tsx
// app/[locale]/page.tsx
import { useTranslations } from 'next-intl';

export default function Home() {
  const t = useTranslations('home');
  
  return <h1>{t('title')}</h1>;
}
```

### Built-in i18n Routing (Pages Router)

```javascript
// next.config.js
module.exports = {
  i18n: {
    locales: ['en', 'es', 'fr'],
    defaultLocale: 'en',
  },
};
```

---

## Vue

### vue-i18n

Official Vue i18n solution.

```bash
npm install vue-i18n
```

```typescript
// i18n.ts
import { createI18n } from 'vue-i18n';
import en from './locales/en.json';
import es from './locales/es.json';

export const i18n = createI18n({
  legacy: false, // Composition API
  locale: 'en',
  fallbackLocale: 'en',
  messages: { en, es },
});
```

```vue
<!-- Component.vue -->
<script setup>
import { useI18n } from 'vue-i18n';

const { t, locale } = useI18n();
</script>

<template>
  <h1>{{ t('greeting', { name: 'World' }) }}</h1>
  
  <button @click="locale = 'es'">Español</button>
</template>
```

```vue
<!-- Formatting -->
<template>
  <p>{{ $n(1234.56, 'currency') }}</p>
  <p>{{ $d(new Date(), 'long') }}</p>
</template>
```

---

## Angular

### @angular/localize

Official Angular i18n.

```bash
ng add @angular/localize
```

```html
<!-- Template -->
<h1 i18n="greeting|A greeting message">Hello, {{ name }}!</h1>

<p i18n>
  {count, plural, 
    =0 {No items}
    =1 {One item}
    other {{{count}} items}
  }
</p>
```

```bash
# Extract messages
ng extract-i18n --output-path src/locale

# Build for specific locale
ng build --localize
```

### ngx-translate (Alternative)

Runtime translations (no build per locale).

```bash
npm install @ngx-translate/core @ngx-translate/http-loader
```

```typescript
// app.module.ts
import { TranslateModule, TranslateLoader } from '@ngx-translate/core';
import { TranslateHttpLoader } from '@ngx-translate/http-loader';

export function HttpLoaderFactory(http: HttpClient) {
  return new TranslateHttpLoader(http, './assets/i18n/', '.json');
}

@NgModule({
  imports: [
    TranslateModule.forRoot({
      loader: {
        provide: TranslateLoader,
        useFactory: HttpLoaderFactory,
        deps: [HttpClient],
      },
    }),
  ],
})
export class AppModule {}
```

```html
<!-- Template -->
<h1>{{ 'greeting' | translate: { name: name } }}</h1>
```

---

## Svelte

### svelte-i18n

```bash
npm install svelte-i18n
```

```typescript
// i18n.ts
import { addMessages, init, getLocaleFromNavigator } from 'svelte-i18n';
import en from './locales/en.json';
import es from './locales/es.json';

addMessages('en', en);
addMessages('es', es);

init({
  fallbackLocale: 'en',
  initialLocale: getLocaleFromNavigator(),
});
```

```svelte
<!-- Component.svelte -->
<script>
  import { _ } from 'svelte-i18n';
</script>

<h1>{$_('greeting', { values: { name: 'World' } })}</h1>
```

---

## SvelteKit

### Paraglide (Recommended)

Type-safe, compile-time i18n.

```bash
npx @inlang/paraglide-js init
```

```typescript
// src/lib/i18n.ts
import * as m from '$paraglide/messages';

// Type-safe, autocomplete for message IDs
m.greeting({ name: 'World' });
```

```svelte
<script>
  import * as m from '$paraglide/messages';
</script>

<h1>{m.greeting({ name: 'World' })}</h1>
```

---

## Vanilla JavaScript

### Lightweight Custom Solution

```typescript
// i18n.ts
type Messages = Record<string, string>;
type Locale = 'en' | 'es' | 'fr';

let currentLocale: Locale = 'en';
let messages: Messages = {};

const allMessages: Record<Locale, Messages> = {
  en: { greeting: 'Hello, {name}!' },
  es: { greeting: '¡Hola, {name}!' },
  fr: { greeting: 'Bonjour, {name}!' },
};

export function setLocale(locale: Locale) {
  currentLocale = locale;
  messages = allMessages[locale];
  document.documentElement.lang = locale;
}

export function t(key: string, values?: Record<string, string>): string {
  let message = messages[key] || key;
  
  if (values) {
    for (const [k, v] of Object.entries(values)) {
      message = message.replace(`{${k}}`, v);
    }
  }
  
  return message;
}

// Initialize
setLocale('en');
```

```typescript
// Usage
import { t, setLocale } from './i18n';

t('greeting', { name: 'World' }); // "Hello, World!"

setLocale('es');
t('greeting', { name: 'World' }); // "¡Hola, World!"
```

---

## Framework Comparison

| Feature | react-intl | react-i18next | next-intl | vue-i18n |
|---------|------------|---------------|-----------|----------|
| ICU MessageFormat | ✅ | Plugin | ✅ | ✅ |
| TypeScript | ✅ | ✅ | ✅ | ✅ |
| SSR | ✅ | ✅ | ✅ | ✅ |
| Bundle size | Medium | Small | Small | Medium |
| Learning curve | Medium | Low | Low | Low |

---

## See Also

- `translations.md` — Translation file formats
- `formatting.md` — Intl API
- `rtl.md` — RTL support
