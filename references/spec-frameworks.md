# Spec frameworks

Use the runner for the capability's surface ([Executable specs](specs.md#the-prescribed-runner)). Do not pick another
without changing this skill first.

| the capability's surface | runner | step code |
|---|---|---|
| an HTTP API, whatever it is written in | [Karate](https://github.com/karatelabs/karate) | none: Karate's own steps |
| a web UI | Karate v2 UI (the same jar and launcher as the API) | none: Karate's own browser steps |
| a Rust crate, library or binary | [cucumber-rs](https://github.com/cucumber-rs/cucumber) | Rust, `tests/spec.rs` |
| a TypeScript or JavaScript package, CLI or app | [cucumber-js](https://github.com/cucumber/cucumber-js) (`@cucumber/cucumber`) | TypeScript, `features/step_definitions/` |
| a Python package or CLI | [behave](https://github.com/behave/behave) | Python, `features/steps/` |

Choose by the surface, not by what the capability is built in. A service written in Rust whose users call it over HTTP
is specified in Karate, and so is the web console it serves. Its crate's library API, if that is published too, has its own capability root and gets
cucumber-rs.

Each setup below was run with the versions named (the web UI one on 2026-12-06): a scenario passing, a wrong expectation
failing, an undefined step failing (exit 1) and, for Karate, a missing `SPEC_URL` failing before any request. The snippets show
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

## Karate v2 UI: web UIs

Karate 2.1.4, the same `karate-2.1.4.jar` as the HTTP APIs above: one runner, one pinned jar, one launcher for a
capability's API and its UI. Karate's browser steps drive Chrome directly over the Chrome DevTools Protocol (its own
WebSocket client; no Selenium, no Playwright, no driver binary), so a UI spec has no step code and no browser package in
the project. It needs a Chrome or Chromium on the machine, headless by configuration. Run with NeoCloud's console
(a Svelte app served by a Rust node) on 2026-12-06: scenarios passing, a wrong expectation failing, a missing test id
failing.

```
features/karate-config.js    where the app is, headless Chrome, and the `t()` locator helper
features/run.sh              the one launcher: build, start, run Karate, stop
features/support/*.feature   @ignore'd helpers other features `call` (seed data through the app's API)
<ui>/features/*.feature      the spec
```

```js
// features/karate-config.js
function fn() {
  var url = java.lang.System.getenv('SPEC_URL');
  if (!url) karate.fail('SPEC_URL is not set: run the spec with <the one command>');
  karate.configure('driver', { type: 'chrome', headless: !java.lang.System.getenv('KARATE_HEADED'), timeout: 20000 });
  return {
    baseUrl: url,
    // the only way a feature finds an element: its data-testid
    t: function (id) { return '[data-testid="' + id + '"]'; }
  };
}
```

```gherkin
@story-012
Feature: Hold and accept a release
  Story: [012 Hold and accept a release](../requirements/stories/012-hold-and-accept-a-release.md)

  @ac-1
  Scenario: A person accepts a held release
    * call read('support/hold-release.feature') { project: 'notes', tag: 'v1.2.0' }
    Given driver baseUrl + '/#/projects/notes'
    When click(t('releases-row-v1-2-0-accept'))
    Then waitForText(t('releases-row-v1-2-0-state'), 'live')
    And match attribute(t('releases-row-v1-2-0'), 'data-live') == 'true'
```

```sh
SPEC_URL=http://localhost:4173 java -jar karate-2.1.4.jar run -g features -f cucumber:json,junit:xml,html -o target/karate-reports features ui/features
```

- **One launcher.** `run.sh` builds or takes the artifact, starts the nodes under test on free ports in a temp dir, runs
  Karate once over the API and UI folders, and stops the nodes on exit (a trap; never `exec` Karate, that skips it).
  Karate's `-g` points at the one `karate-config.js`; give feature paths from the repo root. Download the jar once into a
  cache directory and verify its SHA-256 pinned in `run.sh`; key CI's cache on `run.sh`.
- **Locators are `[data-testid="id"]` only**, through one `t(id)` helper in `karate-config.js`: `click(t('save'))`,
  `waitForText(t('status'), 'ready')`, `text(t('row-0-body'))`, `attribute(t('row'), 'data-live')`. Never `#id`, a class,
  XPath or Karate's wildcard `{button}Save` locators (they find by text). Text is only ever asserted.
- **Waits.** Every element step waits for the element to exist (3 tries, 500 ms; `configure driver = { retryCount,
  retryInterval }`), but not for its text or state: follow an action with `waitForText(locator, text)` or
  `waitUntil("js")` before reading it with `text()`, and wait for a page with `waitFor(t('page'))`. No fixed sleeps.
- **Strictness.** A `match` that fails, an element that never appears (`element not found after 3 retries: [data-testid=...]`
  with the page URL) or a step Karate cannot parse fails the scenario and the run exits 1; there is no undefined-step
  state to guard against. Check by editing one expectation and one test id once, and see both fail.
- **Chrome.** Karate looks in `KARATE_CHROME_EXECUTABLE`, then the platform default (`/usr/bin/google-chrome` on Linux,
  the Applications folder on macOS). The GitHub-hosted `ubuntu-24.04` image has Google Chrome, so CI downloads no
  browser; add `KARATE_CHROME_ARGS="--no-sandbox --disable-gpu --disable-dev-shm-usage"` there (24.04 restricts the user
  namespaces Chrome's sandbox needs) and set up Java 21 with `actions/setup-java` (Temurin). `KARATE_HEADED=1`
  (read by `karate-config.js`) shows the browser when debugging. The build must carry the UI (a console built by the
  artifact's build), so CI builds once and runs the API and UI features against that.
- **Scenarios stay independent.** Each deploys its own data through the app's API with a unique name
  (`'try' + java.lang.System.nanoTime()`) and never reads another scenario's leftovers. Share setup through `@ignore`'d
  features called with `call read('support/x.feature') { ... }` (a call without a result variable shares the driver).
- **No `Rule:`.** Karate v2's parser rejects it, so tag each scenario (`@ac-4`) instead and repeat or `call` the setup.
- **The Gherkin is code here.** The scenario title is the user's words; the steps are Karate's, and test ids appear in
  them. Keep steps short, move repeated sequences into a called helper, and keep the story link and the `@ac` tags
  in the feature so traceability tooling still reads it.
- **Viewport.** The default window suits a desktop layout; set `driver.dimensions` in a step only for a layout that
  needs another.
