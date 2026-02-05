# REST API Conventions

RESTful API design patterns for consistent, predictable APIs.

---

## HTTP Methods

| Method | Purpose | Idempotent | Safe |
|--------|---------|------------|------|
| GET | Retrieve resource(s) | ✅ | ✅ |
| POST | Create resource | ❌ | ❌ |
| PUT | Replace resource | ✅ | ❌ |
| PATCH | Partial update | ❌ | ❌ |
| DELETE | Remove resource | ✅ | ❌ |

### Examples

```http
GET    /users          # List all users
GET    /users/123      # Get user 123
POST   /users          # Create new user
PUT    /users/123      # Replace user 123
PATCH  /users/123      # Update user 123 partially
DELETE /users/123      # Delete user 123
```

---

## URL Design

### Principles

- **Plural nouns** — `/users`, not `/user`
- **Kebab-case** — `/order-items`, not `/orderItems`
- **No verbs** — HTTP method provides the action
- **Hierarchical** — `/users/123/orders` for nested resources

### Good vs Bad

```
✅ GET /users/123/orders
❌ GET /getUserOrders?userId=123

✅ POST /users
❌ POST /createUser

✅ DELETE /users/123
❌ POST /users/123/delete
```

### Query Parameters

Use for filtering, sorting, pagination:

```http
GET /users?status=active&sort=-created_at&page=2&limit=20
```

| Parameter | Purpose |
|-----------|---------|
| `filter` | Filter results (status, type) |
| `sort` | Sort order (prefix `-` for desc) |
| `page` | Page number |
| `limit` | Items per page |
| `fields` | Sparse fieldsets |

---

## Status Codes

### Success (2xx)

| Code | When to Use |
|------|-------------|
| 200 OK | GET, PUT, PATCH success |
| 201 Created | POST success (return Location header) |
| 204 No Content | DELETE success, or PUT/PATCH with no body |

### Client Errors (4xx)

| Code | When to Use |
|------|-------------|
| 400 Bad Request | Invalid request body/params |
| 401 Unauthorized | Missing or invalid auth |
| 403 Forbidden | Valid auth, insufficient permissions |
| 404 Not Found | Resource doesn't exist |
| 409 Conflict | Resource state conflict (duplicate) |
| 422 Unprocessable | Validation errors |
| 429 Too Many Requests | Rate limit exceeded |

### Server Errors (5xx)

| Code | When to Use |
|------|-------------|
| 500 Internal Server Error | Unexpected server failure |
| 502 Bad Gateway | Upstream service failure |
| 503 Service Unavailable | Temporary overload/maintenance |

---

## Request/Response Format

### Content-Type

```http
Content-Type: application/json
Accept: application/json
```

### Request Body

```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

### Response Body

```json
{
  "id": "123",
  "name": "John Doe",
  "email": "john@example.com",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

### Collection Response

```json
{
  "data": [
    { "id": "1", "name": "User 1" },
    { "id": "2", "name": "User 2" }
  ],
  "meta": {
    "total": 100,
    "page": 1,
    "limit": 20
  }
}
```

---

## Naming Conventions

### JSON Fields

- **camelCase** — `firstName`, `createdAt`
- **Consistent** — Always `id`, never mix `userId` and `user_id`

### Timestamps

- **ISO 8601** — `2024-01-15T10:30:00Z`
- **UTC** — Always store and return UTC

### IDs

- **Strings** — `"123"` not `123` (allows UUIDs later)
- **Consistent naming** — `id` for resource's own ID

---

## Relationships

### Embedded

Include related data in response:

```json
{
  "id": "123",
  "name": "Order",
  "items": [
    { "id": "1", "product": "Widget", "quantity": 2 }
  ]
}
```

### Linked

Reference by ID, fetch separately:

```json
{
  "id": "123",
  "name": "Order",
  "itemIds": ["1", "2", "3"]
}
```

### Expand Parameter

Let client choose:

```http
GET /orders/123?expand=items,customer
```

---

## HATEOAS (Optional)

Hypermedia links for discoverability:

```json
{
  "id": "123",
  "status": "pending",
  "_links": {
    "self": { "href": "/orders/123" },
    "cancel": { "href": "/orders/123/cancel", "method": "POST" },
    "items": { "href": "/orders/123/items" }
  }
}
```

---

## See Also

- `error-handling.md` — Error response format
- `versioning.md` — API versioning
- `documentation.md` — OpenAPI specs
