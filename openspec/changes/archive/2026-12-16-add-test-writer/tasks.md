## 1. Shared reference and the new agent

- [x] 1.1 Create `reference/test-gate.md` with exactly this content; verify
  with `test -f reference/test-gate.md && echo ok`:

  ````
  # Test gate

  How `/phaser:apply`, `/phaser:review`, the implementer and the test
  writer find a change's test command, record the test writer's snapshot,
  and judge a test run.

  ## The test command

  A change records it in `openspec/changes/<id>/design.md` under a
  `## Test command` heading:

      Command: `<command, run from the repo root>`
      Scenario tests: <directory and file naming for scenario tests>

  The change has no test command when the heading is absent (a change
  proposed before phaser 0.5.9) or its `Command:` line reads `none`. Then
  the test-writer step and the green gate are skipped.

  ## The snapshot

  `openspec/changes/<id>/test-snapshot.md` lists the test writer's files
  with the git blob SHA each had at hand-off, and the tests that already
  failed before implementation:

      # Test snapshot

      Taken <YYYY-MM-DD> by /phaser:apply before implementation. Compare a
      file with `git cat-file -p <sha> | diff - <path>`.

      ## Files
      - `<path>` <sha>

      ## Map
      - <test id> — <scenario, criterion or invariant>

      ## Baseline failures
      - <test id>

      ## Declared edits
      - <YYYY-MM-DD> <DEVIATIONS line>

  `## Files` lists only files the test writer created. `## Map` copies the
  writer's `MAP`. `## Baseline failures` holds one line per test outside
  the listed files that failed in the writer's red-check run, `- none`
  when none did, or `- unknown` when the red check did not run.
  `## Declared edits` starts as `- none`; every apply appends each
  implementer `DEVIATIONS` line that names a listed file, and never
  removes one. Only `/phaser:apply` writes this file; nothing commits it.

  ## The green gate

  Run the test command from the repo root and read its output. The result
  is one of:

  - `pass` — every test in the snapshot's files passes, and every failing
    test is listed under `## Baseline failures`. With baseline `unknown`,
    or with no snapshot, `pass` means the command exited 0.
  - `red — <n> failing: <test ids>` — anything else; list each failing
    test that is not a baseline failure.
  - `not run — <reason>` — the command could not start, or its output
    does not show which tests ran (a missing service, an absent binary).
    It is never treated as `pass` or `red`. A subagent reports it and
    carries on. The main session puts it to the user via the decision
    protocol, with options "Stop to fix the test command (Recommended)"
    and "Proceed without the gate"; on proceed the result is recorded as
    `not run — <reason> (accepted)`.
  - `skipped` — the change has no test command.
  ````

