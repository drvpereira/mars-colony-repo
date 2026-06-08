# 🚀 Project Ares — Mars Colony Mission Documentation

Welcome to the official documentation repository for **Project Ares**, humanity's
first permanent colony on Mars.

This repository is the **single source of truth** for every colony system. Each file
here is a *living specification* — a document that grows and changes as the mission
planning team designs, debates, and approves the systems that will keep our colonists
alive.

> If it isn't written here, it isn't part of the mission.

## Who works here

| Person | Role | What they care about |
|---|---|---|
| **Mark Watney** | Mission Botanist & Mechanical Engineer (you!) | A workable crop plan, clear specs, decisions getting made |
| **Dr. Chris Beck** | Flight Surgeon | Crew health & morale — nutrition, fresh food, vitamin C |
| **Alex Vogel** | Mission Chemist | The numbers balance — water reclamation, nutrients, resource efficiency |
| **Commander Melissa Lewis** | Mission Commander | Crew can operate it safely under pressure — simplicity, safety |

## What's inside

```
mars-colony-repo/
├── README.md              ← you are here
├── CONTRIBUTING.md        ← how we propose and review changes
├── mission-roadmap.md     ← the master plan and timeline
└── specs/
    ├── greenhouse-spec.md ← growing food on Mars (our focus this mission)
    ├── habitat-spec.md    ← where the crew lives
    └── water-recycling.md ← closing the water loop
```

## The golden rule

`main` is itself a branch — the one holding the official, live mission plan. Git
would happily let you commit and push straight to it. **We don't.** Every change
starts as a **proposal** (a new branch), gets **discussed** (a pull request), and only
becomes official once the team **approves and merges** it.

Why bother, when editing `main` directly is allowed?

- **Safety** — a half-finished or wrong edit on `main` breaks the plan the whole crew
  relies on. Branching keeps `main` always in a known-good, approved state.
- **Review** — changes should be seen and approved before they become the source of
  truth. A branch + pull request makes that possible; a direct commit skips it.
- **Parallel & reversible** — everyone can draft at once on their own branch without
  colliding, and a bad draft is simply deleted, leaving `main` untouched.

That's how we make sure no single person can accidentally strand a colonist on Mars.
