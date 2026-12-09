+++
draft = false
title = 'Infrastructure'
status = 'approved'
+++

> - What development tools did you use through process to help write code and automate the build/deployment process?
> - What is one specific problem (e.g., debugging and issue) that you encountered while writing code and how did your tools help or hinder your ability to address that problem?

## Infrastructure Sample

### Location

Our workflows are in [`.github/workflows`](https://github.com/grinnell-csc324-fall-2026/room-reserve/tree/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/.github/workflows) in our repo. The email fix is commit [2818566](https://github.com/grinnell-csc324-fall-2026/room-reserve/commit/2818566759c59cfb90704e1541bfd0f4292c567e).

### My contributions

I set up our three GitHub Actions workflows and fixed the sign-up email problem.

### Generative AI use

I used Claude Code to help write the workflows and debug the email problem. I reviewed every change before it was merged.

### Competency Demonstration

The development tools we used were Git, GitHub, GitHub Actions, Python, Flask, SQLAlchemy, MySQL, pip, React, Vite, Node, npm, unittest, coverage, Hypothesis, ruff, mypy, bandit, pip-audit, npm audit, Lean, Gmail SMTP and Claude Code.

The most important one for me was GitHub Actions, which runs our checks on every push and pull request. CI stands for continuous integration, which means testing every change as soon as it's pushed. Our backend workflow starts a fresh MySQL database, runs all 193 tests and fails unless they cover every line. If anything breaks, GitHub shows a red X before the code is merged.

One problem came up after I added email sign-up: signing up on campus failed with "request timed out." The frontend hindered me, because it gave up after 4 seconds and made it look like our server was slow. So I tested the connection to Gmail by hand. On port 587, Gmail never answered, but port 465 worked right away. A port is the numbered door a server listens on. It turned out Grinnell's network blocks port 587. I switched the emails to port 465 and gave sign-up 20 seconds, so users now see the real error instead of a timeout.
