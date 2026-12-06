# Rust

## Idiom

- Borrow inputs (`&str`, `&[T]`, `&T`) unless ownership is required; return owned values where appropriate. Narrow
  borrows before cloning; use shared ownership (`Rc`, `Arc`) deliberately.
- Prefer enums for alternatives, newtypes for domain distinctions, and exhaustive matching where adding a variant
  should make callers act.
- Prefer slices and iterators in APIs, `From` for infallible conversions and `TryFrom` for fallible ones. Use a loop
  when it is clearer than an iterator chain.
- Follow ecosystem naming and visibility conventions; expose APIs deliberately and document meaningful contracts.
  Avoid needless lifetime parameters, generics and abstractions.

## Errors

- `Result<T, E>` for expected failure, `Option<T>` for normal absence; propagate with `?`. Typed library errors with
  context and a source chain; use the project's `thiserror`/`anyhow` convention and do not add error crates by default.
- `unwrap`, `expect` and `panic!` only in tests or behind a proven invariant, with the invariant stated in a comment.
  Expected input or operational failures stay return values.
- At a language-binding boundary (mlua, napi-rs, PyO3, wasm-bindgen), wrong usage by the script raises in the host
  language; bad content returns that language's error value convention; a Rust panic must never cross the boundary.

## Safety and lints

- Prefer safe Rust. Keep unavoidable `unsafe` minimal, encapsulated and justified with a `// SAFETY:` comment naming
  its invariants; never add it to satisfy the borrow checker. Where the project allows, set
  `unsafe_code = "forbid"` in `[workspace.lints.rust]`.
- Consider denying `clippy::unwrap_used`, `clippy::expect_used` and `clippy::panic` outside tests (in `build.rs` too).
- Run `cargo fmt`, `cargo clippy --all-targets -- -D warnings` and the relevant `cargo test -p <crate>`. Address
  warnings without unrelated lint churn or blanket `allow`s. Iterate on the one crate that holds the change.

## Fully typed surfaces

When Rust exposes an API to another language, the declarations (`.d.ts`, `.d.luau`, `.pyi`) are generated from the Rust
signatures, never hand-written beside them. Every argument, option, return, stream item and error kind has a real
type; never return an erased `serde_json::Value` (or an "unknown" wrapper) for data a Rust type already describes.
Option structs use `#[serde(default, deny_unknown_fields)]` so a misspelt option is wrong usage, not silently ignored.
Commit the generated declarations and check them for drift in CI. (Example: neoc native modules derive `.d.luau` from
`mlua-ir` attributes on typed Rust functions.)

## Coverage notes

- Unit tests in `src/<file>_tests.rs`, included with `#[cfg(test)] #[path = "<file>_tests.rs"] mod tests;`, so
  `cargo llvm-cov` measures the code and not the tests.
- llvm-cov misses a line when any generic instantiation misses it: make helpers non-generic (return
  `Result<_, String>` and convert at the call site).
- A `?` alone on a line owns only the error path; write `result.map(|v| ...)` instead.
- Keep `debug_assert!` on one line (under rustfmt's split width) so its condition line counts in release builds.

Reference: [Rust error handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html).
