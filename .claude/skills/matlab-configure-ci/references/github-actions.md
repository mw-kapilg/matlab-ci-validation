# Read GitHub Actions Docs, Pin Actions, and Diagnose Runs

Workflows live in `.github/workflows/*.yml`.

## MATLAB Actions

| Action | Repository |
|--------|------------|
| Set up MATLAB | [matlab-actions/setup-matlab](https://github.com/matlab-actions/setup-matlab) |
| Run MATLAB Tests | [matlab-actions/run-tests](https://github.com/matlab-actions/run-tests) |
| Run MATLAB Build | [matlab-actions/run-build](https://github.com/matlab-actions/run-build) |
| Run MATLAB Command | [matlab-actions/run-command](https://github.com/matlab-actions/run-command) |

## Read an Action's Docs at Its Latest Release

Do this for the MATLAB actions and every other action the workflow uses (for example `actions/checkout`, `actions/upload-artifact`, `actions/cache`). Either way gives the same result. If one way is denied or fails, use the other before concluding the docs can't be read. A denied `curl` command doesn't mean the shell is blocked: run the `gh` commands on their own, not chained with `curl` or other commands.

| What | Web fetch or `curl` | `gh` (against github.com, even when `gh` is set up for another host) |
|------|---------------------|----------------------------------------------------------------------|
| Latest release tag | `https://github.com/<owner>/<action>/releases/latest` — redirects to the newest release tag | `gh release view -R github.com/<owner>/<action> --json tagName -q .tagName` |
| README at that release | `https://raw.githubusercontent.com/<owner>/<action>/<major>/README.md` | `gh api -H "Accept: application/vnd.github.raw" --hostname github.com "repos/<owner>/<action>/readme?ref=<major>"` |

- Prereleases are not returned as the latest release.
- `<major>` is the major of the latest release tag: `vN` for `vN.M.P`.
- Read the README at the major tag, not on the default branch. The major tag points to the latest release in that major; the default branch can document features that are not released yet.

## Pin and Verify

- Pin as `<owner>/<action>@vN`, for example `matlab-actions/run-build@vN`.
- After writing the workflow, check that every `uses:` line you added or changed is pinned to the major you found, and that every `with:` key appears in that action's README inputs table.

| Mistake | Correct Approach |
|---------|------------------|
| Reading the README on the default branch | Read it at the major tag of the latest release; the default branch can describe unreleased features |
| Taking the major from a deprecation or runtime note | Take it from the README's examples, matched to the latest release tag |

## Diagnose a Failing Run

- Find the run: `gh run list --limit 5`, then `gh run view <id> --log-failed`.
- If that prints nothing (timeouts, cancelled jobs), run `gh run view <id>` for the summary and annotations, then `gh run view <id> --log`.
- In a matrix with `fail-fast`, one failing leg cancels the others; the cancelled legs aren't failures.
- To confirm a fix: push a branch or `gh pr create`, then `gh run watch <id>` or `gh pr checks <number> --watch`.

| What the run shows | Check |
|--------------------|-------|
| `Licensing Error 1` | Is the repo private without `MLM_LICENSE_TOKEN`, or is MATLAB started with a raw `matlab -batch` step instead of a `run-*` action? The message is the same for both |
| `Undefined function` for code that is in the repo, and no other error | `startup.m`: its errors don't appear in the log. Then the path set up in `buildfile.m` |
| A green run that ran 0 tests | A test selection input (such as `select-by-folder`) that matches nothing |
| An input that seems to have no effect | Its name: an unknown input only produces a warning annotation, and the step runs with defaults |

----

Copyright 2026 The MathWorks, Inc.

----
