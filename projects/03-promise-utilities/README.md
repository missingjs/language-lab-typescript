[← Back to projects](../README.md)

# Project 3: Promise Utilities

Implement Promise helpers.

## Functions

```text
delay(ms)
timeout(promise, ms)
retry(fn, options)
parallelLimit(tasks, concurrency)
promiseAllSettledLite(promises)
raceWithTimeout(promise, ms)
```

## Focus

- Promise composition
- `async` / `await`
- Error propagation
- Concurrency control
- Timeout
- Preparation for cancellation

## Completion Criteria

- Supports concurrency limits.
- Supports retry.
- Supports timeout.
- Tests cover success, failure, timeout, and partial failure.
