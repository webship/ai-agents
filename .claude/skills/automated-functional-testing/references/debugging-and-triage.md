# Debugging a red run and triage

## Contents

- Read the failure first
- Triage: which kind of failure
- Tools for a closer look
- Fix, then prove it
- Reporting a real bug

## Read the failure first

A webship-js failure is written for a tester: what was looked for, what was found, the page address and a hint (Recipe 434). With this plugin, `webshipjs_run_tests` returns for every failed scenario:

- the feature file and line, the failed step and its line, the error message;
- the **failure screenshot** (`tests/screenshots/failed_*.png`) and the **failure page** (`failed_*.html`, the page's HTML at the moment of failure);
- the JSON and HTML reports.

Open the failure page before touching the feature: it shows whether the text was there in other words, the element was hidden, a dialog covered the page, or the site showed an error (Recipes 204, 249).

## Triage: which kind of failure

Sort every red scenario into one of five before fixing anything (Recipes 656, 730):

| Kind | Signs | Action |
| --- | --- | --- |
| **Product bug** | The page shows an error, a wrong value, a missing feature; reproducible by hand | Keep the scenario red, file the bug with the failure page and steps (Recipe 654) |
| **Test bug** | The phrase, value or selector is wrong; the page is right | Fix the feature; confirm the phrase with `webshipjs_list_steps` |
| **Undefined or ambiguous step** | `Undefined` / `Ambiguous` in the output | Use the exact phrase from the step reference; `--dry-run` to check (Recipe 205) |
| **Environment** | Connection refused, unknown host, certificate, a service down, login refused for everyone | Fix `LAUNCH_URL`, the site or the credentials, not the test |
| **Flaky** | Passes on a rerun, fails in CI only, depends on order | Follow [waits-and-flakiness.md](waits-and-flakiness.md); quarantine with `@flaky` if not fixed today (Recipe 652) |

Rerun one scenario, not the suite: the `feature` input (`tests/features/cart.feature:12`) or `name` of `webshipjs_run_tests`.

## Tools for a closer look

- `npx cucumber-js --dry-run`: step matching without a browser (Recipe 205).
- `HEADLESS=false` (and `SLOW_MO=800`) to watch it run (Recipes 138, 206, 661).
- `Then I save screenshot` mid-scenario, `Then print JavaScript errors`, network recording: `Given I start recording network requests` then `Then a request to "**/api/users" should have been made` (Recipes 207-209, 380).
- Video of the run (Recipe 210) and Playwright traces (see [cucumber-and-playwright.md](cucumber-and-playwright.md)).
- `Then there should be no JavaScript errors` to catch the page error behind a failed click (Recipes 429, 441).

## Fix, then prove it

- Change one thing at a time and rerun only that scenario.
- A fix that adds a wait is not a fix: find the state the step should wait for (Recipe 199).
- When the UI changed on purpose, update the steps in one place: the named selector or the custom step, not twenty features (Recipes 211, 212).
- Run the whole tier again before calling it green; a suite is green when it is green twice.

## Reporting a real bug

One scenario per bug (Recipe 654): the feature lines that reproduce it, the failure page and screenshot, the environment (URL, browser, webship-js version). The scenario stays in the suite and turns green with the fix (Recipe 673).
