## Context

See proposal.md — Why. Commands and agents are markdown prompts with YAML
frontmatter. Subagents get identifiers only and read from disk
(`subagent-steps`); only the main session writes under `docs/phases/`.
`/phaser:apply` already records a base SHA, dispatches the implementer,
relays `BLOCKED` through `spec-advisor`, and writes an `**Apply notes:**`
line. `/phaser:review` already re-judges criteria after fixes and writes
`**Review notes:**`. Archive reads only Review notes' `criteria:` field.
This repo itself has no test suite.

## Goals / Non-Goals

**Goals:** tests the implementer did not write, built from spec scenarios
through public interfaces; a gate the phase must pass; a visible trail when
the implementer touches those tests.

**Non-Goals:** the phase's Out of scope (outcome-only propose, new status or
command, harness building, second cold review of fixes, reviewer coverage or
gaming checks, tests of internals, performance, load or visuals).

## Decisions

1. **The step lives inside `/phaser:apply` as a new Step 2.** No status
   value is added, so `/phaser:stun` and archive are untouched. Rejected: a
   seventh command and status (state-machine change the phase rules out).
2. **Test writer pinned to opus** (user, propose 2026-12-15). Its tests are
   the oracle and its untestable findings are a second scrutiny. Rejected:
   sonnet (cheaper, but shares the implementer's blind spots and produces
   more harness errors blind).
3. **Snapshot is a git blob manifest** (user, propose 2026-12-15): apply
   runs `git hash-object -w <path>` per writer file and writes
   `openspec/changes/<id>/test-snapshot.md` (path + SHA + baseline
   failures). The reviewer diffs with `git cat-file -p <sha> | diff -
   <path>`. Rejected: suffixed copies under the change dir (duplicate test
   code archived forever; relies on a suffix to avoid test discovery). The
   cost — unreachable blobs may be pruned by `git gc` after about two weeks —
   is surfaced as a should-fix review finding rather than a silent pass.
4. **Green gate is the full suite against a baseline** (user, propose
   2026-12-15): pass when every writer test passes and every failing test
   failed in the writer's red-check run. With baseline `unknown` or no
   snapshot, pass means exit 0. Rejected: strict exit 0 (a project with any
   old failure can never pass); writer tests only (regressions slip
   through).
5. **One shared definition in `reference/test-gate.md`.** The test-command
   section, the snapshot shape and the gate rule are read by apply, review,
   the implementer and the test writer from one file. Commands read it via
   `${CLAUDE_PLUGIN_ROOT}`, as they do the decision protocol; no agent
   file in this plugin uses that variable, so apply resolves the absolute
   path and passes it as a `Test gate:` line in the test-writer and
   implementer prompts (user, scrutiny 2026-12-16). Rejected: restating
   the rule in four files (drift); relying on the variable resolving
   inside a subagent (failure found only in a fixture run).
6. **Test command lives in design.md under `## Test command`**, with
   `Command:` and `Scenario tests:` lines or `Command: none`. design.md is
   where propose records decisions and apply can read one section of it
   without warming context with the rest. Rejected: `openspec/config.yaml`
   (project-wide; the phase says "in the change"); a separate file (more
   plumbing). A missing heading means no test command, so changes proposed
   before 0.5.9 run as today.
7. **Apply re-uses an existing snapshot.** If `test-snapshot.md` exists the
   writer is not re-dispatched, so a re-apply after a red gate or a `no`
   review keeps the same tests and the reviewer's tamper diff stays valid.
8. **Untestable items are walked in apply, before the implementer.** The
   writer supplies options; a behaviour option names the spec delta file
   and requirement it goes under, criterion items included, so apply writes
   it there (attributed to the user) and never edits the plan's criteria;
   the same writer is then resumed via SendMessage to test it. Items the
   project's tests cannot reach offer only "Accept untested" and "Stop"
   (user, scrutiny 2026-12-16). The red check is reported, not walked,
   unless it reads `not run` (decision 11).
