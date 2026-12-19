## Context

See proposal.md for why. Today every step assumes one track. A phase's
progress lives only in its status line (`Planned` → … → `Complete`), whose
parenthetical every step parses for the change id. The steps chain under a
`--stun` driver flag that each strips from `$ARGUMENTS` first. Subagents
cannot resolve `${CLAUDE_PLUGIN_ROOT}`, so Phase 9 passed the absolute path
of `reference/test-gate.md` in their prompts. `agents/implementer.md`
carries `model: sonnet`, but apply always names the model on the Agent
call, which overrides it.

Verified: `agents/test-writer.md` and `reference/test-gate.md` need no
changes. The writer tests only observable behaviour through what
proposal.md and design.md pin, and on blast the pinned entry points
(Decision 4) give it that. The test command section and the green gate do
not depend on the track.

## Goals / Non-Goals

**Goals:**
- A blast-track phase runs end to end with only the pinned categories
  prescribed, and leaves specs, tests and a decision record behind.
- A phase with no Track line behaves exactly as on 0.5.9.

**Non-Goals:**
- A new status value, a second state machine, or a per-project default
  track.
- Separate blast copies of any command or agent.

## Decisions

1. **Track stored as a `**Track:** blast` line in the phase header.**
   Blast inserts it after `**Defined:**`; steps recognise it anywhere
   between the phase heading and the first `###`, because apply later
   inserts its notes line directly after `**Defined:**`. Absent means the
   stun track.
   (My call.) Rejected: encoding it in the status parenthetical, because
   every step parses the change id from it, so all five steps' parsing
   would change. Rejected: storing it in the change's `.openspec.yaml`,
   because no change exists at Planned, when the track is chosen.

2. **Blast chains with the existing `--stun` flag.** blast.md writes the
   Track line, then dispatches with stun's table and `--stun`. The steps
   read the track from disk, not from a flag. (My call.) Rejected: a new
   `--blast` flag, which would add a second flag to strip in every step,
   and a manual step run would forget the track.

3. **One shared `reference/blast-track.md`** holding the pinned categories,
   each role's rules, the decision-log format and the warning text.
   Commands read it with `${CLAUDE_PLUGIN_ROOT}` when the Track line says
   `blast`. Apply, scrutinize and review add
   `Track: <absolute path>` to subagent prompts, on blast only. The user
   chose this. Rejected: an inline "On the blast track" section in each of
   seven files, because the category list would be copied five times and
   drift.

4. **Pinned entry points.** On blast, propose pins the public entry point
   (CLI command, endpoint, exported function) each scenario is tested
   through, so the cold test writer can still reach the code. The user
   chose this. Rejected: pinning nothing extra, which leaves internal
   features without cold tests and makes the reviewer the only check.

5. **Stun at Planned clears a blast Track line.** At Planned nothing has
   been built on the track yet, so switching is free. Past Planned, each
   driver refuses the other track's phase. (My call.) Rejected: refusing at
   Planned too, which would strand a phase whose blast propose was stopped
   before it changed the status.

6. **Same implementer agent, track in the prompt.** On blast, apply
   dispatches `phaser:implementer` with `model: opus` and a `Track:` line;
   the agent file gains a short paragraph telling it to follow the
   reference's Implementer section in place of "Follow the spec exactly"
   and "Do NOT improvise" when that line is present. The same goes for the
   scrutinizer, reviewer and spec advisor. (My call.) Rejected: separate
   `blast-*` agent files, which duplicate isolation, read and return rules.

7. **Decision record in design.md.** Apply appends the implementer's
   `DECISIONS:` lines, dated, under `## Implementation decisions` in the
   change's design.md, so they archive with the change. It adds
   `; decisions: <n>` to the Apply notes. Archive reads the Track line and
   that count for the phase log. (My call.) Rejected: `docs/decisions.md`,
   which is the project's long-lived reasons log, not a per-change record.
   Rejected: a separate `decisions.md` in the change, an artifact the
   spec-driven schema does not know about.

8. **`commands/apply.md` keeps `model: sonnet`.** The main session only
   relays and records; the Opus pin binds on the Agent call. (My call.)

9. **The stun-track text is not reworded.** Each blast hook is an added
   paragraph that begins "On a blast-track phase" or "When your prompt
   carries a `Track:` line". Existing sentences stay unchanged except
   where a sentence lists fields (Apply notes, return block) and gains a
   blast-only clause, and for Decision 10. (My call; it is what acceptance criterion 5 checks.)

