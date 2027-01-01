# Cucumber.js and Playwright, for webship-js users

Only what a webship-js project needs. Start with the webship-js docs (the **webship-js-docs** skill: `docs-global-settings.md`, `docs-01-getting-started.md`, `docs-16-ci-cd.md`); go to the official docs for anything deeper:

- Cucumber.js: https://github.com/cucumber/cucumber-js/tree/main/docs (configuration, profiles, tags, hooks, world, parallel, retry, formatters)
- Playwright: https://playwright.dev/docs/intro (locators, auto-waiting, assertions, browser contexts, trace viewer)

## Contents

- cucumber.js in a webship-js project
- Profiles and the command line
- Hooks and the World
- Playwright under the steps
- Traces and videos

## cucumber.js in a webship-js project

`npx init-webship-js` writes it. The parts you change:

- `require`: webship-js steps first (`node_modules/webship-js/tests/step-definitions/**/*.js`), then any step pack, then `tests/step-definitions/**/*.js`.
- `paths`: `tests/features/**/*.feature`; `FEATURES=a.feature,b.feature` or a path on the command line runs a subset.
- `format`: the pretty formatter and `json:tests/reports/cucumber_report.json` (the HTML report is built from it).
- `worldParameters`: `launchUrl` (`LAUNCH_URL` wins), `minWaitTime`, `timeouts` (`lookup`, `step`, `page`), `users`, `selectors` (css, xpath, files, breakpoints), `screenshot` (dir, onFailed, failedPrefix...).
- `timeout`: webship-js sets its own step timeout; raise it with `WEBSHIP_STEP_TIMEOUT`.

Change them with the `webshipjs_update_config` tool or by hand; keep secrets in environment variables.

## Profiles and the command line

- More profiles next to `default` in cucumber.js (a `ci` profile with `SLOW_MO=0`, a `smoke` profile with `tags`), run with `--profile ci`.
- `--tags "@smoke and not @wip"`, `--name "Login"`, `file.feature:12`, `--dry-run`, `--parallel 4`, `--retry 1 --retry-tag-filter @flaky`.
- Environment: `BROWSER`, `HEADLESS=false`, `SLOW_MO`, `LAUNCH_URL`, `WEBSHIP_*` settings.

## Hooks and the World

- webship-js registers the hooks that open a fresh browser context per scenario, settle the page, capture failures and record JavaScript errors. Your hooks run after its hooks, in the order they are registered (Recipes 171-177).
- Tagged hooks for setup a group needs: `Before({ tags: '@admin' }, ...)` (Recipe 175). Cucumber.js has no `order` option for hooks.
- The World is webship-js's `PlaywrightWorld`: `this.page`, `this.context`, `this.launchUrl`, `this.parameters`. Extend it, never replace it (Recipes 159-161).

## Playwright under the steps

- Locators are lazy and re-resolve on every use; webship-js steps find elements by role, label, placeholder and name, like Playwright's `getByRole` and `getByLabel`.
- Auto-waiting: Playwright waits for an element to be visible, stable, enabled and receiving events before it acts; web-first assertions retry until they pass or time out. That is why a feature needs no waits.
- Browser contexts: each scenario gets a new context (clean cookies and storage); the auth state steps save and restore a context's storage.
- In a custom step use `this.page` locators and the webship-js helpers, not raw `page.goto` or `waitForTimeout` (see [steps-and-packs.md](steps-and-packs.md)).

## Traces and videos

- webship-js video steps record a scenario (Recipes 210, 394-396, 511-525).
- A Playwright trace (`context.tracing.start` in a tagged hook, opened with `npx playwright show-trace`) shows every action, DOM snapshot and request; see the Playwright trace viewer docs.
