# How we change the mission plan

Every colonist's life depends on these specs being right. So we never edit them
casually. We follow one simple flight procedure for *every* change — from fixing a
typo to redesigning the greenhouse.

## The flight procedure

1. **Branch** — Make a private copy of the plan to work on. Your draft can't break
   the official plan while you experiment.
2. **Edit** — Change the spec file. Write like a PM: clear, decision-oriented.
3. **Commit** — Save a checkpoint with a short note explaining *why* you changed it.
4. **Push** — Send your draft up to Mission Control (GitHub) so others can see it.
5. **Open a Pull Request (PR)** — Formally propose your draft become official.
6. **Review** — Dr. Beck, Alex, and Commander Lewis comment, challenge, and approve.
7. **Merge** — Once approved, your change becomes part of the official mission plan.

> **Why not just edit `main`?** `main` is a branch too — Git will let you commit and
> push straight to it. But `main` holds the *official, live* mission plan, so we never
> touch it directly. Branching keeps `main` in a known-good state, lets the crew review
> a change before it becomes official, and lets several people draft at once without
> colliding. The cost is one extra command; the payoff is nobody breaks the plan.

## Branch naming

Use a short, readable name describing the proposal:

```
spec/greenhouse-crop-selection
spec/habitat-airlock-update
fix/water-spec-typo
```

## Commit messages

Write the *why*, not just the *what*:

- ✅ `Add tomato crop tier to greenhouse for crew morale`
- ❌ `update file`

## Reviews

A spec change needs at least one approval before merging. Reviewers may:

- **Comment** — ask a question or raise a concern
- **Request changes** — block until something is fixed
- **Approve** — give it a green light 🟢

When two stakeholders want conflicting things, we resolve it *in the PR discussion*,
not in private. The PR is the meeting room.
