# spec-test-writer Specification

## Purpose

Before implementation, a cold subagent writes tests from the scrutinized
spec so a phase's behaviour is checked by tests the implementer did not
write, and a green gate keeps a phase from advancing while those tests or
previously passing tests fail.

## Requirements

### Requirement: Propose records a test command
`/phaser:propose` SHALL decide, with the user where it is not obvious, the
single command that runs the project's whole test suite from the repo root
and where scenario tests live, and SHALL record them in the change's
`design.md` under a `## Test command` heading as `Command: \`<command>\``
and `Scenario tests: <location>`, or as `Command: none` when the project has
no runnable suite. Propose SHALL NOT set up a test framework. When a command
is recorded, no task in `tasks.md` SHALL write tests for spec scenarios or
behavioural acceptance criteria. A change whose `design.md` lacks the
heading SHALL be treated as having no test command.

#### Scenario: Project with a suite
- **WHEN** propose runs in a project whose tests run with `npm test`
- **THEN** design.md carries `## Test command` with `Command: \`npm test\`` and a `Scenario tests:` line, and tasks.md has no task that writes a test for a spec scenario

#### Scenario: Project without a suite
- **WHEN** propose runs in a project with no runnable tests
- **THEN** design.md carries `## Test command` with `Command: none`, and no task sets up a test framework

#### Scenario: Older change
- **WHEN** apply runs on a change whose design.md has no `## Test command` heading
- **THEN** it behaves as for `Command: none`

### Requirement: Apply dispatches a cold test writer first
When the change has a test command and `openspec/changes/<id>/test-snapshot.md`
does not exist, `/phaser:apply` SHALL dispatch the `phaser:test-writer`
subagent (model opus) with only the change id, plan file path, phase
number and the absolute path of the plugin's test-gate reference, before
dispatching the implementer. When the change has no test
command, apply SHALL dispatch no test writer and record `tests: skipped (no
test command)`; when the snapshot already exists, it SHALL keep the existing
tests and snapshot and record `tests: kept from earlier apply`.

#### Scenario: Order of dispatch
- **WHEN** apply runs on a change with a test command and no snapshot
- **THEN** the test writer is dispatched and returns before the implementer is dispatched

#### Scenario: Skip path
- **WHEN** apply runs on a change whose test command is `none`
- **THEN** no test writer is dispatched and the `**Apply notes:**` line carries `tests: skipped (no test command)` and `green gate: skipped`

#### Scenario: Re-apply keeps the tests
- **WHEN** apply runs again on a change whose `test-snapshot.md` already exists
- **THEN** no test writer is dispatched and the snapshot's `## Files` and `## Map` are unchanged

### Requirement: Tests cover observable behaviour the spec states
The test writer SHALL write one test for every scenario in the change's spec
deltas, for every acceptance criterion of the phase that is neither
command-shaped nor marked user-run, and for every invariant the phase's Key
code touchpoints state unless an existing test already covers it. Each test
SHALL exercise only what a user or caller can observe and SHALL assert only
what the spec states. Where the expected behaviour is left open, the writer
SHALL NOT choose one and SHALL report the item as untestable. The writer
SHALL read the change's proposal, design and spec deltas but never its task
list, SHALL create only new test files and fixtures at the location the
change names, SHALL NOT edit a file that existed before it started, SHALL NOT install
dependencies or set up a framework, and SHALL never commit.

#### Scenario: Scenario coverage
- **WHEN** the spec deltas contain five scenarios and the phase has one behavioural criterion
- **THEN** the writer's map lists at least six tests, each naming the scenario or criterion it covers

#### Scenario: Open behaviour
- **WHEN** a scenario says an invalid input "is rejected" without stating how
- **THEN** the writer writes no test for it and lists it under `UNTESTABLE` with options

#### Scenario: Writes stay in new test files
- **WHEN** the test writer returns
- **THEN** `git status` shows only new untracked files, every one of them under its `FILES` list, and no existing file modified

#### Scenario: Pinned interface is visible
- **WHEN** design.md names the endpoint a scenario's behaviour is served from
- **THEN** the writer's test calls that endpoint rather than reporting the scenario untestable

