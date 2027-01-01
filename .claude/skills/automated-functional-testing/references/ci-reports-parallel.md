# CI, reports, tiers and parallel runs

## Contents

- Suite tiers
- Reports
- CI
- Parallel and sharded runs
- Browsers and viewports

## Suite tiers

| Tier | Tag expression | When |
| --- | --- | --- |
| Smoke | `@smoke` | every push; minutes, not more (Recipes 601, 669) |
| Critical paths | `@critical` | every merge request |
| Full | all but `@wip` and `@flaky` | nightly, and before every release (Recipes 670, 671) |
| Quarantine | `@flaky` | its own job and report; never blocks, always visible (Recipe 652) |
| Accessibility | `@a11y` | before a release, or on every page change (Recipes 642, 643) |

Tiers and folders are covered in Recipes 178-185.

## Reports

- The JSON report (`tests/reports/cucumber_report.json`) is the source. webship-js builds the HTML report on exit (`WEBSHIP_REPORT_DISABLE=1` to skip); `npx generate-reports --format all` adds a PDF (Recipes 29, 30, 223).
- Failure screenshots and pages land in `tests/screenshots/` with the `failed_` prefix; attach them as CI artifacts **always**, not only on success (Recipe 659).
- Annotate the run with the build, the environment and the browser (Recipe 660).

## CI

- Install: `npm ci`, then `npx playwright install --with-deps chromium`.
- Run: `LAUNCH_URL=<environment> npx cucumber-js --tags "@smoke"`; the exit code is the gate.
- Set `SLOW_MO=0` in CI for speed.
- Node.js 24 or later.
- Provider recipes for GitHub Actions, GitLab CI, Jenkins, Bitbucket, CircleCI, Azure, AWS CodeBuild, Cloud Build and more: Recipes 220-222 and 451-470. webship-js ships a pipeline file for most of them in its repository.
- A deployment gate runs the smoke tier against the new environment before traffic moves (Recipe 224).

## Parallel and sharded runs

- `--parallel N` runs scenarios in N workers; it works only when scenarios share nothing (Recipes 183, 201, 219, 551).
- Shard across CI machines by feature folders or tags, and merge the JSON reports (Recipes 184, 657).
- Measure before optimising: the slowest features, the waits, and tests that belong at the API level (Recipes 216-218, 200).

## Browsers and viewports

- `BROWSER=chromium|firefox|webkit` (or `npm run test:firefox`); a browser matrix only for the tier that needs it (Recipes 134-137, 658).
- `@desktop` and `@mobile` tags, or `When I set the viewport to the "mobile" breakpoint`; named breakpoints in `worldParameters.selectors.breakpoints` (Recipes 143-147, 315).
