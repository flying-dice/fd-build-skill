# TypeScript

- `strict: true`, and keep the project's additional checks (`noUncheckedIndexedAccess`,
  `exactOptionalPropertyTypes`, ...). Tighten configuration only as its own authorised change.
- Generated and hand-written declarations give every member its real shape; `any` or an index signature of `any` only
  where the source is genuinely shapeless, with a comment saying why (see
  [Types and errors](types-and-errors.md#fully-typed-apis)).
- `unknown` for untrusted values, narrowed by validation. A type assertion does not validate; avoid `any`, unchecked
  `as` casts and non-null `!` as escapes.
- Parse what crosses a boundary (HTTP responses, `postMessage`, storage, environment, host APIs) with a schema
  validator such as zod at the edge, and derive the static type from the schema (`z.infer`) so there is one source.
  A failed parse is an error the caller shows, never a throw out of a render.
- Model alternatives as discriminated unions, not unrelated optional fields. Prefer `const`, `readonly` and
  `as const` where mutation is not intended.
- Errors: wrong usage throws (`TypeError`, a `RangeError`, a typed misuse error). Expected failures are typed `Error`
  subclasses that are thrown or reject, or a discriminated-union result, following the module's existing convention;
  do not introduce a Result library or mix conventions in one module. Give errors distinguishable classes and typed
  context and set `cause`.
- Narrow a caught value with `instanceof` before reading it. Use a `never` exhaustiveness check where every case must
  be handled.
- Translate only known dependency failures; rethrow unknown ones. Preserve `AbortSignal` cancellation; avoid
  catch-alls that turn programming errors into ordinary outcomes. Never leave a floating promise.
- Prefer inference for locals and explicit types for public contracts. Use branded types only where domain
  distinctions warrant them.
- Unit tests beside the code as `name.test.ts`, excluded from coverage. Run the project's typecheck, lint and tests
  without bypass comments (`@ts-ignore`, `eslint-disable`) unless the line says why.

Reference: [TypeScript strict checking](https://www.typescriptlang.org/tsconfig/strict.html).
