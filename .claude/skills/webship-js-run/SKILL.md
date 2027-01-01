---
name: webship-js-run
description: Run a webship-js suite, a tag expression, one feature or one scenario, build the HTML or PDF report, and explain the failures with their screenshots and failure pages. Use when asked to run the tests, run smoke or critical tests, rerun a failed scenario, generate the test report, or say what failed and why.
license: MIT
argument-hint: "[tags or feature path]"
---

# Run the suite and read the results

## Run

With the plugin's MCP server, use `webshipjs_run_tests`:

- the whole suite: no arguments;
- a tier: `tags` such as `"@smoke"` or `"@critical and not @wip"`;
- one feature or scenario: `feature` such as `tests/features/login.feature:12`;
- by name: `name` (a regular expression).

Without it, the same from the project folder:

```bash
npx cucumber-js --tags "@smoke"
npx cucumber-js tests/features/login.feature:12
HEADLESS=false SLOW_MO=800 npx cucumber-js --name "Login"    # watch it
BROWSER=firefox npm test
```

## Report

webship-js builds `tests/reports/cucumber_report.html` when a run ends. `webshipjs_generate_report` (or `npx generate-reports --format all`) rebuilds it and adds a PDF.

## Explain the failures

For each failed scenario, report:

1. the feature and line, the step that failed and its error;
2. the failure screenshot and failure page (`tests/screenshots/failed_*.png` and `.html`): open the HTML to see what the page really showed;
3. the kind of failure: product bug, test bug, undefined step, environment, or flaky (the **automated-functional-testing** skill, `references/debugging-and-triage.md`);
4. the fix, or the bug to file (Recipes 204-210 and 249 in the **automated-functional-testing-recipes** skill).

Summarise as: the command, passed or failed, the counts, then one block per failure. Never call a run green when it was stopped or timed out.
