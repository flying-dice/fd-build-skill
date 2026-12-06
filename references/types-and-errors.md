# Types and errors

## Strong types everywhere

- Prefer idiomatic standard-library patterns and the strongest practical type safety. Model distinct states
  explicitly (enums, discriminated unions), not as unrelated optional fields or flags.
- Keep strict checking on. Do not silence the checker with unsafe casts, `any`, ignored diagnostics, or fallback
  values that disguise failure as success.
- Types enforce nothing at runtime. Validate values that cross a boundary (requests, messages, stored rows, files,
  environment, tool arguments) before trusting their type.

## Fully typed APIs

Every API surface is fully typed: each parameter, option, body, return value, stream item and error kind has its real
shape in the declarations (`.d.ts`, `.d.luau`, `.pyi`, a schema) and in the code that produces them. An untyped surface
is a defect, not a style preference.

- `any`, `unknown`, `{ [key: string]: any }`, an erased JSON value or an equivalent "anything" type is banned on a
  surface unless the data is **genuinely shapeless**: its shape is decided at run time by data no one controls (what a
  JSON parser returns, a value a user stored). Where it is, a comment on that line says why no shape exists.
- A shape the upstream library already knows is not unknown. When a dependency has typed models (a generated OpenAPI
  type, a library's model structs), expose those types; do not serialize them to JSON and erase them. If the
  declaration machinery cannot express them yet, extending it is part of the change, not a follow-up.
- Types are read from the code, never written as strings beside it. A hand-written type string passed to a macro,
  attribute or declaration helper is a second source that drifts from the implementation. Give the function real
  typed parameters and returns and derive the declarations from them.
- Shapes are never described in prose instead of types. A doc comment listing fields in place of a typed return is
  exactly the defect this rule exists for.
- Error kinds are typed: a declared union of string literals, an enum, or typed error classes, not kinds listed only
  in a doc comment. The success value is narrowed separately from the error.
- Distinguish list from map, required from optional, and alternatives as unions of literals or discriminated unions.
- In review, each untyped surface is blocking. Do not add one to match its neighbours; when touching one, type it or
  record why its source is genuinely shapeless.

## One error model

| Situation | Response | Why |
| --- | --- | --- |
| **Wrong usage**: the caller broke the contract (wrong argument type, unknown option, calling a closed handle) | Raise / throw / panic at the API boundary, with a message naming the misuse | It is a bug in the caller's code; it should fail loudly where it is written, not be handled at run time |
| **Bad content**: the input, the file, the network or the user produced something invalid or failed | Return a typed error value (`Result`, `(value, err)`, a rejected typed `Error`, a discriminated union), with context and cause | It will happen in production; the caller must decide what to do and the type makes them |
| **Broken invariant**: something the code itself guarantees did not hold | Panic / assert | Continuing would corrupt state; it is a bug in this code |

- Use the language's own result mechanism (see the language reference). Do not invent Result wrappers or add Result
  libraries where the language or project already has a convention.
- Check, handle or propagate an error before consuming the value. Normal absence (a lookup that finds nothing) is a
  successful absent value, distinct from a `NotFound` that blocks an operation.
- At a dependency boundary, translate known failures into your own error kinds with context and the original cause.
  Let unknown bugs escape. Preserve cancellation and cleanup.
- Do not write defensive branches for conditions that cannot happen; assert the invariant once, where it is
  established, and say why it holds (see [Testing](testing.md#writing-for-both-gates)).
- Verify success, each expected failure and propagation in tests.

## Logging

Log what only the code can say, once, at the place it is decided:

- **A failure caught and turned into something else** (a status, a fallback, an error swallowed in a loop): log it
  once where it is caught, with a plain-words message and the original error in a field.
- **Turning points of background work** (a watcher stops, a connection comes back): once per change, never per poll.
- **Spans** only around steps where knowing which one took the time or failed helps; name them for what is done.
- Do not log again what the platform already records (a failed request, an unhandled task error).

Levels: `error` for a bug or lost work; `warn` for expected failures outside the code's control (the network is
down, the person gave a bad value); `info` for a change of state nobody asked for at that moment; `debug` for detail.

Never log a secret's value: passwords, tokens, keys, connection strings, environment values.
