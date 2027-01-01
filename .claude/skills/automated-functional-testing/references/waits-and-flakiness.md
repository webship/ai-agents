# Waits and flaky tests

webship-js is built on one idea: react to the page, not to the clock. A scenario that needs a sleep is a scenario that does not yet say what it is waiting for.

## How webship-js waits for you

- **After an action** (`I press`, `I click`, `I fill in`, `I select`, `I check`, `I follow`...), webship-js settles the page: no request in flight, no timer due, the DOM quiet. You add nothing after it.
- **An assertion is its own wait.** `Then I should see "Saved"` waits for the text; the web-first steps wait for a state: `Then "#dashboard" should be visible`, `Then "#loading-spinner" should not be visible`, `Then ".product-card" should have a count of 12`, `Then "h1" should contain text "Welcome"`, `Then "#email" should have value "alice@example.com"` (Recipes 343-354).
- **Text that arrives late, on its own schedule:** `Then eventually I should see "Report ready" within 30 seconds` bounds the wait in the scenario itself.
- **Explicit event waits** when the behaviour is the event: `When I wait for "#results" to appear`, `When I wait for "#loading-spinner" to disappear`, `When I wait for the text "Dashboard" to appear`, `When I wait until the URL contains "/dashboard"`, `When I wait for the modal to appear`.
- **Wait lengths come from configuration:** `worldParameters.timeouts` (`lookup`, `step`, `page`) in cucumber.js, or `WEBSHIP_WAIT_LOOKUP`, `WEBSHIP_WAIT_STEP`, `WEBSHIP_WAIT_PAGE`. The step timeout is `WEBSHIP_STEP_TIMEOUT` (45 s); every wait stays under it so the friendly message reaches you.

`When I wait for 1 second` and `When I wait for AJAX to finish` still exist for older suites. Treat them as a smell: replace each with the event or state it stands for (Recipes 67, 69, 199, 217).

## Diagnosing a flaky scenario

Work through the usual causes in this order (Recipes 192-198):

1. **Timing** (Recipe 192): the check ran before the page was ready. Replace any fixed wait with a web-first assertion on the thing you need; check the failure page's HTML to see what was there.
2. **Race conditions** (Recipes 70, 193): two things update the same region; wait for the final state, not the first change.
3. **Shared state** (Recipe 194): a scenario depends on data or a login another scenario made. Make it set up its own state (auth state steps, API setup, a seed).
4. **External services** (Recipe 195): block or mock them: `Given the URL "**/analytics.js" is blocked`, `Given the URL "**/api/users" returns the JSON:` (Recipes 375-384).
5. **Fixture data** (Recipe 196): data another run changed. Create what the scenario needs, or restore it; run the suite twice and compare.
6. **Brittle assertions** (Recipe 197): exact text that changes with a date or a count. Use `I should see text matching "..."` or narrow to the element.
7. **Markup coupling** (Recipe 198): a selector tied to the theme. Use the role, label or a named selector.
8. **Time itself:** freeze the clock instead of waiting for it: `Given the system time is "2026-05-08T10:00:00Z"`, `When I advance the clock by 5 minutes` (Recipes 365-374).

## Quarantine, not retry

- A scenario that stays flaky after the fix goes to `@flaky` and its own lane and report, with an issue linked; it never blocks the gate silently and never hides behind a retry loop (Recipes 652, 664).
- Retrying a whole run to get green hides a bug. Cucumber's `--retry` is acceptable only for the quarantined lane, and the report must show the retries.

## In custom steps

The same rules, enforced: no `waitForTimeout`, no sleeps, no literal timeouts, no hand-made poll loops. See [steps-and-packs.md](steps-and-packs.md).
