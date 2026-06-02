[← Back to projects](../README.md)

# Project 11: Tiny Reactive State System

Implement a tiny reactive state or store system.

## Example API

```ts
const store = createStore({ count: 0 })

store.subscribe(state => console.log(state.count))

store.setState(state => ({ count: state.count + 1 }))
```

## Focus

- Closure
- Subscription lifecycle
- Observer pattern
- Immutability
- Generic state type
- Memory leak prevention

## Completion Criteria

- Supports subscribe / unsubscribe.
- Supports state updates.
- TypeScript infers state type.
- No duplicate subscription leaks.
