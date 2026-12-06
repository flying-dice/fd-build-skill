# fd-coding-skill

The `fd-coding` agent skill.

A general-purpose agent skill for writing, testing, tuning and reviewing code in any language: Rust, TypeScript,
Luau and Lua, Svelte and other UI frameworks. It holds the practices flying-dice projects have learned, each stated as
a rule with the reason for it. It tells an agent how to

- keep one source of truth: shared code, constants and pins in one versioned place, generated artifacts checked for
  drift, and DRY enforced by CI rather than by reviewers;
- type every API surface fully, and follow one error model: wrong usage raises, bad content returns a typed error
  value, panics only on broken invariants;
- keep dependencies pointing inward (ports and adapters) and keep hot paths on the dependency's own representation;
- specify behaviour by user story, test the shipped artifact as a black box in its real runtime, and hold two
  coverage gates at 100% of lines, black box and white box;
- be performance-aware by default: a pinned reference, instruction counts for decisions, baselines before and after
  every change, warn and fail gates;
- build UIs with atomic design, Storybook stories for every state, Playwright tests that select only by
  `data-testid`, and accessible roles and labels;
- review a change against eight clean-code principles (SRP, DRY, NAMING, COUPLING, DEAD, KISS, BOUNDARY, PANIC) and
  tag what remains as scored `TODO: clean-code` markers, cleared one per pass;
- measure before claiming, judge tests by reading them (no mutation testing), report outcomes faithfully, keep
  commits small with messages that say why, and release only green commits on main;
- keep the skill itself current as processes change and findings come in.

[`SKILL.md`](SKILL.md) is the skill; [`references/`](references) holds the detail it links to: `review.md`,
`single-source.md`, `types-and-errors.md`, `architecture.md`, `testing.md`, `performance.md`, `ui.md`, `delivery.md`,
and one per language, `rust.md`, `typescript.md`, `luau.md` and `svelte.md`. It pairs with the
[executable-specs](https://github.com/flying-dice/executable-specs-skill) skill for Gherkin specs and the
[product-requirements](https://github.com/flying-dice/product-requirements-skill) skill for the stories a change
serves, and with the [fd-review](https://github.com/flying-dice/fd-review-skill) skill for reviewing a pull or merge
request against them.

## Install it in a project

The repository is one skill. Add it as a submodule in the shared skills folder, beside any other skills, and
link it for Claude Code, which reads `.claude/skills`:

```sh
git submodule add https://github.com/flying-dice/fd-coding-skill.git .agents/skills/fd-coding
mkdir -p .claude/skills
ln -s ../../.agents/skills/fd-coding .claude/skills/fd-coding
git add .gitmodules .agents/skills/fd-coding .claude/skills/fd-coding
git commit -m "Add the fd-coding skill"
```

Agents that read `.agents/skills` (Codex and others) find it there; Claude Code finds it through the link.
Both read the same files.

Anyone cloning the project gets the skill with

```sh
git clone --recurse-submodules <project repository>
# or, in an existing clone
git submodule update --init .agents/skills/fd-coding
```

## Update it

A project pins one commit of the skill. To move it to the latest:

```sh
git submodule update --remote .agents/skills/fd-coding
git add .agents/skills/fd-coding
git commit -m "Update the fd-coding skill"
```

To pick up a pin someone else committed, run `git pull` and then `git submodule update`.

## Remove it

```sh
git rm .agents/skills/fd-coding .claude/skills/fd-coding
rm -rf .git/modules/.agents/skills/fd-coding
git commit -m "Remove the fd-coding skill"
```

## Change the skill

Edit it here, not inside a project's submodule, and push to `main`; projects pick it up when they update. Keep it
to what has been done: every rule the skill gives must have been applied on real code, and every number must come
from a measurement.

## Licence

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
