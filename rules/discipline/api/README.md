# API Discipline

Rules for building web APIs — REST, GraphQL, authentication, and documentation.

---

## Purpose

This folder contains patterns and best practices for API development. These rules apply when building backend services that expose data and functionality to clients.

## Files

| File | Purpose |
|------|---------|
| `rest.md` | REST conventions, HTTP methods, status codes, URLs |
| `graphql.md` | GraphQL patterns, queries, mutations, subscriptions |
| `authentication.md` | Auth patterns (JWT, OAuth, API keys) |
| `versioning.md` | API versioning strategies |
| `rate-limiting.md` | Throttling, quotas, backoff |
| `documentation.md` | OpenAPI/Swagger, API docs |
| `error-handling.md` | Error responses, problem details |

## Applies To

Any project exposing an API:

- REST APIs (Express, Fastify, Hono)
- GraphQL APIs (Apollo, Yoga)
- Backend-for-Frontend (BFF)
- Microservices

## Key Principles

- **REST-first** — Use REST unless you have a compelling reason for GraphQL
- **Consistent naming** — Plural nouns for resources, kebab-case
- **Proper status codes** — Use HTTP semantics correctly
- **Version early** — Plan for breaking changes
- **Document everything** — OpenAPI for REST, schema for GraphQL

## REST vs GraphQL

| Scenario | Recommendation |
|----------|----------------|
| CRUD operations | REST |
| Multiple client types | GraphQL |
| Caching important | REST |
| Complex nested data | GraphQL |
| Public API | REST |
| Internal API | Either |

## See Also

- `../web-ui/` — Frontend consuming APIs
- `../../general/core/security.md` — Security patterns
- `../../general/core/error-model.md` — Error handling principles
