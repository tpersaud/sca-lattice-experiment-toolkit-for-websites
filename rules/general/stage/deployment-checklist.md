# Deployment Checklist (2026 Standards)

## Pre-Deployment

### Code Quality

- [ ] All tests passing
- [ ] No console.log statements in production code
- [ ] No commented-out code
- [ ] ESLint/Prettier passing
- [ ] TypeScript errors resolved (if applicable)

### Security

- [ ] Environment variables not hardcoded
- [ ] API keys in environment, not code
- [ ] HTTPS enforced
- [ ] Security headers configured (see `security.md`)
- [ ] CSP header set
- [ ] npm audit clean (no high/critical vulnerabilities)

### Performance

- [ ] Images optimized (WebP/AVIF)
- [ ] Assets minified (CSS, JS)
- [ ] Gzip/Brotli compression enabled
- [ ] Lazy loading for below-fold content
- [ ] Critical CSS inlined
- [ ] Lighthouse performance score > 90

### SEO

- [ ] Meta titles and descriptions set
- [ ] Open Graph tags configured
- [ ] Canonical URLs set
- [ ] robots.txt configured
- [ ] sitemap.xml generated and submitted
- [ ] 404 page exists and is accessible

### Accessibility

- [ ] Lighthouse accessibility score > 90
- [ ] Keyboard navigation works
- [ ] Screen reader tested
- [ ] Color contrast passing
- [ ] All images have alt text

### Legal

- [ ] Privacy policy published
- [ ] Terms of service published
- [ ] Cookie consent banner working
- [ ] Accessibility statement (if US)

---

## Environment Configuration

### Environment Variables

```bash
# .env.production
NODE_ENV=production
API_URL=https://api.example.com
ANALYTICS_ID=G-XXXXXXX

# Never commit:
# - API keys
# - Database credentials
# - JWT secrets
```

### Build Configuration

```json
{
  "scripts": {
    "build": "npm run lint && npm run test && npm run build:prod",
    "build:prod": "vite build",
    "preview": "vite preview"
  }
}
```

---

## DNS & Domain

### DNS Records

| Type  | Name | Value        | Purpose             |
| ----- | ---- | ------------ | ------------------- |
| A     | @    | Server IP    | Root domain         |
| CNAME | www  | example.com  | WWW redirect        |
| TXT   | @    | verification | Domain verification |
| MX    | @    | mail server  | Email routing       |

### SSL/TLS

- [ ] SSL certificate installed
- [ ] Certificate auto-renewal configured
- [ ] HSTS header enabled
- [ ] CAA record set (optional)

---

## Hosting Setup

### Static Hosting (Netlify/Vercel/Cloudflare)

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
```

### Node.js Server

```javascript
// Production settings
if (process.env.NODE_ENV === 'production') {
  app.use(helmet());
  app.use(compression());
  app.set('trust proxy', 1);
}
```

### Docker

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

---

## Redirects

### Common Redirects

```
# netlify.toml or _redirects
/old-page    /new-page    301
/blog/*      /articles/:splat    301
/*           /index.html    200    # SPA fallback
```

### Trailing Slash Consistency

```apache
# .htaccess - remove trailing slash
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)/$ /$1 [R=301,L]
```

---

## Error Pages

### Required Pages

- [ ] 404 page (accessible, branded)
- [ ] 500 page (static, no JS dependencies)
- [ ] Maintenance page (for planned downtime)

### Static 500 Page

```html
<!-- Must work without JS or CSS -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Server Error</title>
    <style>
      body {
        font-family: system-ui;
        text-align: center;
        padding: 50px;
      }
    </style>
  </head>
  <body>
    <h1>Something went wrong</h1>
    <p>We're working on it. Please try again later.</p>
    <a href="/">Go to homepage</a>
  </body>
</html>
```

---

## Monitoring Setup

### Uptime Monitoring

- [ ] Uptime monitor configured (UptimeRobot, Pingdom)
- [ ] Alert notifications set (email, Slack)
- [ ] Status page configured (optional)

### Error Tracking

- [ ] Error tracking installed (Sentry, LogRocket)
- [ ] Source maps uploaded
- [ ] Alert thresholds configured

### Analytics

- [ ] Analytics installed
- [ ] Consent mode configured
- [ ] Key events tracking

---

## Backup & Recovery

### Database

- [ ] Automated backups configured
- [ ] Backup retention policy set
- [ ] Recovery procedure documented and tested

### Static Assets

- [ ] CDN configured
- [ ] Cache headers set
- [ ] Fallback origin configured

---

## Post-Deployment

### Immediate Checks

- [ ] Site loads correctly (desktop + mobile)
- [ ] All pages accessible
- [ ] Forms submit correctly
- [ ] Authentication works
- [ ] Payment processing works (if applicable)
- [ ] No console errors

### SEO Verification

- [ ] Google Search Console verified
- [ ] Sitemap submitted
- [ ] No indexing errors
- [ ] Rich results preview correct

### Performance Verification

- [ ] Run Lighthouse in production
- [ ] Check Core Web Vitals in Search Console
- [ ] Verify CDN caching working

### Security Verification

- [ ] SSL Labs test (A+ rating)
- [ ] Security headers check (securityheaders.com)
- [ ] No mixed content warnings

---

## Rollback Plan

### Quick Rollback

```bash
# Git-based rollback
git revert HEAD
git push origin main

# Or deploy previous version
netlify deploy --prod --dir=dist-backup
vercel rollback
```

### Rollback Triggers

- Critical errors in production
- Security vulnerability discovered
- Major functionality broken
- Significant performance degradation

---

## Documentation

### Update on Deploy

- [ ] README updated
- [ ] Changelog updated
- [ ] API documentation current
- [ ] Environment variables documented

---

## Notifications

### Notify Stakeholders

```markdown
**Deployment Complete**

- Environment: Production
- Version: 1.2.3
- Time: 2026-01-18 16:00 UTC
- Changes: [Link to changelog]
- Deployed by: [Name]
```
