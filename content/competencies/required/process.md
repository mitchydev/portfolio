+++
draft = false
title = 'Process'
status = 'approved'
+++

> - What software engineering practices did your group employ to manage, distribute, and execute on their work?
> - In your estimation, how well did your group follow through on using these processes throughout the semester?
> - What, if anything, got in the way of integrating these process into your workflow?

## Process Sample

### Location

Sprint retros and Sprint 2 planning are in the [`dox`](https://github.com/grinnell-csc324-fall-2026/room-reserve/tree/de3e60bd38188dd84d4d7efd6f106c2a9fdfd72f/dox) folder of our repo. The [pull requests](https://github.com/grinnell-csc324-fall-2026/room-reserve/pulls?q=is%3Apr) and [issues](https://github.com/grinnell-csc324-fall-2026/room-reserve/issues?q=is%3Aissue) are on GitHub.

### My contributions

I took part in sprint planning and the retros, did my backend work on branches with pull requests, and set up the CI checks that run on every pull request.

### Generative AI use

No AI was used for Process.

### Competency Demonstration

We worked in sprints, and each one ended with a retrospective (a meeting about what went well and what to change). Each person owned one part of the app: Myles the database, Brian the frontend, and me the backend. We split up the advanced competencies the same way. We used GitHub issues to track work and branches with pull requests to add code. GitHub Actions ran our tests on every pull request. We also planned a review rotation: Brian reviews Mitch, Mitch reviews Myles, and Myles reviews Brian.

We followed through on sprints, splitting the work, and pull requests. We did not follow through on code reviews. Only one pull request got a real review, and most were merged by the person who wrote them. Because of that, two merges broke our tests on main, and Claude Code had to fix them after the fact.

The biggest thing that got in the way was time. All of us were busy with other classes, which our Sprint 1 retro points out. Working separately also made it easy to skip reviews and just merge.
