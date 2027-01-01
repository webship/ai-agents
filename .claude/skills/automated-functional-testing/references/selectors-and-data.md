# Selectors, test data and logins

## Contents

- Finding elements
- Named selectors
- Test data
- Accounts and logins
- Cookies and storage

## Finding elements

webship-js finds fields and buttons the way a person does. `When I fill in "Email" with "..."` tries the label, then the placeholder, then the name (Recipe 281); `When I press "Save"` finds the button by its text. So the first choice in a feature is always the visible words.

When words are not enough:

1. **By attribute**, still without CSS in the phrase: `When I fill in "uname" with "John Smith" by attr`, `When I press "btn-pressid" by attr`, `Then I should see a "uname" element by its "id" attr` (Recipe 282).
2. **Inside a region:** `When I click "Edit" in the "John Smith" row`, `When I click "Confirm" in the modal`, `When I click "Confirm" inside the iframe` (Recipes 90, 76, and the iframe chapter).
3. **A named selector** for markup that varies (below).

Avoid long CSS chains, nth-child and generated class names: they break with the next theme release (Recipes 198, 211).

## Named selectors

Register markup once and use the name in features (Recipes 310-320):

```gherkin
When I add "main nav" selector for "nav[aria-label='Main']" css selector
Then I see logo inside of header
```

- Inline: `When I add "mobile logo" selector for "header img#logo" css selector`.
- In bulk from a table, or from a file: `When I add selectors from "selectors.json" file` (files under `tests/selectors/`).
- In `cucumber.js`: `worldParameters.selectors.css` and `.xpath`.
- Spatial checks read like a design review: `Then I see header above footer`, `Then I see logo to the left of nav` (Recipe 314).
- Debug the registry with `Then I print css selectors` (Recipe 318). Keep selectors in the registry and texts in the features (Recipe 694).

## Test data

- Each scenario creates or names the data it needs; nothing depends on what an earlier scenario left (Recipes 194, 196).
- Builders and factories in custom steps for complex records; data tables in the feature for what the reader must see (Recipes 187, 188).
- Fixtures shared by many scenarios rot: prefer data made per scenario, or an API setup step (Recipes 190, 200, 603).
- Leave the site as you found it: a second full run must be green with the same data counts (Recipe 214).

## Accounts and logins

- Accounts live in `worldParameters.users` by handle, with passwords from environment variables, never in a feature file:

```javascript
users: {
  editor: { username: 'editor', password: process.env.EDITOR_PASSWORD },
},
```

- Log in through the real form once, save the session, restore it elsewhere: `When I save the auth state to "tests/auth/editor.json"`, then `Given I restore the auth state from "tests/auth/editor.json"` (Recipes 604, 605).
- Platform packs add their own login steps (for example `Given I am a logged in user with the "admin" user` in the Drupal core pack): see the **webship-js-step-packs** skill.
- Test role boundaries as their own scenarios: an anonymous user redirected, an editor refused (Recipes 109, 110).
- Suites never create or delete real accounts on a shared site.

## Cookies and storage

Cookie, local storage and session storage steps set and assert state without the UI, for consent banners and feature flags (Recipes 566-577). Clear them in a hook, not in the next scenario.
