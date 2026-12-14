Claude Code skills

overnight - work unattended on a task while you sleep: asks every question up front,
            logs each decision, and publishes a morning report.
handoff   - hand work over between sessions. When the context is getting full, say
            "handoff" (or /handoff): Claude writes a short HANDOFF.md (state, next steps,
            decisions, dead ends). Start a fresh session and say "continue": it reads
            the note, checks nothing has changed, carries on, and clears the note.
            Usually better than letting the context auto-compact, because the note
            is written while the details are still there.

Install: copy a folder (e.g. handoff/) into ~/.claude/skills/ (all projects)
or <project>/.claude/skills/ (one project). The .skill files are the same folders
zipped, for uploading in the Claude app (Settings > Capabilities > Skills).

handoff, one-time setup: add this line to ~/.claude/CLAUDE.md so new sessions pick up
a waiting handoff without being asked (the skill offers to do this the first time):
  - At the start of every session, if the project has a HANDOFF.md that doesn't read "(empty)", use the handoff skill to resume it.
