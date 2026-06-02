[← Back to projects](../README.md)

# Project 4: Mini EventEmitter

Implement a simplified EventEmitter.

## Features

```text
on(event, handler)
off(event, handler)
once(event, handler)
emit(event, payload)
listenerCount(event)
```

Second version: rewrite it as a typed TypeScript EventEmitter.

Example:

```ts
type Events = {
  login: { userId: string }
  logout: { userId: string }
  error: { message: string }
}

const emitter = new TypedEventEmitter<Events>()

emitter.on("login", payload => {
  console.log(payload.userId)
})
```

## Focus

- Closure
- `Map` and `Set`
- Callback lifecycle
- Generic types
- `keyof`
- Indexed access types

## Completion Criteria

- JavaScript version works.
- TypeScript version infers payload types from event names.
- `once` fires only once.
- `off` removes handlers correctly.
