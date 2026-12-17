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
