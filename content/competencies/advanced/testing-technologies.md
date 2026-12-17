+++
draft = false
title = 'Testing Technologies'
status = 'approved'
+++

> Use static analysis or formal verification tools to rigorously assert the correctness of a portion of your project.

## Testing Technologies Sample

### Location

[`backend/VERIFICATION.md`](https://github.com/grinnell-csc324-fall-2026/room-reserve/blob/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/backend/VERIFICATION.md), [`backend/verification/`](https://github.com/grinnell-csc324-fall-2026/room-reserve/tree/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/backend/verification), [`backend/src/signup_rules.py`](https://github.com/grinnell-csc324-fall-2026/room-reserve/blob/76cb9cb2e9df3d6d4059b473e28a86328c2656bb/backend/src/signup_rules.py), [PR 39](https://github.com/grinnell-csc324-fall-2026/room-reserve/pull/39)

### My contributions

I chose what to verify, wrote the rules to prove, and planned and revised the approach. I built the proofs and tests with Claude Code.

### Generative AI use

Claude Code helped me with this.

### Competency Demonstration

Formal verification means proving code correct mathematically, for every possible input, instead of testing a few examples. Static analysis means checking code by reading it, without running it.

**What we verified:** the sign-up code check. When you sign up, we email you a 6-digit code. It works for 15 minutes, allows 5 wrong guesses, and works only once.

**How we verified it:** We wrote six rules the check must always follow and proved them in Lean. Lean is the proof assistant we have been talking about: a program that checks a mathematical proof one step at a time and rejects it if any step is wrong. The most important rule is that out of all one million possible codes, at most 5 could ever be accepted, no matter what anyone guesses.

A proof only matters if it's about the code that actually runs. So Claude connected the two:

- We moved the rules into one small Python function, and the Lean model copies it line for line.
- Lean prints a table of every decision the model makes, and a test checks that the Python gives the same answer on every row.
- mypy, a static type checker (it reads Python code and checks the kinds of values it uses), proves that every possible outcome of the check is handled.
- The database code can't be proved in Lean, so we tested it against the rules in two ways. First, every possible sequence of up to 4 sign-up steps (780 sequences). Second, Hypothesis, a property-based testing tool: it generates many random inputs and checks that a rule always holds.
- GitHub rebuilds and re-checks the proofs on every push (CI, continuous integration).

We wrote a plan and had it reviewed through planning, revising, and implementing. It pointed out three things, and we fixed each one with Claude Code.

- A hand-written copy of the model in Python wouldn't itself be checked, so Lean now generates the table instead.
- One rule was stated too strongly.
- Lean treats an unfinished proof as only a warning, so the build now treats warnings as errors.

We (Claude Code and I) used mutation testing: we planted 8 bugs on purpose, one at a time, to see if the checks caught them. All 8 were caught. Verification also found a real bug: codes worked up to half a second too long, because MySQL rounds times to the nearest second. That's fixed. It also found the "password swap" (described on the Security page), which is still open.

**Follow-up questions answered:**

**What the Lean proof checks:** it proves that our sign-up code rule, `decide()`, can never accept more than 5 of the 1,000,000 possible codes, no matter what anyone guesses.

```lean
theorem at_most_n_six_digit_codes_win {n : Nat} (positive : 0 < n) (minutes : Nat)
    (started : Int) (password : Nat) (attempts : List (Int × Nat)) :
    ((List.range 1000000).filter fun code =>
      (answers n (start minutes started code password) attempts).any Option.isSome).length ≤ n
```

**What the Hypothesis test checks:** it generates random sequences of sign-ups, right and wrong guesses, and waiting, then checks that the real database always matches what the proven rule says should happen.

```python
STEPS = st.one_of(
    st.tuples(st.sampled_from(("start", "right", "wrong")), st.sampled_from(EMAILS)),
    st.tuples(st.just("wait"), st.integers(min_value=0, max_value=20 * 60 * 10**6)),
)

@given(st.lists(STEPS, max_size=20))
def test_random_longer_sequences_for_two_emails_match_the_reference(self, steps):
    self.run_sequence(steps)
```
