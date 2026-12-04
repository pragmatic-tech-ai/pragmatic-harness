# Backlog

Every piece of work in this repository is a backlog item: one file here, worked in its own agent session.
Specs say what to build (`docs/specs/`), plans say how (`docs/plans/`), records say what happened
(`docs/records/`), the roadmap says the order (`docs/roadmap.md`), and the backlog says what is next and where
each item stands.

## Items

One file per item: `docs/backlog/<id>-<slug>.md`, ids `B001`, `B002`, ... in creation order, never reused.
Each file starts with this header:

```
# B0NN <title>

- Status: todo | in-progress | blocked | done
- Kind: phase | design | fix | owner | chore
- Session model: sonnet | opus
- Depends on: B0NN, ... | none
- Spec: docs/specs/<spec>.md | none
- Plan: docs/plans/<plan>.md | none
- Branch: <branch> | none
- Records: docs/records/<plan>/ | none
```

Then the sections `## Goal` (what done means), `## Context` (only the files a session must read), `## Resume`
(the exact next step, rewritten at every stop) and `## Log` (one dated line per session: what was done, commits,
tokens spent if known).

`owner` items wait on the owner (a decision, a hand-check, a key, a push). A session never works them; it only
records the owner's answer when given, and then unblocks the items that depend on it.

A roadmap step goes through three kinds of item: a `design` item (Opus: talk with the owner, write the spec, get
"go", write the plan), then one `phase` item per plan (Sonnet implements, Opus reviews), then the live proof inside
that phase item (needs the owner's go for merge, push and deploy).

## Board

| Id | Title | Status | Kind | Depends on |
|---|---|---|---|---|
| B001 | [OpenRouter: Max tokens -1 reserves the model's whole output](B001-openrouter-max-tokens-default.md) | blocked | fix | B002 |
| B002 | [Owner decision: Max tokens -1 default for OpenRouter](B002-owner-max-tokens-decision.md) | blocked | owner | none |
| B003 | [Owner decision: fix the mural stale-text bug in mural itself?](B003-owner-mural-stale-text.md) | blocked | owner | none |
| B004 | [Owner decision: rename folders and app identity to pragmatic-harness?](B004-owner-rename-follow-ups.md) | blocked | owner | none |
| B005 | [Roadmap step 5, Planning: design (spec and plan)](B005-step5-planning-design.md) | todo | design | none |
| B006 | [Roadmap step 5, Planning: build and live proof](B006-step5-planning-build.md) | todo | phase | B005 |

Update this table in the same commit that changes an item's status. Steps 6-8 of the roadmap get their design
items when step 5 is done, so their briefs are written against the code as it then is.

## The manager session

The manager (coordinator) session owns the board, not the code. The owner starts it fresh (`claude` in
`D:\local-llm-harness`, or `/clear`) and says "manage the harness backlog". It:

1. Reads only this README, the board, and the items it is asked about. It does not read code or records.
2. Picks the next item (owner items first if the owner has answered, then the lowest-numbered unblocked `todo`),
   runs the pre-flight check on that item's brief (do the files, symbols and commits it names exist?), fixes the
   brief if it is wrong, and writes the one-line prompt the owner pastes into a fresh item session.
3. Records owner decisions into `owner` items, unblocks dependants, and files new items for anything discovered.
4. Commits backlog changes and stops. It never implements, never dispatches sub-agents, and never runs builds.

## How a session works an item

The owner starts a fresh session (`claude` in `D:\local-llm-harness`, or `/clear`) and says
"work backlog item B0NN". The session then:

1. Reads only this README, `CLAUDE.md`, the item file, and the files the item's Context names. It does not
   re-explore the repo, and does not read other items or old records unless the item names them.
2. Runs the pre-flight check: do the files, branches, symbols and commits the item names exist as described? A wrong
   brief is fixed in the item file first (and reported), before any build work.
3. Sets the item to `in-progress` (board and file), works it, and at every stop rewrites `## Resume`, appends a `## Log`
   line, commits the item file, and says "safe to start a new session".
4. When the Goal is met: records go to `docs/records/<plan>/`, the branch is fast-forward merged into local main,
   the item is set to `done`, and anything discovered is either fixed in the item (no leftovers) or filed as a new
   item with its own id.

## Token-spend rules

Adopted from the dev-kit e2e program's controls (`D:\architecture-agent\dev-kit\docs\superpowers\plans\2026-11-23-wave-2-resume-and-cost-plan.md`,
"Token-spend controls from 2026-11-25"), which the owner approved:

1. **One session per item.** A new item, or a new working day on a long item, starts a fresh session. Long sessions
   re-read their whole history on every turn; the item file carries the state instead.
2. **No sub-agents while implementing.** The session implements inline, task by task from the plan (the
   superpowers executing-plans style, not subagent-driven development). The one exception is a single fresh Opus
   reviewer at the end of the item (or of a large task group), dispatched in the foreground
   (`run_in_background: false`), handed the diff as a file.
3. **Model per step.** Sonnet sessions implement items whose plan already specifies each step, and do mechanical
   work. Opus does design, plan writing, reviews and judgment-heavy debugging. The item's `Session model` says
   which to start; the reviewer is Opus.
4. **One review cycle.** One review of the item's diff, scoped by the plan's Review Focus; one fix pass in which every
   finding, Minors included, is fixed with a test where it is behaviour; one verification pass that rechecks only the
   Critical and Important findings. A further round only if that pass reopens a Critical or Important finding.
5. **One item in flight.** The hive laptop runs one build or test job at a time, and backend and app share files.
6. **Wait without polling.** Long hive runs go to the background and the session waits for the notification;
   no sleep loops. Run the focused filter (`scripts/hive-test.sh -- <filter>`) during work and the full suite
   (`-- --tests`, then `--features llamacpp`) once, at the end.
7. **A daily budget of about 10-12% of the weekly limit** unless the owner names another. When it is used, stop at
   the next clean point (task committed, item file updated).
8. **Short messages.** Tell the owner only when an item is done, blocked, or needs them.
