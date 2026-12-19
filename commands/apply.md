---
description: "Step 4 of 6 — Write tests from the scrutinized OpenSpec change in a cold subagent, then implement it in an isolated subagent: exactly as specified with no architectural decisions on the stun track, or to the pinned outcomes with logged decisions on the blast track (invoke only when the user asks, as the user-confirmed hand-off from /phaser:scrutinize, or when driven by /phaser:stun or /phaser:blast)"
argument-hint: "[optional: openspec change id, defaults to the phase's active change] [optional: plan file path]"
model: sonnet
---

> Invocation note: this command is only ever run by the user directly, as a
> user-confirmed hand-off from `/phaser:scrutinize`, or when driven by
> `/phaser:stun` or `/phaser:blast`. Never invoke it on your own initiative.

# phaser:apply — Implement the spec

The tests come first, from the `phaser:test-writer` subagent, pinned to
Opus, which works from the spec alone. The implementation then happens
in the `phaser:implementer` subagent, pinned to Sonnet regardless of
your session model (Opus on a blast-track phase, see Step 1). Your job here is to dispatch them, relay anything
they need from the user, run the green gate, and record the outcome.

## Step 1: Preflight

- Note whether the literal token `--stun` is present in `$ARGUMENTS`, then
  remove it from `$ARGUMENTS` before parsing anything else. It is a driver
  flag, never a change id, scope or path.
- If what remains of `$ARGUMENTS` carries a path to an existing
  `implementation-plan*.md`, use that as the plan file and skip the
  resolution bullets below.
- Resolve the plan file: `docs/phases/implementation-plan.md`, or a scoped
  `docs/phases/implementation-plan-<scope>.md`. With several plan files, use
  the one whose status line references the change id in `$ARGUMENTS`; with
  no id given, ask which plan/scope.
- Legacy location: if no plan file exists in `docs/phases/` but an
  `implementation-plan*.md` sits at the repo root, offer to `git mv` it into
  `docs/phases/` (creating the dir) before continuing.
- Target phase: the one whose status line references the change id in
  `$ARGUMENTS`; with no id given, the highest-numbered phase with status
  "Scrutinized". If there is none, ask which phase to apply.
- If that phase's status is "Implemented" for this change id, this is a
  re-apply: continue without the warning below.
- Otherwise, if that phase's status is not "Scrutinized", warn the user that the spec
  has not been through `/phaser:scrutinize` and ask whether to proceed anyway.
- Record the base: `git rev-parse HEAD` now, before any changes — the review
  step diffs from it. If the status line already carries a base (a re-apply
  after review), or the phase's `**Apply notes:**` line carries
  `base <sha>` (a re-apply after a red green gate), keep that one.
- Read `${CLAUDE_PLUGIN_ROOT}/reference/test-gate.md`, then only the
  `## Test command` section of `openspec/changes/<id>/design.md`, and
  note whether the change has a test command. Resolve the absolute path
  of that `test-gate.md`; it is the `<test gate>` you pass to both
  subagents.
- Note whether the target phase's header (between its `## Phase N` heading and its first `###` heading) carries `**Track:** blast`.
  If it does, read `${CLAUDE_PLUGIN_ROOT}/reference/blast-track.md` and
  resolve its absolute path; it is the `<blast track>` path, and Steps 3,
  4 and 6 follow its Apply section where they say so.

## Step 2: Write the tests

Skip this step when the change has no test command (tests: `skipped (no
test command)`), or when `openspec/changes/<id>/test-snapshot.md` already
exists — a re-apply keeps the tests and snapshot it has (tests: `kept
from earlier apply`).

Otherwise dispatch the `phaser:test-writer` subagent via the Agent tool
with `model: opus`, `subagent_type: phaser:test-writer`, and exactly this
prompt. Note the agent name/id the call returns:

```
Change id: <id>
Plan file: <path>
Phase: <N>
Test gate: <test gate>
Follow your agent definition and return your block.
```

If `UNTESTABLE` is above 0, walk its items ONE at a time via the
**decision protocol** in `${CLAUDE_PLUGIN_ROOT}/reference/decision-protocol.md`
(read it first), using the options the writer supplied. For each choice
that states a behaviour, write it into the spec delta and Requirement
that option names, attributed to the user. "Accept untested" changes
nothing. "Stop" ends this command now, after the cleanup below. When the
walk is done and any spec delta changed, SendMessage the test writer,
using the name/id its Agent call returned:

```
Spec updated for: <each item reference>
Write tests for them and return your full block.
```

Walk any new `UNTESTABLE` items the same way. Count the items accepted
untested.

Report the `RED CHECK` result to the user: the count of each class, and
every `harness`, `passing` and `not run` line in full. If the block
reads `RED CHECK: not run`, put it to the user as `test-gate.md` says
before going on; "Stop" ends this command now, after the cleanup below.

On either "Stop" in this step, no snapshot exists yet, so the writer's
files would be mistaken for old tests by the next apply. List every path
under the writer's `FILES` to the user, delete those files (the writer
created them in this run), then report where the phase stands and do not
continue.

