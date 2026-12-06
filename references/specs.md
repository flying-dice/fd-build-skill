# Executable specs

The first step of building anything is to turn the plan into `.feature` files. The plan (written with the `fd-plan`
skill) says who needs what and how they will know it works: user stories with acceptance criteria. The features say
the same thing as Gherkin scenarios that run against the built capability as a black box, on every change. They are
written before the code, and the code is done when they pass and reach every line.

## From the plan to features

1. **One feature per story or need.** Open it with the story in the user's voice, and link the story it comes from in
   a comment so a reviewer can check one against the other:

   ```gherkin
   # Story: requirements/stories/004-edit-json.md
   Feature: Edit a JSON document without corrupting it
     As a module developer
     I want a document I decode and encode again to come back the same
     So that I can read a file or a response, change it, and write it back
   ```

2. **Each acceptance criterion becomes one or more scenarios**, named for what the criterion promises. A criterion
   with no scenario is not specified; a scenario with no criterion is behaviour the plan does not ask for (add the
   criterion to the plan, or drop the scenario).
3. **Run the features and watch them fail** for the reason you expect, before writing the code.
4. **Make them pass** through the public surface, changing the capability, not the scenario.
5. **Check coverage through the features** and add the missing story (to the plan, then the features) or delete the
   code nobody needs for each line they miss.

If writing a scenario shows the plan is unclear or wrong, fix the plan first (see `fd-plan`), then the feature.

## Layout

A capability is anything with a surface someone else relies on: a library, a CLI, a service, a module, an app. Its
spec lives at the capability root, beside its README:

```
README.md               what it is, how to use it, the one command that runs the spec
features/*.feature      the executable spec, one file per need
<step code>             where the runner expects it (see spec-frameworks.md)
<source>                the capability itself
```

- In a repository with several capabilities, each has its own root with its own `README.md` and `features/`. Do not
  gather every capability's features into one top-level folder: the spec is versioned and released with the
  capability it describes.
- The README links `features/` as the specification and names the single command that runs it and what it needs from
  outside (the built artifact, a URL). Where the README and a feature disagree, the feature is right, because it runs.
- Name feature files by need, not by function, endpoint or class (`round-trip.feature`, not `encoder.feature`).

## The prescribed runner

| The capability's surface | Runner |
| --- | --- |
| An HTTP API, whatever it is written in | Karate (no step code: its steps are HTTP) |
| A web UI | Karate v2 UI (no step code: its steps drive the built app in Chrome and select by `data-testid`, [UI](ui.md)) |
| A Rust crate, library or binary | cucumber-rs |
| A TypeScript or JavaScript package or CLI | cucumber-js (`@cucumber/cucumber`, TypeScript via tsx) |
| A Python package or CLI | behave |

Choose by the surface a user touches, not the language it is written in. A Rust service whose users call it over HTTP
is specified in Karate. Setup, the run command and each runner's pitfalls: [Spec frameworks](spec-frameworks.md).

## Writing the features

Write for the person who uses the capability. A scenario is a promise to them: what they do and what they get, in
their terms, with nothing about how it is achieved.

A starting set of features that fits most capabilities:

| Feature | The need |
| --- | --- |
| The capability's own verbs (`encode.feature`, `deploy.feature`, `search.feature`) | Do the thing, get the result |
| `round-trip.feature` | What goes in comes back out unchanged, where that is the point |
| `failures.feature` | Be told why something cannot be done, without a crash; a wrong call fails loudly |
| `untrusted-input.feature` | Hostile or oversized input is refused safely |
| `install.feature` (or `require`, `startup`) | Get it running the way a user would; refused when not allowed |
| `contract.feature` (or `types`) | The published surface (types, schema, help text) matches what is really there |
| `performance.feature` | A bound the user relies on, stated against a named baseline |

Scenarios:

- **One behaviour per scenario**, named by what it means to the user: "An empty array stays an array, and an empty
  object an object", not "test empty collections".
- **Concrete examples.** Real inputs and the capability's real output: `When I encode { "build", "release", 3 }` /
  `Then I get the JSON ["build","release",3]`. A reader could try the same thing by hand.
- **The whole contract a user sees:** the value, the error for bad content (check its message), the failure for a
  wrong call, exit codes and output streams for a CLI, status and body for an API, what is on screen for a UI.
- **No machinery.** No mocks, internal class names, database tables, request IDs, hosts, CSS selectors or test ids in
  the Gherkin. If a scenario only makes sense to someone who has read the code, it is a unit test.
- **Equivalence where order is not promised**; ordered output compared exactly.
- **Given for state, When for the one action, Then for what is observed.** One When per scenario. `Background` only for
  what every scenario shares; `Scenario Outline` only where the rows are the same behaviour over different data.

Gherkin pitfalls:

- Table cells only escape `\|`, `\\` and `\n`. Put other backslashes in step text, and name inputs a cell cannot spell
  (`a table that contains itself`, `text that is not UTF-8`), mapping them in the steps.
