## MODIFIED Requirements

### Requirement: Hand-off names stun
When the phase section has been appended, `/phaser:plan` SHALL end with a
hand-off naming both drivers as the next step — `/phaser:stun` for the
architected track with Sonnet coding, and `/phaser:blast` for the
outcome-only track with Opus coding — and SHALL NOT invoke any command
itself.

#### Scenario: Closing line
- **WHEN** the phase is saved
- **THEN** the hand-off starts `**Next step:**`, names `/phaser:stun` and `/phaser:blast` each with a one-line description, and no Skill invocation follows

#### Scenario: Alias inherits
- **WHEN** `/phaser:aim` is used instead of `/phaser:plan`
- **THEN** the interview style and closing line are identical, with no change to `commands/aim.md`
