# API Authentication

Patterns for securing APIs with authentication and authorization.

---

## Authentication Methods

| Method | Use Case | Pros | Cons |
|--------|----------|------|------|
| JWT | SPAs, mobile apps | Stateless, scalable | Token management |
| Session | Server-rendered apps | Simple, revocable | Requires session store |
| API Keys | Server-to-server | Simple | No user context |
| OAuth 2.0 | Third-party access | Standard, granular | Complex |

---

## JWT (JSON Web Tokens)

### Structure

```
header.payload.signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjMiLCJuYW1lIjoiSm9obiJ9.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

### Payload Claims

```json
{
  "sub": "user_123",           // Subject (user ID)
  "iat": 1704067200,           // Issued at
  "exp": 1704153600,           // Expiration
  "iss": "api.example.com",    // Issuer
  "aud": "app.example.com",    // Audience
  "roles": ["user", "admin"]   // Custom claims
}
```

### Implementation

```javascript
// Generate token
const token = jwt.sign(
  { sub: user.id, roles: user.roles },
  process.env.JWT_SECRET,
  { expiresIn: '15m' }
);

// Verify token
const middleware = (req, res, next) => {
  const token = req.headers.authorization?.replace('Bearer ', '');
  
  if (!token) {
    return res.status(401).json({ error: 'Missing token' });
  }
  
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);
    req.user = payload;
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Invalid token' });
  }
};
```

### Token Refresh

```javascript
// Short-lived access token (15 min)
const accessToken = jwt.sign({ sub: user.id }, SECRET, { expiresIn: '15m' });

// Long-lived refresh token (7 days) — store in httpOnly cookie
const refreshToken = jwt.sign({ sub: user.id }, REFRESH_SECRET, { expiresIn: '7d' });

// Refresh endpoint
app.post('/auth/refresh', (req, res) => {
  const refreshToken = req.cookies.refreshToken;
  
  try {
    const payload = jwt.verify(refreshToken, REFRESH_SECRET);
    const newAccessToken = jwt.sign({ sub: payload.sub }, SECRET, { expiresIn: '15m' });
    res.json({ accessToken: newAccessToken });
  } catch {
    res.status(401).json({ error: 'Invalid refresh token' });
  }
});
```

---

## API Keys

### Generation

```javascript
const crypto = require('crypto');

function generateApiKey() {
  return `sk_${crypto.randomBytes(32).toString('hex')}`;
}
```

### Validation

```javascript
const validateApiKey = async (req, res, next) => {
  const apiKey = req.headers['x-api-key'];
  
  if (!apiKey) {
    return res.status(401).json({ error: 'Missing API key' });
  }
  
  const hashedKey = crypto.createHash('sha256').update(apiKey).digest('hex');
  const client = await db.apiKeys.findUnique({ where: { hash: hashedKey } });
  
  if (!client) {
    return res.status(401).json({ error: 'Invalid API key' });
  }
  
  req.client = client;
  next();
};
```

### Best Practices

- **Hash keys** in database (never store plaintext)
- **Prefix keys** for identification (`sk_live_`, `sk_test_`)
- **Rotate regularly** — support multiple active keys
- **Scope keys** — limit to specific endpoints/actions

---

## OAuth 2.0

### Authorization Code Flow (Web Apps)

```
1. User clicks "Login with GitHub"
2. Redirect to: github.com/login/oauth/authorize?
     client_id=xxx&
     redirect_uri=xxx&
     scope=user:email&
     state=random_string

3. User authorizes, GitHub redirects back with code
4. Server exchanges code for access token
5. Server uses token to fetch user info
```

### Implementation

```javascript
// Step 1: Redirect to provider
app.get('/auth/github', (req, res) => {
  const state = crypto.randomBytes(16).toString('hex');
  req.session.oauthState = state;
  
  const url = new URL('https://github.com/login/oauth/authorize');
  url.searchParams.set('client_id', process.env.GITHUB_CLIENT_ID);
  url.searchParams.set('redirect_uri', process.env.GITHUB_CALLBACK_URL);
  url.searchParams.set('scope', 'user:email');
  url.searchParams.set('state', state);
  
  res.redirect(url.toString());
});

// Step 2: Handle callback
app.get('/auth/github/callback', async (req, res) => {
  const { code, state } = req.query;
  
  if (state !== req.session.oauthState) {
    return res.status(400).json({ error: 'Invalid state' });
  }
  
  // Exchange code for token
  const tokenResponse = await fetch('https://github.com/login/oauth/access_token', {
    method: 'POST',
    headers: { Accept: 'application/json' },
    body: new URLSearchParams({
      client_id: process.env.GITHUB_CLIENT_ID,
      client_secret: process.env.GITHUB_CLIENT_SECRET,
      code,
    }),
  });
  
  const { access_token } = await tokenResponse.json();
  
  // Fetch user info
  const userResponse = await fetch('https://api.github.com/user', {
    headers: { Authorization: `Bearer ${access_token}` },
  });
  
  const githubUser = await userResponse.json();
  
  // Create or update user in your database
  const user = await upsertUser(githubUser);
  
  // Issue your own JWT
  const jwt = generateJWT(user);
  res.json({ token: jwt });
});
```

---

## Authorization

### Role-Based (RBAC)

```javascript
const requireRole = (...roles) => (req, res, next) => {
  if (!roles.some((role) => req.user.roles.includes(role))) {
    return res.status(403).json({ error: 'Insufficient permissions' });
  }
  next();
};

app.delete('/users/:id', requireRole('admin'), deleteUser);
```

### Attribute-Based (ABAC)

```javascript
const canAccess = (user, resource, action) => {
  // Owner can edit their own resources
  if (action === 'edit' && resource.ownerId === user.id) return true;
  
  // Admins can do anything
  if (user.roles.includes('admin')) return true;
  
  // Check specific permissions
  return user.permissions.includes(`${resource.type}:${action}`);
};
```

---

## Security Checklist

- [ ] Use HTTPS everywhere
- [ ] Store tokens in httpOnly cookies (not localStorage)
- [ ] Implement token refresh flow
- [ ] Validate token signature and expiration
- [ ] Use short-lived access tokens (15 min)
- [ ] Hash API keys before storing
- [ ] Rate limit auth endpoints
- [ ] Log authentication failures
- [ ] Implement account lockout after failed attempts

---

## See Also

- `../../general/core/security.md` — Security principles
- `rate-limiting.md` — Rate limiting
- `error-handling.md` — Auth error responses