10. **The five step commands name `/phaser:blast` as a driver.** Their
    descriptions and invocation notes gain "or `/phaser:blast`", so a
    blast dispatch is not refused. The user chose this in scrutiny; it is
    the one wording change to stun-track lines, and changes no behaviour.
    Rejected: a sentence in blast.md only, because the skill listing would
    still say stun only.

11. **An exported-function entry point is pinned with its module path.**
    The user chose this in scrutiny, so the cold test writer can import
    it. Rejected: preferring CLI or endpoint entry points without pinning
    the module, which leaves the import unknown when a function is
    unavoidable.

12. **Version 0.6.0.** A second track is a feature-level addition. (My
    call.)

## Pinned outcomes

Not applicable: this change runs on the stun track.

## Risks / Trade-offs

- [An Opus implementer costs more than Sonnet] → It is the point of the
  track; README says when to pick each.
- [Without a test command the reviewer is the only check] → A warning at
  apply and in Apply notes, per the phase constraint.
- [The implementer logs too little] → The reviewer reports a significant
  choice that is visible in the diff but not logged as a should-fix.
- [A step misses the Track line and silently runs stun rules] → Every
  touched step reads the line in its Step 1, and fixture test J checks the
  whole run.

## Migration Plan

None. Phases with no Track line are unaffected. Users get blast after
`/plugin update phaser@krusetech` to 0.6.0.

## Test command

Command: none

## Appendix A: `reference/blast-track.md` text

Task 1.1 writes this file verbatim (the text between the fences).

````markdown
# Blast track

The outcome-only track. A phase is on it when its header in the plan file
(between the `## Phase N` heading and the first `###` heading) carries the
line `**Track:** blast`. With no
such line the phase is on the stun track and nothing in this file applies.
Only `/phaser:blast` and `/phaser:stun` write or remove the line.

The spec pins what must be true. The implementer, on Opus, decides how to
build it and logs its significant choices.

## Pinned categories

On this track the spec pins exactly these, and nothing else:

1. Behaviour: the spec scenarios and the phase's acceptance criteria.
2. External contracts: APIs, CLI interfaces, file formats, stored data
   shapes and any other surface outside callers rely on.
3. Test entry points: the public entry point (CLI command, endpoint,
   exported function) each scenario is tested through. An exported
   function is pinned together with the module path it is imported from.
4. Irreversible data changes.
5. New dependencies.
6. Security boundaries: authentication, authorization, visibility rules,
   secrets.
7. Invariants the phase states.
8. Every entry under the phase's "Constraints / early decisions".

Internal file layout, internal names and signatures, module structure and
algorithms belong to the implementer.

## Propose

- Make, and put to the user, only decisions in the pinned categories.
  Never decide or ask about internal paths, names, signatures or module
  layout.
- Write each task as an outcome to reach plus how to verify it, naming
  only pinned items: "`app export --csv` writes one row per order with
  the columns in the spec; verify by running it on the fixture data" —
  not "add `exportCsv()` to `src/export.ts`".
- Add a `## Pinned outcomes` section to design.md listing every pinned
  item as `- <category>: <item>`, with each test entry point named, and
  for an exported function the module path it is imported from.
- Record rejected alternatives for pinned decisions only.
- Write the `## Test command` section as on the stun track.

## Scrutinizer

- Do not apply the angle "Is every task truly decision-free for a
  smaller implementing model?" and never flag a task for leaving the
  implementer a choice.
- Instead flag: a scenario or acceptance criterion too vague to test or
  review against; a pinned category the change touches but the spec
  leaves silent; a scenario with no pinned public entry point to test it
  through; a task or design decision that pins an internal choice outside
  the pinned categories (recommend dropping it).
- Every other angle applies as written.

## Implementer

- Two rules of engagement under Work, "Follow the spec exactly" and "Do NOT
  improvise", do not apply. Meet every pinned outcome exactly. Everything
  else is your call: where code lives, internal names, structure, approach.
  You may refactor code your work touches. Do not add behaviour the spec
  does not ask for.
- The first paragraph of Block applies only to pinned items. An
  ambiguity or a collision with the code over something the spec does not
  pin is your choice to make and log under `DECISIONS`.
- Never block on an unpinned choice. Log each significant one under
  `DECISIONS:` as `- <task id>: <choice> — because <one-line reason>`.
  Significant means where new code lives, a new internal interface or
  data shape, an approach chosen over a plausible alternative, or reuse
  versus new code. Local names and formatting are not logged. List every
  significant choice made since you were dispatched, including those made
  before an earlier `BLOCKED` reply.
