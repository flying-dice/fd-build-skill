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

## Run CI locally

CI confirms a change; it is not where failures are found. A round of push, wait for runners, fix and push again costs
an image build and a full suite per round, and an afternoon goes on a few typos.

- **Before the first push, run every step CI will run for the change.** Use the project's change selector if it has
  one. Run the steps in full, not a sample: a UI change runs the UI features, and an API change runs the black-box spec
  against the built image. Run the cheap steps first (format, lint, unit tests, the changed features) and stop at the
  first failure.
- **Declare the environment once.** Keep the CI commands in a script in the repository and the tools in one pinned
  CI image. The workflow then only checks out and runs the script in the image, and a local run runs the same script
  in the same image, so local and CI can't drift apart. Commands written inline in workflow YAML can't be run locally
  without being copied out by hand.
- **Cover the platforms.**
  - On Windows, run the Linux jobs and container builds in WSL 2 and the Windows jobs on the host.
  - On a Mac, run the macOS jobs on the host and Linux in a container.
  - Give WSL its own clone in the Linux file system, with LF line endings (a CRLF checkout breaks every shell script
    with `bash\r`) and its own build directory.
  - Linux-only scripts refuse to run under Git Bash and say where to run them instead.
- **Say what could not run.** List each step that can't run here (macOS without a Mac, a native arm64 runner, a step
  that needs a repository secret) in the change's description with the reason. A record of the local run (commit,
  steps, results) goes in the description too.
- **When CI fails anyway, reproduce it locally first.** Fix it locally, rerun the local set and push once. A failure
  that doesn't reproduce locally shows a gap between the local run and CI: close it in the same change.
- **Remove the flakes you meet.** Cache or bake in downloads that hit rate limits (for example GitHub's anonymous API
  returning 403), pass a token wherever a step calls GitHub, and retry network fetches briefly. A job that passes on
  rerun still costs a round.

## Keep shared skills current

Skills are how the next person, or agent, learns what this one learned. When a process changes (a command, a gate,
a convention) or a finding would save someone time (a pitfall, a measured cost, a fix that took a while), update the
skill in its own repository in the same piece of work, then bump the submodule pin in the project. Never edit a
skill inside a project's submodule checkout: the change is lost on the next update.