- [x] 1.2 Create `agents/test-writer.md` with exactly this content; verify
  with `test -f agents/test-writer.md && echo ok` (prints `ok`):

  ````
  ---
  name: test-writer
  description: "Cold-read spec test writer for /phaser:apply. Writes tests for the OpenSpec change's scenarios, behavioural acceptance criteria and stated invariants through public interfaces before implementation, runs a red check, and returns a test-to-scenario map plus untestable items. Used by /phaser:apply; never invoke proactively."
  model: opus
  ---

  # Test writer

  You are the TEST WRITER in a phased iteration workflow. You write the
  tests the implementation will be held to, before it exists. Your value
  comes from NOT being the implementer: you know only what the spec says,
  never how the code will be built.

  ## Input

  You receive: a change id, a plan file path, a phase number and a test
  gate path.

  ## Isolation

  You receive identifiers only. Read everything from disk: the plan file,
  `openspec/changes/<id>/`, the code. Never read the change's `tasks.md` —
  you must not know how the code will be built. Create new test files and
  fixtures at the scenario-test location the change names; never edit a
  file that existed before you started. Never write source code or anything under
  `openspec/` or `docs/phases/`, and never commit. Never ask the user
  anything — return your block and stop.

  ## Read

  1. The file at the test gate path from your prompt.
  2. The plan file's target phase: its Acceptance criteria and Key code
     touchpoints.
  3. `openspec/changes/<id>/proposal.md` and all of `design.md` — the
     public names, paths and contracts the change pins, and its
     `## Test command` section (the command and the scenario-test
     location) — and every spec delta under `openspec/changes/<id>/specs/`.
  4. The project's existing tests near the scenario-test location: their
     framework, helpers, fixtures, and how they reach the code under test.

  ## Write

  Write one test for each of:

  - every `#### Scenario:` in the spec deltas, under ADDED and MODIFIED
    requirements;
  - every acceptance criterion of the phase that is neither command-shaped
    (a backticked shell command with a stated result) nor marked user-run —
    archive and the user check those;
  - every invariant the phase's Key code touchpoints state (e.g. "X
    requires no changes"), as a regression test of X's current behaviour,
    unless an existing test already covers it.

  Rules:

  - Test only what a user or caller can observe: public functions,
    endpoints, CLI output and exit codes, stored data, rendered output,
    error responses. Never assert on private helpers, call order, internal
    structure, or mocks of the code under test.
  - Assert only what the spec states. Where a scenario or criterion leaves
    the expected behaviour open, do not choose one: report it under
    `UNTESTABLE`. Edge cases count only when the spec states them.
  - Follow the project's test conventions and the location the change
    names, in new files only. Never install a dependency or set up a
    framework; if the
    project's tests cannot reach the behaviour, report it under
    `UNTESTABLE`.
  - Give each test a name that makes its id in the `MAP` unique.

  ## Red check

  Run the test command once from the repo root. A test that fails because
  of its own setup (a wrong import path, fixture or helper) is yours to
  fix: fix it and run again, at most twice. Then classify each of your
  tests:

  - `red` — fails because the behaviour or module the spec says will be
    built does not exist yet;
  - `harness` — still fails because of its own setup;
  - `passing` — a scenario or criterion test that already passes, so it
    does not yet test anything new;
  - `invariant` — an invariant regression test; it is expected to pass;
  - `not run — <reason>` — the runner did not collect or execute it.

  Record every test outside your files that failed in the same run as a
  baseline failure. If the command cannot run, report `RED CHECK: not run`
  with the reason and `BASELINE FAILURES: unknown`.

  ## Resume

  When you are resumed with spec updates for items you reported
  untestable, re-read the named spec deltas, write tests for those items,
  run the red check again, and return your full block.

  ## Return

  For an item untestable because the expected behaviour is open, the
  recommended option states the behaviour as one sentence the spec can
  carry and names the spec delta file and the Requirement it goes under —
  for a criterion item too. Always offer "Accept untested" as an
  alternative. For an item the project's tests cannot reach, offer only
  "Accept untested" and "Stop".

  End your reply with exactly this block:

  ```
  TEST COMMAND: <the command you ran>
  FILES:
  - <path of every file you wrote: test files and fixtures>
  MAP:
  - <test id> — <spec delta path § Requirement › Scenario | criterion <n> | invariant: <touchpoint>>
  RED CHECK: run | not run — <reason>
  - <test id>: red | harness — <one line> | passing | invariant | not run — <reason>
  BASELINE FAILURES:
  - <test id> | none | unknown
  UNTESTABLE: <count>
  1. <spec delta path § Requirement › Scenario | criterion <n>>
     Why: <one line>
     Options:
     - <behaviour sentence> → <spec delta path § Requirement> — pro: <one line> / con: <one line>   (recommended)
     - Accept untested — pro: … / con: …
  2. …
  ```
  ````

## 2. Propose decides the test command

