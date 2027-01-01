---
name: webship-js-debug
description: Use whenever a webship-js or Cucumber.js test fails or is flaky - a failed step, an error such as a text not found on the page, a failure page or screenshot, a red CI run. Reads the failure page HTML first, decides whether it is a product bug, a test bug, an undefined step, an environment problem or a flaky test, fixes test-side causes without adding waits, writes up product bugs, and cites the debugging recipes.
license: MIT
argument-hint: "[feature:line or the error]"
---

# Debug a red or flaky scenario

Follow the **automated-functional-testing** skill, `references/debugging-and-triage.md` (and `references/waits-and-flakiness.md` for timing). The book: Recipes 192-203 (when tests go bad) and 204-210 (debugging techniques), in the **automated-functional-testing-recipes** skill.

## Method

1. **Read the failure page first.** Open the `failed_*.html` the run saved (and the `.png`). Compare what the step looked for with what the page held: other words, a hidden element, a dialog on top, an error page.
2. **Rerun only that scenario**: `webshipjs_run_tests` with `feature` set to `file:line`, or `npx cucumber-js tests/features/x.feature:18`. Does it fail again?
3. **Classify** it:
   - **product bug**: the page is wrong and a person would see it too (Recipe 654: one scenario per bug);
   - **test bug**: the phrase, value or selector is wrong, the page is right;
   - **undefined or ambiguous step**: `--dry-run` shows it (Recipe 205);
   - **environment**: connection refused, unknown host, certificate, service down, login refused for every user;
   - **flaky**: passes on a rerun, depends on order or time (Recipes 192-199).
4. **Act**: fix a test bug in the feature or the named selector; replace a fixed wait with the state to await (Recipe 199); give a scenario with shared state its own setup (Recipe 194); report an environment problem and stop; leave a product bug red and write it up (title, the Gherkin steps, expected, actual, the failure page and screenshot paths, the environment); quarantine what stays flaky with `@flaky` and an issue (Recipe 652).
5. **Prove**: the scenario green twice, then its tier. Never weaken an assertion to make it pass.

Report one block per failure: scenario, kind, evidence, action, result, and the recipe that applied.

End with `Recipes: <numbers>` (for example 192, 199, 204, 654).
