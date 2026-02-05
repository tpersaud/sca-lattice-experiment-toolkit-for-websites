# API Versioning

Strategies for managing breaking changes in APIs.

---

## Why Version?

APIs evolve. Versioning lets you:

- Make breaking changes without breaking clients
- Support multiple client versions simultaneously
- Deprecate old versions gracefully

---

## Versioning Strategies

### 1. URL Path (Recommended)

```
https://api.example.com/v1/users
https://api.example.com/v2/users
```

**Pros:** Explicit, easy to route, cacheable  
**Cons:** URL changes between versions

### 2. Query Parameter

```
https://api.example.com/users?version=1
https://api.example.com/users?version=2
```

**Pros:** Same URL structure  
**Cons:** Easy to forget, caching issues

### 3. Header

```http
GET /users
Api-Version: 2024-01-15
```

**Pros:** Clean URLs  
**Cons:** Hidden, harder to test

### 4. Content Negotiation

```http
Accept: application/vnd.example.v2+json
```

**Pros:** RESTful  
**Cons:** Complex, rarely used

---

## Recommendation

**Use URL path versioning** for most APIs:

```
/v1/users    # Version 1
/v2/users    # Version 2
```

Simple, explicit, and well-supported by tooling.

---

## Version Numbering

### Major Versions Only

```
v1, v2, v3
```

- Increment for **breaking changes** only
- Non-breaking changes don't need new version
- Most APIs never go past v3

### Date-Based (Alternative)

```
2024-01-15, 2024-06-01
```

- Used by Stripe, Twilio
- Clear timeline
- Good for frequent changes

---

## Breaking vs Non-Breaking Changes

### Breaking Changes (Require New Version)

- Removing a field
- Renaming a field
- Changing field type
- Changing required/optional status
- Removing an endpoint
- Changing authentication

### Non-Breaking Changes (Same Version)

- Adding a new field
- Adding a new endpoint
- Adding optional parameters
- Fixing bugs
- Performance improvements

---

## Implementation

### Router Setup

```javascript
// Express
const v1Router = express.Router();
const v2Router = express.Router();

app.use('/v1', v1Router);
app.use('/v2', v2Router);

// v1 routes
v1Router.get('/users', v1Controllers.getUsers);

// v2 routes (different response format)
v2Router.get('/users', v2Controllers.getUsers);
```

### Shared Logic

```javascript
// services/userService.js (shared)
export const getUsers = async (options) => {
  return db.users.findMany(options);
};

// v1/controllers/users.js
export const getUsers = async (req, res) => {
  const users = await userService.getUsers();
  res.json(users); // v1 format
};

// v2/controllers/users.js
export const getUsers = async (req, res) => {
  const users = await userService.getUsers();
  res.json({
    data: users,
    meta: { total: users.length },
  }); // v2 format
};
```

---

## Deprecation

### Timeline

```
v1 released     → v2 released     → v1 deprecated  → v1 sunset
    |               |                   |               |
    |    12 months  |    6 months      |   6 months    |
```

### Communication

```http
# Response headers
Deprecation: true
Sunset: Sat, 01 Jun 2025 00:00:00 GMT
Link: <https://api.example.com/v2/users>; rel="successor-version"
```

### Documentation

```markdown
## Deprecation Notice

**v1 is deprecated** and will be removed on June 1, 2025.

Please migrate to v2. See the [migration guide](/docs/v1-to-v2).

### Breaking Changes in v2

- `user.name` split into `user.firstName` and `user.lastName`
- Pagination now uses cursor-based format
- Authentication requires Bearer token (Basic auth removed)
```

---

## Migration Guide Template

```markdown
# Migrating from v1 to v2

## Timeline

- **Now:** v2 available
- **March 2025:** v1 deprecated (warnings in responses)
- **June 2025:** v1 removed

## Breaking Changes

### 1. User Name Field

**Before (v1):**
```json
{ "name": "John Doe" }
```

**After (v2):**
```json
{ "firstName": "John", "lastName": "Doe" }
```

### 2. Pagination

**Before (v1):**
```json
{ "users": [...], "page": 1, "total": 100 }
```

**After (v2):**
```json
{ "data": [...], "meta": { "cursor": "abc", "hasMore": true } }
```

## Migration Steps

1. Update client library to v2
2. Update name field handling
3. Update pagination logic
4. Test thoroughly
5. Deploy
```

---

## See Also

- `documentation.md` — Documenting versions
- `error-handling.md` — Version-specific errors