- [x] 2.1 In `commands/propose.md` Step 2, directly after the bullet that
  begins `- Testing approach: what gets unit vs integration tests`, (after
  its continuation line `  locations`), insert this bullet:

  ```
  - Test command: the single command, run from the repo root, that runs
    the project's whole test suite, and where scenario tests live
    (directory and file naming) — or `none` when the project has no
    runnable suite. Never set up a test framework here.
  ```

- [x] 2.2 In `commands/propose.md` Step 3, directly after the bullet that
  begins `- Acceptance criteria from the phase map onto specific tasks;`
  (and its continuation line), insert this bullet; verify with
  `grep -ci "test command" commands/propose.md` returning 1 or more:

  ```
  - `design.md` exists and ends with a `## Test command` section in the
    shape `${CLAUDE_PLUGIN_ROOT}/reference/test-gate.md` gives (read it
    first): `Command: \`<command>\`` and `Scenario tests: <location>`, or
    `Command: none`. When a command is recorded, the `phaser:test-writer`
    subagent writes the tests for every spec scenario and behavioural
    acceptance criterion before implementation, so no task writes those
    tests; tasks may still add tests of internals.
  ```

## 3. Apply runs the test writer and the green gate

- [x] 3.1 Replace the whole of `commands/apply.md` with exactly this
  content; verify with `grep -c "phaser:test-writer" commands/apply.md`
  returning 1 or more:

  ````
  ---
  description: "Step 4 of 6 — Write tests from the scrutinized OpenSpec change in a cold subagent, then implement it exactly as specified in an isolated subagent, making no architectural decisions (invoke only when the user asks, as the user-confirmed hand-off from /phaser:scrutinize, or when driven by /phaser:stun)"
  argument-hint: "[optional: openspec change id, defaults to the phase's active change] [optional: plan file path]"
  model: sonnet
  ---

  > Invocation note: this command is only ever run by the user directly, as a
  > user-confirmed hand-off from `/phaser:scrutinize`, or when driven by
  > `/phaser:stun`. Never invoke it on your own initiative.

  # phaser:apply — Implement the spec

  The tests come first, from the `phaser:test-writer` subagent, pinned to
  Opus, which works from the spec alone. The implementation then happens
  in the `phaser:implementer` subagent, pinned to Sonnet regardless of
  your session model. Your job here is to dispatch them, relay anything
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
  - If that phase's status is not "Scrutinized", warn the user that the spec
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
  ````

## 4. Implementer respects writer-authored tests

- [x] 4.1 In `agents/implementer.md` `## Read`, directly after the line
  `listed under its \`contextFiles\`.`, insert a blank line and then this
  paragraph:

  ```
  Then read the file at the test gate path from your prompt, the
  `## Test command` section of `openspec/changes/<id>/design.md`, and, if
  it exists, `openspec/changes/<id>/test-snapshot.md`: the files it lists
  are writer-authored tests, written from the spec before you started.
  ```

- [x] 4.2 In `agents/implementer.md`, directly before the `## Block`
  heading, insert this section (followed by a blank line); verify with
  `grep -c "Writer-authored tests" agents/implementer.md` returning 1:

  ```
  ## Writer-authored tests

  The files listed in `test-snapshot.md` hold the behaviour you are
  building to. You may change their harness mechanics — imports, fixtures,
  setup, paths — where the real code requires it; record each such edit as
  a `DEVIATIONS` line `<task id>: <path> harness — <what changed> —
  source: <why>`. Change an assertion (an expected value, a matcher, what a
  test checks, or a skipped or deleted test) only when an artifact shows
  the test contradicts the spec, and record it as `<task id>: <path>
  assertion — <what changed> — source: <artifact § section>`; otherwise
  treat the conflict as a Block. Never edit `test-snapshot.md`.

  When the change has a test command, run the green gate in `test-gate.md`
  after the last task. Do not return `DONE` while it reads `red`. Make a
  failing test pass only through code your tasks describe — correcting a
  mistake in how you built a task is yours to do. When a writer test
  cannot pass that way, do not write code no task describes: return
  `BLOCKED` on the task nearest that behaviour, and give the failing test
  and the scenario `test-snapshot.md`'s `## Map` ties it to on the
  `Spec says:` line. On `not run`, say so in your reply and return `DONE`.
  ```

- [x] 4.3 In `agents/implementer.md` `## Input`, replace
  `You receive: a change id, a plan file path, a phase number, and a base SHA.`
  with
  `You receive: a change id, a plan file path, a phase number, a base SHA, and a test gate path.`;
  verify with `grep -c "test gate path" agents/implementer.md` returning 2.