9. **Every edit to a writer file is a `DEVIATIONS` line**, tagged `harness`
   or `assertion`, in the existing `<task id>: <what> — source: <…>` shape
   (the file and tag lead the "what"). This makes the reviewer's check
   mechanical: any diff not covered by a line is undeclared. An assertion
   edit needs an artifact source, else the implementer blocks — the same
   rule its Block section already applies to tasks. Apply appends these
   lines to a cumulative `## Declared edits` section of `test-snapshot.md`,
   which is what the reviewer checks, because the `**Apply notes:**` line
   is replaced on every apply (user, scrutiny 2026-12-16). Rejected:
   carrying lines over inside Apply notes (fragile merging).
10. **Red gate in apply keeps the status line and stops.** The base goes on
    the `**Apply notes:**` line (`base <sha>`), and preflight keeps a base
    from either the status line or Apply notes, so the next apply still
    diffs the whole phase. Rejected: writing the base into a
    `Scrutinized (<id>, base <sha>)` status (changes the status line, which
    the phase says stays as it was).
11. **`not run` goes to the user** (user, scrutiny 2026-12-16): at the red
    check and at either gate the main session asks "Stop to fix the test
    command (Recommended)" or "Proceed without the gate"; proceed is
    recorded as `not run — <reason> (accepted)`. A subagent that meets
    `not run` reports it and carries on, since it cannot ask. Rejected:
    never blocking (a mistyped command would run the phase to Complete
    with no test executed); always blocking (a missing service would stall
    every phase).
12. **Review runs the gate in Step 4, after all fixes, every time** a test
    command exists — not only when a fix was made — so anything changed
    since apply is covered. Red forces `no`; Review notes gains
    `green gate:` after `auto-applied:`, which archive's `criteria:` parse
    ignores.
13. **Tamper findings are never `[auto]`.** Restoring an assertion vs
    keeping it is the user's call.
14. **Writer coverage excludes command-shaped and user-run criteria.**
    Archive re-runs the first kind and the user runs the second; reporting
    them as untestable would add a picker to every phase.

15. **The writer reads proposal.md and all of design.md, never tasks.md**
    (user, scrutiny 2026-12-16), so it can reach the public names and
    contracts the change pins without seeing the build steps. Rejected:
    spec deltas only (no entry point for new behaviour); the whole change
    (it would know how the code is built).
16. **The implementer passes a writer test only through code its tasks
    describe; otherwise it blocks** (user, scrutiny 2026-12-16), naming the
    test and its mapped scenario, so the advisor or the user decides. The
    snapshot carries the writer's `## Map` for this. The spec-advisor is
    told the tests exist and may not resolve a block by editing an
    assertion. Rejected: "fix the code until green" (changes the
    no-improvise rule, which the phase puts out of scope).
17. **The writer creates new files only** (user, scrutiny 2026-12-16), and
    its `FILES` list includes fixtures. Old failures in existing test files
    therefore stay baseline failures. Rejected: redefining the baseline per
    test id (more rule changes; ids must match across runs).

## Invariants verified at propose time

- `commands/stun.md` needs no change: it matches only the status value and
  reads `<id>` from the status parenthetical; no new value is added and the
  red path leaves the status line as it was.
- `commands/archive.md` needs no change: it reads only `**Review notes:**`'s
  `criteria:` field; `green gate:` is appended after `auto-applied:`.
- Nothing commits: `git hash-object -w` writes an object, not a commit.

## Risks / Trade-offs

- [Blind tests fail on harness] → the writer fixes its own setup up to
  twice; the implementer may fix harness with a declared line.
- [Implementer weakens a test] → assertion edits need a source or block; the
  reviewer diffs against the snapshot.
- [Baseline judged from runner output] → the writer names failing tests;
  `unknown` falls back to exit 0.
- [Blob pruned before review] → should-fix finding naming the file.
- [Writer tests mirror pinned signatures] → the writer is told to assert
  only observable behaviour; outcome-only propose is a later phase.

## Test command

Command: none
