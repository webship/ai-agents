# Accessibility, visual, API, network and JavaScript checks

## Contents

- Accessibility
- Visual checks
- API steps
- Network mocking
- JavaScript errors
- Clock

## Accessibility

axe-core and structural checks as steps (Recipes 154-158, 642-647):

```gherkin
@a11y
Scenario: The home page meets the basics
  Given I am on homepage
  Then the page should have exactly one h1
  And the heading hierarchy should be valid
  And every image should have an alt attribute
  And every form field should have an accessible label
  And every button should have an accessible name
  And the page should have a skip link
  And the page should declare a language
```

Keyboard and focus: `Then the focused element should be labeled "Email"` (Recipes 154, 155). The full set is in the **webship-js-docs** skill, `references/steps-a11y.md`.

## Visual checks

- `Then I save screenshot`, `Then I save fullscreen screenshot`, `Then I save 1440 x 900 screenshot`, `Then I save screenshot with name "homepage.png"` (Recipes 148-153).
- Compare screenshots between builds for visual regression (Recipe 152); the Diffy step pack covers a hosted visual comparison (see the **webship-js-step-packs** skill).
- User preferences: `Given I emulate "prefers-color-scheme: dark"` (Recipes 610-612).

## API steps

Test at the API level what does not need a browser; it is faster and steadier (Recipes 116-133, 200):

```gherkin
@api
Scenario: A user is created
  Given the API base URL is "https://api.example.com"
  And I set the header "Content-Type" to "application/json"
  When I send a POST request to "/users" with body:
    """
    {"name": "Jon", "email": "jon@example.com"}
    """
  Then the API response code should be 201
  And the API response should contain "jon@example.com"
```

REST shortcuts (`When I send a REST "GET" request to "/api/users"`) and XML or YAML assertions are in the docs skill (`steps-api.md`, `steps-rest.md`, `steps-xml.md`, `steps-yaml.md`). Contract checks: Recipes 618-622.

## Network mocking

Control what the page receives (Recipes 375-386):

- `Given the URL "**/api/users" returns the JSON:` with a doc string;
- `Given the URL "**/api/login" returns status 401 with body "Unauthorized"`;
- `Given the URL "**/analytics.js" is blocked`, `Given the URL "**/api/**" is delayed by 1500 ms`;
- `Given the network is offline` (Recipes 385, 614);
- `Then a GET request to "**/api/users" should have been made`, `Then no request to "**/tracking" should have been made`.

## JavaScript errors

`Then there should be no JavaScript errors`, `Then there should be no JavaScript warnings`, `Then JavaScript errors should not match "TypeError"`, `When I clear the recorded JavaScript errors` (Recipes 429-450). A standard health block at the end of a smoke scenario catches broken pages early (Recipe 450).

## Clock

Freeze and move time instead of waiting for it: `Given the system time is "2026-05-08T10:00:00Z"`, `When I advance the clock by 30 seconds`, `When I pause the clock` (Recipes 365-374).
