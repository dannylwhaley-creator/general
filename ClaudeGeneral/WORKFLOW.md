# Session workflow

## In Claude Code (default for building since 2026-12-20)
- You are on the PC: work in the project folder in place. Skip every staging, workspace-clone and commit-call step
  below and in project notes.
- History (needs Git for Windows): git dir outside OneDrive, work tree in place:
  `git --git-dir="%LOCALAPPDATA%\<Project>\git" --work-tree=.` (first time: `git clone --bare history\<p>.bundle`
  into that dir, then `git reset`). End: commit, `git bundle create history\<p>.bundle --all`. No git: skip, note it.
- Run quick checks/tests on the PC; `.sh` scripts need Git Bash. Danny still runs build.bat unless he asks.

## Start (cheap, chat app)
1. Read the project's CLAUDE.md + STATUS.md only.
2. If a history bundle exists: stage it, `git clone <bundle>` in the workspace, then list the PC folders once
   and stage **only** files whose mtime is newer than `git log -1 --format=%ct` (the user may have edited/run things).
3. Do the STATUS.md "Next" step unless the user asks for something else.

## During
- Work in the workspace clone; run the quick check there.
- Read files in bulk: one stage call for many files; `for f in ...; do echo "== $f"; cat "$f"; done`;
  big files: `grep -n '^#'` then `sed -n '/Heading/,/^## /p'`.
- If a shell on the PC (device_bash) is available, work on the PC directly and skip staging.
- Node native modules (better-sqlite3) in the workspace: `npm_config_nodedir=/opt/node22 npm ci` (nodejs.org header download is blocked).

## End
1. Full gate check passes (QUALITY.md).
2. Update STATUS.md handoff (≤10 lines) + "Health" and "Efficiency" lines; tick ROADMAP boxes.
3. `git commit`, `git bundle create <project>.bundle --all`.
4. Copy changed files + the bundle back to the PC in **one** commit call.
5. Reply: what changed in a line or two, and what the user should do ("restart / rebuild to see it").

## PC-side rules
- No git on the PC; history = one bundle file in `<Project>\history\`. Never commit files > 1 MB.
- User runs `.bat` files (build, soak tests, training). Claude never builds; zips only when asked, same file name every time.
- Heavy/generated folders outside OneDrive (`%LOCALAPPDATA%\<Project>`): faster sync, no "file locked" errors.