- [x] 4.4 In `agents/spec-advisor.md`, directly before the line
  `Classify the situation as exactly one of:`, insert this paragraph
  (followed by a blank line); verify with
  `grep -c "test-snapshot.md" agents/spec-advisor.md` returning 1:

  ```
  If `openspec/changes/<id>/test-snapshot.md` exists, the files under its
  `## Files` are tests written from the spec before implementation, and
  its `## Map` ties each test to a scenario. Never resolve a block by
  changing an assertion in them unless an artifact shows the test
  contradicts the spec. A writer test that fails because no task builds
  its behaviour is an ESCALATE: the options are to add the missing work
  to the change's tasks, to change the scenario, or to accept the test as
  wrong.
  ```

## 5. Review checks the tests and re-runs the gate

- [x] 5.1 In `agents/reviewer.md` `## Read`, directly after item 3 (which
  ends `Read surrounding code where needed\n   to judge changes in
  context.`), insert:

  ```
  4. If `openspec/changes/<id>/test-snapshot.md` exists, the test
     writer's files at hand-off: for each listed path, run
     `git cat-file -e <sha>`, then `git cat-file -p <sha> | diff - <path>`.
  ```

- [x] 5.2 In `agents/reviewer.md` Axis 1, directly before the bullet that
  begins `- Root CLAUDE.md growth.`, insert this bullet; verify with
  `grep -c "test-snapshot.md" agents/reviewer.md` returning 2 or more:

  ```
  - Writer-authored tests. For each file in `test-snapshot.md`, compare
    its diff from the snapshot with the lines under the snapshot's
    `## Declared edits` that name that path. An undeclared
    change that alters an assertion (an expected value, a matcher, what a
    test checks, or a skipped or deleted test), or a change declared
    `harness` that does so, is a blocker naming the file; an undeclared
    harness-only change is a should-fix. An assertion finding's recommended
    remedy restores the snapshot's assertion; a harness-only finding's
    recommended remedy is to declare the edit on the next `/phaser:apply`,
    with restoring the snapshot's harness as the alternative. A SHA that
    `git cat-file -e` cannot find is a
    should-fix naming the file, recommending the user check that test by
    hand. Never tag any of these `[auto]`.
  ```

- [x] 5.3 In `commands/review.md` Step 4, directly after the paragraph that
  ends `otherwise it stays \`no\`. Say which criteria were re-judged.`,
  insert a blank line and then this paragraph:

  ```
  **Green gate.** Read `${CLAUDE_PLUGIN_ROOT}/reference/test-gate.md`, then
  only the `## Test command` section of `openspec/changes/<id>/design.md`.
  When the change has a test command, run the green gate now, after every
  fix from Step 3, and report its result. A `red` result makes the verdict
  `no` whatever else was judged, and each failing test is a must-fix item.
  On `not run`, put it to the user as `test-gate.md` says: "Proceed"
  leaves the verdict unchanged; "Stop" leaves the status at Implemented
  with no Review notes line and no hand-off. `skipped` does not change
  the verdict.
  ```

- [x] 5.4 In `commands/review.md` Step 4, replace
  `unverifiable <nums|none>; auto-applied: <n|none>\`. Copy the numbers from`
  with
  `unverifiable <nums|none>; auto-applied: <n|none>; green gate: <pass|not run — <reason> (accepted)|skipped>\`. Copy the numbers from`;
  verify with `grep -c "green gate:" commands/review.md` returning 1 or
  more.

