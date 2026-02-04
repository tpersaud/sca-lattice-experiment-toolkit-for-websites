# Documentation Standards (2026)

Standards for code documentation, comments, and project docs.

**See also:**

- `readme-standards.md` — README structure and content
- `gitignore-standards.md` — What to exclude from git

---

## Deployment

See `docs/deployment.md` for deployment instructions.

## Contributing

See `CONTRIBUTING.md` for guidelines.

## License

MIT

````

---

## Code Comments

### When to Comment
- Complex algorithms
- Non-obvious business logic
- Workarounds with explanations
- API integration quirks

### When NOT to Comment
- Self-explanatory code
- Restating what code does
- Commented-out code (delete it)

### Comment Format
```javascript
// Single line for brief explanations

/*
 * Multi-line for complex explanations
 * that need more detail.
 */

/**
 * JSDoc for functions and classes
 * @param {string} name - User's name
 * @returns {string} Greeting message
 */
function greet(name) {
  return `Hello, ${name}!`;
}
````

---

## JSDoc Standards

### Functions

```javascript
/**
 * Calculates the total price with tax
 * @param {number} subtotal - The pre-tax amount
 * @param {number} taxRate - Tax rate as decimal (e.g., 0.08 for 8%)
 * @returns {number} Total price including tax
 * @throws {Error} If subtotal is negative
 * @example
 * calculateTotal(100, 0.08) // Returns 108
 */
function calculateTotal(subtotal, taxRate) {
  if (subtotal < 0) throw new Error('Subtotal cannot be negative');
  return subtotal * (1 + taxRate);
}
```

### Classes

```javascript
/**
 * Manages user authentication state
 * @class
 */
class AuthManager {
  /**
   * Creates an AuthManager instance
   * @param {Object} config - Configuration options
   * @param {string} config.apiUrl - Authentication API URL
   * @param {number} [config.timeout=5000] - Request timeout in ms
   */
  constructor(config) {
    this.apiUrl = config.apiUrl;
    this.timeout = config.timeout || 5000;
  }

  /**
   * Authenticates user with credentials
   * @param {string} email - User email
   * @param {string} password - User password
   * @returns {Promise<User>} Authenticated user object
   * @throws {AuthError} If credentials are invalid
   */
  async login(email, password) {
    // ...
  }
}
```

### Type Definitions

```javascript
/**
 * @typedef {Object} User
 * @property {string} id - Unique identifier
 * @property {string} email - Email address
 * @property {string} name - Display name
 * @property {Date} createdAt - Account creation date
 */

/**
 * @typedef {Object} ApiResponse
 * @property {boolean} success - Whether request succeeded
 * @property {*} data - Response data
 * @property {string} [error] - Error message if failed
 */
```

---

## Changelog

### Format (Keep a Changelog)

```markdown
# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added

- New feature X

### Changed

- Updated dependency Y

### Fixed

- Bug in component Z

## [1.2.0] - 2026-01-18

### Added

- User authentication
- Password reset flow

### Changed

- Updated to Node 20

### Deprecated

- Old API endpoint `/api/v1/users`

### Removed

- Legacy IE11 support

### Fixed

- Form validation on mobile

### Security

- Updated dependencies to patch CVE-XXXX
```

### Categories

| Category   | When to Use                       |
| ---------- | --------------------------------- |
| Added      | New features                      |
| Changed    | Changes in existing functionality |
| Deprecated | Soon-to-be removed features       |
| Removed    | Removed features                  |
| Fixed      | Bug fixes                         |
| Security   | Vulnerability fixes               |

---

## API Documentation

### Endpoint Documentation

````markdown
## Create User

Creates a new user account.

**Endpoint:** `POST /api/users`

**Headers:**
| Header | Required | Value |
|--------|----------|-------|
| Content-Type | Yes | application/json |
| Authorization | No | Bearer {token} |

**Request Body:**

```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "name": "John Doe"
}
```
````

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "usr_123",
    "email": "user@example.com",
    "name": "John Doe"
  }
}
```

**Errors:**
| Status | Code | Description |
|--------|------|-------------|
| 400 | INVALID_EMAIL | Email format is invalid |
| 409 | EMAIL_EXISTS | Email already registered |
| 500 | SERVER_ERROR | Internal server error |

````

---

## Inline Documentation

### CSS
```css
/* ==========================================================================
   Component: Card
   ========================================================================== */

/**
 * Base card container
 *
 * 1. Establish stacking context for absolute children
 * 2. Prevent content from overflowing rounded corners
 */
.card {
  position: relative; /* 1 */
  overflow: hidden; /* 2 */
  border-radius: 8px;
  background: var(--bg-card);
}
````

### Complex Logic

```javascript
/**
 * Debounce implementation
 *
 * Why: Prevents excessive API calls during rapid user input.
 * The function will only execute after the user stops typing
 * for the specified delay period.
 *
 * @param {Function} fn - Function to debounce
 * @param {number} delay - Delay in milliseconds
 */
function debounce(fn, delay) {
  let timeout;
  return (...args) => {
    clearTimeout(timeout);
    timeout = setTimeout(() => fn(...args), delay);
  };
}
```

---

## Decision Records (ADR)

### Template

```markdown
# ADR-001: Use Flat BEM Selectors

## Status

Accepted

## Context

Native CSS nesting has inconsistent browser support, causing styles
to not apply correctly in Safari versions before 16.4.

## Decision

Use flat BEM selectors exclusively. No native CSS nesting.

## Consequences

- **Positive:** 100% browser compatibility
- **Positive:** Easier to search for selectors
- **Negative:** More verbose CSS
```

---

## Error Messages

### User-Facing

```javascript
const ERROR_MESSAGES = {
  NETWORK_ERROR: 'Connection failed. Please check your internet and try again.',
  AUTH_FAILED: 'Invalid email or password. Please try again.',
  SESSION_EXPIRED: 'Your session has expired. Please log in again.',
  NOT_FOUND: 'The page you're looking for doesn't exist.',
  SERVER_ERROR: 'Something went wrong on our end. We're working on it.',
};
```

### Developer-Facing

```javascript
const DEV_ERRORS = {
  INVALID_CONFIG: 'ApiClient requires baseUrl in config',
  MISSING_PARAM: (param) => `Required parameter "${param}" is missing`,
  TYPE_ERROR: (expected, got) => `Expected ${expected}, got ${got}`,
};
```

---

## File Headers

### Standard Header

```javascript
/**
 * @file User authentication module
 * @module auth
 * @description Handles user login, logout, and session management
 * @requires ./api-client.js
 */
```

---

## Checklist

- [ ] README with quick start, prerequisites, structure
- [ ] All public functions have JSDoc
- [ ] Complex logic has explanatory comments
- [ ] Changelog maintained
- [ ] API endpoints documented
- [ ] Error messages documented
- [ ] Decision records for significant choices
- [ ] No commented-out code
- [ ] No TODO comments in production (use issue tracker)
