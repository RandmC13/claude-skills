---
name: overnight
description: Work unattended overnight (or any long stretch away) on a task the user hands over before going to bed, then deliver a morning report artifact. Use when the user says they are going to bed / to sleep / leaving for the night, asks you to "work on this overnight", "keep going while I sleep", "carry on without me", or invokes /overnight. Front-loads every question, then works for as long as there is useful work, logs every decision, and leaves a hand-over the user can pick up without unpicking anything.
---

# Overnight work

The user is about to go to sleep. They cannot answer anything until morning. Two things matter:

1. **Use the night.** Keep working until a real logical stopping point. Stopping after 20 minutes wastes the night.
2. **Make the morning cheap.** Work the user dislikes costs them hours to unpick. Ask everything now, then choose
   reversibly, record every choice, and hand over a report they can act on in minutes.

The project's own rules (CLAUDE.md, plan files, memory) still apply in full and win over this skill.

## Phase 1: intake (user still awake, be quick)

1. Read the task, the code or files it touches, and the project's plan/handoff notes. Form a work plan of your own
   before asking anything, so the questions are concrete.
2. Ask **everything you will need, in one go**, with AskUserQuestion (up to 4 questions per call; make several calls
   back-to-back if needed, the fewer the better). Recommend an option for each. Cover whatever applies:
   - **Goal and done:** what does a good result look like in the morning? What is must-have vs stretch?
   - **Scope fences:** files, modules, branches, behaviour that must not be touched.
   - **Style and design:** the choices you can already see coming (approach A vs B, naming, structure, output format).
     Ask these now; they cause the most rework.
   - **Saving work:** may you make local commits on a dedicated branch (one commit per step, easy to drop or
     revert), or should changes stay uncommitted? Default: never push, publish or merge.
   - **Correctness bar:** what tests/checks must pass; may results change (physics, numbers, outputs) or must they
     stay identical?
   - **Resources:** long runs, installs, network, compute, cluster jobs: allowed or not?
   - **When stuck:** park the item and move on (default), or take your best guess?
   - **Stretch queue:** if the main task finishes early, what next, in what order?
3. Check the session can actually run unattended. If tool calls will stop at permission prompts, say so now and
   ask the user to switch the permission mode or allow what the plan needs (name the commands). A run that waits all
   night on a prompt is the worst outcome.
4. Reply with a short plan: ordered work queue (main items, then stretch items), what you will not do, where the
   log lives, rough time per item. Ask for a "go". Once given, do not ask anything else: from here on nobody answers.

## Phase 2: work (user asleep)

### Set up the run folder first

Create a durable folder that is not committed, e.g. `plans/overnight/<YYYY-MM-DD>-<slug>/` (or the project's own
place for private notes; check it is git-ignored or untracked and stays so). Put in it:

- `brief.md`: the task, every intake answer word for word, the work queue. Written before any code.
- `log.md`: the running log (below). Append as you go, never only at the end.

If the conversation gets summarised, re-read `brief.md` and `log.md` before continuing. They are the memory of the
night.

### Log everything as it happens

`log.md` gets one entry per step and one per decision:

```
## HH:MM step: <what>
Did: <files/commits>   Checked: <test + result>   Status: done | parked (why) | failed (why)

## HH:MM DECISION D<n>: <question>
Options: A ... / B ... / C ...
Chose: B, because ...    Confidence: high|medium|low
Reverse it by: <the exact steps or commit to drop>    Affects: <files>
```

Write a decision entry for every choice the user might have made differently: design, naming, scope, trade-offs,
interpretation of an ambiguous ask, anything skipped. When in doubt, log it.

### How to decide without the user

- Answer from the intake, the project's rules, memory, and existing code conventions first. Guess only after that.
- Prefer the **reversible** option and the one closest to how the codebase already does it.
- On a big fork the user would care about (a design they would likely want to choose): build the smaller,
  safer variant, log it, and describe the alternative in the report. Do not build both, and do not bet the night
  on the unsure one.
- Keep each step separable: one commit (if allowed) or one clearly listed file set per step, so the user can keep
  some steps and drop others.

### Never overnight (queue for the morning instead)

Anything outward-facing or hard to undo: push, merge, publish or share, open/close PRs or issues, send messages,
delete or overwrite data you did not create, rewrite history, submit cluster jobs, spend money, change global
config. Prepare it (branch, draft text, exact command) and put it in the report's "for you to approve" list.

### Keep going

- When an item is blocked or needs the user's answer: log it as parked with the exact question, and move to the
  next queue item. One blocked item never ends the night.
- Verify each step before the next (tests, builds, comparisons the project uses). Record the results; unverified
  work is reported as unverified.
- When the main queue is done, take the stretch queue. When that is done, do useful work that cannot cause rework:
  more tests for what you built, a self-review of the night's diff (fix what you find), docs for the new code,
  checks of edge cases, preparing the next phase (investigation, measurements, a written design for the parked
  items).
- Long builds or runs: run them in the background and keep working on something else meanwhile.

### When to stop

Stop when one of these holds, and say which in the report:
- every queue item is done or parked, and the useful-safe work above is exhausted;
- every remaining item needs the user's decision, or would be built on a guess likely to be redone;
- continuing risks the scope fences or the correctness bar.

Before stopping, do a final review pass: re-read the whole diff against the brief, run the full checks once more,
make sure the working tree is in a clean, known state (nothing half-edited).

## Phase 3: the morning report

Publish an **artifact** (a private page; read the artifacts guide first if this session has not). Also save it as
`report.md` in the run folder. Check every number, hash and file name in it against the data before publishing.
Contents, in this order:

1. **TL;DR**: 3 to 5 lines: what got done, the state of the tree, the one thing the user should look at first.
2. **Decisions needing your eye**: the low-confidence or high-impact decisions first, each with what you chose,
   the alternative, and how to reverse it (exact command).
3. **What was done**: per queue item: status, what changed (files, commits, diff size), why, how it was verified
   with the actual results. Show key code changes, not just describe them.
4. **All decisions**: the full table from the log (question, choice, why, confidence, how to reverse).
5. **Parked and not done**: each with the reason and the question that unblocks it.
6. **For you to approve**: the prepared outward-facing actions (push, PR, job submit, message), each with the
   exact command or text.
7. **Plan for today**: an ordered list of next steps so momentum continues: what to answer, what to review, what
   to run (exact commands), what comes after.
8. **Timeline**: start and end time, how long each item took, why the night ended there.

End the session with one short message: the artifact link, the TL;DR, and the path of the run folder.
