---
name: fd-build
description: Build code the flying-dice way, in any language (Rust, TypeScript, Luau/Lua, Svelte and others). Starts by turning the plan's user stories and acceptance criteria into Gherkin .feature files run against the built artifact as a black box, then one source of truth, fully typed APIs, typed errors, 100% line coverage measured black box and white box, performance baselines with warn/fail gates, atomic-design UIs with Storybook stories and Karate UI specs that select by data-testid, and a scored clean-code review. Use when writing or changing code or .feature files, adding a UI component, setting up tests, specs, CI or benchmarks, or reviewing a change before pushing.
---

# fd-build

Rules for writing code that stays correct, fast and easy to change. Each rule says why; the references hold the
detail. Read only the references the change touches.

## Work a change

1. **Read first.** The requirements the change serves (stories, acceptance criteria, decisions; the
   `fd-plan` skill describes a vault), the neighbouring code, the project's language versions and its
   checks. Existing code is evidence of what ships today, not of what is right.
2. **Write the features from the plan, before the code.** Take the user stories and acceptance criteria (written
   with `fd-plan`) and write or change the `.feature` files: one feature per story in the user's voice, each
   acceptance criterion as one or more scenarios, run against the built artifact as a black box. Run them and watch
   them fail. A bug fix starts with the scenario that reproduces it. [Executable specs](references/specs.md)
3. **Record baselines** for anything on a measured path before touching it. [Performance](references/performance.md)
4. **Make the change** in the project's idiom, smallest unit first: build and test the one package, crate or module
   that holds the change while iterating, and run the whole-repository checks once at the end.
5. **Check it:** format, lint with warnings as errors, typecheck, both coverage gates, the black-box spec, the
   performance comparison, drift checks on generated files, and for a UI the stories and the Karate UI features.
   Run them locally: every step CI will run for this change, on every platform this machine can reach. For example,
   on Windows run the Linux jobs and container builds in WSL 2 and the Windows ones on the host; on a Mac run
   Linux in a container. Do this before the first push. CI confirms a change; it is not where failures are found.
   [Delivery](references/delivery.md#run-ci-locally)
6. **Review it** against the clean-code principles and tag what remains. [Review](references/review.md) Before
   asking for review, self-review the change with the `fd-review` skill, the same checklist reviewers use.
7. **Report it** faithfully: what changed and why, the checks run and their results, coverage figures, performance
   numbers before and after, and anything left undone or uncertain. [Delivery](references/delivery.md)

A change is done when every check above passes, or a failure is reported with its reason. Never report done on the
strength of a check that did not run.

## Rules

### One source of truth

Every fact (shared code, a constant, a version pin, a schema, a type) lives in one versioned place, and everything
else imports or derives it. A repository never restates another system's facts: copying a constant means it will
drift, so import it. Generated artifacts (type declarations, schemas, clients, docs tables) are produced from their
source and CI fails when the committed copy drifts. Enforce DRY with checks in CI, not by asking reviewers to notice.
[One source of truth](references/single-source.md)

### Types and errors

Every API surface is fully typed: parameters, options, returns, stream items and error kinds, with no `any` unless
the data is genuinely shapeless, and then a comment says why. Types are read from code, never written as strings
beside it. Errors follow one model: **wrong usage raises** (a caller bug), **bad content returns a typed error value**
(input, I/O, the network: things that will happen), **panics only on broken invariants**. Validate what crosses a
boundary before trusting its type. [Types and errors](references/types-and-errors.md)

### Architecture

Dependencies point inward: domain logic owns its models and ports and knows nothing of frameworks or I/O; adapters
implement ports; composition roots wire them. Keep business rules out of UI and out of catch-all `util` modules.
Prefer the dependency's own fast representation over generic bridges in hot paths. [Architecture](references/architecture.md)

### Specify by user story, cover every line

Behaviour is specified as Gherkin `.feature` files made from the plan's stories and acceptance criteria, run against the shipped artifact as a black box in its real runtime, never
through a bespoke harness. Complete stories exercise every line: a line no story reaches is a missing story or dead
code. Two gates, both 100% of lines: black box (the built artifact through the real host) and white box (unit tests
kept beside the code in separate files excluded from coverage). Do not write defensive branches nothing can reach;
assert the invariant instead. [Executable specs](references/specs.md), [Testing](references/testing.md)

### Performance-aware by default

Every measured path has a pinned reference, deterministic instruction counts for decisions (wall clock is noisy),
saved baselines compared before and after every change, and gates that warn (for example over 1.1x the reference) and
fail (over 1.5x). Report the numbers with the change, and know whether the baseline is one people actually use.
Avoid per-item conversion overhead. [Performance](references/performance.md)

Performance is an acceptance criterion, not a side lane: the story stays generic ("As a user I want a performant
JSON encoder") and its criteria state the bound relative to the pinned reference ("responds within 1.5x of the
OpenResty reference; above 1.1x warns"). A feature scenario checks that criterion from the paired bench report, as the
neoc module kit's standard performance feature does. No absolute millisecond budgets: they flake on shared runners and
say nothing about the alternative the user would pick. [Executable specs](references/specs.md#performance-is-an-acceptance-criterion)

### UIs: atomic design, stories, test ids

Components are atoms, molecules, organisms, templates and pages; a level uses only lower levels, and atoms and
molecules hold no business logic. Every component has Storybook stories for each state a person can meet (empty,
loading, error, populated, disabled, longest content): the stories are its spec and its catalogue. Karate UI features
test behaviour and select elements only by `data-testid`, never by text, CSS class or DOM shape; every interactive
element and assertion target has a test id, and roles and labels for accessibility beside it. [UI](references/ui.md)

### Measure, verify, report

Measure before claiming a speed-up, a fix or a cause. Judge a test by reading it: it must assert the reported
behaviour (an assertion that would still hold with the defect present is a bad test) and reach the call site where
the behaviour lives, not a helper beside it. No mutation testing: it slows iteration and the pipeline. Report outcomes
as they are, including the ones that did not go to plan.

### Commits and releases

Small, focused commits whose messages say why. Push once, after the local run of every CI step passes. When CI fails
anyway, reproduce the failure locally, fix it, rerun the local set and push once more. Never debug by pushing and
waiting for runners. CI green on one commit before releasing it; tags only on green main.

Fix the process and tooling problems a change runs into (a flaky check, a step CI runs that can't run locally, a
missing guide) in that same change, as boy-scout work. Name them in a "Boy-scout" section of its description. They
are the exception to keeping a change to its scope; an unrelated feature still gets its own change.
[Delivery](references/delivery.md)

## Languages

| Code | Reference |
| --- | --- |
| Rust | [rust.md](references/rust.md) |
| TypeScript, JavaScript | [typescript.md](references/typescript.md) |
| Luau, Lua | [luau.md](references/luau.md) |
| Svelte | [svelte.md](references/svelte.md), plus TypeScript and [UI](references/ui.md) |
| Any other UI framework | [UI](references/ui.md), plus its language |
| `.feature` files and their steps | [specs.md](references/specs.md), [spec-frameworks.md](references/spec-frameworks.md) |

For other languages, apply the rules through their native idioms.

## Keep this skill current

This skill is shared memory. When a piece of work changes a process or turns up a finding the next person needs (a
pitfall, a measured cost, a gate that caught something), update the skill in its own repository,
[flying-dice/fd-build-skill](https://github.com/flying-dice/fd-build-skill), never inside a project's submodule.
Keep it to what has been done: every rule must have been applied on real code. Push to `main`, then bump the
submodule in the project you are working in (`git submodule update --remote .agents/skills/fd-build`).
