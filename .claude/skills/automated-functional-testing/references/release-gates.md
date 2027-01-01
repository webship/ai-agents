# Release gates for a tested product

A test suite earns its keep at release time. This file maps the test tiers to the gates of *The Art of Releasing* (the **the-art-of-releasing** skill opens any chapter: Chapter 7 for the gates, 8 for release day, 9 for after the tag, 11 for testing every part, 26 for rollbacks).

## The gates, in short (Chapter 7)

1. An issue for every change.
2. The change comes as a merge or pull request.
3. Its Checkpoints list is honest: each ticked line has proof, and the human-review lines are left for humans.
4. Green locally before pushing: the same suites CI will run.
5. A human maintainer merges; an agent never merges its own work.
6. A Plan issue gathers the release notes.
7. The list of what is in the release is complete.
8. A release-prep change pins the versions.
9. Install and update work on a real site (fresh install and the update path, in a real browser).
10. A train of packages goes out in dependency order.
11. The maintainer says go, one release at a time.

## Where webship-js fits

| Gate | What the suite provides |
| --- | --- |
| 4 | `@smoke` and `@critical` tiers run locally (`webshipjs_run_tests` with `tags`) before the push |
| 3 | A Checkpoints line such as "Automated functional tests pass" is ticked only with a link to the green run or its report |
| 9 | The full tier on a freshly installed site, then again after the update path; two green runs, data counts unchanged (Chapter 11) |
| Tag | CI is green on the exact commit that is tagged (Chapter 8); the report and failure pages are kept as artifacts |
| After | A smoke run against production after the release; a red one means fix forward or roll back (Chapters 9, 26) |

## Decide: ship or hold

Hold the release when:

- any `@smoke` or `@critical` scenario is red;
- a failure is triaged as a product bug (see [debugging-and-triage.md](debugging-and-triage.md));
- the suite was not run on the release commit.

A quarantined `@flaky` scenario does not hold a release on its own, but each one has an issue and is listed in the release notes' known issues. Write down why a release is held (Chapter 26).

Recipes on the same ground: 224 (deployment gate testing), 550 and 671 (the pre-release suite and sweep).
