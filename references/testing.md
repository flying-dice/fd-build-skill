# Testing and coverage

## Specify by user story

Specify behaviour by what a user of the code can do and observe, not by code path. A story names who, what and why,
and its scenarios give concrete inputs and real outputs. Writing tests per function or per branch tests the
implementation you happen to have; writing them per story tests the promise, and survives a rewrite.

- Write or change the story first, run it and see it fail, then implement.
- The stories are `.feature` files made from the plan's acceptance criteria, with the runner, layout and step rules
  in [Executable specs](specs.md). For a UI, the features drive the built app through Playwright, and the component
  stories in Storybook specify each component's states ([UI](ui.md)).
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

## Judge a test by reading it

A test is good when, read on its own, it would fail if the behaviour it names were broken:

- **It asserts the reported behaviour.** The result a user sees, the value returned, the error raised. An assertion
  that would still hold with the defect present (checking an attribute is set, a tautology, a mocked-out subject, "did
  not throw") is a bad test.
- **It reaches the call site where the behaviour lives**: through the public surface, or the function the defect was
  in, not a helper beside it or a fixture that skips the branch.
- **A list or rule is tested from both sides**: an allow-list test also shows an unlisted entry is rejected.
- **The harness can express the failure**: layout, focus and keyboard behaviour need a real browser, not a DOM shim.

No mutation testing, and no re-running tests against deliberately altered code: it slows iteration and the pipeline,
and reading the test answers the same question. A new behaviour and each fixed defect get a test that meets the
points above; the coverage gates show the rest of the code is reached.

## Keep the spec green and strict

Nothing skipped, pending, tagged out or marked flaky on the main branch. A failing scenario is fixed or the change
is reverted; it is never muted to get a release out.
