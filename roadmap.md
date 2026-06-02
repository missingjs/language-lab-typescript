# JavaScript and TypeScript Learning Roadmap

A roadmap for learners who want to master **JavaScript and TypeScript as languages**, rather than being immediately absorbed by the enormous frontend ecosystem.

JavaScript and TypeScript should be understood as a continuum:

- **JavaScript** defines the runtime behavior.
- **TypeScript** provides a typed development layer on top of JavaScript.
- TypeScript improves safety, design, and maintainability, but it does not replace the need to understand JavaScript runtime semantics.

The central learning principle is:

```text
Learn JavaScript runtime behavior first.
Then learn TypeScript type modeling.
Use frontend and Node.js topics as application contexts, not as the center of the roadmap.
```

This roadmap is the knowledge map: what to learn and in what order. For the project sequence that turns these concepts into practical engineering skill, see [projects/README.md](projects/README.md).

---

## 1. Core Learning Philosophy

JavaScript and TypeScript are often learned through frontend frameworks such as React, Vue, Next.js, or Angular. That approach can be useful, but it often leads to a shallow understanding of the language itself.

A better route is:

```text
JavaScript runtime semantics
-> modern JavaScript programming model
-> asynchronous programming
-> modules and tooling
-> TypeScript type system
-> typed application architecture
-> selected browser and Node.js contexts
```

Avoid this route early on:

```text
React / Next.js / CSS / build tools / state libraries
-> scattered JavaScript knowledge
-> partial TypeScript usage
```

The goal is to become someone who understands why JS/TS programs behave the way they do, not merely someone who can assemble framework code.

---

## 2. Stage One: JavaScript Runtime Foundations

The first stage is understanding how JavaScript actually executes. JavaScript is not difficult because of syntax — it is difficult because of its runtime model. Most "weird JS" stories trace back to a handful of concepts: references, scope, closures, `this`, and prototypes. Get these right and modern features start to look like ergonomic shortcuts rather than magic.

### 2.1 JavaScript Runtime Fundamentals

JavaScript is not difficult because of syntax. It is difficult because of its runtime model.

You should systematically learn:

- Primitive values vs objects
- Value copying vs reference sharing
- Mutation and immutability
- Scope and lexical environments
- Closures
- `this` binding
- Prototypes and classes
- Property descriptors
- Iteration protocols
- Error handling
- Event loop
- Promise and async execution

#### Key Concepts

##### Values, Objects, and References

You need to understand how references are shared:

```js
const a = { count: 1 }
const b = a
b.count = 2

console.log(a.count) // 2
```

This affects almost every modern JS/TS program, including React state updates, caches, memoization, data transformation, and API response handling.

##### Scope and Closure

Closures are central to JavaScript:

```js
function createCounter() {
  let count = 0

  return function increment() {
    count += 1
    return count
  }
}
```

You should understand:

- Lexical scope
- Function scope vs block scope
- `let`, `const`, and `var`
- Closure over variables, not just values
- Closure in callbacks, event handlers, async code, and React hooks

##### `this`

`this` is determined by how a function is called, not where it is defined.

You should understand:

- Global `this`
- Method call `this`
- Function call `this`
- Arrow function lexical `this`
- `bind`, `call`, and `apply`
- Class methods and lost `this`

##### Prototypes and Classes

JavaScript classes are built on top of prototypes.

Learn:

- Prototype chain
- Constructor functions
- `class` syntax
- Method lookup
- `instanceof`
- `Object.create`

Modern code may use classes or composition, but prototypes remain essential to understanding JavaScript.

---

### 2.2 Modern JavaScript Language Features

After understanding the runtime model, become comfortable with modern JavaScript syntax and idioms:

- Destructuring
- Rest and spread
- Optional chaining
- Nullish coalescing
- Template literals
- Arrow functions
- Default parameters
- Modules
- Iterators and generators
- `Map`, `Set`, `WeakMap`, `WeakSet`
- `Array` methods
- `Object` utilities

Important collection methods:

```text
map
filter
reduce
flatMap
some
every
find
findIndex
sort
toSorted
toSpliced
with
```

A mature JavaScript developer should understand whether each operation mutates data or returns a new value.

---

## 3. Stage Two: Asynchronous JavaScript

Asynchronous programming deserves its own stage. The JavaScript event loop and the Promise model shape almost every real program — frontend rendering, network calls, file IO, timers — and this is also where most subtle bugs live. Learn it deliberately rather than picking it up by osmosis from framework code.

### 3.1 Asynchronous JavaScript

Asynchronous programming is one of the most important parts of JS/TS.

You should learn:

