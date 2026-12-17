# Phase log

## Phase 9 — Spec test writer step (2026-12-16, add-test-writer)

Phase 9 added a cold test-writer step to `/phaser:apply`. When a change
records a test command in design.md, a new Opus `test-writer` subagent
reads the plan phase and the change's proposal, design and spec deltas
(never tasks.md) and writes one test per spec scenario, behavioural
acceptance criterion and stated invariant, through public interfaces and in
new files only, before any code exists. It runs a red check and returns a
test-to-scenario map, baseline failures and the items it could not test,
which apply walks with the user. Apply snapshots the writer's files as git
blobs (no commit) in `test-snapshot.md`; the implementer may fix their
harness but must declare every edit, passes a failing test only through
code its tasks describe, and blocks otherwise; the reviewer flags undeclared
assertion changes against the snapshot's cumulative declared edits. A green
gate, the full suite judged against the pre-implementation baseline, runs
after apply and again after review's fixes; red stops the phase, and a
suite that cannot run is put to the user. The shared rules live in
`reference/test-gate.md`. With no test command the step and gate are
skipped. Version 0.5.9.
