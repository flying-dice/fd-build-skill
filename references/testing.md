# Testing and coverage

## Specify by user story

Specify behaviour by what a user of the code can do and observe, not by code path. A story names who, what and why,
and its scenarios give concrete inputs and real outputs. Writing tests per function or per branch tests the
implementation you happen to have; writing them per story tests the promise, and survives a rewrite.

- Write or change the story first, run it and see it fail, then implement.
- For a Gherkin spec, follow the [executable-specs](https://github.com/flying-dice/executable-specs-skill) skill
  (runner per surface, layout, step rules). For a UI, the component stories and Playwright tests are the spec
  ([UI](ui.md)).
- **Complete stories exercise every line.** When the black-box gate below finds an unrun line, either a story is
  missing (add it) or the line serves nobody (delete it). Do not keep defensive branches nothing can reach.

## Test the shipped artifact, in the real runtime

The black-box spec runs against the artifact that ships (the built library, binary, image, bundle) loaded by the real
host (the runtime, the browser, the server) that users run. Never build a bespoke test host or harness per
repository: it drifts from the real one, and then the tests pass against something no user runs. Steps reach the
artifact only through its public surface and are handed it from outside, so the same spec can run against a release
build, a coverage build or a deployed instance.

## Two coverage gates, both 100% of lines

Coverage is measured two ways, and both gates are 100% of the project's own source lines. Lines are gated; regions
and branches may be reported but are not gated. Dependencies, the toolchain and test files are not counted.

- **Black box, through the stories.** The shipped artifact built with coverage instrumentation, driven by the spec
  through the real host. This is the check that the stories are complete.
- **White box, unit tests.** In-process unit tests of internals, including what the public surface cannot reach
  (an error from a dependency that the real host never produces). This is the check that each piece does what it says.

CI holds both on every change. A gate under 100% fails the change; it is not a number to report and move on from.

## Writing for both gates

- **Unit tests beside the code, in separate files**, excluded from coverage: `foo.rs` + `foo_tests.rs`
  (`#[cfg(test)] #[path = "foo_tests.rs"] mod tests;`), `foo.ts` + `foo.test.ts`, `foo.luau` + `foo.spec.luau`.
  Coverage then measures the code, not the tests; a helper's `panic!` closure in an inline test module otherwise
  counts as a missed line.
- **No unreachable defensive branches.** If nothing can reach it, it is dead code that costs a line of coverage and a
  reader's attention. State the invariant with an assertion where it is established and say why it holds.
- **Generic instantiations count separately.** A generic function is compiled once per type, and line coverage
  misses a line when any instantiation misses it. Make helpers non-generic where possible and convert at the call
  site.
- **A line holding only `?`** (`}?;` after a multi-line expression) owns only the error path, so it counts as unrun
  when the error never happens. Write `result.map(|v| ...)` or restructure so the happy path shares the line.
- **Asserts split over lines.** A `debug_assert!` whose condition rustfmt splits over lines leaves the condition's line
  unrun in a release build; keep it on one line with a short message.
- **Code compiled out of the release** (debug-only, schema or declaration generation) is not counted by the black-box
  gate but is by unit tests; keep it behind a feature or `cfg` so each gate measures what it should.
- **Trait methods no story can call** (a required method only a debugger or error message path reaches): prefer the
  library's own representation or a shared implementation over implementing the trait yourself.
- Start from the tool's per-instantiation or per-line missed list, not the summary percentage.

Tools, as examples: `cargo llvm-cov` (Rust, both gates: `--lib` for units, an instrumented build for the black box),
`c8`/`v8` or `istanbul` via Vitest or Playwright (TypeScript), `luacov` (Lua).

## Prove a test can fail

A test that has never failed has not been shown to test anything. After writing one, break the code it covers once
(invert a condition, return early, delete the line), run it, see it fail for the right reason, then restore the code.
Do the same for a new gate or check: feed it a known violation once.

## Keep the spec green and strict

Nothing skipped, pending, tagged out or marked flaky on the main branch. A failing scenario is fixed or the change
is reverted; it is never muted to get a release out.
