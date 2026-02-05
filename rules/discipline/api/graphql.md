# GraphQL Patterns

Best practices for GraphQL API design.

---

## When to Use GraphQL

### ✅ Good Fit

- **Multiple clients** with different data needs (web, mobile, IoT)
- **Complex nested data** with many relationships
- **Rapid iteration** — clients can query what they need
- **Aggregating microservices** — single gateway

### ❌ Poor Fit

- **Simple CRUD** — REST is simpler
- **File uploads** — GraphQL handles these poorly
- **Public APIs** — REST is more familiar
- **Heavy caching** — HTTP caching is easier with REST

---

## Schema Design

### Types

```graphql
type User {
  id: ID!
  email: String!
  name: String
  createdAt: DateTime!
  orders: [Order!]!
}

type Order {
  id: ID!
  status: OrderStatus!
  total: Float!
  items: [OrderItem!]!
  user: User!
}

enum OrderStatus {
  PENDING
  CONFIRMED
  SHIPPED
  DELIVERED
  CANCELLED
}
```

### Naming Conventions

- **Types** — PascalCase (`User`, `OrderItem`)
- **Fields** — camelCase (`firstName`, `createdAt`)
- **Enums** — SCREAMING_SNAKE_CASE (`PENDING`, `IN_PROGRESS`)
- **Mutations** — verb + noun (`createUser`, `updateOrder`)

---

## Queries

### Basic Query

```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    id
    name
    email
  }
}
```

### Connections (Pagination)

```graphql
type Query {
  users(first: Int, after: String): UserConnection!
}

type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
}

type UserEdge {
  cursor: String!
  node: User!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}
```

### Filtering

```graphql
type Query {
  users(filter: UserFilter): [User!]!
}

input UserFilter {
  status: UserStatus
  createdAfter: DateTime
  search: String
}
```

---

## Mutations

### Create

```graphql
mutation CreateUser($input: CreateUserInput!) {
  createUser(input: $input) {
    user {
      id
      name
      email
    }
    errors {
      field
      message
    }
  }
}

input CreateUserInput {
  name: String!
  email: String!
  password: String!
}

type CreateUserPayload {
  user: User
  errors: [FieldError!]!
}
```

### Update

```graphql
mutation UpdateUser($id: ID!, $input: UpdateUserInput!) {
  updateUser(id: $id, input: $input) {
    user {
      id
      name
    }
    errors {
      field
      message
    }
  }
}

input UpdateUserInput {
  name: String
  email: String
}
```

### Delete

```graphql
mutation DeleteUser($id: ID!) {
  deleteUser(id: $id) {
    success
    errors {
      message
    }
  }
}
```

---

## Error Handling

### Field Errors (Validation)

```graphql
type FieldError {
  field: String!
  message: String!
}

type CreateUserPayload {
  user: User
  errors: [FieldError!]!
}
```

### GraphQL Errors (System)

```json
{
  "data": null,
  "errors": [
    {
      "message": "Not authorized",
      "extensions": {
        "code": "UNAUTHORIZED"
      }
    }
  ]
}
```

---

## Subscriptions

```graphql
type Subscription {
  orderStatusChanged(orderId: ID!): Order!
  newMessage(chatId: ID!): Message!
}
```

```javascript
// Client
const subscription = client.subscribe({
  query: gql`
    subscription OnOrderStatus($orderId: ID!) {
      orderStatusChanged(orderId: $orderId) {
        id
        status
      }
    }
  `,
  variables: { orderId: '123' },
});

subscription.subscribe({
  next: (data) => console.log(data),
});
```

---

## Performance

### N+1 Problem

Use DataLoader to batch requests:

```javascript
const userLoader = new DataLoader(async (ids) => {
  const users = await db.users.findMany({ where: { id: { in: ids } } });
  return ids.map((id) => users.find((u) => u.id === id));
});

// In resolver
resolve: (order) => userLoader.load(order.userId);
```

### Query Complexity

Limit query depth and complexity:

```javascript
const server = new ApolloServer({
  validationRules: [
    depthLimit(10),
    createComplexityLimitRule(1000),
  ],
});
```

### Persisted Queries

For production, use persisted queries:

```javascript
// Client sends hash instead of full query
{
  "extensions": {
    "persistedQuery": {
      "sha256Hash": "abc123..."
    }
  },
  "variables": { "id": "123" }
}
```

---

## Security

- **Authentication** — Validate JWT in context
- **Authorization** — Check permissions per field/resolver
- **Query limits** — Depth, complexity, rate limiting
- **Introspection** — Disable in production

```javascript
const server = new ApolloServer({
  introspection: process.env.NODE_ENV !== 'production',
});
```

---

## See Also

- `rest.md` — REST alternative
- `authentication.md` — Auth patterns
- `error-handling.md` — Error conventions
