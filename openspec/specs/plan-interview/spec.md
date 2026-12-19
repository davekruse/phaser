# plan-interview Specification

## Purpose

Defines how `/phaser:plan` (and its alias `/phaser:aim`) gathers a phase definition from the user and what it names as the next step once the phase is recorded.

## Requirements

### Requirement: Interview through the decision protocol
`/phaser:plan` SHALL open with a prose question about what the phase should
accomplish. After that, whenever it can propose candidate answers (goal
wording, requirements, out-of-scope items, dependencies, acceptance
criteria, splitting a too-large phase), it SHALL present them through the
decision protocol as one AskUserQuestion per message, using `multiSelect`
where the candidates are not mutually exclusive, and SHALL fall back to a
prose question only when it cannot enumerate candidates.

#### Scenario: Opening question
- **WHEN** `/phaser:plan` or `/phaser:aim` starts with no seed topic
- **THEN** its first message is a prose question about the phase's purpose, not a picker and not a draft

#### Scenario: Requirements as a picker
- **WHEN** the interview has enough context to propose candidate requirements
- **THEN** they arrive as one multi-select AskUserQuestion, with the user free to add others via the built-in "Other"

#### Scenario: One question per message
- **WHEN** the interview needs several things settled
- **THEN** each arrives in its own message; no message bundles two decisions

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

### Requirement: Companion docs default away from root CLAUDE.md
`/phaser:plan` SHALL describe Companion docs as the phase log, runbook,
operator to-do file, decisions log and the CLAUDE.md of the area the phase
touches, and SHALL NOT suggest root CLAUDE.md as a companion doc. A user who
names root CLAUDE.md explicitly may still have it recorded.

#### Scenario: Default suggestion
- **WHEN** the interview reaches Companion docs and the user names none
- **THEN** any candidates offered are drawn from the phase log, runbook, operator to-do file, decisions log and area CLAUDE.md, never root CLAUDE.md
