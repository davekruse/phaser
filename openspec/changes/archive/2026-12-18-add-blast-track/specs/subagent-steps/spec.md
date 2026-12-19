## MODIFIED Requirements

### Requirement: Apply runs in a subagent with an advisor relay
`/phaser:apply` SHALL record the base commit (`git rev-parse HEAD`) unless
the status line, or the phase's `**Apply notes:**` line, already carries
one, run the test-writer step defined by the spec-test-writer capability,
then dispatch the `implementer`
subagent (model sonnet, or opus on a blast-track phase) with identifiers only (change id, plan file path,
phase number, base SHA, test gate path, and on a blast-track phase a `Track:` line). The implementer SHALL work the task list via the
`openspec` CLI and return `DONE` or `BLOCKED`. When a task is ambiguous,
self-contradictory, or collides with the codebase, the implementer SHALL
first look for the answer in the change's other artifacts (proposal, design,
spec deltas); if exactly one resolution follows from them it SHALL apply it
and record it under `DEVIATIONS`; it SHALL return `BLOCKED` only when no
artifact answers the question or the artifacts contradict each other. On
`BLOCKED`, the main session SHALL dispatch `spec-advisor`; on `RESOLVED` it
SHALL resume the same implementer with the resolution; on `ESCALATE` it
SHALL put the decision to the user via the decision protocol and then resume
the same implementer with the choice. On `DONE` it SHALL run the green gate
when the change has a test command, report every `DEVIATIONS` line to the
user, record `**Apply notes:** <YYYY-MM-DD>; base <sha>; tests: <tests>;
green gate: <result>; deviations: <none | <n> — <lines>>` (followed on a
blast-track phase by `; decisions: <n>`) in the phase
section of the plan file, and apply every item the advisor listed under
`SPEC UPDATES NEEDED` to the OpenSpec artifacts. It SHALL then set the
status line to `Implemented (<id>, base <sha>)` unless the green gate is
`red` or the user chose to stop on a `not run` gate, in which case the status line SHALL stay as it was and apply SHALL
not chain. The `**Apply notes:**` line SHALL sit directly after the phase's
`**Defined:**` line, replacing any earlier one.

#### Scenario: Blocked round-trip
- **WHEN** the implementer returns BLOCKED on task 3
- **THEN** spec-advisor is consulted, the same implementer is resumed via SendMessage with the outcome, and it continues from task 3 without re-reading completed tasks

#### Scenario: Re-apply keeps base
- **WHEN** apply runs on a phase whose status line already reads `Implemented (<id>, base <sha>)`
- **THEN** the existing base SHA is kept

#### Scenario: Not yet scrutinized
- **WHEN** the target phase's status is not Scrutinized
- **THEN** apply warns and asks whether to proceed before dispatching anything

#### Scenario: Ambiguity answered elsewhere in the change
- **WHEN** a task names two candidate file paths and the design doc names one of them
- **THEN** the implementer uses the design doc's path without blocking, and its `DEVIATIONS` block names the task, the path chosen, and the design decision it came from

#### Scenario: Ambiguity answered nowhere
- **WHEN** a task names two candidate file paths and no artifact in the change chooses between them
- **THEN** the implementer returns BLOCKED naming that task

#### Scenario: Deviations reach the plan file
- **WHEN** the implementer returns DONE with one or more `DEVIATIONS` lines
- **THEN** the user sees each line, and the phase section gains an `**Apply notes:**` line directly after `**Defined:**` carrying them, before the status line changes to Implemented

#### Scenario: No deviations
- **WHEN** every task was executed exactly as its text reads
- **THEN** `DEVIATIONS` reads `none` and the `**Apply notes:**` line records "deviations: none"

#### Scenario: Apply notes fields
- **WHEN** apply finishes on a change with no test command and no deviations
- **THEN** the `**Apply notes:**` line reads `<date>; base <sha>; tests: skipped (no test command); green gate: skipped; deviations: none`

#### Scenario: Blast-track implementer
- **WHEN** apply runs on a phase whose Track line reads `blast`
- **THEN** the implementer is dispatched with `model: opus` and a `Track:` prompt line, and the Apply notes line ends `; decisions: <n>`

