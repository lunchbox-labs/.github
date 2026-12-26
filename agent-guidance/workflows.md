# GitHub Actions conventions

Use these names when adding a workflow for the corresponding purpose:

| Purpose | Filename | Workflow display name |
| --- | --- | --- |
| Routine checks | `check.yml` | `Check` |
| Separate integration suite, when useful | `integration.yml` | `Integration Tests` |
| GitHub Pages deployment | `pages.yml` | `Pages` |

These are names, not a requirement to create each workflow. The [release conventions](releases.md) name release workflows and set their triggers, inputs, permissions, environments and tags.

Keep job IDs short, such as `check`, `native`, `verify`, `publish` and `release`. For npm publication inside a release workflow, the job names are `Verify` and `Publish npm`.

Do not rename existing workflow files, workflows, jobs or checks as part of unrelated work: required checks, integrations and publishing configuration refer to them by name.

## Keeping checks fast

These defaults apply unless the repository documents why not. A pull request waits for its slowest job, so base workflow changes on job and step durations from recent runs, and state the before and after in the pull request.

- Cache the installed dependencies, not only the package manager's download cache. Key the cache by runner image, architecture, toolchain version and the lockfile plus manifest; install only on a miss, and save the install before the checks run so a failing run still seeds it.
- Cancel superseded pull request runs with a concurrency group per pull request. Never cancel runs on the default branch.
- Gate expensive jobs on what a pull request changes with a small tested script that reads the changed files from the merge commit and reports whether the jobs are needed. Keep at least one job unconditional, run every job on pushes to the default branch and on manual runs, and run every job whenever the script cannot show what changed. A failed gate fails the run; it never skips work silently.
- Run slow platform lanes, such as Windows jobs, on pushes to the default branch and on manual runs, and run the fast lane on pull requests. Give such workflows a `workflow_dispatch` trigger so a branch can be run in full before a risky merge.
- Do not add steps that only confirm a prerequisite the real step would fail without, such as toolchain version probes or a build the test step repeats. Do not run platform-independent checks (typecheck, lint, formatting) on more than one platform, or lane-independent work in more than one matrix lane.
- Build only the architecture the job runs.
- A job skipped by an `if` condition still satisfies a required status check; a matrix leg that is not generated does not. Keep required-check lists to the jobs that run on every pull request.

## Diagnosing failed checks

- Rely on normal command output and exit status, with bounded timeouts. Uploading logs or test results that already exist is optional, and only on failure.
- Add process stacks, system log collection and diagnostic probes only for a specific investigation, within the job timeout and without masking the original failure status. Do not hide a failure behind blind retries.
- Check a reliability fix against the failure that was observed. A faster build or fewer compiled architectures does not show that a runner or runtime failure is fixed.
