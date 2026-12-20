# Quality infrastructure

## The gate (one command)
`check` runs, in order, stopping at the first failure: typecheck/compile → linter → unit tests →
regression tests → data probe. Nothing is handed to the user until it passes.

## Regression rule (feed mistakes back in)
Every bug fixed = one test in `tests/regressions/` named `<date>-<what-broke>` with a one-line comment on the cause.
Pitfalls that can't be tested go in GOTCHAS.md (symptom → fix table).

## Data probe
A script that checks stored data makes sense (no duplicates, no impossible values, foreign keys valid, row counts
match inputs). Runs inside `check`; also runnable alone against the user's real data.

## Detectors & labels (don't overclaim)
Anything that names something (a tech, a combo, a status) shows the name only when every required condition is
checked; otherwise it shows what was actually observed, or is labelled approximate. Each detector gets
positive and negative tests (near-misses must be rejected).

## Doc & version checks (part of `check` once docs/versions exist)
- `verify-docs`: every relative link and #anchor in the docs resolves.
- `verify-version`: the version string agrees everywhere it appears (package.json, README, in-game menu, changelog).
- Checklists for "adding X touches N files" go in the project docs, so no step is missed silently.

## Fixtures
Prefer small slices of **real** data over invented data. Keep fixtures tiny and committed.

## Refactor & speed tools (add when the code base grows)
- **Fingerprint:** hash the exact outputs of a fixed run; a "no behaviour change" refactor must keep the hash.
- **Bench:** CPU time per unit of work, best of 5; use for A/B speed comparisons, not wall-clock.
- **Health:** size limits + growth vs a saved baseline (PRINCIPLES.md 9); a long soak `.bat` the user runs
  overnight writes a one-line verdict first, details below (Claude reads only line 1 unless it says FAIL).

## Noise
Random/statistical results need enough samples before judging a change; write the sample size and its
noise (e.g. "n=100 → ±5%") next to the tool that produces it.

## CI
Skipped by default: the gate runs in Claude's workspace before every handoff. Add CI only if the project
moves to GitHub.
