# <Project name>

<One line: what it is, stack.>

## Rules (keep this file under 2 KB)
- Start: read this + STATUS.md only. Read other docs only when the task needs them (map below).
- Gate: `<check command>` must pass before any handoff. Every fixed bug gets a test in tests/regressions/.
- Short replies; no unrequested reports, zips or doc rewrites. Decisions already made: docs/DECISIONS.md.
- End of session: update STATUS.md (handoff ≤10 lines, Health, Efficiency), commit + bundle (ClaudeGeneral/WORKFLOW.md).

## Hard invariants
- <things that must never be violated>

## Commands
- `<check>` — gate
- `<run>` — run the app

## Doc map
| Task | Read |
|---|---|
| Status / next step | STATUS.md |
| Standing decisions | docs/DECISIONS.md |
| <area> | docs/<FILE>.md |
