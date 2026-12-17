## Why

Phase 9 ("Spec test writer step") of `docs/phases/implementation-plan.md`.
Nothing in the workflow proves the code works: the implementer runs only the
tests a task names, writes its own tests (which share its misreadings), and
a phase can reach Complete with a red suite. This change adds a cold test
writer that writes tests from the scrutinized spec before implementation,
and a green gate the phase must pass to advance. The writer tests
observable behaviour only, so a later move to outcome-only specs (parked in
the user's `brainstorm.md`) can build on it unchanged.

## What Changes

- New `agents/test-writer.md` (`phaser:test-writer`, model opus): reads the
  plan phase, the change's proposal, design and spec deltas (never
  tasks.md) and the project's existing tests;
  writes one test per spec scenario, per behavioural acceptance criterion
  and per stated invariant, through public interfaces only; runs a red
  check; returns a test-to-scenario map, red-check classes, baseline
  failures and untestable items with options.
- New `reference/test-gate.md`: the one definition of the test command
  section, the snapshot file and the green-gate pass rule, read by apply,
  review, the implementer and the test writer.
- `commands/propose.md`: Step 2 decides the test command; Step 3 requires a
  `## Test command` section in design.md and keeps scenario tests out of
  tasks.md when a command is recorded.
- `commands/apply.md`: new Step 2 dispatches the test writer (skipped with
  no test command or when a snapshot already exists), walks untestable items
  with the user, snapshots the writer's files as git blobs; new Step 5 runs
  the green gate; Apply notes gains base, tests and green-gate fields; a red
  gate leaves the status line unchanged and stops.
- `agents/implementer.md`: reads the snapshot; may fix harness mechanics in
  writer files but declares every edit; changes an assertion only with a
  sourced artifact, otherwise blocks; passes a failing writer test only
  through code its tasks describe, otherwise blocks; must not return
  `DONE` on a red gate.
- `agents/reviewer.md`: diffs writer files against the snapshot and reports
  undeclared or mislabelled assertion changes as blockers, checking
  against the snapshot's cumulative `## Declared edits`.
- `agents/spec-advisor.md`: told the writer's tests exist and that a block
  is not resolved by editing their assertions.
- `commands/review.md`: re-runs the green gate after fixes; red forces
  verdict `no`; Review notes gains a `green gate:` field.
- README describes the step; version 0.5.8 → 0.5.9.

## Capabilities

### New Capabilities
- `spec-test-writer`: the cold test-writer step, its snapshot, the assertion-ownership rule and the green gate in apply and review.

### Modified Capabilities
- `subagent-steps`: apply records base, tests and green gate in Apply notes and sets Implemented only when the gate is not red; review's verdict is forced to `no` by a red gate and Review notes carries the gate result; isolation covers the new `phaser:test-writer` agent; fixed return blocks names the test-writer block and lets a `harness` deviation cite the code it adapts to.

## Impact

- Created: `agents/test-writer.md`, `reference/test-gate.md`.
- Edited: `commands/propose.md`, `commands/apply.md`, `commands/review.md`,
  `agents/implementer.md`, `agents/reviewer.md`, `agents/spec-advisor.md`,
  `README.md`,
  `.claude-plugin/plugin.json`.
- Unchanged, verified at propose time and re-checked by task 7.1:
  `commands/stun.md` dispatches only on the status value (Planned …
  Reviewed) and reads the change id from the status parenthetical; this
  change adds no status value and leaves the status line's shape as it is,
  so stun's table still holds. `commands/archive.md` reads only the
  `criteria:` field of `**Review notes:**` and never `**Apply notes:**`;
  the new fields are appended after existing ones, so its parsing still
  holds.
- No commits: snapshots use `git hash-object -w` (an object write, not a
  commit), so "nothing in the plugin commits" still holds.
- Projects whose changes predate 0.5.9 have no `## Test command` section;
  they are treated as having no test command and behave as today.
