---
name: webship-js-create
description: Write webship-js BDD feature files (Gherkin) for a page or user flow, using only real webship-js and step-pack phrases, one behaviour per scenario, no waits and no CSS in steps, then run them until they pass. Use when asked to write tests or scenarios for a page, form, login, checkout or other flow, or to turn acceptance criteria into features.
license: MIT
argument-hint: "[page path or flow]"
---

# Write features for a page or flow

## 1. Understand what to test

- Open the page (a web fetch, or the browser tools you have) and list what a user does there and what they see when it worked or failed: the happy path, the required fields, the errors, the roles.
- Turn that list into behaviours. Each behaviour becomes one scenario (**automated-functional-testing** skill, `references/gherkin-and-scenarios.md`).

## 2. Find the phrases

- For each action and check, find the real phrase: the **webship-js-docs** skill (`references/steps-<file>.md`) or `webshipjs_list_steps` with `search` ("fill in", "should see", "modal").
- For a platform (Drupal, WordPress, ...), the **webship-js-step-packs** skill: its login and content steps.
- No phrase fits? Prefer composing built-in steps. Write a custom step only if the same five lines would repeat across scenarios (`references/steps-and-packs.md` in the core skill).

## 3. Write the feature

- File: `tests/features/<page>--<category>.feature` (`webshipjs_create_feature` writes it).
- A `Feature:` with a user story (As a / I want / So that), purpose tags (`@smoke`, `@critical`, `@a11y`...) and viewport tags (`@desktop`, `@mobile`) where they matter.
- Each scenario: `Given` the starting page or state, `When` the user's actions, `Then` what they see. No `I wait for N seconds`; no CSS in steps; no scenario depends on another.
- For many inputs of one rule, a `Scenario Outline` with `Examples` (the validation messages of a form).
- The matching recipes: forms 45-66, logins 21-27 and 103-115, modals 74-85, tables 89-102, navigation 31-44 (the **automated-functional-testing-recipes** skill).

## 4. Run it until it is right

1. `npx cucumber-js --dry-run` (no undefined or ambiguous steps), or `webshipjs_run_tests` with `feature`.
2. On a failure, read the failure page and screenshot the run lists, then triage: test bug or product bug (`references/debugging-and-triage.md`). Fix the feature only when the test is wrong.
3. Finish with the scenario green twice in a row, and report: the files written, the scenarios, the result, and any product bugs found.

## Output

The feature in a ```gherkin block, then one line: `Recipes followed: <numbers>` (for example 45, 59-62, 239).
