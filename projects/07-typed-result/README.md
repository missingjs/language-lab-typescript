[← Back to projects](../README.md)

# Project 7: Typed Result Library

Build a small Result / Either-style library.

## Type

```ts
type Result<T, E> =
  | { ok: true; value: T }
  | { ok: false; error: E }
```

## Functions

```text
ok(value)
err(error)
map(result, fn)
mapError(result, fn)
andThen(result, fn)
unwrapOr(result, fallback)
fromThrowable(fn)
fromPromise(promise)
```

## Focus

- Discriminated unions
- Generic types
- Typed errors
- Functional composition
- Async error handling

## Completion Criteria

- Type narrowing works correctly.
- Supports sync and async error conversion.
- Avoids unnecessary `throw`.
- Can compose multiple fallible operations.
