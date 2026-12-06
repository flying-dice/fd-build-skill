# Delivery

## Measure, verify, report

- **Measure before claiming.** A speed-up needs before and after numbers; a fix needs the failing check that now
  passes; a cause needs the experiment that isolates it. "Should be faster" and "probably fixed" are not results.
- **Read the tests.** A test counts as evidence only if it asserts the behaviour at the real call site (see
  [Testing](testing.md#judge-a-test-by-reading-it)). No mutation testing.
- **Report faithfully.** State what was done, which checks ran and their actual results, the numbers, and what was
  not done or did not work. A failed check is reported as failed, with its output, never summarised as passing.
  Do not describe a check you did not run.

## Commits

- **Small and focused**: one logical change per commit, so each can be reviewed, reverted and bisected alone. A
  refactor and a behaviour change are separate commits.
- **Messages say why.** The subject is a short imperative summary of the outcome; the body explains the reason, the
  trade-off and anything surprising. The diff already says what.
- Keep formatting, generated-file updates and dependency bumps out of unrelated commits.
- Never commit secrets, local settings or machine-specific paths.

## CI and releases

- CI runs on every push and pull request: the DRY and pin checks first, then format, lint (warnings as errors),
  typecheck, unit tests with the white-box gate, the black-box spec with its gate, drift checks for generated files,
  performance gates, and for a UI the Storybook build, test-id guard and Karate UI features.
- **Green on one commit before releasing it.** A release is cut from a commit whose full CI run passed, not from a
  commit whose pieces passed separately.
- **Tags only on green main.** Release tags point at commits on the main branch that passed CI. Never tag a branch,
  never re-tag, and never release by skipping a failing job.
- Pin the toolchain and the shared CI workflows to versions, the same way as dependencies.

## Keep shared skills current

Skills are how the next person, or agent, learns what this one learned. When a process changes (a command, a gate,
a convention) or a finding would save someone time (a pitfall, a measured cost, a fix that took a while), update the
skill in its own repository in the same piece of work, then bump the submodule pin in the project. Never edit a
skill inside a project's submodule checkout: the change is lost on the next update.
