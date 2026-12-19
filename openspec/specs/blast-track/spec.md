# blast-track Specification

## Purpose

An outcome-only track for a phase: the spec pins what must be true, an Opus
implementer decides how to build it and logs its significant choices, and
the run still produces OpenSpec specs, tests and a decision record.

## Requirements

### Requirement: Blast driver
`/phaser:blast` SHALL resolve the plan file and pick the target phase with
the same rules as `/phaser:stun`, apply the track rules below, then read the
target phase's status line from disk and invoke the single matching step
via the Skill tool with `--stun` and the plan file path, using stun's
dispatch table. It SHALL print nothing after dispatching. The description
and invocation note of propose, scrutinize, apply, review and archive SHALL
name `/phaser:blast` alongside `/phaser:stun` as a driver. Stop conditions
SHALL be those of stun, owned by the steps. `/phaser:blast` SHALL carry
`disable-model-invocation: true`.

#### Scenario: Planned phase
- **WHEN** `/phaser:blast` runs on a Planned phase 10 with no Track line
- **THEN** the phase section gains `**Track:** blast` directly after `**Defined:**` and the only step dispatched is `/phaser:propose 10 --stun <plan file>`

#### Scenario: Mid-phase continue
- **WHEN** `/phaser:blast` runs on a phase whose Track line reads `blast` and whose status is Scrutinized
- **THEN** the only step dispatched is `/phaser:apply <id> --stun <plan file>`

#### Scenario: Nothing to run
- **WHEN** every phase in the plan file is Complete
- **THEN** blast stops and tells the user to run `/phaser:plan`

### Requirement: Track line
A phase's track SHALL be recorded as a `**Track:** blast` line in the
phase's header, inserted directly after the `**Defined:**` line. A step
SHALL recognise the line anywhere between the phase's heading and its first
`###` heading. A phase with no Track line is on the stun track.
Only `/phaser:blast` and `/phaser:stun` SHALL write or remove the line.
Every step SHALL decide its track from the line on disk, so a step run by
hand, or re-run, follows the phase's track.

#### Scenario: Blast refuses a stun-track phase
- **WHEN** `/phaser:blast` runs on a phase with no Track line whose status is past Planned
- **THEN** it stops without dispatching and says the phase is on the stun track and to continue it with `/phaser:stun`

#### Scenario: Manual step on a blast phase
- **WHEN** the user runs `/phaser:apply <id>` by hand on a phase whose Track line reads `blast`
- **THEN** apply follows the blast track rules

### Requirement: Shared blast reference
`reference/blast-track.md` SHALL be the single definition of the pinned
categories, each role's blast-track rules, the implementer's decision-log
format and the no-test-command warning text. Propose and apply SHALL read
it before acting on a blast-track phase. Scrutinize and review SHALL add
the line `Track: <absolute path of blast-track.md>` to the prompt of their
subagent, and apply to the implementer's and spec advisor's prompts, on a
blast-track phase; the test writer's prompt SHALL carry no `Track:` line.
On the stun track every prompt SHALL be sent unchanged. A subagent whose prompt carries a
`Track:` line SHALL read that file and follow its section for the
subagent's role where it differs from the agent's own file.

#### Scenario: Agent prompt on blast
- **WHEN** apply dispatches the implementer on a blast-track phase
- **THEN** the prompt carries a `Track:` line naming the absolute path of `reference/blast-track.md`

#### Scenario: Agent prompt on stun
- **WHEN** apply dispatches the implementer on a phase with no Track line
- **THEN** the prompt is exactly the one sent on 0.5.9

### Requirement: Pinned categories
On the blast track the spec SHALL pin exactly these categories: behaviour
(spec scenarios and acceptance criteria), external contracts (APIs, CLI
interfaces, file formats and other surfaces outside callers rely on), the
public entry point each scenario is tested through (an exported function
together with the module path it is imported from), irreversible data
changes, new dependencies, security boundaries, invariants the phase
states, and every entry under the phase's "Constraints / early decisions".
Anything else — internal file layout, internal names and signatures,
module structure, algorithms — SHALL be left to the implementer.

#### Scenario: Constraint pins a how
- **WHEN** the phase's Constraints / early decisions says "use the existing job queue"
- **THEN** the blast spec pins it and the implementer may not choose another queue

#### Scenario: Internal name not pinned
- **WHEN** the phase adds behaviour reached through an existing CLI command
- **THEN** the blast spec names the CLI command and none of the new internal functions

### Requirement: Outcome-only propose
On a blast-track phase `/phaser:propose` SHALL make and put to the user only
the decisions in the pinned categories, SHALL NOT decide or ask about
internal paths, names, signatures or module layout, SHALL write tasks that
state an outcome to reach and how to verify it rather than a mechanical
edit, and SHALL record in design.md, under `## Pinned outcomes`, each pinned
item with its category. The `## Test command` section SHALL be written as on
the stun track.

#### Scenario: Task shape
- **WHEN** propose writes a task for a new CLI flag on a blast-track phase
- **THEN** the task states the flag's observable behaviour and how to verify it, and names no internal file or function

#### Scenario: No naming picker
- **WHEN** two internal module layouts are equally defensible on a blast-track phase
- **THEN** propose does not ask the user and leaves the choice to the implementer

