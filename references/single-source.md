# One source of truth

Every fact has one home. A copy is a second source that drifts the first time someone changes the original and
forgets the copy, and nothing tells them they forgot.

## What lives once

- **Shared code** lives in one versioned package (a crate, an npm package, a library module) that its users depend
  on at a pinned version. When several repositories need the same helper, step, workflow or config, it moves to the
  shared package; a repository keeps only what is its own.
- **Constants and limits** (a maximum depth, a port, a timeout, a list of offered modules) are defined once and
  imported. If a test, a doc or another service needs the value, it imports or reads it; it does not type it again.
- **Version pins.** A version that several things must agree on (a toolchain image, a library, a reusable CI
  workflow) is named once, or the tooling checks that every place names the same one and refuses a mismatch.
- **Another system's facts.** A repository never restates what another system owns: its schema, its error codes, its
  defaults. Import its published types or generate from its published schema.
- **Types.** Types come from the code that implements them (see [Types and errors](types-and-errors.md)). A type
  written as a string beside the code, or a shape described in prose, is a second source.

## Generated artifacts

Declarations (`.d.ts`, `.d.luau`, `.pyi`), schemas (JSON Schema, OpenAPI), clients, docs tables and golden files are
generated from their source by a committed command, never edited by hand. They are committed when consumers need
them without building, and CI regenerates them and fails on any difference:

```sh
<generate command>
git diff --exit-code -- <generated paths>
```

Tell the person how to regenerate in the failure message.

## Enforce it in CI, not in review

Reviewers miss copies; checks do not. Where a rule can be stated mechanically, make it a CI job that names the rule
and the fix:

- a `doctor`/`lint` step that refuses known copies (a direct dependency that must come through the shared package, a
  hand-written file that must be generated, a vendored copy of a shared workflow) and missing required files;
- a pin check that all version references agree;
- the drift check above for every generated artifact;
- duplicate-code detection where the language has a reliable tool, with its threshold committed.

Run these first in CI, so a DRY violation fails fast and before slower jobs.
