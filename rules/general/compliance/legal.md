# Legal Compliance Rules (2026 Standards)

## Privacy Regulations Overview

| Regulation    | Region     | Applies When                               |
| ------------- | ---------- | ------------------------------------------ |
| **GDPR**      | EU/EEA     | Any EU user data                           |
| **CCPA/CPRA** | California | CA residents, $25M+ revenue or 100K+ users |
| **LGPD**      | Brazil     | Brazilian user data                        |
| **PIPEDA**    | Canada     | Canadian user data                         |

**Default:** Comply with GDPR (strictest) and you're covered for most.

---

## Cookie Consent (GDPR/ePrivacy)

### Required Banner

```html
<div
  id="cookie-banner"
  role="dialog"
  aria-label="Cookie consent"
  aria-modal="true"
>
  <p>
    We use cookies to improve your experience. <a href="/privacy">Learn more</a>
  </p>
  <div class="cookie-banner__actions">
    <button id="accept-cookies" class="btn btn--primary">Accept All</button>
    <button id="reject-cookies" class="btn btn--secondary">
      Reject Non-Essential
    </button>
    <button id="customize-cookies" class="btn btn--link">Customize</button>
  </div>
</div>
```

### Cookie Categories

| Category               | Consent Required | Examples                   |
| ---------------------- | ---------------- | -------------------------- |
| **Strictly Necessary** | No               | Session, CSRF, auth        |
| **Functional**         | Yes              | Preferences, language      |
| **Analytics**          | Yes              | Google Analytics, Mixpanel |
| **Marketing**          | Yes              | Ad tracking, retargeting   |

### Implementation

```javascript
const COOKIE_CONSENT_KEY = 'cookie_consent';

function getConsent() {
  const consent = localStorage.getItem(COOKIE_CONSENT_KEY);
  return consent ? JSON.parse(consent) : null;
}

function setConsent(categories) {
  localStorage.setItem(
    COOKIE_CONSENT_KEY,
    JSON.stringify({
      categories,
      timestamp: new Date().toISOString(),
      version: '1.0',
    })
  );

  applyConsent(categories);
}

function applyConsent(categories) {
  if (categories.analytics) {
    loadAnalytics();
  }
  if (categories.marketing) {
    loadMarketingPixels();
  }
}

// Don't load tracking until consent given
if (!getConsent()) {
  showCookieBanner();
}
```

---

## Privacy Policy Requirements

### Required Sections

1. **What data we collect** — Be specific
2. **How we use it** — Each purpose
3. **Who we share it with** — Third parties
4. **How long we keep it** — Retention periods
5. **Your rights** — Access, deletion, portability
6. **How to contact us** — DPO or contact info
7. **Cookie policy** — Can be separate page
8. **Updates** — How we notify of changes

### Required Links

```html
<footer>
  <a href="/privacy">Privacy Policy</a>
  <a href="/terms">Terms of Service</a>
  <a href="/cookies">Cookie Policy</a>
</footer>
```

---

## Data Collection Forms

### Consent Checkboxes

```html
<form>
  <!-- Required checkbox for marketing -->
  <label class="checkbox">
    <input type="checkbox" name="marketing_consent" id="marketing" />
    <span>I agree to receive marketing emails</span>
  </label>

  <!-- Link to privacy policy -->
  <p class="form__legal">
    By submitting, you agree to our
    <a href="/privacy" target="_blank">Privacy Policy</a>.
  </p>
</form>
```

### Double Opt-In (Email Marketing)

```javascript
// 1. User submits email
// 2. Send confirmation email
// 3. User clicks confirmation link
// 4. Only then add to marketing list

async function subscribeEmail(email) {
  await api.post('/subscribe', {
    email,
    pending: true, // Not confirmed yet
    timestamp: new Date().toISOString(),
  });

  await sendConfirmationEmail(email);
}
```

---

## Right to Deletion (GDPR Article 17)

### Delete User Data Endpoint

