---
name: webship-js-custom-step
description: Write a webship-js custom step definition (Given, When or Then in tests/step-definitions/custom.js) the webship-js way - a regular expression phrase with the (?:I |we )* group, the webship-js helpers instead of raw Playwright waits, waits from configuration, a friendly failure, and five JSDoc examples. Use when asked to write, fix or review a custom step or step definition code for webship-js or Cucumber.js with Playwright.
license: MIT
argument-hint: "[the step phrase]"
---

# Write a custom step

First check that no built-in or pack step does it (the **webship-js-steps** skill, or `webshipjs_list_steps` with `search`). Then follow the standard in the **automated-functional-testing** skill, `references/steps-and-packs.md`, and the helpers in the **webship-js-docs** skill, `references/docs-17-helpers-for-step-packs.md`.

## Template

```javascript
const { Then } = require('@cucumber/cucumber');
const { failure, waitBudget } = require('webship-js/tests/step-definitions/webship');

/**
 * Assert the number the cart badge shows. The badge is found by its
 * accessible name, as a person reads it, and the check waits web-first.
 *
 * Example #1: Then the cart badge should show 3
 * Example #2: Then we should see the cart badge show 1
 * Example #3: And the cart badge should show 0
 * Example #4: Then the cart badge should not show 2
 * Example #5: And I should see the cart badge show 12
 */
Then(/^(?:I |we )*(?:should see )?the cart badge (?:should )?(not )?show (\d+)$/, async function (not, count) {
  const badge = this.page.getByLabel('Cart items');
  const withCount = badge.filter({ hasText: new RegExp(`^\\s*${count}\\s*$`) });
  try {
    await withCount.waitFor({ state: not ? 'detached' : 'visible', timeout: waitBudget(this, 'step') });
  } catch (e) {
    const found = (await badge.allTextContents()).join(', ') || 'no cart badge';
    throw failure(this.page, `The cart badge does${not ? '' : ' not'} show ${count}.`, {
      found,
      hint: 'Check the badge after the action that changes it: When I press "Add to cart"',
    });
  }
});
```

To change a step you added before, call `webshipjs_create_custom_step` with `mode: "replace"`, `match` (a phrase the step handles) and the new `step_code`; `mode: "remove"` deletes it. Never append a second copy of a step.

Check the exports and their signatures in the installed webship-js (`docs-17-helpers-for-step-packs.md`) before you use them.

## Rules

- Phrase: a regular expression that starts with `(?:I |we )*`, plain English, no camelCase, no product name, both polarities with `( not)*`.
- Find by role and name, label, placeholder or name; a test id or a named selector only when nothing a person reads is there.
- Let webship-js settle the page after an action verb, or call `await this.smartSettle()`; navigate with `gotoUrl`; fill with `fillField`/`fillLocator`; check with `setChecked`; take the visible copy with `oneVisible`.
- Wait lengths from configuration (`waitBudget(this, 'lookup' | 'step' | 'page')`), never a literal.
- Never `waitForTimeout`, sleeps, literal timeouts, DOM value setters in `page.evaluate`, retry loops around a fill or click, or hand-made poll loops.
- Fail with `failure(page, message, { found, hint })`: what was looked for, what was found, a hint step.
- A JSDoc block with a description and at least five `Example #n:` lines that match.
- Prove it: `npx cucumber-js --dry-run`, one passing scenario and one that must fail with a clear message.

Recipes: 162-170 (custom steps), 676-700 (when a custom step wins, and the anti-patterns), in the **automated-functional-testing-recipes** skill.
