# Project-Based Learning Path

The best way to learn JavaScript and TypeScript deeply is to build small but complete projects. Each project should focus on one to three core skills, and most projects benefit from being written first as JavaScript and then rewritten in TypeScript — see the three-version method below.

The recommended progression is:

```text
JavaScript values and functions
-> event loop and async behavior
-> typed events and generics
-> Node.js and TypeScript setup
-> runtime validation
-> typed error modeling
-> browser environment
-> small frontend framework usage
-> backend TypeScript
-> advanced async architecture
-> advanced TypeScript type system
```

For the conceptual map behind these projects, see [../roadmap.md](../roadmap.md).

---

## The Fifteen Projects

1. [JavaScript Utilities Library](01-js-utilities/README.md) — Values vs references, closures, `this`, array methods.
2. [Event Loop Playground](02-event-loop-playground/README.md) — Microtasks, macrotasks, Promise jobs, async/await.
3. [Promise Utilities](03-promise-utilities/README.md) — Composition, concurrency limits, timeout, retry.
4. [Mini EventEmitter](04-mini-eventemitter/README.md) — Closures, generic types, `keyof`, indexed access.
5. [CLI TODO Tool](05-cli-todo/README.md) — Node.js basics, `fs/promises`, TypeScript project setup.
6. [Runtime Schema Validator](06-schema-validator/README.md) — `unknown`, type guards, generic inference.
7. [Typed Result Library](07-typed-result/README.md) — Discriminated unions, generics, async error handling.
8. [Typed HTTP Client](08-typed-http-client/README.md) — `fetch`, `AbortController`, runtime validation, template literal types.
9. [Markdown / CSV / JSON Parser](09-mini-parser/README.md) — String processing, state machines, generators.
10. [Browser DOM Mini App](10-browser-dom-app/README.md) — DOM, events, `localStorage`, no framework.
11. [Tiny Reactive State System](11-reactive-state/README.md) — Observer pattern, subscription lifecycle, generic state.
12. [React + TypeScript Mini App](12-react-mini-app/README.md) — Typed props, custom hooks, async state modeling.
13. [Node.js HTTP API Server](13-node-http-server/README.md) — Routing, runtime validation, layered service.
14. [Async Job Queue](14-async-job-queue/README.md) — Promise concurrency, `AbortController`, retry, backoff.
15. [Advanced TypeScript Type Challenges](15-advanced-type-challenges/README.md) — Conditional types, `infer`, recursive types.

---

## Recommended Project Order

```text
1. JavaScript Utilities Library
2. Event Loop Playground
3. Promise Utilities
4. Mini EventEmitter
5. CLI TODO Tool
6. Runtime Schema Validator
7. Typed Result Library
8. Typed HTTP Client
9. Markdown / CSV / JSON Parser
10. Browser DOM Mini App
11. Tiny Reactive State System
12. React + TypeScript Mini App
13. Node.js HTTP API Server
14. Async Job Queue
15. Advanced TypeScript Type Challenges
```

---

## If Time Is Limited

Prioritize these projects:

```text
1. Promise Utilities
2. Mini EventEmitter
3. Runtime Schema Validator
4. Typed Result Library
5. Typed HTTP Client
6. Browser DOM Mini App
7. Async Job Queue
```

These cover the most important JS/TS skills:

- Closure
- Event loop
- Promise and async control flow
- Generics
- Discriminated unions
- Runtime validation
- Typed errors
- Browser APIs
- Cancellation
- Concurrency control

---

## Three-Version Method for Each Project

For each project, build it in three passes.

### Version 1: JavaScript First

Focus on behavior:

- Runtime semantics
- Data mutation
- Closure
- Async behavior
- Module boundaries

### Version 2: TypeScript Rewrite

Focus on modeling:

- `unknown` instead of `any`
- Generic APIs
- Discriminated unions
- Narrowing
- Strict `tsconfig`
- Typed errors

### Version 3: Testing and Tooling

Focus on reliability:

- Vitest or Jest
- ESLint
- Prettier
- `tsc --noEmit`
- Fake timers
- Type tests
- Coverage

This three-step method is especially effective for JS/TS because it prevents you from being overwhelmed by runtime behavior, type modeling, and tooling all at once.

---

## Common Mistakes to Avoid

### Mistake 1: Learning React Before JavaScript

React is valuable, but it should not replace learning JavaScript.

Understand closures, async behavior, mutation, modules, and `this` first.

### Mistake 2: Treating TypeScript as Runtime Validation

TypeScript does not validate JSON, API responses, or localStorage data at runtime.

Validate data at system boundaries.

### Mistake 3: Using `any` to Escape Design Problems

`any` removes the benefits of TypeScript.

Prefer:

```text
unknown
narrowing
schema validation
generic constraints
discriminated unions
```

### Mistake 4: Overusing Advanced Type Tricks

Conditional types and recursive mapped types are useful, but they can become unreadable.

Application code should prioritize clarity.

### Mistake 5: Ignoring Cancellation and Timeout

Modern JS/TS code often talks to networks, files, timers, and user interfaces.

Learn `AbortController`, timeout patterns, cleanup, and partial failure handling.

---

## Advanced User Checklist

You are moving toward advanced JS/TS proficiency when you can:

```text
Explain value vs reference behavior
Avoid accidental object mutation
Use closures intentionally
Explain `this` binding rules
Understand prototypes and classes
Explain microtasks and macrotasks
Compose Promises safely
Handle async errors correctly
Implement cancellation and timeout
Design clear module boundaries
Use TypeScript to model state and errors
Use discriminated unions to avoid invalid states
Write useful generic functions and types
Understand structural typing and branded types
Validate runtime data at boundaries
Configure strict TypeScript projects
Write reliable async tests
Build small Node.js and browser programs
Read modern TypeScript frontend or backend projects
Use React as an application context without letting it dominate language learning
```
