# Analytics Rules (2026 Standards)

## Privacy-First Analytics

### Consent-Based Loading

```javascript
// Only load analytics after consent
function initAnalytics() {
  const consent = getConsent();

  if (!consent?.analytics) {
    return; // No tracking without consent
  }

  loadAnalyticsScript();
}
```

### Privacy-Friendly Alternatives

| Service                | Privacy Level      | Features                            |
| ---------------------- | ------------------ | ----------------------------------- |
| **Plausible**          | High (no cookies)  | Simple, GDPR-compliant              |
| **Fathom**             | High (no cookies)  | Simple, privacy-focused             |
| **Umami**              | High (self-hosted) | Open source, no cookies             |
| **Google Analytics 4** | Medium             | Full features, requires consent     |
| **Mixpanel**           | Medium             | Product analytics, requires consent |

---

## Google Analytics 4 (GA4)

### Consent Mode V2 (Required 2024+)

```html
<!-- Load with consent mode -->
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag() {
    dataLayer.push(arguments);
  }

  // Default: denied
  gtag('consent', 'default', {
    analytics_storage: 'denied',
    ad_storage: 'denied',
    ad_user_data: 'denied',
    ad_personalization: 'denied',
  });
</script>

<!-- Load GA4 -->
<script
  async
  src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX"
></script>
<script>
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXX');
</script>
```

### Update Consent

```javascript
function updateAnalyticsConsent(granted) {
  gtag('consent', 'update', {
    analytics_storage: granted ? 'granted' : 'denied',
  });
}
```

### IP Anonymization (Default in GA4)

```javascript
gtag('config', 'G-XXXXXXX', {
  anonymize_ip: true, // Enabled by default in GA4
});
```

---

## Core Metrics to Track

### Page Views

```javascript
// Automatic in GA4, or manual:
gtag('event', 'page_view', {
  page_title: document.title,
  page_location: window.location.href,
  page_path: window.location.pathname,
});
```

### User Engagement

```javascript
// Track meaningful interactions
gtag('event', 'engagement', {
  engagement_time_msec: timeOnPage,
});
```

### Conversions

```javascript
// Key actions that matter to business
gtag('event', 'sign_up', {
  method: 'email',
});

gtag('event', 'purchase', {
  transaction_id: orderId,
  value: 29.99,
  currency: 'USD',
});

gtag('event', 'generate_lead', {
  lead_source: 'contact_form',
});
```

---

## Custom Events

### Event Naming Convention

```javascript
// Use snake_case, be descriptive
gtag('event', 'video_play', { video_id: 'intro' });
gtag('event', 'form_submit', { form_name: 'contact' });
gtag('event', 'button_click', { button_id: 'cta_hero' });
gtag('event', 'file_download', { file_name: 'whitepaper.pdf' });
```

### Event Parameters

```javascript
gtag('event', 'product_view', {
  item_id: 'SKU123',
  item_name: 'Product Name',
  item_category: 'Category',
  price: 29.99,
  currency: 'USD',
});
```

---

## Performance Monitoring

### Core Web Vitals Tracking

```javascript
import { onCLS, onINP, onLCP } from 'web-vitals';

function sendToAnalytics({ name, delta, id }) {
  gtag('event', name, {
    event_category: 'Web Vitals',
    event_label: id,
    value: Math.round(name === 'CLS' ? delta * 1000 : delta),
    non_interaction: true,
  });
}

onCLS(sendToAnalytics);
onINP(sendToAnalytics);
onLCP(sendToAnalytics);
```

### Error Tracking

```javascript
window.addEventListener('error', (event) => {
  gtag('event', 'exception', {
    description: event.message,
    fatal: false,
  });
});
```

---

## E-Commerce Tracking

### Product Impressions

```javascript
gtag('event', 'view_item_list', {
  item_list_id: 'category_page',
  item_list_name: 'Electronics',
  items: products.map((p) => ({
    item_id: p.sku,
    item_name: p.name,
    price: p.price,
  })),
});
```

### Add to Cart

```javascript
gtag('event', 'add_to_cart', {
  currency: 'USD',
  value: 29.99,
  items: [
    {
      item_id: 'SKU123',
      item_name: 'Product Name',
      price: 29.99,
      quantity: 1,
    },
  ],
});
```

### Purchase

```javascript
gtag('event', 'purchase', {
  transaction_id: 'T12345',
  value: 59.98,
  tax: 4.8,
  shipping: 5.0,
  currency: 'USD',
  items: cartItems,
});
```

---

## UTM Parameters

### Track Campaign Sources

```
https://example.com/?utm_source=newsletter&utm_medium=email&utm_campaign=spring_sale
```

| Parameter      | Purpose          | Example                     |
| -------------- | ---------------- | --------------------------- |
| `utm_source`   | Traffic source   | google, newsletter, twitter |
| `utm_medium`   | Marketing medium | cpc, email, social          |
| `utm_campaign` | Campaign name    | spring_sale, launch         |
| `utm_term`     | Paid keywords    | running+shoes               |
| `utm_content`  | Ad variation     | hero_cta, sidebar_ad        |

### Parse and Store

```javascript
function getUTMParams() {
  const params = new URLSearchParams(window.location.search);
  return {
    source: params.get('utm_source'),
    medium: params.get('utm_medium'),
    campaign: params.get('utm_campaign'),
    term: params.get('utm_term'),
    content: params.get('utm_content'),
  };
}

// Store for attribution
const utm = getUTMParams();
if (utm.source) {
  sessionStorage.setItem('utm', JSON.stringify(utm));
}
```

---

## Debug Mode

### GA4 Debug View

```javascript
gtag('config', 'G-XXXXXXX', {
  debug_mode: true, // Enable in development
});
```

### Console Logging

```javascript
const DEBUG = import.meta.env.DEV;

function trackEvent(name, params) {
  if (DEBUG) {
    console.log('[Analytics]', name, params);
    return;
  }
  gtag('event', name, params);
}
```

---

## Self-Hosted Analytics (Umami)

### Setup

```html
<script
  async
  src="https://analytics.yourdomain.com/script.js"
  data-website-id="your-website-id"
></script>
```

### Custom Events

```javascript
umami.track('signup', { plan: 'pro' });
umami.track('download', { file: 'whitepaper.pdf' });
```

### Benefits

- No cookies = no consent banner needed
- Full data ownership
- GDPR compliant by design
- Open source

---

## Data Retention

### Configure Retention Period

- GA4: Set to 2 months (minimum) or 14 months
- Consider business needs vs privacy

### Anonymize Historical Data

```javascript
// After user requests deletion, anonymize analytics
function anonymizeUserAnalytics(userId) {
  // Replace user ID with hash
  // Keep aggregate data, remove PII
}
```

---

## Checklist

- [ ] Analytics loaded only after consent (if cookies used)
- [ ] GA4 Consent Mode V2 implemented
- [ ] Core Web Vitals tracked
- [ ] Key conversions defined and tracked
- [ ] E-commerce events configured (if applicable)
- [ ] UTM parameters captured
- [ ] Debug mode enabled in development
- [ ] Data retention period configured
- [ ] Privacy policy lists analytics provider
