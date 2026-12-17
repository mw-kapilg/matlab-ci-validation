---
name: matlab-configure-ci
description: >
  Write, change, and repair GitHub Actions workflows that install MATLAB and run
  tests, builds, or commands with matlab-actions (setup-matlab, run-tests,
  run-build, run-command). Use when setting up CI with GitHub Actions for a
  MATLAB project, adding caching or job summaries, testing across MATLAB releases or operating systems,
  licensing CI for private repos or transformation products, migrating matlab
  -batch steps or another CI system to GitHub Actions, upgrading or repairing an
  existing workflow, or diagnosing and fixing a failing CI run. Do NOT use for
  running or debugging MATLAB tests locally, or collecting coverage
  (use matlab-run-tests), writing tests (use matlab-write-tests), installing
  MATLAB on a machine or image with mpm (use matlab-install-products),
  reading credentials in MATLAB code (use matlab-secure-credentials), or
  writing pipelines for other CI systems.
license: https://www.mathworks.com/content/dam/mathworks/license/pmrl/license.md
metadata:
  author: MathWorks
  version: "1.0"
---

# Configure CI for MATLAB

Write, change, and repair CI pipelines that install MATLAB and run tests, builds, or commands, including diagnosing and fixing a failing run. Each CI platform's MATLAB integration documents, at its latest release, the version to pin and the inputs to use: features change with every release, and versions and inputs from memory are usually a major version behind.

## When to Use

- Creating a GitHub Actions workflow for a MATLAB repository that installs MATLAB and runs tests, a build, or a command
- Changing a workflow: caching, job summaries, test or coverage reports, matrices across MATLAB releases and operating systems, prerelease testing, headless graphics on Linux
- Licensing CI for a private repository or for transformation products such as MATLAB Coder
- Migrating `matlab -batch` shell steps, or a Jenkins, Azure DevOps, or CircleCI pipeline, to GitHub Actions
- Repairing or upgrading a workflow: wrong input names, outdated major versions
- Diagnosing a failing run and fixing it

## When NOT to Use

- Running or debugging MATLAB tests locally, or collecting coverage in MATLAB — use `matlab-run-tests`. A failing CI run is this skill's job, even when a test fails: find the failing step or test and explain the cause; deeper analysis of the test goes to `matlab-run-tests`
- Writing tests — use `matlab-write-tests`
- Writing `buildfile.m` tasks — use `matlab-run-tests` for the `TestTask`; this skill writes the pipeline that runs the build
- Installing MATLAB with mpm on a local machine, container image, or self-hosted runner — use `matlab-install-products`
- Installing, resolving, or declaring MATLAB package dependencies (`mpminstall`, `matlab.toml` dependencies, package repositories) — use `matlab-use-package-manager`; this skill adds the pipeline step that runs that MATLAB code and maps any repository token from CI secrets
- Reading or storing credentials in MATLAB code — use `matlab-secure-credentials`; this skill maps CI secrets in the pipeline
- Packaging a toolbox — use `matlab-package-toolbox`; this skill writes the pipeline that calls the package task
- Writing pipelines for a CI platform without a reference below (Jenkins, Azure DevOps, GitLab, CircleCI), or GitHub Agentic Workflows — not covered yet

## Platform References

| Platform | Reference | Load when |
|----------|-----------|-----------|
| GitHub Actions | [references/github-actions.md](references/github-actions.md) | The repository has `.github/workflows/`, or the user asks for GitHub CI. Lists the MATLAB actions, how to read their docs at the latest release (web fetch, `curl`, or `gh`), how to pin and verify them, and how to diagnose a failing run |

## Workflow

1. **Load the platform reference first.** It says where the docs for each MATLAB integration live and how to read them at the latest release.
2. **Read the docs.** Before writing or changing a pipeline, for each MATLAB integration and other CI component it uses, find the latest release and read its docs at that release in full: the version in its examples, its inputs, and every section that matches the task. With web fetch, ask for the exact text of those parts, not a summary.
3. **Pin each component you add to the major of its latest release**, in the form the reference shows. Take the major from the docs' examples and the latest release, not from warnings or notes that mention older majors. Leave older pins already in the pipeline as they are: point them out and propose the upgrade (see Guardrails), unless the user asked to update the pipeline.
4. **Use what the integration documents.** When the docs document an input or behavior for the job (caching, job summaries, reports), use it instead of adding a custom step that does the same thing: a custom step misses the integration's own behavior and can turn the built-in feature off. Read how inputs interact before combining them.
   - If the pipeline already gets the result through a documented default, tell the user and change nothing unless they ask.
   - When migrating a pipeline, keep every report and artifact it produced. If one turns off a built-in feature, keep it anyway and explain the trade-off.
5. **Check release support.** The docs mark options that need a minimum MATLAB release (for example "_since <release>_"); on an older release the build fails. Use such an option only for the MATLAB releases that support it: in a matrix, set it only for those releases, for example with a per-release matrix value. If no release the pipeline sets up supports it, leave it out and say why.
6. **Write or change the pipeline** where the platform expects it, then verify the pins and inputs as the reference describes.
7. **Reply with what the user must do.** Explain any secrets to create (such as the batch licensing token mapped to `MLM_LICENSE_TOKEN`), licensing, and other repository or CI settings.

## If the Docs Can't Be Read

If every way the reference gives to read the docs fails, still write the pipeline, but name in the reply each integration whose docs you couldn't read, and say that the versions and inputs come from memory and are unchecked. Ask the user to check the first run for warnings about anything outdated or deprecated.

## Repair and Verify

When a pipeline run fails and the user asks why or asks you to fix it:

1. **Read the failed run, not just the pipeline file.** Use the reference's commands to get the log; when the failed-step log is empty, they show where else to look.
2. **Find the earliest real error.** Cancelled jobs, missing artifacts, and later steps that fail because an earlier one did are symptoms. If the earliest error stopped the run early, the later steps never ran: before reporting, check what the failing commit changed for problems the runner's OS would expose, such as case-sensitive file names.
3. **Check the table in the reference's "Diagnose a Failing Run" before changing code.** Some errors point to the wrong cause: the same `Licensing Error 1` for two different problems, a `startup.m` error that leaves no trace, a green run that ran no tests.
4. **Before changing any version, read the docs at the latest release** (workflow step 2), even when the current pin still works. A request to fix a failing run counts as asking to update its outdated actions: an old major is often the next failure once the first is fixed.
5. **Confirm the fix in CI.** With the user's OK, push to a branch or open a pull request and watch the run until it passes. A local pass on another OS is weak evidence: Windows hides case-only file-name mismatches.
6. **Edit only when asked to fix.** If the user asked only why it fails, explain and change nothing.

## Guardrails

- **Always:** read the docs of each component at its latest release before writing or changing a pipeline.
- **Ask first:** upgrading outdated majors in an existing pipeline — point them out and propose the upgrade; change them only after the user confirms, or if the user already asked to update the pipeline or to fix a failing run.
- **Ask first:** committing, pushing, or creating repository or CI secrets.
- **Never:** write a secret value, such as a licensing token, into any file.

----

Copyright 2026 The MathWorks, Inc.

----
