## Why

Phase 10 of `docs/phases/implementation-plan.md` ("/phaser:blast
outcome-only track"). Phaser today controls both the outcome and the
implementation: propose pins paths, names and signatures so Sonnet can type
them, and scrutiny and review enforce that pinning. The user's goal is
control of the outcome, not prescribing how code is written. `/phaser:blast`
adds a second track where the spec pins only what must be true and an Opus
implementer decides how, while `/phaser:stun` and the existing track stay
exactly as they are.

## What Changes

- New `/phaser:blast` command: same arguments, phase selection and stop
  conditions as `/phaser:stun`; records `**Track:** blast` on the phase and
  dispatches the matching step with the existing `--stun` chaining flag.
- The track is recorded in the plan file as a `**Track:** blast` line
  directly after `**Defined:**` (no line = the existing track). Every step
  reads it, so manual step runs and re-runs stay on the phase's track.
  `/phaser:stun` refuses a blast phase past Planned; blast refuses a
  stun-track phase past Planned.
- New shared `reference/blast-track.md`: the pinned categories, what each
  role does differently on blast, the implementer's decision-log format and
  the no-test-command warning. Commands read it when the Track line says
  `blast`; apply, scrutinize and review pass its absolute path to their
  subagents with a `Track:` prompt line, on blast only.
- Pinned categories on blast: behaviour (spec scenarios), external
  contracts, the public entry point each scenario is tested through (the
  user's choice in propose), irreversible data changes, new dependencies,
  security boundaries, stated invariants, and every entry under the phase's
  "Constraints / early decisions".
- On blast: propose pins only those categories and asks the user only about
  them; scrutiny judges whether the outcome is pinned well enough to test
  and review against; apply dispatches the implementer on Opus, which owns
  unpinned choices, logs significant ones under a new `DECISIONS:` block
  section and blocks only on pinned categories; review judges against
  scenarios, criteria, tests, invariants and pinned categories, not paths
  and names.
- Decision record: apply writes the implementer's decisions into the
  change's design.md under `## Implementation decisions` and adds
  `decisions: <n>` to the Apply notes; archive notes the track and count in
  the phase log.
- No test command on blast: the run continues with a warning at the start
  of apply and in the Apply notes.
- `/phaser:plan` hand-off names both drivers, and the five step commands'
  descriptions and invocation notes name `/phaser:blast` as a driver.
- README describes the two tracks; version 0.6.0.

## Capabilities

### New Capabilities
- `blast-track`: the `/phaser:blast` driver, the Track line, the shared
  blast reference, and how propose, scrutinize, apply, the implementer, the
  spec advisor, review and archive behave on the blast track.

### Modified Capabilities
- `stun-harness`: stun refuses a blast-track phase past Planned (new
  requirement); `/phaser:blast` joins the not-model-invocable rule.
- `plan-interview`: the hand-off names both `/phaser:stun` and
  `/phaser:blast`.
- `subagent-steps`: the implementer runs on Opus on the blast track; its
  return block carries `DECISIONS:` on the blast track only; apply's Apply
  notes gain `decisions: <n>` and the no-test-command warning on blast.

## Impact

- New: `commands/blast.md`, `reference/blast-track.md`.
- Edited: `commands/stun.md`, `commands/plan.md`, `commands/propose.md`,
  `commands/scrutinize.md`, `commands/apply.md`, `commands/review.md`,
  `commands/archive.md`, `agents/scrutinizer.md`, `agents/implementer.md`,
  `agents/spec-advisor.md`, `agents/reviewer.md`, `README.md`,
  `.claude-plugin/plugin.json`.
- Unchanged (verified against the code): `agents/test-writer.md` and
  `reference/test-gate.md` — the writer already tests only observable
  behaviour through what design.md pins, and the test command section and
  green gate are track-independent. `commands/aim.md` and
  `commands/clean.md` are untouched.
- Existing plan files: phases with no Track line behave exactly as on
  0.5.9.
