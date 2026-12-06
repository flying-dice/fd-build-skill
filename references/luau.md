# Luau and Lua

Luau first; plain Lua and LuaJIT follow the same rules where they have the feature.

- Every Luau file starts with `--!strict` and checks clean under luau-lsp (or `luau-analyze`) in strict mode: no type
  error, no lint warning. Prefer locals and explicit module tables; avoid accidental globals and coercion-dependent
  logic.
- Type the module's surface: exported functions, state tables, and unions of string literals for alternatives. Do not
  reach for `any` or a `::` cast to quiet the checker; where a cast is unavoidable, say why on the line above. A host
  declaration that returns `any` for data with a known shape is a bug in the declarations: fix them, do not cast
  around them (see [Types and errors](types-and-errors.md#fully-typed-apis)).
- Types enforce nothing at runtime. Validate values that cross a boundary (tool arguments, RPC payloads, stored rows,
  file contents) before trusting their type.
- **Errors.** Wrong usage (a bad argument type, an unknown option) raises with `error(...)`. Calls that can fail on
  content or I/O return `(value, err)`, both optional: check `err ~= nil` first, then narrow the value separately,
  because checking the error does not narrow the value and `nil` or `false` may be a valid success value. A failing
  `assert` is for bugs and broken invariants; one that only narrows a type the code above has established is fine.
- Preserve multiple return values when forwarding an outcome; assignment and expression position discard the second.
- A failure meant for a person or an agent is raised as an error object whose `tostring` is a plain sentence, and
  caught with `pcall` at one deliberate boundary. Anything else caught there is a bug: show a generic sentence, never a
  source position.
- Do not introduce Result wrapper tables.
- `require` only relative paths, the runtime's own modules and the native modules the script is granted. Do not name
  a script after a module it requires: a local file shadows the library.
- Code shared between Luau and LuaJIT (benchmark workloads, fixtures) is plain Lua 5.1: no `+=`, no `continue`, no
  type annotations.
- Format with StyLua; lint with selene where configured.

Reference: [Luau type checking](https://luau.org/typecheck).
