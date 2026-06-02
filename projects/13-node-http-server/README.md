[← Back to projects](../README.md)

# Project 13: Node.js HTTP API Server

Build a small API server using Node.js directly or a lightweight framework such as Hono or Fastify.

## Endpoints

```text
POST   /bookmarks
GET    /bookmarks
GET    /bookmarks/:id
DELETE /bookmarks/:id
```

## Focus

- Node.js HTTP model
- Request / response handling
- Routing
- JSON parsing
- Runtime validation
- Typed service layer
- Error responses
- Testing

## Recommended Layers

```text
domain
service
repository
http
```

## Completion Criteria

- Request bodies are runtime-validated.
- Service layer does not depend on HTTP.
- Error response format is consistent.
- Handlers have tests.
- Supports graceful shutdown.
