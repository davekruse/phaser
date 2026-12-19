## ADDED Requirements

### Requirement: Track guard
Before dispatching, `/phaser:stun` SHALL read the target phase's
`**Track:**` line. When it reads `blast` and the status is past Planned,
stun SHALL stop without dispatching and say the phase is on the blast track
and to continue it with `/phaser:blast`. When it reads `blast` and the
status is Planned, stun SHALL remove the line and dispatch as usual.

#### Scenario: Blast phase past Planned
- **WHEN** `/phaser:stun` runs on a phase with `**Track:** blast` and status Proposed
- **THEN** it dispatches nothing and names `/phaser:blast`

#### Scenario: Blast phase still Planned
- **WHEN** `/phaser:stun` runs on a phase with `**Track:** blast` and status Planned
- **THEN** the Track line is removed and `/phaser:propose <N> --stun <plan file>` is dispatched

## MODIFIED Requirements

### Requirement: Not model-invocable
`/phaser:stun` and `/phaser:blast` SHALL carry
`disable-model-invocation: true`; only the user starts a run.
`/phaser:plan` and `/phaser:aim` SHALL keep theirs; it SHALL be absent from
propose, scrutinize, apply, review and archive so the chain can invoke
them.

#### Scenario: Model cannot start a run
- **WHEN** a command's hand-off is reached with no `--stun` flag
- **THEN** no command invokes `/phaser:stun` or `/phaser:blast` on its own
