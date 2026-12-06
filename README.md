# fd-build-skill

The `fd-build` agent skill.

The build skill of the [fd skills](#the-fd-skills). A general-purpose agent skill for writing, testing, tuning and reviewing code in any language: Rust, TypeScript,
Luau and Lua, Svelte and other UI frameworks. It holds the practices flying-dice projects have learned, each stated as
a rule with the reason for it. It tells an agent how to

- keep one source of truth: shared code, constants and pins in one versioned place, generated artifacts checked for
  drift, and DRY enforced by CI rather than by reviewers;
- type every API surface fully, and follow one error model: wrong usage raises, bad content returns a typed error
  value, panics only on broken invariants;
- keep dependencies pointing inward (ports and adapters) and keep hot paths on the dependency's own representation;
- turn the plan's user stories and acceptance criteria into Gherkin `.feature` files before the code, run by the
  prescribed runner (Karate for HTTP APIs and web UIs, cucumber-rs, cucumber-js, behave) against the built artifact;
- specify behaviour by user story, test the shipped artifact as a black box in its real runtime, and hold two
  coverage gates at 100% of lines, black box and white box;
- be performance-aware by default: a pinned reference, instruction counts for decisions, baselines before and after
  every change, warn and fail gates;
- build UIs with atomic design, Storybook stories for every state, Karate UI features that select only by
  `data-testid`, and accessible roles and labels;
- review a change against eight clean-code principles (SRP, DRY, NAMING, COUPLING, DEAD, KISS, BOUNDARY, PANIC) and
  tag what remains as scored `TODO: clean-code` markers, cleared one per pass;
- measure before claiming, judge tests by reading them (no mutation testing), report outcomes faithfully, keep
  commits small with messages that say why, and release only green commits on main;
- keep the skill itself current as processes change and findings come in.

[`SKILL.md`](SKILL.md) is the skill; [`references/`](references) holds the detail it links to: `specs.md`,
`spec-frameworks.md`, `review.md`, `single-source.md`, `types-and-errors.md`, `architecture.md`, `testing.md`,
`performance.md`, `ui.md`, `delivery.md`, and one per language, `rust.md`, `typescript.md`, `luau.md` and `svelte.md`. It replaces the
[executable-specs](https://github.com/flying-dice/executable-specs-skill) skill, whose content is now `specs.md` and
`spec-frameworks.md`.

## The fd skills

Four skills that work as one: plan, build, review, and the coordination that delegates them.

- [fd-plan](https://github.com/flying-dice/fd-plan-skill): what to build: product requirements, user stories, acceptance criteria, designs and decisions in a linked requirements vault.
- [fd-build](https://github.com/flying-dice/fd-build-skill) (this skill): how to build it: the coding standard, per-language rules, testing and coverage, performance, and UIs with atomic design, Storybook, Karate v2 UI specs and `data-testid`s.
- [fd-review](https://github.com/flying-dice/fd-review-skill): whether it is ready: one checklist for the author and the reviewer of a pull or merge request, reporting only high-value findings.
- [fd-coordinate](https://github.com/flying-dice/fd-coordinate-skill): how to run it: the main thread coordinates and delegates plan, build and review to workers in fresh, isolated contexts.

Stories and acceptance criteria written with fd-plan are what fd-build turns into `.feature` files before the code,
and what fd-review checks a change against. fd-coordinate is how the main thread hands each of those to a worker.
To install all four in a project:

```sh
mkdir -p .claude/skills
for s in plan build review coordinate; do
  git submodule add https://github.com/flying-dice/fd-$s-skill.git .agents/skills/fd-$s
  ln -s ../../.agents/skills/fd-$s .claude/skills/fd-$s
done
git add .gitmodules .agents/skills .claude/skills
git commit -m "Add the fd-plan, fd-build, fd-review and fd-coordinate skills"
```


## Install it in a project

The repository is one skill. Add it as a submodule in the shared skills folder, beside any other skills, and
link it for Claude Code, which reads `.claude/skills`:

```sh
git submodule add https://github.com/flying-dice/fd-build-skill.git .agents/skills/fd-build
mkdir -p .claude/skills
ln -s ../../.agents/skills/fd-build .claude/skills/fd-build
git add .gitmodules .agents/skills/fd-build .claude/skills/fd-build
git commit -m "Add the fd-build skill"
```

Agents that read `.agents/skills` (Codex and others) find it there; Claude Code finds it through the link.
Both read the same files.

Anyone cloning the project gets the skill with

```sh
git clone --recurse-submodules <project repository>
# or, in an existing clone
git submodule update --init .agents/skills/fd-build
```

## Update it

A project pins one commit of the skill. To move it to the latest:

```sh
git submodule update --remote .agents/skills/fd-build
git add .agents/skills/fd-build
git commit -m "Update the fd-build skill"
```

To pick up a pin someone else committed, run `git pull` and then `git submodule update`.

## Remove it

```sh
git rm .agents/skills/fd-build .claude/skills/fd-build
rm -rf .git/modules/.agents/skills/fd-build
git commit -m "Remove the fd-build skill"
```

## Change the skill

Edit it here, not inside a project's submodule, and push to `main`; projects pick it up when they update. Keep it
to what has been done: every rule the skill gives must have been applied on real code, and every number must come
from a measurement.

## Licence

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
