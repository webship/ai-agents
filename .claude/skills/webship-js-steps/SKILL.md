---
name: webship-js-steps
description: Look up webship-js step definitions by category or words - navigation, forms and fields, clicks, assertions, web-first auto-wait checks, waits, modals and dialogs, iframes, tables, API and REST, network mocking, cookies and storage, auth state, accessibility, screenshots and video, viewports, selectors, clock, JavaScript errors, XML and YAML. Use when asked which steps exist, how to assert or do something in Gherkin, or whether there is a step for a task.
license: MIT
argument-hint: "[category or words]"
---

# Step lookup

1. **In a project with webship-js installed**, the truth is the installed version: call `webshipjs_list_steps` with `category` (a step file name, a pack name, `project` for custom steps, `categories` for the list) or `search` (words every step must contain). Without the MCP server: `grep -h "Example #1:" node_modules/webship-js/tests/step-definitions/*.steps.js`.
2. **Anywhere else**, read the **webship-js-docs** skill: `references/steps-<file>.md` holds every step of that file with its description, examples and pattern.
3. **For a platform**, the **webship-js-step-packs** skill.

Answer with the exact phrase (one real example), what it does in one line, and the file it comes from. If no step exists, say so and suggest the nearest built-in step or a custom step (the **automated-functional-testing** skill, `references/steps-and-packs.md`).

Common ones:

```gherkin
Given I am on "/contact"
When I fill in "Email" with "jon@example.com"
When I select "Blue" from "Colour"
When I check "Remember me"
When I press "Send"
When I click "Edit" in the "John Smith" row
Then I should see "Thank you"
Then I should not see "Error"
Then "#dashboard" should be visible
Then ".product-card" should have a count of 12
Then eventually I should see "Report ready" within 30 seconds
Then I should see a modal with title "Confirm Action"
Then the API response code should be 200
Then there should be no JavaScript errors
```
