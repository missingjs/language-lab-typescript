[← Back to projects](../README.md)

# Project 12: React + TypeScript Mini App

Build a small React app, but keep the focus on language and types rather than UI complexity.

## Options

```text
Task board
Searchable notes
Small dashboard
Form wizard
```

## Focus

- Typed props
- Typed state
- Discriminated union state
- Custom hooks
- Async data loading
- Runtime validation
- Event typing
- Form typing

## Example State

```ts
type LoadState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: string }
```

## Completion Criteria

- All props are typed.
- Async state is not represented by scattered booleans.
- API responses are validated.
- Custom hooks have clear input and output types.
- No unnecessary state management library.