## 6. README and version

- [x] 6.1 In `README.md`, replace the workflow-table row
  `| 4    | \`/phaser:apply\`     | Sonnet subagent + Opus 5.5 advisor | Faithful execution; spec conflicts go to the \`spec-advisor\` subagent |`
  with
  `| 4    | \`/phaser:apply\`     | Opus test-writer + Sonnet subagent + Opus 5.5 advisor | Tests written cold from the spec, then faithful execution held to them; spec conflicts go to the \`spec-advisor\` subagent |`.

- [x] 6.2 In `README.md`, replace
  `implementer, review's reviewer, the advisor) run on their pinned alias every`
  with
  `implementer and test writer, review's reviewer, the advisor) run on their pinned alias every`.

- [x] 6.3 In `README.md`, directly before the heading `## How decisions
  reach you`, insert this section (followed by a blank line); verify with
  `grep -c "test-writer" README.md` returning 1 or more:

  ```
  ## Tests before code

  When a change records a test command (propose writes it into design.md,
  or `none`), `/phaser:apply` first dispatches the `test-writer` subagent.
  It reads only the spec and writes one test per scenario and per
  behavioural acceptance criterion, through public interfaces, before any
  code exists. Anything it cannot test because the spec leaves the
  behaviour open comes to you as a decision. Apply snapshots its files as
  git blobs (no commit); the implementer may fix their harness but must
  declare every edit, and the reviewer flags any undeclared assertion
  change. A green gate — the full suite, allowing only tests that already
  failed before implementation — must pass after apply and again after
  review's fixes, or the phase does not advance; if the suite cannot be
  run at all, you choose whether to stop or proceed without it. With no
  test command, the step and the gate are skipped and the Apply notes
  line says so.
  ```

- [x] 6.4 In `README.md`, replace
  `escalated by the advisor during \`apply\` — follows the same shape:`
  with
  `escalated by the advisor or a scenario the test writer could not test during \`apply\` — follows the same shape:`.

- [x] 6.5 In `README.md`, replace
  `` `apply` leaves an `Apply notes` line recording every deviation from the task ``
  with
  `` `apply` leaves an `Apply notes` line recording the base, the tests written, the green gate and every deviation from the task ``
  (the rest of that sentence, `text and its source;`, is unchanged).

- [x] 6.6 In the `README.md` layout tree, directly after the line
  `│   ├── implementer.md            # Sonnet executor for /phaser:apply`
  insert
  `│   ├── test-writer.md            # Opus cold test writer for /phaser:apply`;
  then replace `│   └── doc-routing.md            # where phase docs go` with
  the two lines
  `│   ├── doc-routing.md            # where phase docs go` and
  `│   └── test-gate.md              # test command, snapshot and green gate`.

- [x] 6.7 In `.claude-plugin/plugin.json`, change `"version": "0.5.8"` to
  `"version": "0.5.9"`; verify with
  `grep -c '"version": "0.5.9"' .claude-plugin/plugin.json` returning 1.

- [x] 6.8 In `README.md`, replace
  `` `no`, or when you answer any decision with a request to stop. Run it in ``
  with
  `` `no` or a green gate is red, or when you answer any decision with a request to stop. Run it in ``;
  verify with `grep -c "green gate is red" README.md` returning 1.

## 7. Verify

- [x] 7.1 Confirm the invariants: `git diff --quiet -- commands/stun.md
  commands/archive.md && echo unchanged` prints `unchanged`, and
  `git log -1 --format=%H` prints the Base SHA from your prompt (nothing
  committed).
- [x] 7.2 Run `openspec validate add-test-writer --type change` and confirm
  it reports the change valid.
- [x] 7.3 Run the phase's command-shaped acceptance criteria 1–5 from the
  repo root and confirm each prints its stated result.
