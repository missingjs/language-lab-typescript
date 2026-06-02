[← Back to projects](../README.md)

# Project 14: Async Job Queue

Build an in-memory background job queue.

## Features

```text
enqueue job
worker executes job
retry on failure
maximum retry count
timeout
cancellation
status query
```

## Focus

- Promise concurrency
- `AbortController`
- Queue design
- Retry
- Backoff
- Async state machines
- Typed job payloads

## Example Status Model

```ts
type JobStatus =
  | { type: "queued" }
  | { type: "running"; startedAt: Date }
  | { type: "succeeded"; completedAt: Date }
  | { type: "failed"; error: string }
```

## Completion Criteria

- Supports multiple workers.
- Supports concurrency limits.
- Supports timeout.
- Failed jobs can retry.
- State is modeled with discriminated unions.
- Tests use fake timers where appropriate.