- Callback style
- Promise
- `async` / `await`
- `Promise.all`
- `Promise.allSettled`
- `Promise.race`
- `Promise.any`
- Error propagation
- Unhandled rejection
- Timeout
- Cancellation
- `AbortController`
- Async iterator
- Streams

### 3.2 Event Loop

You must understand:

- Call stack
- Task / macrotask queue
- Microtask queue
- Promise jobs
- `setTimeout`
- `queueMicrotask`
- Browser event loop
- Node.js event loop

Example:

```js
console.log("A")

Promise.resolve().then(() => console.log("B"))

setTimeout(() => console.log("C"), 0)

console.log("D")
```

Output:

```text
A
D
B
C
```

Key questions to answer:

```text
Is Promise eager or lazy?
Does await block the thread?
What happens when Promise.all fails?
How do you limit concurrency?
How do you cancel a fetch request?
How do you handle partial success and partial failure?
What does an async function return?
```

---

## 4. Stage Three: TypeScript Fundamentals

The next stage is putting types on the JavaScript you already understand. TypeScript is not a separate runtime — it is a typed development layer over the JS semantics from Stage One. Begin by learning the basic type system and the crucial principle that types are erased at runtime.

### 4.1 TypeScript as Typed JavaScript

TypeScript should be understood as a typed layer over JavaScript, not as a separate runtime language.

TypeScript types are mostly erased at runtime. This means:

```ts
type User = {
  name: string
}

const user: User = JSON.parse(input)
```

The type annotation does not validate that `input` is actually a `User` at runtime.

This is a crucial principle:

```text
TypeScript improves compile-time safety, but runtime data still needs runtime validation.
```

---

### 4.2 TypeScript Fundamentals

Learn the basic type system first:

- `string`
- `number`
- `boolean`
- `bigint`
- `symbol`
- `null`
- `undefined`
- `object`
- Arrays
- Tuples
- Literal types
- Union types
- Intersection types
- Type aliases
- Interfaces
- Function types

Avoid thinking of TypeScript as merely adding annotations:

```ts
const name: string = "Alice"
```

The real value of TypeScript is type modeling.

---

## 5. Stage Four: Type Modeling and Runtime Validation

This is the stage where TypeScript starts paying for itself. You stop annotating values and start designing types: discriminated unions for state, generics for reuse, branded types for domain identity. Pair that with runtime validation at every boundary, because the compiler trusts your annotations but the network and disk do not.

### 5.1 Type Modeling with TypeScript

TypeScript becomes powerful when you model state, errors, and API boundaries.

Instead of this:

```ts
type Payment = {
  status: string
  transactionId?: string
  errorMessage?: string
}
```

Prefer this:

```ts
type Payment =
  | { status: "pending" }
  | { status: "paid"; transactionId: string }
  | { status: "failed"; errorMessage: string }
```

This allows the compiler to help you prevent invalid states.

#### Important TypeScript Concepts

##### Narrowing

Learn:

- `typeof` narrowing
- `instanceof` narrowing
- `in` operator
- Discriminated unions
- Custom type guards
- Control-flow analysis

Example:

```ts
function render(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase()
  }

  return value.toFixed(2)
}
```

##### Discriminated Unions

Use them to model state and errors:

```ts
type Result<T, E> =
  | { ok: true; value: T }
  | { ok: false; error: E }
```

##### Generics

Generics are essential for reusable TypeScript:

```ts
function first<T>(items: T[]): T | undefined {
  return items[0]
}
```

Learn:

- Generic functions
- Generic types
- Generic interfaces
- Constraints
- Default type parameters
- `keyof`
- Indexed access types

##### Utility Types

Important built-in utility types:

```text
Partial<T>
Required<T>
Readonly<T>
Pick<T, K>
Omit<T, K>
Record<K, V>
ReturnType<T>
Parameters<T>
Awaited<T>
NonNullable<T>
Extract<T, U>
Exclude<T, U>
```

##### Structural Typing

TypeScript uses structural typing:

```ts
type User = { id: string }
type Product = { id: string }

const user: User = { id: "u1" }
const product: Product = user // allowed
```

This is convenient, but it can mix up domain concepts. Later, learn branded types or opaque type patterns.

Example:

```ts
type UserId = string & { readonly brand: unique symbol }
```

##### Conditional and Mapped Types

Learn these after you are comfortable with everyday TypeScript:

```ts
type Nullable<T> = {
  [K in keyof T]: T[K] | null
}
```

```ts
type UnwrapPromise<T> =
  T extends Promise<infer A> ? A : T
```

These are especially important for library design, schema inference, API clients, and framework typings.

---

### 5.2 Runtime Validation

All external input should be treated as untrusted:

- `JSON.parse`
- `fetch` responses
- `localStorage`
- URL query parameters
- Form input
- Message events
- Database responses
- Third-party SDKs

Mature TypeScript projects validate data at boundaries.

Common libraries include:

- Zod
- Valibot
- io-ts
- ArkType
- TypeBox

Core principle:

```text
Validate at runtime boundaries.
Use reliable static types inside the application.
```

Example:

```ts
const UserSchema = z.object({
  id: z.string(),
  email: z.string().email(),
})

const user = UserSchema.parse(json)
```

This connects compile-time types with runtime safety.

---

## 6. Stage Five: Modules, Tooling, and Environments

A program is more than its source. This stage covers how JS/TS code is packaged, configured, and executed — module systems, tsconfig, package managers, and the two main runtimes you will actually deploy to (browsers and Node.js). Learn enough of each to be deliberate, not exhaustive.

### 6.1 Modules, Packages, and Tooling

You should understand the module system:

- ES Modules
- CommonJS
- `import` / `export`
- Default export
- Named export
- Dynamic import
- Tree shaking
- Module resolution
- `package.json`
- npm packages
- ESM vs CJS

Package management:

- npm
- pnpm
- yarn
- Lock files
- Semantic versioning
- `dependencies` vs `devDependencies`

TypeScript project configuration:

- `tsconfig.json`
- `strict`
- `noUncheckedIndexedAccess`
- `exactOptionalPropertyTypes`
- `module`
- `moduleResolution`
- `target`
- `lib`

Recommended strict settings:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true
  }
}
```

Tooling to learn early:

- TypeScript compiler
- Vitest or Jest
- ESLint
- Prettier
- Vite
- `tsx`
- `tsc --noEmit`

Do not try to master every bundler immediately. Learn what problem each tool solves.

---

### 6.2 Minimal Browser Knowledge

Frontend knowledge is useful, but it should not dominate this roadmap.

Learn the minimal browser environment needed to understand JavaScript in the browser:

- DOM
- DOM events
- Event bubbling and capturing
- `fetch`
- `AbortController`
- `FormData`
- `localStorage` and `sessionStorage`
- `URL` and `URLSearchParams`
- Basic browser security concepts

Delay advanced frontend topics:

- Complex CSS
- Large React architecture
- Next.js
- SSR / SSG / RSC
- Complex state management
- Micro-frontends
- Design systems
- Deep Webpack configuration

React can be learned later as an application context for JS/TS, not as the starting point.

---

### 6.3 Node.js Basics

Node.js helps you understand JavaScript outside the browser.

Learn:

- Node.js module system
- `fs/promises`
- `path`
- `process`
- Environment variables
- Streams
- `EventEmitter`
- Basic HTTP server
- CLI tools
- Worker threads basics

This allows you to build:

- CLI tools
- Automation scripts
- Test utilities
- Small backend services
- Build tools

---

## 7. Stage Six: Error Handling and Testing

The final stage of the knowledge map is how you make programs reliable. Errors and tests are not afterthoughts — they are how runtime behavior, async control flow, and types come together. Decide deliberately when to throw and when to return a Result, and treat tests as the place where async, time, and types are forced to behave.

### 7.1 Error Handling

JavaScript and TypeScript error handling should be studied deliberately.

Learn:

- `throw`
- `try` / `catch` / `finally`
- `Error` objects
- Custom error classes
- Promise rejection
- Unhandled rejection
- Result pattern
- Typed error modeling

Two useful styles:

```text
Exception-based errors
Result/Either-based errors
```

Example Result type:

```ts
type Result<T, E> =
  | { ok: true; value: T }
  | { ok: false; error: E }
```

You should understand:

- Which errors should be thrown
- Which errors should be returned
- How to preserve context
- How to handle async errors
- How to represent expected failures in types

---

### 7.2 Testing

Testing is one of the best ways to learn JS/TS deeply.

Learn:

- Vitest or Jest
- Unit tests
- Table-driven tests
- Mocking
- Fake timers
- Async tests
- DOM testing basics
- Property-based testing
- Type-level tests

Testing helps reinforce:

- Pure functions
- Async behavior
- Time-dependent logic
- Module boundaries
- Runtime validation
- Error handling

---

## Final Advice

The goal of this roadmap is not to become a framework user first. It is to become someone who deeply understands:

```text
How JavaScript runs
How asynchronous JavaScript behaves
How TypeScript models programs
How runtime data and static types interact
How to design reliable JS/TS modules
How to use browser and Node.js environments deliberately
```

After completing this roadmap, you should be able to move into React, Next.js, Node.js backend development, frontend tooling, or full-stack TypeScript with a much stronger foundation.