### Requirement: Outcome-only scrutiny
On a blast-track phase the scrutinizer SHALL NOT flag a task for leaving the
implementer a choice. It SHALL flag: a scenario or acceptance criterion too
vague to test or review against; a pinned category the change touches but
the spec leaves silent; a scenario with no public entry point to test it
through; and a task or design decision that pins an internal choice outside
the pinned categories.

#### Scenario: Open choice is not a finding
- **WHEN** a blast-track task says "persist the setting" without naming a file
- **THEN** the scrutinizer reports no finding for the missing file name

#### Scenario: Over-pinning is a finding
- **WHEN** a blast-track task names the internal helper function to create and no Constraint asks for it
- **THEN** the scrutinizer reports a finding recommending the name be dropped

### Requirement: Free implementer with logged decisions
On a blast-track phase `/phaser:apply` SHALL dispatch the implementer with
`model: opus`. The implementer SHALL own every choice the spec does not
pin, MAY refactor code its work touches, and SHALL NOT block on such a
choice. It SHALL log each significant choice — where new code lives, a new
internal interface or data shape, an approach chosen over a plausible
alternative, reuse versus new code — as a line under `DECISIONS:` in its
return block, in the form `- <task id>: <choice> — because <one-line
reason>`. It SHALL return `BLOCKED` when a pinned outcome cannot be met,
when its work would add a dependency, change data irreversibly, cross a
security boundary or change an external contract that the spec does not
pin, or when a writer-authored test can pass only by changing its
assertion. Before its first task it SHALL read the
`## Implementation decisions` section of every archived change's design.md
that has one, keep to those choices where its work touches the same code,
and log a departure from one as a significant choice. Writer-authored test
rules and the green gate SHALL apply as on the stun track.

#### Scenario: Earlier decision carried forward
- **WHEN** an archived blast change logged where a kind of code lives and a later blast phase adds more of that kind
- **THEN** the implementer puts it in the same place, or logs the departure and its reason under `DECISIONS:`

#### Scenario: Unpinned choice logged
- **WHEN** the implementer picks a new module path for code the spec does not place
- **THEN** it does not block, and its `DECISIONS:` section contains a line naming the task, the path and the reason

#### Scenario: Unpinned dependency blocks
- **WHEN** the implementer finds the outcome needs a library the project does not have and the spec does not name
- **THEN** it returns `BLOCKED`, and the spec advisor escalates it to the user as a decision

### Requirement: Spec advisor on blast
On a blast-track phase the spec advisor SHALL classify a block that names
an unpinned dependency, irreversible data change, security boundary or
external contract as `ESCALATE`, never `RESOLVED`, and SHALL list under
`SPEC UPDATES NEEDED` a line for design.md's `## Pinned outcomes` recording
the user's choice. For any other block it
SHALL return `RESOLVED` only when the spec answers the question, and SHALL
NOT resolve an unpinned implementation choice for the implementer — it
tells the implementer the choice is its own.

#### Scenario: Pinned category escalates
- **WHEN** the implementer blocks on a new dependency on a blast-track phase
- **THEN** the advisor returns `ESCALATE` with options, and apply puts it to the user

### Requirement: No test command warning
On a blast-track phase whose change records no test command, apply SHALL
continue, SHALL tell the user before dispatching the implementer that the
reviewer's judgement is the only check on the implementer, and SHALL record
`tests: skipped (no test command — reviewer is the only check)` on the
Apply notes line.

#### Scenario: Warn and continue
- **WHEN** apply runs on a blast-track phase whose design.md reads `Command: none`
- **THEN** the warning is shown, the implementer is dispatched, and the Apply notes carry the warning text

### Requirement: Decision record
On a blast-track phase, before setting the status to Implemented, apply
SHALL append the implementer's `DECISIONS:` lines to the change's design.md
under a `## Implementation decisions` heading (creating it on the first
apply, appending on a re-apply, prefixing each line with the date), SHALL
report them to the user, and SHALL add `decisions: <n>` to the Apply notes
line after `deviations:`. Archive SHALL add the track and the decision count
to the phase log summary of a blast-track phase.

#### Scenario: Decisions archived with the change
- **WHEN** a blast-track phase is archived after the implementer logged three decisions
- **THEN** the archived design.md lists them under `## Implementation decisions` and the phase log entry says the phase ran on the blast track with 3 implementer decisions

### Requirement: Outcome-only review
On a blast-track phase the reviewer SHALL judge the diff against scenarios,
acceptance criteria, writer-authored tests, invariants and the pinned
categories, and on code quality. It SHALL NOT report an internal path,
name or structure as a deviation from the spec. It SHALL report as a
blocker any added dependency, irreversible data change, security boundary
crossing or external contract change that design.md's `## Pinned outcomes`
does not cover, and as a should-fix a significant choice visible in the
diff that `## Implementation decisions` does not log.

#### Scenario: Different internal layout
- **WHEN** the implementer placed new code in a module the spec never named
- **THEN** the reviewer reports no finding for the placement

#### Scenario: Unlogged dependency
- **WHEN** the diff adds a package to the manifest and no pin or user decision covers it
- **THEN** the reviewer reports a blocker naming the dependency

### Requirement: Stun track unchanged
On a phase with no Track line every step, agent and driver SHALL behave as
on phaser 0.5.9.

#### Scenario: Existing phase
- **WHEN** `/phaser:stun` runs a phase with no Track line on 0.6.0
- **THEN** propose pins paths and names, the implementer runs on Sonnet under its 0.5.9 rules of engagement, and no `DECISIONS:` section, `decisions:` field or `## Implementation decisions` heading appears