- Return `BLOCKED` when a pinned outcome cannot be met; when your work
  would add a dependency, change data irreversibly, cross a security
  boundary or change an external contract that the spec does not pin; or
  when a writer-authored test can pass only by changing its assertion.
  Name which on the `Needed:` line.
- `DEVIATIONS` still records departures from pinned items and edits to
  writer-authored tests. Choices go under `DECISIONS`, not there.
- Add this section to your return block, directly after `DEVIATIONS:`:

  ```
  DECISIONS:
  - <task id>: <choice> — because <one-line reason>
  (none only when you made no significant choice)
  ```

## Spec advisor

- A block that names an unpinned dependency, irreversible data change,
  security boundary or external contract is always `ESCALATE`. Under
  `SPEC UPDATES NEEDED`, list a `- <category>: <item>` line to add to
  design.md's `## Pinned outcomes` for the option the user picks, so the
  approval survives a re-apply.
- Any other block is `RESOLVED` only when the spec answers it. When the
  question is an implementation choice the spec does not pin, return
  `RESOLVED` telling the implementer the choice is its own, to make and
  log under `DECISIONS`. Never pick the choice for it.

## Reviewer

- In place of the bullet "Is every task in the spec actually implemented,
  and implemented as specified (paths, names, contracts, behaviors)?",
  judge whether every item in design.md's `## Pinned outcomes` is met.
  Then judge each scenario and acceptance criterion against the diff,
  together with the writer-authored tests and the invariants.
- Never report an internal path, name or structure as a deviation from
  the spec.
- An added dependency, irreversible data change, security boundary
  crossing or external contract change is a blocker when
  `## Pinned outcomes` does not cover it.
- A significant choice visible in the diff with no line under design.md's
  `## Implementation decisions` is a should-fix. Its recommended remedy
  adds that line.
- Axis 2, code quality, applies as written.

## Apply

- Dispatch the implementer with `model: opus`.
- When the change has no test command, tell the user before dispatching
  the implementer: "This change has no test command, so on the blast track
  the reviewer's judgement is the only check on the implementer." Record
  `<tests>` on the Apply notes line as `skipped (no test command —
  reviewer is the only check)`.
- After the implementer returns `DONE`, append each `DECISIONS:` line,
  prefixed with today's date, under a `## Implementation decisions`
  heading at the end of the change's design.md. Create the heading if it
  is absent; on a re-apply, append below the earlier lines. Report the
  lines to the user. End the Apply notes line with `; decisions: <n>`,
  where `<n>` is this apply's count.
- When the green gate is red, name `/phaser:blast` in place of
  `/phaser:stun` in the message about the next run.
````

## Appendix B: `commands/blast.md` text

Task 2.1 writes this file verbatim (the text between the fences).

````markdown
---
description: "Drive the current phase from Planned to Complete on the outcome-only track: the spec pins what must be true, Opus decides how to build it and logs its choices (run in accept-edits or auto mode for unattended apply)"
argument-hint: "[optional: scope] [optional: openspec change id]"
model: opus
disable-model-invocation: true
---

# phaser:blast — Drive the phase to Complete, outcome-only

You dispatch ONE step, exactly as `/phaser:stun` does, after putting the
phase on the blast track. The step you dispatch chains to the next one
itself until the phase is Complete or something stops the run. The track
rules live in `${CLAUDE_PLUGIN_ROOT}/reference/blast-track.md`; each step
reads them from there.

> The apply step runs unattended. For the run to proceed without stopping at
> every file write, the user should be in accept-edits or auto mode.

**The plan file is the state machine. Never decide the next step from memory.**

## Step 1: Resolve the plan file and the target phase

Read `${CLAUDE_PLUGIN_ROOT}/commands/stun.md` and follow its Step 1 and
Step 2 exactly, treating `$ARGUMENTS` as its arguments, except its Track
guard bullet, which Step 2 below replaces.

## Step 2: Put the phase on the blast track

Read the target phase's header (between its `## Phase N` heading and its first `###` heading) from disk now.

- If it carries `**Track:** blast`, go to Step 3.
- If it has no Track line and its status is Planned, insert the line
  `**Track:** blast` directly after its `**Defined:**` line, then go to
  Step 3.
- If it has no Track line and its status is past Planned, stop without
  dispatching anything. Tell the user the phase is on the stun track and
  to continue it with `/phaser:stun`.

## Step 3: Dispatch once

Follow Step 3 of `stun.md` exactly: read the status line from disk, invoke
the single matching command from its table via the Skill tool with
`--stun` and the resolved plan file path, then stop. Print nothing after
the dispatch. Stop conditions are owned by the steps, as in `stun.md`.
````
