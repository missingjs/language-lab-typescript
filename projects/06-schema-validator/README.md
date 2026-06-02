[← Back to projects](../README.md)

# Project 6: Runtime Schema Validator

Build a minimal runtime validation library.

## Example API

```ts
const UserSchema = object({
  id: string(),
  age: number(),
  email: string(),
})

const result = UserSchema.parse(input)
```

Support:

```text
string
number
boolean
array
object
optional
literal
union
```

Advanced goal:

```ts
type User = Infer<typeof UserSchema>
```

## Focus

- `unknown`
- Type guards
- Runtime validation
- Generic inference
- Conditional types
- Mapped types
- Schema-to-type inference

## Completion Criteria

- External input is `unknown`, not `any`.
- Successful parse returns a reliable static type.
- Failed parse returns useful errors.
- Object, array, and optional fields are supported.