### Requirement: Traceability, red check and untestable walk
The test writer SHALL return a block listing the test command it ran, the
files it wrote, a map of each test to its scenario, criterion or invariant,
a red-check class for each test (`red`, `harness`, `passing`, `invariant`,
`not run`),
the baseline failures (tests outside its files that failed in the same run,
`none`, or `unknown` when the red check could not run), and untestable items
each with options. Apply SHALL walk every untestable item with the user one
at a time via the decision protocol; for each choice that states a
behaviour it SHALL write that behaviour into the spec delta and requirement
the option names, attributed to the user, and SHALL then resume the same
test writer to write tests for those items. An option that states a
behaviour SHALL name the spec delta file and requirement it goes under,
for a criterion item too; an item the project's tests cannot reach SHALL
offer only "Accept untested" and "Stop". Apply SHALL NOT edit the plan's
acceptance criteria. When the red check reads `not run`, apply SHALL ask
the user whether to stop or proceed before dispatching the implementer.
When the user chooses "Stop" during the untestable walk or on that
question, apply SHALL name the files the writer created, delete them, and
end without taking a snapshot, so the next apply starts with no leftover
writer tests.
Apply SHALL report the red-check counts and every
`harness`, `passing` and `not run` line to the user.

#### Scenario: Clarified behaviour gets a test
- **WHEN** the user picks the recommended behaviour for an untestable scenario
- **THEN** the spec delta states that behaviour, the test writer is resumed, and its next block maps a test to that scenario

#### Scenario: Accepted untested
- **WHEN** the user picks "Accept untested"
- **THEN** the spec is unchanged and the `**Apply notes:**` line counts it under `untestable accepted`

#### Scenario: Criterion item
- **WHEN** an untestable item concerns acceptance criterion 3 and the user picks its behaviour option
- **THEN** the behaviour is written under the spec delta requirement the option named, and the plan's criterion text is unchanged

#### Scenario: Red check cannot run
- **WHEN** the writer's block reads `RED CHECK: not run`
- **THEN** the user is asked to stop or proceed, and on stop no implementer is dispatched

#### Scenario: Stop before the snapshot
- **WHEN** the user chooses "Stop" on an untestable item
- **THEN** apply lists the writer's files, deletes them, writes no `test-snapshot.md`, and the next apply dispatches a writer into a tree with none of those files

#### Scenario: Red check reported
- **WHEN** the writer classifies one test `passing`
- **THEN** apply shows that line to the user before the implementer is dispatched

#### Scenario: Uncollected test
- **WHEN** the runner does not collect one of the writer's tests
- **THEN** the writer's block classes it `not run` with a reason and apply shows that line to the user

### Requirement: Snapshot without a commit
After the untestable walk, apply SHALL record each file the writer listed
as a git blob (`git hash-object -w <path>`) and SHALL write
`openspec/changes/<id>/test-snapshot.md` listing each path with its blob
SHA, the writer's test-to-scenario map, the baseline failures and a
`## Declared edits` section. After every implementer run apply SHALL append
to that section each `DEVIATIONS` line that names a listed file and SHALL
never remove one. Apply SHALL NOT commit, and no subagent SHALL edit the
snapshot file.

#### Scenario: Snapshot taken
- **WHEN** the writer listed two files
- **THEN** `test-snapshot.md` lists both paths, each with a SHA for which `git cat-file -e <sha>` succeeds, and `git log` shows no new commit

#### Scenario: Declared edits survive a re-apply
- **WHEN** a first apply declared a harness edit to a writer file, the gate was red, and a second apply declares none
- **THEN** `## Declared edits` still carries the first run's line

