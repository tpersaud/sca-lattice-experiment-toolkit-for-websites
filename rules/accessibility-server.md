# Server-Side Accessibility Rules

Accessibility considerations that vary by hosting platform.

---

## Node.js / Express

### Security Headers (Middleware)

```javascript
// Allow assistive tech browser extensions
app.use((req, res, next) => {
  // Don't block accessibility tools
  res.setHeader(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self' 'unsafe-inline'"
  );

  // Allow screen readers to cache
  res.setHeader('Cache-Control', 'public, max-age=3600');

  next();
});
```

### Server-Side Rendering (SSR)

```javascript
// Pre-render HTML for screen readers that don't execute JS
// Use frameworks: Next.js, Nuxt, Astro

// Provide meaningful <title> per route
app.get('/products/:id', (req, res) => {
  const product = getProduct(req.params.id);
  res.render('product', {
    title: `${product.name} | My Store`, // Dynamic title
    product,
  });
});
```

### Accessible Error Pages

```javascript
// Custom 404/500 with proper structure
app.use((err, req, res, next) => {
  res.status(err.status || 500);
  res.render('error', {
    title: 'Error - Page Not Found',
    message: err.message,
    // Include skip link and landmarks
  });
});
```

### Language Headers

```javascript
// Set content language for screen readers
res.setHeader('Content-Language', 'en');
```

---

## cPanel / Apache (.htaccess)

### Security Headers

```apache
# .htaccess
<IfModule mod_headers.c>
  # Allow assistive tech
  Header set Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'"

  # Content language
  Header set Content-Language "en"

  # Proper MIME types (screen readers need correct types)
  Header set X-Content-Type-Options "nosniff"
</IfModule>
```

### Accessible Error Documents

```apache
# Custom accessible error pages
ErrorDocument 404 /errors/404.html
ErrorDocument 500 /errors/500.html
```

### Force UTF-8 (Required for Special Characters)

```apache
AddDefaultCharset UTF-8
```

### Redirect HTTP to HTTPS

```apache
# Screen readers work better on secure sites
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

### PHP Specific

```php
<?php
// Set language in PHP
header('Content-Language: en');

// Dynamic page titles
$pageTitle = htmlspecialchars($product['name']) . ' | My Store';
?>
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title><?= $pageTitle ?></title>
</head>
```

---

## IIS (web.config)

### Security Headers

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <httpProtocol>
      <customHeaders>
        <!-- Allow assistive tech -->
        <add name="Content-Security-Policy"
             value="default-src 'self'; script-src 'self' 'unsafe-inline'" />

        <!-- Content language -->
        <add name="Content-Language" value="en" />

        <!-- Proper MIME types -->
        <add name="X-Content-Type-Options" value="nosniff" />
      </customHeaders>
    </httpProtocol>
  </system.webServer>
</configuration>
```

### Custom Error Pages

```xml
<configuration>
  <system.webServer>
    <httpErrors errorMode="Custom">
      <remove statusCode="404" />
      <error statusCode="404" path="/errors/404.html" responseMode="ExecuteURL" />
      <remove statusCode="500" />
      <error statusCode="500" path="/errors/500.html" responseMode="ExecuteURL" />
    </httpErrors>
  </system.webServer>
</configuration>
```

### Force HTTPS

```xml
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="HTTPS Redirect" stopProcessing="true">
          <match url="(.*)" />
          <conditions>
            <add input="{HTTPS}" pattern="off" />
          </conditions>
          <action type="Redirect" url="https://{HTTP_HOST}/{R:1}" redirectType="Permanent" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

### ASP.NET Specific

```csharp
// Set language header
Response.Headers.Add("Content-Language", "en");

// Dynamic titles in Razor
@{
    ViewData["Title"] = $"{Model.ProductName} | My Store";
}
```

---

## Universal Server Rules

### 1. Always Set Content-Language Header

Screen readers use this to select correct pronunciation.

### 2. Custom Accessible Error Pages

404/500 pages must have:

- Proper `<title>`
- Skip link
- ARIA landmarks
- Clear error message
- Navigation back to home

### 3. UTF-8 Everywhere

Special characters, screen reader pronunciation depends on proper encoding.

### 4. HTTPS Required

Many assistive browser extensions require secure context.

### 5. No JavaScript-Only Content

Server-side render critical content for:

- Screen readers that don't execute JS
- SEO (which affects discoverability for all users)
- Slow connections

### 6. Proper MIME Types

Serve files with correct Content-Type headers.
