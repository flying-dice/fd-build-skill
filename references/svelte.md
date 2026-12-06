# Svelte

Svelte 5 with runes. The [TypeScript](typescript.md) reference applies to script blocks and `.svelte.ts` modules, and
[UI](ui.md) applies to every component.

## Components

- Components sit in the atomic layers under `src/lib/components/{atoms,molecules,organisms,templates}`, pages under
  `src/lib/pages` (or SvelteKit routes). A component imports components only from strictly lower layers.
- Reuse the project's primitives (for example shadcn-svelte or bits-ui under `src/lib/components/ui`) before adding
  one.
- A component is composition: props in, callbacks out, markup and styles. It holds only view-local state (open,
  hovered, focused, a draft input). Atoms and molecules take a `testid` prop and put it on their root as `data-testid`.

## State apart from composition

- State and behaviour live in `.svelte.ts` modules as rune-based classes or functions, with no markup and no DOM.
  What they need from outside (the API client, a clock) arrives through the constructor as a narrow interface, so a
  test or story builds one with fakes.
- Logic that needs no reactivity is a plain `.ts` module with unit tests beside it.
- Prefer `$derived` to an `$effect` that writes state. Keep `$effect` for reaching outward (the DOM, a subscription, a
  timer) and return its cleanup. Use `$state.raw` for a value replaced whole rather than edited.
- A component that is hard to render without a server or network has state in it that belongs in a `.svelte.ts`
  module. Move it rather than mocking around it.

## Storybook

- Stories sit beside the component as `Name.stories.svelte` (Svelte CSF, `defineMeta`) or `Name.stories.ts`.
- One story per state a person can meet: empty, loading, populated, failed, disabled, and the longest content the
  layout must survive.
- Feed stories through props and fake dependencies only. No story reaches a running server, the network or real time.
- Check with `svelte-check` (0 errors, 0 warnings) and build Storybook in CI.

Reference: [Svelte runes](https://svelte.dev/docs/svelte/what-are-runes).
