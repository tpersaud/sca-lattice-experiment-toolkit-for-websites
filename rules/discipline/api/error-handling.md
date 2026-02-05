# API Error Handling

Consistent error responses for APIs.

---

## Error Response Format

### Standard Structure

```json
{
  "error": "validation_error",
  "message": "Invalid input data",
  "details": [
    { "field": "email", "message": "Invalid email format" },
    { "field": "age", "message": "Must be at least 18" }
  ],
  "requestId": "req_abc123"
}
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `error` | ✅ | Machine-readable error code |
| `message` | ✅ | Human-readable message |
| `details` | ❌ | Additional error information |
| `requestId` | ❌ | For support/debugging |

---

## Error Codes

### Use Consistent Codes

```javascript
const ErrorCodes = {
  // Authentication
  UNAUTHORIZED: 'unauthorized',
  INVALID_TOKEN: 'invalid_token',
  TOKEN_EXPIRED: 'token_expired',
  
  // Authorization
  FORBIDDEN: 'forbidden',
  INSUFFICIENT_PERMISSIONS: 'insufficient_permissions',
  
  // Validation
  VALIDATION_ERROR: 'validation_error',
  INVALID_FORMAT: 'invalid_format',
  REQUIRED_FIELD: 'required_field',
  
  // Resources
  NOT_FOUND: 'not_found',
  ALREADY_EXISTS: 'already_exists',
  CONFLICT: 'conflict',
  
  // Rate Limiting
  RATE_LIMIT_EXCEEDED: 'rate_limit_exceeded',
  
  // Server
  INTERNAL_ERROR: 'internal_error',
  SERVICE_UNAVAILABLE: 'service_unavailable',
};
```

---

## HTTP Status Mapping

```javascript
const statusToError = {
  400: { error: 'bad_request', message: 'Invalid request' },
  401: { error: 'unauthorized', message: 'Authentication required' },
  403: { error: 'forbidden', message: 'Access denied' },
  404: { error: 'not_found', message: 'Resource not found' },
  409: { error: 'conflict', message: 'Resource conflict' },
  422: { error: 'validation_error', message: 'Validation failed' },
  429: { error: 'rate_limit_exceeded', message: 'Too many requests' },
  500: { error: 'internal_error', message: 'Internal server error' },
  503: { error: 'service_unavailable', message: 'Service temporarily unavailable' },
};
```

---

## Implementation

### Error Class

```javascript
class ApiError extends Error {
  constructor(status, code, message, details = null) {
    super(message);
    this.status = status;
    this.code = code;
    this.details = details;
  }

  static badRequest(message, details) {
    return new ApiError(400, 'bad_request', message, details);
  }

  static unauthorized(message = 'Authentication required') {
    return new ApiError(401, 'unauthorized', message);
  }

  static forbidden(message = 'Access denied') {
    return new ApiError(403, 'forbidden', message);
  }

  static notFound(resource = 'Resource') {
    return new ApiError(404, 'not_found', `${resource} not found`);
  }

  static conflict(message) {
    return new ApiError(409, 'conflict', message);
  }

  static validation(details) {
    return new ApiError(422, 'validation_error', 'Validation failed', details);
  }

  static rateLimit(retryAfter) {
    const error = new ApiError(429, 'rate_limit_exceeded', 'Too many requests');
    error.retryAfter = retryAfter;
    return error;
  }

  toJSON() {
    return {
      error: this.code,
      message: this.message,
      ...(this.details && { details: this.details }),
    };
  }
}
```

### Error Handler Middleware

```javascript
const errorHandler = (err, req, res, next) => {
  // Log error
  console.error({
    requestId: req.id,
    error: err.message,
    stack: err.stack,
    path: req.path,
    method: req.method,
  });

  // API errors
  if (err instanceof ApiError) {
    return res.status(err.status).json({
      ...err.toJSON(),
      requestId: req.id,
    });
  }

  // Validation errors (from library like Joi/Zod)
  if (err.name === 'ValidationError') {
    return res.status(422).json({
      error: 'validation_error',
      message: 'Validation failed',
      details: formatValidationErrors(err),
      requestId: req.id,
    });
  }

  // Unknown errors
  res.status(500).json({
    error: 'internal_error',
    message: process.env.NODE_ENV === 'production' 
      ? 'An unexpected error occurred' 
      : err.message,
    requestId: req.id,
  });
};

app.use(errorHandler);
```

### Usage in Routes

```javascript
app.get('/users/:id', async (req, res, next) => {
  try {
    const user = await db.users.findUnique({ where: { id: req.params.id } });
    
    if (!user) {
      throw ApiError.notFound('User');
    }
    
    res.json(user);
  } catch (error) {
    next(error);
  }
});

app.post('/users', async (req, res, next) => {
  try {
    const { email, name } = req.body;
    
    // Validation
    const errors = [];
    if (!email) errors.push({ field: 'email', message: 'Required' });
    if (!name) errors.push({ field: 'name', message: 'Required' });
    
    if (errors.length > 0) {
      throw ApiError.validation(errors);
    }
    
    // Check duplicate
    const existing = await db.users.findUnique({ where: { email } });
    if (existing) {
      throw ApiError.conflict('Email already registered');
    }
    
    const user = await db.users.create({ data: { email, name } });
    res.status(201).json(user);
  } catch (error) {
    next(error);
  }
});
```

---

## Validation Errors

### Detailed Format

```json
{
  "error": "validation_error",
  "message": "Validation failed",
  "details": [
    {
      "field": "email",
      "message": "Invalid email format",
      "code": "invalid_format"
    },
    {
      "field": "password",
      "message": "Must be at least 8 characters",
      "code": "min_length",
      "params": { "min": 8 }
    }
  ]
}
```

### With Zod

```javascript
import { z } from 'zod';

const UserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1),
  age: z.number().min(18),
});

const validate = (schema) => (req, res, next) => {
  const result = schema.safeParse(req.body);
  
  if (!result.success) {
    const details = result.error.issues.map((issue) => ({
      field: issue.path.join('.'),
      message: issue.message,
      code: issue.code,
    }));
    
    return next(ApiError.validation(details));
  }
  
  req.validated = result.data;
  next();
};

app.post('/users', validate(UserSchema), createUser);
```

---

## Problem Details (RFC 7807)

Alternative standard format:

```json
{
  "type": "https://api.example.com/errors/validation",
  "title": "Validation Error",
  "status": 422,
  "detail": "The request body contains invalid data",
  "instance": "/users",
  "errors": [
    { "field": "email", "message": "Invalid format" }
  ]
}
```

---

## Don't Leak Sensitive Info

```javascript
// ❌ Bad — exposes internal details
{
  "error": "Database error: Connection refused to postgres://user:pass@host"
}

// ✅ Good — generic message, log internally
{
  "error": "internal_error",
  "message": "An unexpected error occurred",
  "requestId": "req_abc123"  // For support lookup
}
```

---

## See Also

- `../../general/core/error-model.md` — Error handling principles
- `rest.md` — HTTP status codes
- `documentation.md` — Documenting errors
