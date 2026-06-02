[← Back to projects](../README.md)

# Project 5: CLI TODO Tool

Build a Node.js command-line TODO app.

## Commands

```text
todo add "learn TypeScript"
todo list
todo done 1
todo remove 1
todo search "typescript"
```

## Focus

- Node.js basics
- `fs/promises`
- `path`
- `process.argv`
- JSON persistence
- Modules
- TypeScript project setup
- Error handling

## Suggested Structure

```text
todo-cli/
├── src/
│   ├── domain/
│   ├── storage/
│   ├── cli/
│   └── main.ts
├── test/
├── package.json
└── tsconfig.json
```

## Completion Criteria

- Written in TypeScript.
- Domain logic is separated from CLI parsing.
- Data persists to a JSON file.
- Core logic has tests.
- Errors are clear.
