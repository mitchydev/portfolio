+++
draft = false
title = 'Quality'
status = 'approved'
+++

## Quality Sample

### Competency Demonstration

Overall, I think our codebase shows strong engineering, especially the backend.

**Where it's strong:**

- **Testing:** the backend has 193 tests with 100% line and branch coverage, and the build fails if coverage drops.
- **Proofs:** the sign-up code rules are proven correct in Lean, and Hypothesis tests random cases against the real database.
- **Automatic checks:** ruff (style), mypy in strict mode (types), bandit (security) and pip-audit (unsafe packages) all run on every pull request through GitHub Actions, and `backend/check.sh` runs all of them locally with one command.
- **Documentation:** every backend function and class has a docstring, enforced by ruff, plus a README for setup and separate docs for verification and our threat model.
- **Clean design:** pieces like password hashing sit behind simple interfaces, so they can change without touching the rest of the app.
- **Security and accessibility:** passwords are hashed with Argon2id, a STRIDE threat model covers 36 threats, and color contrast is tested against WCAG.

**Where it falls short:**

- **Inconsistent code:** the backend and the database layer talk to MySQL in two different ways, because they were written by different people at different times. With more time, we'd move everything to one approach.
- **Not enough code reviews:** we didn't review each other's pull requests consistently. Next time, we'd require an approving review before any merge.
- **Known open issues:** the "password swap" from our threat model is still open, and restarting the server logs everyone out because no secret key is set. We'd fix both before a real launch.
