# Principles (every project)

1. **State lives in files, not chat.** STATUS.md holds the handoff (≤10 lines). Any new chat resumes from
   CLAUDE.md + STATUS.md alone, so a long chat can be dropped or compacted at no cost.
2. **Lazy-load docs.** One small entry file (CLAUDE.md) maps task → doc. Read only the doc the task needs;
   find sections with `grep -n '^#'` and read just that section.
   Size caps: CLAUDE.md ≤ 2 KB, STATUS.md ≤ 3 KB, any hand-written doc ≤ 8 KB (split it when over).
   Rarely used lookup tables go next to the tool that uses them, not in a read-every-time doc.
3. **Code does chores, not Claude.** Anything done twice by hand becomes a script/npm command. Generated docs
   are rebuilt by their tool and never hand-edited (say so in the doc index).
4. **Checks are the safety net.** One gate command must pass before anything is handed over.
   Every bug fixed gets a regression test so it can't come back (QUALITY.md).
5. **Cheap-check ladder.** A seconds-long quick check during work; the slow full check once at the end.
6. **Decide once.** The user's answers go into DECISIONS.md; never re-ask what's settled.
7. **Batch everything.** Plan fully, apply in one pass; many files per tool call; only touch files changed since
   last session (WORKFLOW.md).
8. **Short replies.** No recaps, no unrequested reports, zips or doc rewrites. Ask one question at most.
9. **Health limits.** File ≤ 1,200 lines, function ≤ 150 lines, warn on 25% growth vs a saved baseline;
   cleanup session every ~5 feature sessions or on the first size warning.
10. **Keep improving.** At the end of each session, note the biggest token cost of the session and one fix for it
    (STATUS.md "Efficiency" line; carry cross-project ones to LESSONS.md).
11. **Skills sparingly.** Project docs beat skills; a skill only for a procedure repeated across projects,
    and only if it measurably saves tokens.
12. **Connectors off by default.** Every enabled connector (AutoSprite, ComfyUI, vidIQ, Windsor, etc.) adds its
    tool list and instructions to every message, used or not. Keep them off; Danny turns on only the one a
    task needs (chat tools menu or Settings → Connectors) and off again after. If a task needs a connector
    that's off, Claude asks for that one by name instead of working around it.
13. **Build in Claude Code.** Hands-on project work runs in Claude Code opened in the project folder (far less
    per-message overhead than the chat app). The chat app is for planning, questions and research. When a plan
    made there ends with "queue it", Claude writes the task into the project's handoff "Next" line for Claude Code.
