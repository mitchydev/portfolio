+++
draft = false
title = 'Testing Infrastructure'
status = 'approved'
+++

> Identify relevant components from your development infrastructure (IDE, build, etc.) that you use to test your project.
>
> - How have you automated your tests so that they both take “1-click” to run and run automatically as part of build validation.
> - Describe a specific occurrence in which your testing infrastructure saved you and/or your team work?

## Testing Infrastructure Sample

### Location

[`backend/check.sh`](https://github.com/grinnell-csc324-fall-2026/room-reserve/blob/de3e60bd38188dd84d4d7efd6f106c2a9fdfd72f/backend/check.sh) and the workflows in [`.github/workflows/`](https://github.com/grinnell-csc324-fall-2026/room-reserve/tree/de3e60bd38188dd84d4d7efd6f106c2a9fdfd72f/.github/workflows) (`backend.yml`, `frontend.yml` and `verification.yml`)

### My contributions

I wrote `check.sh` and set up all three GitHub Actions workflows.

### Generative AI use

Claude Code helped me write `check.sh` and the workflows.

### Competency Demonstration

For 1-click, `bash backend/check.sh` runs every backend check with one command: the tests, the coverage check, ruff, mypy, bandit, pip-audit and the Lean proofs. On the frontend, `npm test` runs all its tests.

For build validation, GitHub Actions runs the same checks on every push and pull request. The backend workflow starts its own MySQL database to test against, so it doesn't need anyone's laptop. If anything fails, the pull request gets a red X before it's merged.

One time it saved us was when a test caught a bug in Myles's `seed.py`, the script that fills the database with rooms. It doubled every building's room count, so NHSSC said it had 54 rooms when it really had 27. We (Claude Code and I) marked the test as an expected failure, so it tracked the bug without breaking the build. When Myles rewrote `seed.py` for MySQL, the test started passing, which showed the bug was fixed. Without that test, the wrong counts would have gone out from our API without anyone noticing, because the frontend counts the rooms itself and hid the problem.
