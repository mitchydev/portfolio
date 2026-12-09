+++
draft = false
title = 'Medium Scale Abstraction'
status = 'not-done'
+++

> Choose a part of the project that you (co-)wrote that employs medium-scale abstraction.
>
> - What functionality does your code sample abstract away?
> - How does it mechanical achieve abstraction?
> - What purpose does this abstraction serve in your larger program?

## Medium Scale Abstraction Sample

### Location

[`backend/src/passwords/`](https://github.com/grinnell-csc324-fall-2026/room-reserve/tree/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/backend/src/passwords), mainly `base.py` and `manager.py`

### My contributions

I designed and wrote the passwords package in [PR 28](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/28). It replaced my earlier single file, `passwords.py`. I also wrote the tests for it in `backend/tests/test_passwords.py`, plus the login tests that use it.

### Generative AI use

Claude Code wrote the code alongside me.

### Competency Demonstration

The passwords package hides how passwords are hashed and checked from the backend side. `app.py` and `accounts.py` only ever talk to one object, a `PasswordManager`. They never know which algorithm made a user’s hash.

There are three layers to this:

- `base.py` defines `PasswordHasher`, an abstract base class with four methods: `hash`, `verify`, `recognizes` and `needs_rehash`. Because it uses Python’s `abc` module (Abstract Base Classes, specific methods required), Python refuses to create a hasher that is missing any of them.
- `argon2_hasher.py` and `bcrypt_hasher.py` are two implementations of that interface. `factory.py` picks which one makes new hashes from the `ROOM_RESERVE_PASSWORD_HASHER` setting.
- `manager.py` holds one preferred hasher and a list of accepted ones. Every new hash comes from the preferred hasher. To check a password, the manager finds the accepted hasher that recognizes the stored hash by its label (`$argon2id$` or `$2b$`) and lets that hasher verify it.

```python
def verify(self, stored_hash, password):
    hasher = self._hasher_for(stored_hash)
    if hasher is None:
        log.warning("A stored password hash was not recognized by any accepted hasher")
        return False
    return hasher.verify(stored_hash, password)
```

The interface also hides how each library reports a wrong password. `argon2-cffi` raises an exception, but the interface promises that `verify` never raises. A wrong password, a damaged hash or an unknown hash all come back as `False`, so login turns them into a normal 401 instead of a crash.

This serves the larger program because hashing algorithms get weaker over time.

To switch algorithms, we change one setting; no code changes. Old hashes still work because the old hasher stays in the accepted list. `accounts.authenticate` then quietly replaces an old hash with a new one the next time that person logs in, which is the only moment we know their password.

Claude tested that the routes really don't depend on the algorithm: `test_sign_up_and_login_work_with_a_hasher_the_routes_do_not_know` plugs in a fake hasher, and sign-up and login still work.
