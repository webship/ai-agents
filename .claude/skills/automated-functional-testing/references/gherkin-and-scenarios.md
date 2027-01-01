# Gherkin and scenario design

How to write features a stakeholder can read and a machine can run. The recipe numbers point to *Automated Functional Testing Recipes* (the **automated-functional-testing-recipes** skill opens any chapter).

## Contents

- Before you write
- The shape of a feature
- Declarative steps
- One behaviour per scenario
- Background, Outline, tables and doc strings
- Tags
- Naming and layout
- Review checklist

## Before you write

1. Read the page or flow as a user: what do they want, what do they see when it worked, what goes wrong. Three Amigos in short: the business rule, the developer's edge cases, the tester's "what if" (Recipe 244).
2. Look up every step phrase you mean to use: the **webship-js-docs** skill (`references/steps-*.md`), the **webship-js-step-packs** skill for the site's platform, or the `webshipjs_list_steps` tool. Copy the phrase exactly; change only the quoted values.
3. Write the acceptance criteria as scenarios before code when you can: a failing scenario is the specification (Recipes 673, 674).

## The shape of a feature

```gherkin
@contact @desktop
Feature: Contact form
  As a visitor
  I want to send a message to the team
  So that I get an answer without calling

  Scenario: A complete message is sent
    Given I am on "/contact"
    When I fill in "Name" with "Jon Smith"
    And I fill in "Email" with "jon@example.com"
    And I fill in "Message" with "Hello"
    And I press "Send message"
    Then I should see "Thank you"

  Scenario: The email is required
    Given I am on "/contact"
    When I press "Send message"
    Then I should see "Email field is required"
```

Every line above is a real webship-js phrase. There is no wait: `I press` settles the page itself, and `I should see` waits for the text (Recipes 59-62, 199).

## Declarative steps

- Say what happens in the domain's words: `When I fill in "Email" with "jon@example.com"`, not `When I type into "#edit-mail"` (Recipes 19, 203).
- Imperative steps are right when the clicks are the behaviour under test, such as a keyboard path (Recipe 20).
- Keep implementation out: no CSS, XPath, ids or API paths in a feature a business reader sees. When markup must be named, register a named selector and use its name (Recipes 243, 310).

## One behaviour per scenario

- A scenario proves one rule. Two `Then` blocks about different rules are two scenarios (Recipes 239, 656).
- Each scenario starts from nothing: webship-js gives every scenario a fresh browser context. Never rely on a scenario that ran before (Recipes 194, 242).
- A long scenario that walks a whole journey is a smoke test; tag it and keep it short (Recipes 601, 655).

## Background, Outline, tables and doc strings

- `Background` holds only the `Given` lines every scenario shares, and stays under about four lines (Recipes 4, 5).
- `Scenario Outline` with `Examples` for the same behaviour over many inputs, such as validation messages (Recipes 6-8, 26).
- Data tables for several fields or rows: `When I fill in the following:` (Recipes 9-11, 283).
- Doc strings for long text and JSON bodies: `When I fill in "Message" with:` and `When I send a POST request to "/users" with body:` (Recipes 12, 13).

## Tags

- Purpose tags: `@smoke` (the few scenarios that prove the site is up), `@critical`, `@regression`, `@a11y`, `@api`, `@wip` for work in progress, `@flaky` for a quarantined scenario (Recipes 14, 180, 652, 653).
- Viewport tags: `@desktop` and `@mobile` open the scenario at that breakpoint.
- Environment tags keep a scenario off an environment it must not touch (Recipes 16, 182).
- Run by expression: `--tags "@smoke and not @wip"` (Recipe 15), or the `tags` input of `webshipjs_run_tests`.

## Naming and layout

- One feature file per page or capability: `tests/features/<page>--<test-category>.feature`, such as `login--form-validation.feature`.
- Group by domain in folders when the suite grows (Recipe 178). Features read as living documentation (Recipes 17, 202).

## Review checklist

- [ ] Every step line matches a real webship-js or pack phrase (run `npx cucumber-js --dry-run`: no undefined, no ambiguous; Recipe 205).
- [ ] No `I wait for N seconds` unless the app itself requires a delay; no CSS in steps.
- [ ] One behaviour per scenario; each passes alone and in any order.
- [ ] Tags say why the scenario exists and when it runs.
- [ ] The feature reads as a story to someone who has never seen the code (Recipe 245).