### Requirement: Fixed return blocks
Each subagent SHALL end its reply with the block defined for it in design.md
(scrutinizer: `FINDINGS`/`SPEC CLAIMS VERIFIED`; implementer:
`VERDICT`/`TASKS`/`BLOCKED ON`/`DEVIATIONS`, plus `DECISIONS` on a
blast-track phase only; reviewer:
`VERIFY`/`FINDINGS`/`CRITERIA`/`VERDICT`; test writer: `TEST
COMMAND`/`FILES`/`MAP`/`RED CHECK`/`BASELINE FAILURES`/`UNTESTABLE`), with
findings and untestable items numbered so the main
session can walk them without parsing anything else. Each `DEVIATIONS` line
SHALL name the task, what was done, and its source (an artifact and section,
the advisor, or the user); a line recording a `harness` edit to a
writer-authored test MAY instead give as its source the code the edit adapts
to. Each `CRITERIA` line SHALL carry the criterion's
number in plan-file order, one of `met`, `not-met` or `unverifiable`, and a
one-line reason. A reviewer or scrutinizer finding MAY carry an `[auto]` tag
directly after its severity or kind tag, and SHALL carry it only when all of
the following hold: the subagent is highly confident; the recommended remedy's
con reads `none` or names only extra work; no alternative remedy is equally
good. Any severity is eligible, including a blocker or a finding naming a
`not-met` criterion. When the recommended remedy's only effect is to bring
OpenSpec artifacts or specs, README or other docs, or CLAUDE.md in line with
the actual code, and the subagent is confident the code rather than the doc is
correct, the finding SHALL carry `[auto]` regardless of that remedy's con. For
the scrutinizer, a factual correction to the plan phase's Key code touchpoints
counts as such a sync; an option that edits the phase's Requirements,
Constraints / early decisions or Acceptance criteria SHALL never carry
`[auto]`. Every `[auto]` finding SHALL carry an `Auto because:` line giving in
one line why the choice is obvious. When a scrutinizer or reviewer finding is
that an artifact states something false about the codebase, the remedy marked
recommended SHALL be the one that corrects the artifact.

#### Scenario: Empty findings
- **WHEN** the scrutinizer or reviewer finds nothing
- **THEN** the block reads `FINDINGS: 0` and the command proceeds straight to its status update and hand-off

#### Scenario: False claim finding
- **WHEN** the scrutinizer finds that design.md describes a file or convention that does not exist as described
- **THEN** the option marked recommended rewords design.md, and "leave as-is" is not the recommendation

#### Scenario: Deviation line shape
- **WHEN** the implementer resumed after a user decision on task 1.1
- **THEN** its `DEVIATIONS` block contains a line naming task 1.1, the choice made, and "user" as the source

#### Scenario: Criteria line shape
- **WHEN** the reviewer judges the phase's second criterion as needing a fixture run
- **THEN** its `CRITERIA` section contains `2. unverifiable — <reason>`

#### Scenario: Auto tag bar
- **WHEN** a nit's recommended remedy is a two-word wording change with `con: none`
- **THEN** the finding reads `[nit] [auto]`

#### Scenario: Auto tag withheld
- **WHEN** a finding's recommended remedy carries a con other than extra work, or two remedies are equally defensible
- **THEN** the finding carries no `[auto]` tag

#### Scenario: Sync not recommended
- **WHEN** a review finding recommends fixing the code and offers "update the spec to match the code" as an alternative
- **THEN** the finding carries no `[auto]` tag

#### Scenario: Plan decision never auto
- **WHEN** a scrutinizer finding's recommended option rewrites a phase requirement
- **THEN** the finding carries no `[auto]` tag

#### Scenario: Doc sync is always auto
- **WHEN** the scrutinizer finds design.md names a file that does not exist, and the recommended option rewords design.md
- **THEN** the finding reads `[Question] [auto]` or `[Decision] [auto]` with an `Auto because:` line

#### Scenario: Test writer block
- **WHEN** the test writer returns
- **THEN** its reply ends with the `TEST COMMAND`/`FILES`/`MAP`/`RED CHECK`/`BASELINE FAILURES`/`UNTESTABLE` block, with untestable items numbered

#### Scenario: Implementer block by track
- **WHEN** the implementer returns on a blast-track phase
- **THEN** its block ends with a `DECISIONS:` section after `DEVIATIONS:`; on a phase with no Track line the block has no `DECISIONS:` section
