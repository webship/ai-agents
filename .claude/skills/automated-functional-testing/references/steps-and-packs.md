# Custom steps and step packs

When no built-in step fits, write a custom step in `tests/step-definitions/custom.js`, or a reusable step pack (`@webship-js/<name>-steps`). These rules are the webship-js steps standard. They apply to every step a person or an agent writes.

## Contents

- Decide first: built-in or custom
- The phrase
- The body: use the webship-js helpers
- Never
- Failures that explain themselves
- Documenting and testing a step
- Step packs

## Decide first: built-in or custom

- A built-in step wins when it exists: search the **webship-js-docs** skill or `webshipjs_list_steps` (Recipes 676, 691).
- A custom step wins when it names a domain action the built-ins need five lines for, such as "I log in as the editor" (Recipes 169, 677). Compose built-in behaviour inside it; do not re-implement it (Recipes 693, 696).
- Walk back a custom step that grew into business logic, conditionals or hidden state (Recipes 681-685, 690, 692).

## The phrase

- A regular expression that starts with the pronoun group `(I |we )*` (or `(?:I |we )*` to keep capture numbers): `/^(?:I |we )*open the account "([^"]*)"$/`.
- Plain English for what a person sees: `the "Settings" dialog`, `local storage`, never camelCase.
- No platform or product name in the phrase: `I log in as "editor"`, not a brand in front of it. Packs load side by side and must not collide.
- One step covers both polarities with a `( not)*` group; never a second definition for "not".

## The body: use the webship-js helpers

webship-js exports the helpers a step needs (see the **webship-js-docs** skill, `docs-17-helpers-for-step-packs.md`):

| Need | Use |
| --- | --- |
| Open a page | `gotoUrl(page, resolveUrl(this.launchUrl, path))`, never `page.goto` |
| Let the page settle after an action | name the step with an action verb (click, press, fill, select, save, log in...) and webship-js settles it; otherwise `await this.smartSettle()` |
| Fill a field | `fillField(page, field, value, world)` or `fillLocator(page, locator, value, name)` |
| Check or uncheck | `setChecked(locator, wanted)` |
| The visible one of several copies | `oneVisible(locator)` |
| Wait for text to come or go | `pageTextLocator(page, text)` then a web-first `waitFor` |
| A page-side condition no locator can express | `pollPage(page, probe, arg, timeout)` |
| How long to wait | the configured wait: `waitBudget(this, 'lookup' | 'step' | 'page')` or the pack's own `worldParameters.<pack>.wait`; a phrase that gives its own length uses `OWN_LENGTH` and `withinTimeLimit` |
| Fail with a useful message | `failure(page, message, { found, hint })` or `friendly({ message, cause, hint })` |
| Accounts | `resolveUser(this, handle)` from `worldParameters.users` |

Find elements the way a person does: `getByRole(role, { name })`, then `getByLabel`, `getByPlaceholder`, `[name=...]`, then a test id. Markup that varies goes in a named selector the project can override. Scope to the region a person looks at (a dialog, a row). A field that re-renders while it takes focus is typed with `pressSequentially`, then left with Tab, then checked web-first.

When a helper cannot handle a case, the fix belongs in webship-js (an issue and a pull request there), not a local workaround.

## Never

- A literal timeout (`timeout: 15000`, `Date.now() + 5000`), or a multiple of the configured one.
- `page.waitForTimeout(n)`, `setTimeout` sleeps, or "wait a moment" pauses. The one exception is a delay the app itself requires (an anti-spam time limit), read from configuration and named in the phrase.
- A DOM value setter in `page.evaluate` (`el.value = ...`, a synthetic `input` event), or `el.click()` in the page to get past actionability.
- A retry loop around a fill or a click, or a hand-made deadline or poll loop where a web-first wait, `pageTextLocator` or `pollPage` does the job.
- `isVisible({ timeout })` as a wait (Playwright ignores that timeout); `.catch(() => {})` on a wait that matters; a snapshot `count()` right after an action.
- A raw Playwright error or stack reaching the tester.
- Creating or deleting accounts in a suite, or leaving data a second run trips on.

Reviewer grep for a step file:

```bash
grep -nE "timeout: [0-9]|Date\.now\(\) \+ [0-9]|waitForTimeout|setTimeout\(|getOwnPropertyDescriptor|\.value = |el\.click\(\)|isVisible\(\{ timeout|page\.goto\(|\.catch\(\(\) => \{\}\)" tests/step-definitions/*.js
```

## Failures that explain themselves

Every failure says what was looked for, what was found, the page, and a hint in Gherkin: `Open one first: When I open the account "..."`. List what is there (the options of a list, the buttons of a dialog). Catch the Playwright error and rethrow it through `failure()`/`friendly()`; use `isTimeout(e)` to tell "not there" from a real error (Recipes 434, 435).

## Documenting and testing a step

- A JSDoc block above every step: a description and at least five `Example #n:` lines that match the pattern. The docs on webship.co and the step reference are generated from them.
- `npx cucumber-js --dry-run`: no undefined or ambiguous step (Recipe 205).
- For a pack: a must-fail lane (each scenario fails at its last step with a message that carries `Hint:` and `Page:`), two full runs with the data counts compared, CI on Node.js 24 and 26.

## Step packs

- One package `@webship-js/<platform>-steps`, MIT, loaded next to webship-js in `require` of cucumber.js; its settings in one `worldParameters.<pack>` block documented in the README; a selector preset in `tests/selectors/<pack>.json` merged without overriding the project's names.
- Learn the platform's flows from its own end-to-end tests and explore it in a real browser before writing steps.
- The **webship-js-step-packs** skill lists every published pack and its steps: check there before writing a new one.