```javascript
// Must delete ALL user data within 30 days
app.delete('/api/user/:id/data', async (req, res) => {
  const userId = req.params.id;

  // Verify identity first
  if (!verifyUserIdentity(req)) {
    return res.status(401).json({ error: 'Identity verification required' });
  }

  // Delete from all systems
  await Promise.all([
    db.users.delete(userId),
    db.orders.anonymize(userId),
    analytics.deleteUser(userId),
    email.unsubscribe(userId),
    cdn.deleteUserAssets(userId),
  ]);

  // Log for compliance audit
  await auditLog.record({
    action: 'user_data_deletion',
    userId,
    timestamp: new Date().toISOString(),
    requestedBy: req.user.id,
  });

  res.json({ success: true });
});
```

---

## Data Export (GDPR Article 20)

### Export User Data

```javascript
app.get('/api/user/:id/export', async (req, res) => {
  const userId = req.params.id;

  const userData = {
    profile: await db.users.findById(userId),
    orders: await db.orders.findByUser(userId),
    preferences: await db.preferences.findByUser(userId),
    exportDate: new Date().toISOString(),
  };

  res.setHeader('Content-Type', 'application/json');
  res.setHeader(
    'Content-Disposition',
    `attachment; filename="user-data-${userId}.json"`
  );
  res.json(userData);
});
```

---

## Age Verification (COPPA)

### If Collecting Data from Minors

```html
<label for="birthdate">Date of Birth</label>
<input type="date" id="birthdate" name="birthdate" required />
```

```javascript
function verifyAge(birthdate) {
  const age = calculateAge(birthdate);

  if (age < 13) {
    // COPPA: Cannot collect data from children under 13
    showError('You must be 13 or older to use this service.');
    return false;
  }

  if (age < 16) {
    // GDPR: Need parental consent for 13-15
    showParentalConsentFlow();
    return false;
  }

  return true;
}
```

---

## Terms of Service

### Required Sections

1. **Acceptance of terms**
2. **User responsibilities**
3. **Prohibited uses**
4. **Intellectual property**
5. **Disclaimers & limitations**
6. **Termination**
7. **Governing law**
8. **Dispute resolution**
9. **Changes to terms**
10. **Contact information**

---

## Accessibility (ADA/Section 508)

### Required for US Businesses

- WCAG 2.1 AA minimum
- See `accessibility-aria.md` for implementation
- Document accessibility statement

### Accessibility Statement

```html
<a href="/accessibility">Accessibility Statement</a>
```

---

## E-Commerce Requirements

### Required Information

```html
<!-- Product pages must include -->
<div class="product">
  <p class="product__price">$29.99</p>
  <p class="product__shipping">Free shipping on orders over $50</p>
  <p class="product__returns">30-day return policy</p>
</div>

<!-- Checkout must include -->
<p>Total includes tax and shipping</p>
<p>By purchasing, you agree to our <a href="/terms">Terms</a></p>
```

### PCI DSS (Credit Cards)

- Never store full card numbers
- Use tokenized payment providers (Stripe, Braintree)
- HTTPS required
- Security headers enabled

---

## Third-Party Services

### Data Processing Agreements (DPA)

Must have DPA with any service processing user data:

- Analytics (Google, Mixpanel)
- Email (Mailchimp, Sendgrid)
- Payment (Stripe, PayPal)
- Hosting (AWS, Vercel)

### Disclosure

List all third parties in privacy policy.

---

## Audit Trail

### Log Consent Changes

```javascript
function logConsentChange(userId, action, categories) {
  auditLog.record({
    type: 'consent_change',
    userId,
    action, // 'granted', 'revoked', 'updated'
    categories,
    ip: request.ip,
    userAgent: request.headers['user-agent'],
    timestamp: new Date().toISOString(),
  });
}
```

---

## Checklist

- [ ] Cookie consent banner before non-essential cookies
- [ ] Privacy policy accessible and up-to-date
- [ ] Terms of service accessible
- [ ] Marketing emails require explicit opt-in
- [ ] Data export functionality available
- [ ] Data deletion functionality available
- [ ] Age verification if applicable
- [ ] Accessibility statement (if US)
- [ ] DPAs with all third-party processors
- [ ] HTTPS enforced
- [ ] Consent changes logged with timestamp
