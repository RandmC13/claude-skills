---
name: handoff
description: Hand work over between Claude Code sessions through a short HANDOFF.md note, so a fresh session (with an empty context) continues exactly where the last one stopped. Use it to WRITE the note when the user says the context is getting full, they want to start a fresh session, wrap up for now, or invokes /handoff; use it to RESUME at the start of a session when HANDOFF.md in the project holds a job (not "(empty)"), or when the user says "continue", "pick up where we left off" or "/handoff resume".
---

# Session handoff

A long session fills its context, and an automatic summary loses the details that matter: why a decision was made,
what already failed, the exact next command. A handoff note is a summary you write deliberately while the details
are still in front of you. The next session reads it, carries on, and clears it.

The note lives in `HANDOFF.md` at the project root (if the project already keeps a plan or notes file with a handoff
section, use that section instead and say so). When the note holds no job, its body is the single line `(empty)`.

## Write mode

Do this while the context still holds the details; don't wait until it is nearly full.

1. **Settle durable things first.** Decisions, preferences and facts that matter beyond the next session belong in
   their lasting home (the project's CLAUDE.md, plan file or memory), not only in the note. Update those first, then
   point to them from the note. The note carries only what's in flight.
2. **Check, don't recall.** Run `git status`, `git log --oneline -5` and `git branch --show-current`, and list any
   background processes, jobs or servers you started (with IDs). Write what you checked, not what you remember.
3. **If HANDOFF.md already holds an unconsumed job**, don't overwrite it silently. Merge both jobs into one note, or
   ask the user which job to keep.
4. **Write the note** using the template below. Keep it under about 40 lines: point to files for detail instead of
   copying them. Name things exactly (paths, commands, commit hashes, function names).
5. **Keep it out of git** unless the user wants it committed. If the project is a git repo and the file is untracked,
   add `HANDOFF.md` to `.git/info/exclude` (local, changes nothing in the repo).
6. **Check the session-start hook** (see Setup). If it is missing, offer once to add it.
7. **Tell the user** in two or three lines what the note says, and that they can now start a fresh session
   (`/clear` or a new terminal) and say "continue".

### Template

```markdown
# Handoff — <YYYY-MM-DD HH:MM>

**Goal:** <the overall task in one line>
**State:** branch `<name>` at `<short hash>`; tree <clean | uncommitted: files and what they hold>

## In progress
<what was being done when the session stopped, and exactly where it stopped>

## Next steps
1. <first action: exact file, command or check>
2. ...

## Decisions and user preferences from this session
- <decision>: <why> (quote the user word for word where the wording matters)

## Don't redo
- <dead end or already-finished step, and why>

## Read first
- <files or docs the next session must read before acting>

## Open questions for the user
- <question, with the options and your recommendation>

## Remind the user
- <running jobs or processes with IDs, things waiting on them>
```

Leave out sections with nothing in them.

## Resume mode

1. **Read HANDOFF.md.** If it reads `(empty)` or doesn't exist, there is nothing to resume: do what the user asks.
2. **If the user asked for something unrelated**, mention in one line that a handoff is waiting and don't touch it.
3. **Check the state against the note**: branch, commit, uncommitted files, running jobs. If anything differs (someone
   committed, files changed, a job finished), say what drifted before acting on the note.
4. **Read the files under "Read first".**
5. **Tell the user in a few lines** what you are picking up, the reminders, and any open questions. Ask the open
   questions now, before the work that depends on them.
6. **Clear the note**: replace its body with `(empty)`, so no later session resumes the same job twice. Its content
   now lives in this conversation.
7. **Continue** with the next steps.

## Setup (once per machine)

A skill can't start itself when a session opens, so add this line to the user-level `~/.claude/CLAUDE.md` (applies
to every project). Offer to add it and ask first; don't edit it without consent:

```markdown
- At the start of every session, if the project has a HANDOFF.md that doesn't read "(empty)", use the handoff skill to resume it.
```
