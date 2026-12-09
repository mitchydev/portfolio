+++
draft = false
title = 'Testing Strategies'
status = 'approved'
+++

> Identify a component of your project that you were responsible for testing.
>
> - According to code coverage tools, what aspects of this component are covered with tests?
> - What kinds of tests are they?
> - For code that is not covered by tests, why did you not cover them?

## Testing Strategies Sample

### Location

[`backend/tests/`](https://github.com/grinnell-csc324-fall-2026/room-reserve/tree/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/backend/tests) (`test_app.py`, `test_passwords.py`, `test_verification.py`) for the Flask backend in `backend/src/`, plus [`backend/.coveragerc`](https://github.com/grinnell-csc324-fall-2026/room-reserve/blob/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/backend/.coveragerc)

### My contributions

Claude Code and I wrote the backend test suite and set up the coverage.

### Generative AI use

Claude Code and Cowork worked with me extensively to develop a comprehensive test suite.

### Competency Demonstration

The backend now has 193 tests. Coverage is 703 of 703 statements and 144 of 144 branches, so 100%. `branch = True` means it checks every if/else path, not just every line. Most of the tests are API tests. They send requests through Flask's test client to a throwaway MySQL database, so the real data is never touched.

Many of the tests are named after an attacker, like `StolenCookieTests` or `SqlInjectionTests`. Some use a fake clock to test reservations expiring and the 1 am reset. Some test the password hashers, and others try every order of sign-up code guesses.

To make sure the tests catch bugs, we planted 8 bugs on purpose. The tests caught all of them.

The build fails if coverage drops below 100%:

```ini
[report]
fail_under = 100
exclude_lines =
    pragma: no cover
    if __name__ == .__main__.:
```