Take the snapshot: for each path under `FILES`, run
`git hash-object -w <path>`, and write
`openspec/changes/<id>/test-snapshot.md` in the shape `test-gate.md`
gives, with the `MAP` lines under `## Map`, the `BASELINE FAILURES`
lines under `## Baseline failures`, and `- none` under
`## Declared edits`. Never commit.

## Step 3: Dispatch the implementer

Dispatch the `phaser:implementer` subagent via the Agent tool with
`model: sonnet`, `subagent_type: phaser:implementer`, and exactly this prompt.
Note the agent name/id the call returns — that is the handle you resume it
with in Step 4:

```
Change id: <id>
Plan file: <path>
Phase: <N>
Base SHA: <sha>
Test gate: <test gate>
Follow your agent definition and return your block.
```

On a blast-track phase, dispatch with `model: opus` instead, and add the
line `Track: <blast track>` after the `Test gate:` line. When the change
has no test command, first give the user the warning the Apply section
of `blast-track.md` gives. On the stun track send the prompt exactly as
shown.

## Step 4: Relay anything it is blocked on

The implementer returns `VERDICT: DONE` or `VERDICT: BLOCKED`. Subagents
cannot spawn subagents, so every escalation is relayed by you.

On `BLOCKED`, dispatch the `phaser:spec-advisor` subagent via the Agent tool
with `model: opus`, `subagent_type: phaser:spec-advisor`, and exactly this
prompt:

```
Change id: <id>
<the implementer's BLOCKED ON block, verbatim>
Classify and return your VERDICT block.
```

On a blast-track phase, add the line `Track: <blast track>` after the
`Change id:` line.

Then, on the advisor's verdict:

- `RESOLVED` — SendMessage the advisor's resolution to the implementer, using
  the name/id its Agent call returned (run ListAgents if you are unsure which
  handle addresses it), so it resumes from the blocked task with its context
  intact.
- `ESCALATE` — put the decision to the user via the **decision protocol** in
  `${CLAUDE_PLUGIN_ROOT}/reference/decision-protocol.md` (read it first). The
  conflict is what the spec says vs what the code actually looks like; the
  options are the advisor's, its recommendation first. Then SendMessage the
  user's choice to the same implementer handle so it resumes.

Repeat this loop until the implementer returns `DONE`. Never resolve a
BLOCKED item yourself — spec gaps at this stage are findings, not license to
architect.

## Step 5: Run the green gate

When the change has a test command, run the green gate in `test-gate.md`
from the repo root and report its result. Otherwise the result is
`skipped`. On `not run`, put it to the user as `test-gate.md` says.

## Step 6: Record the outcome

Report the implementer's `TASKS` count and every line under `DEVIATIONS`.

Insert or replace, directly after the target phase's `**Defined:**` line, an
`**Apply notes:**` line:

`**Apply notes:** <YYYY-MM-DD>; base <sha>; tests: <tests>; green gate: <result>; deviations: <deviations>`

where `<tests>` is `skipped (no test command)`, `kept from earlier apply`,
or `<n> written (red <n>, harness <n>, passing <n>, invariant <n>, not
run <n>); untestable accepted <n>`; `<result>` is the Step 5 result; and
`<deviations>` is `none` if `DEVIATIONS` was empty, or `<n> — <line>;
<line>` listing each `DEVIATIONS` line otherwise. If the phase section
already carries an `**Apply notes:**` line, replace it rather than adding
a second.

On a blast-track phase, before writing that line, append the
implementer's `DECISIONS:` lines to design.md and report them as the
Apply section of `blast-track.md` says. Use its `<tests>` wording when
the change has no test command, end the Apply notes line with
`; decisions: <n>`, and name `/phaser:blast` in place of `/phaser:stun`
in the red-gate message below.

If `test-snapshot.md` exists, append to its `## Declared edits` section
each `DEVIATIONS` line that names a path under its `## Files`, prefixed
with today's date, replacing a lone `- none`. Never remove a line from
that section.

If any escalation happened in Step 4, apply every item the advisor listed
under `SPEC UPDATES NEEDED` to the OpenSpec artifacts now, so the spec records
the decision the user made; `/phaser:review` judges the code against it.
Attribute that decision to the user, never to yourself.

If the green gate is `red`, or the user chose "Stop" on a `not run`,
leave the status line as it is. Tell the user the phase did not advance,
name each failing test or the reason the suite did not run, and say that
the next
`/phaser:apply` (or `/phaser:stun`) re-dispatches the implementer against
the same tests from the recorded base. There is no hand-off under either
mode; end here.

Otherwise update the phase status line in the plan file to
`**Status:** Implemented (<change id>, base <sha>)`.

## Step 7: Hand off

> **Next step:** `/phaser:review <change id>` — senior review of the phase's
> changes. Want me to kick it off now?

If the user answered any decision in this step with a request to stop, do not
chain under either mode: report where the phase stands (plan file, phase
number, current status line) and end.

Otherwise, if `--stun` was in `$ARGUMENTS`, do not ask: invoke
`/phaser:review <change id> --stun <plan file>` via the Skill tool now, passing
the plan file path this command resolved. If `--stun` is absent and the user
says yes, invoke `/phaser:review <change id>` via the Skill tool; if not, leave
the reminder as the final line.
