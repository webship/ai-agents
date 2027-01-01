---
name: webship-js-audit
description: Review webship-js feature files and custom step definitions against the patterns and anti-patterns of automated functional testing - undefined or invented phrases, fixed waits, CSS in steps, coupled scenarios, God steps, missing tags, literal timeouts, waitForTimeout, DOM setters and retry loops in steps. Use when asked to review, audit or lint Gherkin features or step definitions, or before merging test changes.
license: MIT
argument-hint: "[path or glob]"
---

# Audit features and steps

Read the files (default `tests/features/**/*.feature` and `tests/step-definitions/**/*.js`), then report findings by severity. Do not change files unless asked.

## Features

| Check | Severity | Why (recipe) |
| --- | --- | --- |
| A step line matches no real phrase (`npx cucumber-js --dry-run`, or compare with `webshipjs_list_steps`) | error | undefined steps never run (205) |
| `I wait for N seconds` / `for AJAX to finish` where a state or text could be awaited | error | fixed waits are slow and flaky (199) |
| CSS, XPath or ids in steps a reader sees | warning | couples the test to markup (198, 243) |
| A scenario that needs an earlier one (login, data) | error | coupled scenarios (242) |
| More than one behaviour in a scenario | warning | one failure, one cause (239, 656) |
| Imperative click-by-click steps for a business rule | warning | declarative reads better (19) |
| A long Background | info | (5) |
| No tags, or `@wip`/`@flaky` without an issue | info | tiers and quarantine (180, 652) |
| Secrets or real passwords in a feature | error | accounts belong in `worldParameters.users` |

## Custom steps

Apply the **automated-functional-testing** skill's `references/steps-and-packs.md` and run its reviewer grep. Errors: a literal timeout, `waitForTimeout` or a sleep, a DOM value setter in `page.evaluate`, a retry loop around a fill or click, a hand-made poll loop, `page.goto` without `gotoUrl`, `isVisible({ timeout })` as a wait, a raw Playwright error reaching the tester. Warnings: a phrase without the `(I |we )*` group, camelCase or a platform name in a phrase, a second definition for "not", fewer than five JSDoc examples, a custom step that duplicates a built-in (676, 691).

## Output

```
## Audit: <n> files, <e> errors, <w> warnings
### Errors
- file:line - finding - fix (Recipe N)
### Warnings
...
### Top three to fix first
```
When nothing is found, say so and name what was checked.
