+++
draft = false
title = 'Security'
status = 'approved'
+++

> Run a threat model analysis on your project.
>
> - What is the “surface area” of your project, i.e., what are the potential points of interaction that users have with the system?
> - What are the possible threats against your project? State these threats in terms of actors/actions/attacks/assets/objectives?
> - Triage each threat, describing how you will handle the threat in your project (if any).

## Security Sample

### Location

[`backend/THREAT_MODEL.md`](https://github.com/grinnell-csc324-fall-2026/room-reserve/blob/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/backend/THREAT_MODEL.md), and the security tests in `backend/tests/test_app.py`

### My contributions

I wrote the threat model, the backend's security features (PRs [21](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/21) and [38](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/38)), and the fix that came out of the model ([PR 40](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/40)).

### Generative AI use

Claude Code implemented the secure features and helped me with the threat model.

### Competency Demonstration

A threat model is a written list of the ways someone could attack a system, what stops each attack, and what risk is left over. We used the four questions from class on the slides.

#### 1. What are we building?

We drew a data-flow diagram, a picture of where data moves: from the student's browser to our Flask server (the Python program that answers the app's requests), to the MySQL database, to Gmail (which sends sign-up codes), and to GitHub (where the code lives). We marked the trust boundaries, the places where data crosses from something we don't control into something we do, such as browser to server. Then we listed:

1. the entry points (every way in): each API route, the admin command, and the `.env` file that holds our passwords and keys
2. the assets (what's worth protecting): passwords, logins, rooms and the secret keys
3. the actors (who might attack): outsiders, other students, malicious websites, and someone on the same Wi-Fi

#### 2. What can go wrong?

We wrote 36 threats, each as one sentence: "an actor does an action to attack an asset, to cause an effect." To make sure we didn't skip a whole kind of attack, we used STRIDE as a checklist:

- **Spoofing**: pretending to be someone else
- **Tampering**: changing data you shouldn't
- **Repudiation**: doing something with no record of who did it
- **Information disclosure**: seeing data you shouldn't
- **Denial of service**: making the app unusable for others
- **Elevation of privilege**: getting more power than you should, such as becoming an admin

#### 3. What are we doing about it?

Each threat lists its defense and the test that proves the defense works. Some examples:

- Passwords are stored only as Argon2id hashes. A hash is a scrambled version that can check a password but can't be turned back into it.
- Login and sign-up allow 5 tries a minute from each address (a rate limit), to slow down guessing.
- The login cookie (the small piece of data the browser sends to prove you're logged in) is `HttpOnly`, so page scripts can't read it, and `SameSite=Strict`, so other websites can't make your browser use it.

#### 4. Was it enough?

We wrote a plan first and had it reviewed against the code. The review had 16 findings, and we adopted all of them. One finding was that accounts made before we switched to email login (plain usernames like "admin") could still log in, even though our README said they couldn't. We fixed it: login now refuses anything that isn't a Grinnell email, and new tests show an old admin account can't get in.

Some big risks left are:

1. **Anyone can see who holds a room**: room data includes the holder's account number.
2. **The "password swap"**: if someone signs up with your email while your own sign-up is waiting, their password replaces yours.
3. **The dev server is exposed**: the development server (the tool that runs the frontend on our laptops) can be reached by anyone on the same network, without encryption. We are working on getting this on a server.
4. **Gmail's daily limit**: about 500 emails a day can be used up, which blocks all sign-ups.
5. **Holding a room all day**: a script can end and re-reserve a room over and over.

{{< image-grid >}}
{{< image-card src="security/data-flow-diagram.png" alt="Data-flow diagram with trust boundaries. The student's browser (not trusted) holds the React app. Our trusted server holds the Flask API, the .env file and the MySQL database. Outside it are the Vite dev server, an admin with a shell, GitHub, Gmail SMTP and the student's Grinnell inbox." caption="Data-flow diagram, generated in collaboration with Claude Code" >}}
{{< /image-grid >}}
