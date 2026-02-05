# API Documentation

Documenting APIs with OpenAPI/Swagger and best practices.

---

## Why Document?

- **Developer experience** — Easier integration
- **Self-service** — Reduce support burden
- **Contract** — Clear expectations
- **Testing** — Generate mocks and tests

---

## OpenAPI Specification

### Basic Structure

```yaml
openapi: 3.1.0
info:
  title: User API
  version: 1.0.0
  description: API for managing users

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: https://staging-api.example.com/v1
    description: Staging

paths:
  /users:
    get:
      summary: List users
      # ...
    post:
      summary: Create user
      # ...

components:
  schemas:
    User:
      # ...
  securitySchemes:
    bearerAuth:
      # ...
```

### Endpoint Definition

```yaml
paths:
  /users:
    get:
      summary: List all users
      description: Returns a paginated list of users
      operationId: listUsers
      tags:
        - Users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserList'
        '401':
          $ref: '#/components/responses/Unauthorized'
      security:
        - bearerAuth: []
```

### Schema Definitions

```yaml
components:
  schemas:
    User:
      type: object
      required:
        - id
        - email
      properties:
        id:
          type: string
          format: uuid
          example: "123e4567-e89b-12d3-a456-426614174000"
        email:
          type: string
          format: email
          example: "user@example.com"
        name:
          type: string
          example: "John Doe"
        createdAt:
          type: string
          format: date-time
          example: "2024-01-15T10:30:00Z"

    UserList:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/User'
        meta:
          $ref: '#/components/schemas/Pagination'

    Pagination:
      type: object
      properties:
        total:
          type: integer
          example: 100
        page:
          type: integer
          example: 1
        limit:
          type: integer
          example: 20
```

### Security Schemes

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: JWT token in Authorization header

    apiKey:
      type: apiKey
      in: header
      name: X-API-Key
      description: API key for server-to-server calls

# Apply globally
security:
  - bearerAuth: []
```

### Error Responses

```yaml
components:
  responses:
    BadRequest:
      description: Invalid request
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'

    Unauthorized:
      description: Missing or invalid authentication
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'

    NotFound:
      description: Resource not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'

  schemas:
    Error:
      type: object
      required:
        - error
        - message
      properties:
        error:
          type: string
          example: "not_found"
        message:
          type: string
          example: "User not found"
        details:
          type: array
          items:
            type: object
            properties:
              field:
                type: string
              message:
                type: string
```

---

## Code-First vs Spec-First

### Spec-First (Recommended)

Write OpenAPI spec first, generate code:

```bash
# Generate server stub
npx openapi-generator-cli generate \
  -i openapi.yaml \
  -g nodejs-express-server \
  -o ./server

# Generate TypeScript types
npx openapi-typescript openapi.yaml -o ./types/api.ts
```

### Code-First

Generate spec from code annotations:

```javascript
/**
 * @openapi
 * /users:
 *   get:
 *     summary: List users
 *     responses:
 *       200:
 *         description: Success
 */
app.get('/users', listUsers);

// Generate spec
import swaggerJsdoc from 'swagger-jsdoc';

const spec = swaggerJsdoc({
  definition: {
    openapi: '3.1.0',
    info: { title: 'API', version: '1.0.0' },
  },
  apis: ['./routes/*.js'],
});
```

---

## Documentation UI

### Swagger UI

```javascript
import swaggerUi from 'swagger-ui-express';
import spec from './openapi.json';

app.use('/docs', swaggerUi.serve, swaggerUi.setup(spec));
```

### Redoc

```html
<!DOCTYPE html>
<html>
  <head>
    <title>API Docs</title>
  </head>
  <body>
    <redoc spec-url="/openapi.json"></redoc>
    <script src="https://cdn.redoc.ly/redoc/latest/bundles/redoc.standalone.js"></script>
  </body>
</html>
```

---

## Best Practices

### Include Examples

```yaml
properties:
  email:
    type: string
    format: email
    example: "user@example.com"  # Always include examples
```

### Use Tags

```yaml
tags:
  - name: Users
    description: User management operations
  - name: Orders
    description: Order processing

paths:
  /users:
    get:
      tags:
        - Users
```

### Document Errors

```yaml
responses:
  '400':
    description: Validation error
    content:
      application/json:
        example:
          error: "validation_error"
          message: "Invalid input"
          details:
            - field: "email"
              message: "Invalid email format"
```

### Version Your Spec

```yaml
info:
  version: 1.2.3  # Semantic versioning
```

---

## GraphQL Documentation

For GraphQL, the schema is self-documenting:

```graphql
"""
A user in the system
"""
type User {
  """
  Unique identifier
  """
  id: ID!
  
  """
  User's email address
  """
  email: String!
}
```

Use GraphQL Playground or Apollo Studio for interactive docs.

---

## See Also

- `rest.md` — REST conventions to document
- `error-handling.md` — Error response formats
- `versioning.md` — Documenting API versions
