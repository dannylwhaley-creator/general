# ClaudeGeneral — shared rules for every project

The starting point for any project Danny builds with Claude. **Base rule for everything:
token efficiency + well-built infrastructure. Never settle on "it works"; every session should
leave the next one cheaper.**

Read only what the task needs:

| File | When to read it |
|---|---|
| PRINCIPLES.md | Starting a new project, or improving how projects run |
| WORKFLOW.md | How a session starts/ends; moving files between the PC and Claude's workspace |
| QUALITY.md | Setting up checks, tests, health limits, regression rules |
| LESSONS.md | Cross-project lessons (append one line when something new is learned) |
| resources/melee-slippi.md | Any Slippi/Melee replay work: library gotchas, references |
| templates/ | Copy into a new project: CLAUDE.md, STATUS.md, DECISIONS.md |

## New project checklist
1. Copy `templates/` into the project root; fill in CLAUDE.md (keep it under 2 KB).
2. Set up the one-command gate (`check`) before writing features (QUALITY.md).
3. Set up history: git in Claude's workspace, saved to the PC as one `history/<project>.bundle` (WORKFLOW.md).
4. Big generated folders (venv, node_modules, build output) live outside OneDrive in `%LOCALAPPDATA%\<Project>`.
5. The user's PC runs things by double-clicking `.bat` files; Claude never builds exes.

Project CLAUDE.md files already carry the key rules, so this folder is not read every session.
