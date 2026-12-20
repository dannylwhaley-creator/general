# Lessons (one line each, newest last; keep under 8 KB)

- 2026-12-20 (Skyline Scuffle): a docs index with a "kept current by" column (Claude vs a generating tool) stops docs drifting.
- 2026-12-20 (Skyline Scuffle): DECISIONS.md ("things Claude used to ask about") removed repeat questions.
- 2026-12-20 (Skyline Scuffle): git bundle as one history file gives undo without git on the PC.
- 2026-12-20 (Skyline Scuffle): stage only files newer than the last commit instead of re-reading everything.
- 2026-12-20 (Skyline Scuffle): fingerprint + bench + health.py made big refactors safe and cheap to verify.
- 2026-12-20 (Skyline Scuffle): read-every-time files grew to 8-17 KB (NOTES, PROMPTS): cap sizes from day one.
- 2026-12-20 (Reddit tip): every past bug becomes a test, so the same mistake can't happen twice.
- 2026-12-20 (Melee Dashboard): before building a big feature/project, search GitHub for an existing tool first; user found a working one after Phase 5a and paused ours.
- 2026-12-20 (Melee Dashboard): check a spec's data assumptions against the code before building (Trends spec assumed DB columns that were never filled).
- 2026-12-20 (Melee Dashboard): reuse the official library's own calculators (slippi-js ConversionComputer) + a test that matches its output, instead of re-deriving stats.
- 2026-12-20 (Melee Dashboard): UI check = Playwright + /usr/bin/google-chrome against a demo DB with spread-out fake data; screenshot each state.
- 2026-12-20 (TheMAGI review): store a data version per record (e.g. `games.events_version`) and backfill only stale rows, instead of wiping every derived table on a schema bump.
- 2026-12-20 (TheMAGI review): one module per named concept (e.g. a combo/tech definition), used by parsing, UI, alerts, clips and data repair alike; give it positive AND negative tests.
- 2026-12-20 (TheMAGI review): a 30 KB CLAUDE.md read every session is the cost our 2 KB cap avoids; long reference goes in lazy-loaded docs.
- 2026-12-20 (TheMAGI review): an MCP server over the app's own database lets Claude query its data with small tool calls instead of staging files or the DB.
