# Spec frameworks

Use the runner for the capability's surface ([Executable specs](specs.md#the-prescribed-runner)). Do not pick another
without changing this skill first.

| the capability's surface | runner | step code |
|---|---|---|
| an HTTP API, whatever it is written in | [Karate](https://github.com/karatelabs/karate) | none: Karate's own steps |
| a Rust crate, library or binary | [cucumber-rs](https://github.com/cucumber-rs/cucumber) | Rust, `tests/spec.rs` |
| a TypeScript or JavaScript package, CLI or app | [cucumber-js](https://github.com/cucumber/cucumber-js) (`@cucumber/cucumber`) | TypeScript, `features/step_definitions/` |
| a web UI | cucumber-js driving [Playwright](https://playwright.dev) | TypeScript, `features/step_definitions/` |
| a Python package or CLI | [behave](https://github.com/behave/behave) | Python, `features/steps/` |

Choose by the surface, not by what the capability is built in. A service written in Rust whose users call it over HTTP
is specified in Karate. Its crate's library API, if that is published too, has its own capability root and gets
cucumber-rs.

Each setup below, except the web UI one, was run on 2026-12-05 with the versions named: a scenario passing, a wrong expectation failing, an
undefined step failing (exit 1) and, for Karate, a missing `SPEC_URL` failing before any request. The snippets show
the shape; helpers such as `run_cli` are the project's own.

## Karate: HTTP APIs

Karate 2.1.4, the `karate-2.1.4.jar` from the
[karatelabs/karate releases](https://github.com/karatelabs/karate/releases), on Java 21. Karate's steps
(`url`, `path`, `method`, `status`, `match`) are the HTTP surface itself, so a Karate spec has no step code to keep
honest: the `.feature` files are the whole spec, and the service is always a black box.

```
features/karate-config.js   reads the URL under test
features/*.feature          the spec
```

```js
// features/karate-config.js
function fn() {
  var url = java.lang.System.getenv('SPEC_URL');
  if (!url) karate.fail('SPEC_URL is not set: run the spec with <the one command>');
  return { baseUrl: url };
}
```

```gherkin
Feature: Read a user
  As an API client
  I want to read a user by name
  So that I can show their profile

  Background:
    * url baseUrl

  Scenario: A user comes back with their tags
    Given path 'users', 'ada'
    When method get
    Then status 200
    And match response == { name: 'ada', tags: ['a', 'b'] }
```

```sh
SPEC_URL=http://localhost:8080 java -jar karate-2.1.4.jar run -g features features
```

- Reports go to `target/karate-reports/` (HTML by default; `-f cucumber:json,junit:xml` for CI). Add `target/` to
  `.gitignore`.
- `match ==` checks the whole body, so a field the API grows fails the spec until a scenario says so. Use
  `match contains` only where the promise really is "at least these fields".
- **`@ignore` silently drops a scenario** and the run still passes. Use it only on a reusable feature that other
  scenarios `call read(...)`, never to stop a scenario running.
- Point the service's own dependencies at stubs through its configuration; `karate mock` can serve them from feature
  files.

## cucumber-rs: Rust

cucumber 0.23 (with `futures` 0.3), as in
[neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json/blob/main/tests/spec.rs).

```toml
# Cargo.toml
[dev-dependencies]
cucumber = "0.23"
futures = "0.3"

[[test]]
name = "spec"
harness = false
```

```rust
// tests/spec.rs
fn main() {
    // Fail at once, before any scenario, when the artifact is not handed in.
    library();
    futures::executor::block_on(
        Spec::cucumber()
            .fail_on_skipped()
            .run_and_exit(concat!(env!("CARGO_MANIFEST_DIR"), "/features")),
    );
}
```

```sh
SPEC_LIBRARY=target/release/libthing.so cargo test --test spec
```

- `fail_on_skipped()` is what makes an undefined step fail: without it cucumber-rs reports the step skipped and passes.
- `filter_run_and_exit` lets a scenario be scheduled by tag (simd_json's `@kit` scenarios run only when the kit hands
  in its bench report); CI must hand it in, so every scenario runs there.
- cucumber-rs matches with regex and cucumber expressions; wordings where one is a prefix of another are ambiguous
  (see [Writing the features](specs.md#writing-the-features)).

## cucumber-js: TypeScript

`@cucumber/cucumber` 12.9 with `tsx` 4 for TypeScript, on Node 25.

```sh
npm i -D @cucumber/cucumber tsx typescript @types/node
```

```js
// cucumber.mjs
export default { import: ["features/step_definitions/**/*.ts"], format: ["progress"] };
```

```ts
// features/step_definitions/greet.steps.ts
import { When, Then } from "@cucumber/cucumber";
import assert from "node:assert/strict";
```

```json
// package.json
"scripts": { "spec": "NODE_OPTIONS='--import tsx' cucumber-js" }
```

```sh
SPEC_BINARY=dist/cli.js npm run spec
```

- Strict is the default: undefined and pending steps fail the run. Never pass `--no-strict`.
- Use cucumber expressions (`"I greet {string}"`) and `node:assert/strict` for checks.
- Keep scenario state on the World (`this` in a `function` step), not in module variables, so scenarios stay
  independent.

## behave: Python

behave 1.3.3, on Python 3.9.

```sh
python3 -m venv .venv && .venv/bin/pip install behave
```

```
features/*.feature
features/steps/*.py         step code (behave requires it here)
features/environment.py     hooks: read the artifact under test in before_all, fail if missing
```

```python
# features/steps/greet.py
from behave import when, then

@when('I greet "{name}"')
def greet(context, name):
    context.out = run_cli("greet", name)

@then('I see "{expected}"')
def see(context, expected):
    assert context.out == expected, context.out
```

```sh
SPEC_BINARY=dist/thing .venv/bin/behave
```

- An undefined step errors the scenario and the run exits 1.
- A `@skip` tag does nothing on its own; only `--tags` filters, so the one command must not pass a filter that drops
  scenarios.
- Keep scenario state on `context`; behave clears what a scenario sets when it ends.

## cucumber-js with Playwright: web UIs

The cucumber-js setup above, with the `playwright` library as the browser driver. This one is a shape, not yet run
the way the others were: run it once on a real app and record the versions here.

```sh
npm i -D @cucumber/cucumber tsx typescript playwright
npx playwright install chromium
```

```ts
// features/step_definitions/world.ts
import { After, Before, setWorldConstructor, World } from "@cucumber/cucumber";
import { chromium, type Browser, type Page } from "playwright";

class UiWorld extends World {
  browser!: Browser;
  page!: Page;
}
setWorldConstructor(UiWorld);

Before(async function (this: UiWorld) {
  const url = process.env.SPEC_URL;
  if (!url) throw new Error("SPEC_URL is not set: run the spec with <the one command>");
  this.browser = await chromium.launch();
  this.page = await this.browser.newPage({ baseURL: url });
});
After(async function (this: UiWorld) {
  await this.browser?.close();
});
```

```ts
// features/step_definitions/releases.steps.ts
import { Then, When } from "@cucumber/cucumber";
import { expect } from "@playwright/test";
import { slug } from "../../src/lib/testid"; // the app's own id helper: one source for the ids

When("I accept the held release {string}", async function (tag: string) {
  await this.page.goto("/projects/notes");
  await this.page.getByTestId(`releases-row-${slug(tag)}-accept`).click();
});

Then("release {string} is live", async function (tag: string) {
  await expect(this.page.getByTestId(`releases-row-${slug(tag)}`)).toHaveAttribute("data-live", "true");
});
```

```sh
SPEC_URL=http://localhost:4173 npm run spec   # the built app, served the way users get it
```

- The Gherkin stays in the user's words (`When I accept the held release "v1.2.0"`); the test ids live only in the steps.
- Select only by `data-testid` and read state from attributes ([UI](ui.md#test-ids)). `expect` from
  `@playwright/test` gives web-first assertions that wait; no fixed sleeps.
- A new browser context per scenario keeps scenarios independent.
