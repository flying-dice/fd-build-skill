# UI

Any UI, in any framework (Svelte, React, Vue, Lit, ...). Framework specifics are in the framework's reference
([Svelte](svelte.md)); the rules here apply to all of them.

## Atomic design

Components are layered. A level uses only levels below it, never its own level's siblings in a cycle and never a
level above. This keeps small pieces reusable and makes the dependency graph a tree a reader can walk.

| Level | What it is | Holds | Lives in (example) |
| --- | --- | --- | --- |
| **Atoms** | The smallest named pieces: button, input, badge, avatar, icon, empty state | Props in, events out, markup and style; view-local state only (hover, focus, open) | `components/atoms/` |
| **Molecules** | A few atoms that work as one: search field, labelled input, copy field, row with action | Same as atoms: no data fetching, no business rules | `components/molecules/` |
| **Organisms** | A distinct section of a screen: a table with its toolbar, a dialog, a card list, a navigation bar | Composition and presentation logic; data arrives through props or injected interfaces | `components/organisms/` |
| **Templates** | A page's layout with slots for organisms, no real data | Layout and regions | `components/templates/` |
| **Pages** | A template filled with real data: the containers that connect to state, routing and ports | Wiring: which state, which handlers | `pages/` or the router's route files |

- Third-party primitives (a headless or design-system library under `components/ui/`) count as atoms. Reuse one
  before writing a new atom.
- **No business logic in atoms or molecules.** They do not know what an "app", an "order" or a "release" is beyond the
  props they display. A rule about what the product allows belongs in the domain or state layer.
- **State apart from composition.** State and behaviour live in plain modules (stores, hooks, rune classes, view
  models) with no markup and no DOM. What they need from outside (the API client, a clock, storage) arrives through
  the constructor or props as a narrow interface, so a story or test builds one with fakes.
- A component that is hard to render without a server or network has state in it that belongs in a state module.
  Move it rather than mocking around it.
- Components import nothing from the data layer; only pages do. Stories use mocks.

## Storybook: the spec and the catalogue

Every component has stories, next to it (`Name.stories.ts`, `Name.stories.svelte`). The stories are the component's
spec (what states it has and how each looks) and the team's visual catalogue.

- One story per state a person can meet: **empty, loading, populated, error, disabled**, and the **longest content**
  the layout must survive (long names, many rows, narrow viewport). Add others the component really has (selected,
  read-only, offline).
- Stories are fed through props and fake dependencies only. No story reaches a running server, the network or real
  time; freeze the clock and seed any randomness.
- Add **interaction tests** (`play` functions) where behaviour matters at the component level: open, type, submit,
  see the result. They select by test id, like Playwright.
- Run the accessibility addon (axe) on every story and treat its violations as failures.
- Build Storybook in CI; a story that fails to render fails the build.

```ts
import type { Meta, StoryObj } from '@storybook/your-framework';
import { expect, userEvent, within } from 'storybook/test'; // '@storybook/test' before Storybook 9
import { CopyField } from './CopyField';

const meta = { component: CopyField, args: { value: 'npm i left-pad', testid: 'copy-field' } } satisfies Meta<typeof CopyField>;
export default meta;
type Story = StoryObj<typeof meta>;

export const Populated: Story = {};
export const Empty: Story = { args: { value: '' } };
export const LongContent: Story = { args: { value: 'x'.repeat(400) } };
export const Copies: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);
    await userEvent.click(canvas.getByTestId('copy-field-copy'));
    await expect(canvas.getByTestId('copy-field-copied')).toHaveTextContent('Copied');
  },
};
```

## Test ids

Tests find elements by `data-testid` only. Text changes with copy edits and translations, CSS classes change with
restyling, and DOM shape changes with refactoring; a test id changes only when the element's purpose does, and the
component owns it.

- **Every interactive element** (buttons, links, inputs, selects, textareas, anything with an interactive role) and
  **every element a test reads** (page and dialog roots, cards, rows, badges, empty and error states) carries a
  `data-testid`.
- **Name by role and intent, not appearance**: kebab-case `<area>-<element>[-<qualifier>]`: `environment-page`,
  `add-module-dialog-search`, `releases-row-v1-2-0-accept`. Never `blue-button` or `div-3`.
- **Repeated elements are qualified by an identifier** (a name, a key, a tag, slugified), never by display text or a
  list index. An index is allowed only where the item has no identifier.
- **Components own their ids.** Atoms and molecules take a `testid` prop (defaulting to their own name) and put it on
  their root; parts inside are `{testid}-<part>`. The parent passes the qualified id. Organisms and pages set their own.
- **State is read from attributes**, not classes or words: `data-status="failed"`, `data-active`, `aria-expanded`,
  `aria-selected`.
- **Text is asserted, never searched for.** Find by id, then check the text if the text is what the test is about.

### Guard it

Make missing ids a CI failure, not a review comment: a script that renders every story of the built Storybook in a
headless browser and fails on each interactive element without a `data-testid`, listing the story and the element.
Exempt only what you do not own (Storybook's own chrome, a toast library's container, hidden inputs that primitives
mirror state into), named in the script.

## Playwright for behaviour

Playwright drives the built app in a real browser for end-to-end behaviour. The product's user stories are `.feature`
files made from the plan ([Executable specs](specs.md)); their steps use Playwright against the shipped build served
the way users get it ([setup](spec-frameworks.md#cucumber-js-with-playwright-web-uis)). The Gherkin stays in the
user's words; test ids appear only in the step code.

- Select with `page.getByTestId()` only (Playwright's default test id attribute is `data-testid`; do not change it).
  No `page.locator('.class')`, no `getByText` to find, no XPath, no `nth-child`.
- Use web-first assertions (`await expect(locator).toHaveText(...)`, `toBeVisible`, `toHaveAttribute`) that wait; no
  fixed sleeps.
- Each scenario sets up its own data through the app's API or fixtures and does not depend on another test's leftovers.
- Run in CI with traces on first retry, and keep the trace and screenshot of a failure as artifacts.
- Cover each state the stories cover that a user can reach end to end, and the journeys across pages.

```gherkin
Scenario: A person accepts a held release
  Given the release "v1.2.0" of "notes" is held for approval
  When I accept the held release "v1.2.0"
  Then release "v1.2.0" is live
```

```ts
When('I accept the held release {string}', async function (tag: string) {
  await this.page.getByTestId(`releases-row-${slug(tag)}-accept`).click();
});
Then('release {string} is live', async function (tag: string) {
  await expect(this.page.getByTestId(`releases-row-${slug(tag)}`)).toHaveAttribute('data-live', 'true');
});
```

## Accessibility alongside test ids

Test ids are for tests; roles and labels are for people. Give both.

- Use the native element for the job (`button`, `a href`, `label for`, `input type`) before an ARIA role.
- Every control has an accessible name: visible label, `aria-label` for an icon-only button, `alt` for a meaningful
  image (empty `alt` for decoration).
- Dialogs have `role="dialog"`, a label, focus moved in and returned on close, and close on Escape.
- Everything works by keyboard, with a visible focus ring. Colour is never the only signal; contrast meets WCAG AA.
- Announce async results (loading finished, an error) through a live region where the change is not otherwise obvious.

## Review

When reviewing a UI change, flag (see [Review](review.md)):

- a component importing a component from its own or a higher level, or from the data layer;
- business rules in an atom or molecule;
- a state the component has with no story, or a story that reaches the network or real time;
- an interactive element or assertion target without a `data-testid`, or one named by text, index or appearance;
- a test that finds an element by text, class, XPath or position;
- a control without an accessible name, or a dialog without focus handling.
