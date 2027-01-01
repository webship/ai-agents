---
name: automated-functional-testing
description: Expert guidance for automated functional and acceptance testing with Cucumber.js and Playwright through webship-js. Covers BDD and Gherkin craft, feature and scenario design, step design, smart waits and flaky tests, selectors, test data, CI and reports, parallel runs, accessibility, visual, API and network checks, debugging red runs and triage, and release gates. Use when writing or reviewing .feature files or custom steps, planning a test suite, fixing a flaky or failing run, or deciding whether a build can be released.
license: MIT
---

# Automated functional testing with webship-js

The expert playbook for testing web applications with **webship-js** (Cucumber.js + Playwright). It is grounded in the book *Automated Functional Testing Recipes* (cited as "Recipe N") and, for release gates, *The Art of Releasing*. Read only the reference file a task needs.

## Route the task first

| The task | Read first | Then |
| --- | --- | --- |
| Write a feature for a page or flow | [gherkin-and-scenarios.md](references/gherkin-and-scenarios.md) | the **webship-js-docs** skill for the exact step phrases, the **webship-js-step-packs** skill when the site runs a known platform, the Recipes chapter for the topic |
| Write a custom step or a step pack | the **webship-js-custom-step** skill, [steps-and-packs.md](references/steps-and-packs.md) | **webship-js-docs** `docs-17-helpers-for-step-packs.md` |
| A flaky or slow scenario, a wait | [waits-and-flakiness.md](references/waits-and-flakiness.md) | Recipes 67-73, 192-199 |
| Which selector, named selectors, test data, logins | [selectors-and-data.md](references/selectors-and-data.md) | Recipes 310-320, 186-191 |
| A red run: why did it fail | the **webship-js-debug** skill, [debugging-and-triage.md](references/debugging-and-triage.md) | the `webshipjs_run_tests` failure pages, Recipes 204-210 |
| CI, reports, tags, tiers, parallel and sharded runs | [ci-reports-parallel.md](references/ci-reports-parallel.md) | Recipes 178-185, 219-224 |
| Accessibility, visual, API, network, JavaScript errors | [a11y-visual-api.md](references/a11y-visual-api.md) | Recipes 116-133, 148-158, 375-386, 429-450 |
| cucumber.js, profiles, hooks, the World, Playwright locators, traces | [cucumber-and-playwright.md](references/cucumber-and-playwright.md) | the official docs it links to |
| Can this build be released | [release-gates.md](references/release-gates.md) | the **the-art-of-releasing** skill |
| What the book says about a topic | the **automated-functional-testing-recipes** skill | its `references/book-notes.md` for known fixes |

## The ten rules

1. **Use the built-in steps first.** webship-js ships over 400 steps. Look the phrase up before writing a custom step (webship-js-docs skill, or the `webshipjs_list_steps` tool). Never guess a phrase: a step that does not match is `undefined`. (Recipes 676, 691)
2. **Write what the user does and sees, not how the page is built.** Declarative steps in the domain's words; no CSS, XPath or ids in a feature unless a named selector hides them. (Recipes 19, 203, 243)
3. **One scenario, one behaviour.** A scenario that tests two things fails for two reasons. (Recipes 239, 656)
4. **DAMP over DRY in features.** Repeat a line when it keeps the scenario readable on its own; extract a step only when three scenarios need it. (Recipes 191, 238, 689)
5. **No God steps, no coupled scenarios.** A step does one thing; every scenario runs in a fresh browser context and passes alone and in any order. (Recipes 194, 241, 242)
6. **Never wait on the clock.** No `waitForTimeout`, no sleeps, no literal timeouts. Steps auto-wait; assertions are web-first; a wait length comes from configuration. (Recipes 199, 343-354, 695)
7. **Find things the way a person does.** Role and accessible name, then label, then placeholder, then name, then a test id; varying markup goes in a named selector. (Recipes 281, 310-320)
8. **A failure must explain itself.** It names what was looked for, what was found, the page, and a hint, with a screenshot and the page's HTML saved. (Recipes 173, 434-435)
9. **Tag by purpose and run in tiers.** `@smoke` on every commit, the full suite before a release, quarantined flakes in their own lane. (Recipes 14-16, 180-181, 652)
10. **Green twice before it counts.** A suite that passes only on the first run leaks state; a build ships only when its gates are green. (Recipes 196, 224; The Art of Releasing, Chapter 7)

## Tools this plugin adds

When the plugin's MCP server is connected, prefer its tools to hand-made commands:

- `webshipjs_list_steps` (with `category` or `search`) before writing any step line.
- `webshipjs_create_feature`, then `webshipjs_run_tests` with `tags` or `feature` to run only what changed.
- On a failure, read the `failures[]` it returns: the step, the error, the screenshot and the failure page (the page's HTML at the moment of failure). Open the HTML before changing a selector.

## Output standard

A feature you write: a `Feature:` line with a user story, tags, one behaviour per scenario, real webship-js phrases only, no waits, no CSS in steps. Name files `page--test-category.feature`. A custom step you write: the rules in [steps-and-packs.md](references/steps-and-packs.md). When you cite the book, cite the recipe number.
