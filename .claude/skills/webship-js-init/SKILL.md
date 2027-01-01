---
name: webship-js-init
description: Set up a webship-js test project (Cucumber.js and Playwright) for a website - install webship-js, scaffold cucumber.js, playwright.config.ts and the tests folders, set the launch URL, add user accounts and a step pack for the site's platform, install the browser. Use when asked to set up webship-js, start automated functional tests for a site, or add BDD browser tests to a project.
license: MIT
argument-hint: "[site URL]"
---

# Set up a webship-js project

## Steps

1. **Check the project.** Node.js 24 or later (`node --version`). Is webship-js already there (`package.json`, `cucumber.js`)? Then only adjust settings.
2. **Install.** With the plugin's MCP server: `webshipjs_setup` with `project_dir`, `launch_url` and `min_wait_page`. Without it:
   ```bash
   npm install --save-dev webship-js
   npx init-webship-js          # when npm skipped the install script
   npx playwright install chromium
   ```
   The scaffold writes `cucumber.js`, `playwright.config.ts`, `tsconfig.json`, `tests/features/check-homepage.feature`, `tests/step-definitions/custom.js`, `tests/reports/`, `tests/screenshots/`, `tests/selectors/` and the `npm test` scripts. It never overwrites `custom.js`.
3. **Point it at the site.** `worldParameters.launchUrl` in cucumber.js, or `LAUNCH_URL=https://site.example npm test` (`webshipjs_update_config` changes it).
4. **Accounts.** For a site with logins, add `worldParameters.users` by handle, passwords from environment variables, never in the repository (**automated-functional-testing** skill, `references/selectors-and-data.md`).
5. **A platform pack.** If the site runs a platform with a pack (Drupal, WordPress, Laravel, ...), install it and add it to `require` (**webship-js-step-packs** skill).
6. **Prove it.** Run the starter feature: `npx cucumber-js tests/features/check-homepage.feature` or `webshipjs_run_tests`. Green means the browser, the URL and the config work.

## Settings worth knowing

All in the **webship-js-docs** skill, `references/docs-global-settings.md`: `minWaitTime`, `timeouts` (lookup, step, page), `selectors` (css, xpath, files, breakpoints), `screenshot` (dir, onFailed, failedPrefix), and the environment variables `BROWSER`, `HEADLESS`, `SLOW_MO`, `WEBSHIP_STEP_TIMEOUT`, `WEBSHIP_REPORT_DISABLE`. A project on DDEV can use the ddev-webship-js add-on (`references/docs-install-webship-js--ddev-webship-js.md`).

## Then

Write the first real features with the **webship-js-create** skill.