- Avoid step wordings where one is a prefix of another ("I decode ..." and "I decode and encode ..."): regex-matched
  runners report an ambiguous match.
- Keep tags few and meaningful (`@slow`, `@needs-network`), used only to schedule where a scenario runs, never to stop
  it running.

## Steps

The step code turns a scenario into calls on the public surface and judges what comes back. It is the only code that
knows how to reach the capability, and it reaches it only from outside.

- **The capability is handed in.** Whatever runs the spec (a script, CI, a toolchain image) hands over the artifact
  under test, usually by environment variable: `SPEC_LIBRARY=.../libthing.so`, `SPEC_BINARY=.../tool`,
  `SPEC_URL=http://...`, and the host it runs in when it needs one. The same spec then runs against a local build, a
  coverage build, a container or a deployed environment. When a variable is missing, fail at once naming the one
  command that runs the spec.
- **Black box.** Drive the surface a user drives: load the built library, run the binary, send the request, use the
  page. Never link the source into the steps, call internals, or read the capability's database or files behind it.
  Never build a bespoke host or harness for the spec: run it in the real runtime users run.
- **Control the world through the capability's own configuration** (a flag, an environment variable, a stub URL), not
  by patching internals. Each scenario sets up its own data and passes alone and in any order.
- **Independent oracle.** Check output with something other than the capability: a separate parser, the filesystem, a
  plain HTTP client. Never round-trip through the code under test to decide whether it is right. Print what was
  expected and what came back.
- **Keep steps honest by reading them.** A step body that does nothing, or checks less than its wording says, is a
  bad step. Keep step code small and boring; logic of its own (parsing, retries, waiting) goes in plain helpers.
- A flaky scenario is a broken scenario: find the race or the shared state. Do not retry until green.

## Performance is an acceptance criterion

The story says what the user wants ("As a module user I want a performant JSON encoder, so that …"); how performant is
one of its acceptance criteria, written in fd-plan's vault and relative to the pinned reference the user would otherwise
pick:

- "Encoding the 4 KB and 512 KB documents takes at most 1.5x the time OpenResty's cjson takes; above 1.1x the run warns."

The feature carries one scenario (or outline row) per gated operation, tagged with that criterion, and checks it from the
paired bench report (same runner, same machine, rotated trials), never from a wall-clock number measured in the scenario:

```gherkin
@ac-4 @bench
Scenario Outline: Encoding stays within reach of OpenResty's cjson
  Given the bench report for <operation>
  Then it takes at most 1.5 times the reference's time
  And above 1.1 times it warns
```

- The bounds are the kit's gate: fail above 1.5x, warn above 1.1x the reference (stricter is allowed, looser is not).
- The reference is pinned and one people actually use (see [Performance](performance.md)); the criterion names it.
- No absolute millisecond budgets: they flake on shared runners and don't say whether the user would be better off
  with the alternative.
- When a spec moves from an old suite that was timed, its performance moves with it as these criteria; a migrated story
  must not end up without one where a reference exists.
- The neoc module kit implements this as its standard `performance.feature` reading `bench.json` with `max_ratio` and
  `warn_ratio` from `kit.toml`.

## Coverage through the features

The stories are complete when running the features against the built artifact reaches every line of the capability's
own source. Build it with coverage instrumentation, hand that build to the spec as usual, collect the profiles every
process writes, and report against the capability's own source only. Gate lines at 100%. Read each missed line as a
question: a user can reach it (a story is missing) or no user can (delete the code). This is the black-box gate in
[Testing](testing.md#two-coverage-gates-both-100-of-lines); unit tests are the separate white-box gate.

## Green at all times

- **One command** builds the capability, hands it to the spec and runs every scenario, for developers, agents and CI
  alike. If the spec needs a toolchain image or services, the command brings them.
- **Strict runs.** An undefined, pending or skipped step fails the run: `fail_on_skipped()` in cucumber-rs (without it
  an undefined step is skipped and the run passes); cucumber-js is strict by default, so never pass `--no-strict`;
  Karate and behave fail on an undefined step as they are (a Karate step is code: a step it cannot parse or an
  element it cannot find fails the scenario), so never tag a Karate scenario `@ignore` or pass behave a
  `--tags` filter that drops scenarios.
- **In CI**, on every push and pull request, against the artifact that ships, on each platform it ships for, blocking
  the merge. Publish the report and the coverage to the job summary. A tag may move a scenario to another job, but
  every scenario runs somewhere on every change to main. No `@wip`, `@skip` or `@ignore` on main.
- **Unchanged by refactoring.** A diff under `features/` is a behaviour change and is reviewed as one. Removing a
  scenario removes a promise: do it only when the behaviour is meant to go, and say so. Never edit an expectation to
  match what the code now does without saying the behaviour changed.

A change is not done while a scenario fails, is skipped or has an undefined step, an acceptance criterion it claims
has no scenario, the spec cannot be run with the one command the README names, or the features miss a line of the
capability's source without a stated reason.
