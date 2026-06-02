[← Back to projects](../README.md)

# Project 8: Typed HTTP Client

Build a small typed API client.

## Example

```ts
const user = await client.get("/users/:id", {
  params: { id: "u1" },
})
```

## Focus

- `fetch`
- `AbortController`
- Timeout
- Runtime validation
- Generic API response typing
- Template literal types
- Typed errors

## Completion Criteria

- Supports GET and POST.
- Supports timeout and cancellation.
- Response data is runtime-validated.
- Errors distinguish network, timeout, validation, and server errors.
- Return values have accurate TypeScript types.
