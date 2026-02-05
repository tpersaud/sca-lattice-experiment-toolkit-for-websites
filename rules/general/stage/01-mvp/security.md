# MVP — Security

Minimum security requirements for MVP stage.

---

## Philosophy

MVP security is about **not being obviously broken**. You're not building Fort Knox, but you shouldn't leave the door wide open.

---

## Required

### No Hardcoded Secrets

```javascript
// ❌ Never
const apiKey = 'sk-1234567890';

// ✅ Environment variables
const apiKey = process.env.API_KEY;
```

### Basic Input Validation

```javascript
// ❌ Trust no one
const userId = req.params.id;
db.query(`SELECT * FROM users WHERE id = ${userId}`);

// ✅ Validate and parameterize
const userId = parseInt(req.params.id, 10);
if (isNaN(userId)) return res.status(400).json({ error: 'Invalid ID' });
db.query('SELECT * FROM users WHERE id = ?', [userId]);
```

### Authentication (If Applicable)

- [ ] Passwords are hashed (bcrypt, argon2)
- [ ] Sessions/tokens work correctly
- [ ] Logout actually logs out

### HTTPS in Production

- [ ] All traffic over HTTPS
- [ ] No mixed content warnings

---

## Not Required (Yet)

These can wait for Alpha/Beta:

- Rate limiting
- CSRF protection
- CSP headers
- Security audit
- Penetration testing
- Compliance (GDPR, SOC2)

---

## Quick Checklist

- [ ] No secrets in code or git history
- [ ] `.env` file is gitignored
- [ ] Passwords are hashed, not plain text
- [ ] SQL queries are parameterized
- [ ] User input is validated
- [ ] HTTPS enabled

---

## Common MVP Security Mistakes

### 1. Secrets in Git

```bash
# Check for secrets before committing
git diff --staged | grep -i "password\|secret\|key\|token"
```

### 2. Plain Text Passwords

```javascript
// ❌ Never
user.password = req.body.password;

// ✅ Always hash
import bcrypt from 'bcrypt';
user.password = await bcrypt.hash(req.body.password, 10);
```

### 3. SQL Injection

```javascript
// ❌ String concatenation
`SELECT * FROM users WHERE email = '${email}'`

// ✅ Parameterized query
db.query('SELECT * FROM users WHERE email = ?', [email])
```

### 4. XSS in Output

```javascript
// ❌ Raw HTML insertion
element.innerHTML = userInput;

// ✅ Text content or sanitize
element.textContent = userInput;
```

---

## See Also

- `../../core/04-security-baseline.md` — Full security requirements
- `../03-beta/security.md` — Beta security requirements