### Requirement: Implementer owns harness, not assertions
The implementer SHALL treat the snapshot's files as writer-authored tests.
It MAY edit their harness mechanics (imports, fixtures, setup, paths) and
SHALL record each such edit as a `DEVIATIONS` line naming the task, the file
and `harness`. It SHALL change an assertion (an expected value, a matcher,
what a test checks, or a skipped or deleted test) only when an artifact
shows the test contradicts the spec, recording a `DEVIATIONS` line naming
the task, the file, `assertion` and that artifact; otherwise it SHALL treat
the conflict as a block. When the change has a test command, it SHALL run
the green gate after its last task and SHALL NOT return `DONE` while the
gate reads `red`. It SHALL make a failing writer test pass only through
code its tasks describe; when a test cannot pass that way it SHALL return
`BLOCKED` naming the test and the scenario it maps to, and SHALL NOT write
code no task describes. The spec-advisor SHALL NOT resolve a block by
changing a writer test's assertion unless an artifact shows the test
contradicts the spec.

#### Scenario: Harness fix declared
- **WHEN** the implementer corrects a writer test's import path to the module the spec created
- **THEN** its `DEVIATIONS` contains a line naming the task, that file and `harness`

#### Scenario: Test needs unplanned code
- **WHEN** a writer test fails because no task builds the behaviour it checks
- **THEN** the implementer returns `BLOCKED` naming that test and its scenario, and writes no code for it

#### Scenario: Unsourced assertion conflict
- **WHEN** a writer test expects behaviour the implementer believes is wrong and no artifact says so
- **THEN** the implementer returns `BLOCKED` rather than editing the assertion

### Requirement: Green gate in apply
After the implementer returns `DONE`, apply SHALL run the change's test
command from the repo root and judge it: `pass` when every test in the
snapshot's files passes and every failing test is a baseline failure (or,
with baseline `unknown` or no snapshot, when the command exits 0); `red`
naming each other failing test; `not run` with a reason when the command
cannot start or its output does not show which tests ran; `skipped` when
there is no test command. On `red`, apply SHALL record the result and the
base on the `**Apply notes:**` line, leave the status line as it was, tell
the user why the phase did not advance, and not chain. On `not run`, apply
SHALL ask the user via the decision protocol whether to stop or to proceed
without the gate; on stop it SHALL behave as for `red`, and on proceed it
SHALL record `not run — <reason> (accepted)` and continue.

#### Scenario: Green after implementation
- **WHEN** all writer tests pass and the only failing test was a baseline failure
- **THEN** the gate reads `pass` and the status becomes Implemented

#### Scenario: Red stops the phase
- **WHEN** a writer test still fails after the implementer returns `DONE`
- **THEN** the gate reads `red` naming that test, the status line stays `Scrutinized (<id>)`, and apply does not chain to review

#### Scenario: Suite cannot run
- **WHEN** the test command cannot start after the implementer returns `DONE`
- **THEN** the user is asked to stop or proceed; nothing advances silently

#### Scenario: Re-apply after red keeps base
- **WHEN** apply runs again after a red gate
- **THEN** it reuses the base from the `**Apply notes:**` line rather than recording HEAD again

### Requirement: Review detects undeclared test edits
When `test-snapshot.md` exists, the reviewer SHALL compare each listed file
with its snapshot blob and with the lines under the snapshot's
`## Declared edits` that name that file. An undeclared change that
alters an assertion, or one declared `harness` that alters an assertion,
SHALL be a blocker naming the file, with restoring the snapshot's assertion
as the recommended remedy; an undeclared harness-only change SHALL be a
should-fix, with declaring the edit on the next apply as the recommended
remedy. A snapshot blob that cannot be found SHALL be a should-fix
naming the file. None of these findings SHALL carry `[auto]`.

#### Scenario: Tamper path
- **WHEN** the implementer changed an expected value in a writer test with no Declared edits line for it
- **THEN** the reviewer returns a blocker naming that test file, with restoring the snapshot's assertion as the recommended remedy

#### Scenario: Declared assertion change
- **WHEN** the change to an assertion appears under Declared edits as an `assertion` line sourced to a design section
- **THEN** the reviewer reports no tamper finding for it

#### Scenario: Pruned blob
- **WHEN** `git cat-file -e` fails for a snapshot SHA
- **THEN** the reviewer returns a should-fix naming the file and does not treat the file as unchanged
