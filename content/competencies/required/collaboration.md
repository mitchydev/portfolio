+++
draft = false
title = 'Collaboration'
status = 'approved'
+++

> Identify four different instances where you participated in collaborative work with your team as identified by specific commits, pull requests, and/or issue numbers on Github. These instances should not simply be “committing code” but situations that required back and forth with your peers, e.g., a substantial bug or a code review. You should have one instance each of (1) filing and/or resolving a bug, (2) filing a pull request, and (3) performing a code review of a pull request.
>
> - Identify the work you did in each of these instances.
> - Describe the difficulties that necessitated communication with your peers in each instance.
> - Did you encounter any difficulties in collaboration with team during these instances? If so, how did you resolve those difficulties?

## Collaboration Sample

### Location

PRs [27](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/27), [28](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/28), [29](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/29), [30](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/30) and [33](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/33), and [my review of PR 27](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/27#pullrequestreview-6249746823)

### My contributions

I connected the backend to Myles's new MySQL code, fixed the backend each time a database change broke it, merged our two sets of tables into one database, and reviewed Myles's PR.

### Generative AI use

Claude Code helped me write the code, the PR descriptions and the review.

### Competency Demonstration

Our database started in SQLite (a database stored in a single file). Myles moved it to MySQL, a database server, and wrote `AbstractQueries`, a class every database call goes through. My job was to get the backend working on top of it.

1. **Resolving a bug**: the backend broke when the database changed. When Myles merged the MySQL switch ([PR 27](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/27)), our automatic backend tests on GitHub (CI) failed. The backend tests still loaded the old SQLite setup file, which no longer worked: `sqlite3.OperationalError`. We fixed it in [PR 28](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/28) without touching Myles's code. The same thing happened when Myles renamed a file in [PR 29](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/29) (`No module named 'hssc_rooms'`), and I fixed that in [PR 30](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/30). We used pair programming to fix this in collaboration with Claude Code.
2. **Filing a pull request**: [PR 33](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/33), "Prepare Myles's tables for the backend." The backend kept its own account tables, separate from Myles's. To use one database, I added the columns the backend needed to Myles's tables, plus a script that safely updates an existing database. Because these were Myles's files, I asked for Myles's review in the title and explained what Myles had to run afterward. [PR 34](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/34) then switched the backend over to those tables.
3. **Code review**: [PR 27](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/27). Under our review rotation, I review Myles's PRs. Claude Code and I found that `remove_room`, the function that deletes a room, crashes every time: it reads the room's status without ever fetching it. We reproduced it on the test database. Worse, the delete still happens later while the building's room count stays the same. We also pointed out that nothing runs Myles's own tests automatically, which is why their failures went unnoticed.
4. **Connecting the backend** ([PR 28](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/28)): The backend now loads every room through Myles's `AbstractQueries`. This also closed out a bug my tests had found earlier: buildings showed double their real room counts. Myles's new seed data fixed it, so the test passed and we removed its "expected failure" mark.

**Difficulties:** CI was already red on both of Myles’s PRs before they were merged, but nothing required checks to pass, so main broke twice.
