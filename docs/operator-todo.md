# Operator to-do

## Phase 9 — Spec test writer step (2026-12-16, add-test-writer)

- [ ] Fixture test I, tamper path (user-run). Run a phase in which the
      implementer changes an assertion in a writer-authored test. Pass when
      the change appears as a `DEVIATIONS` line or, if undeclared, as a
      reviewer finding naming the test file.

## Phase 10 — /phaser:blast outcome-only track (2026-12-18, add-blast-track)

- [ ] Fixture test J, blast happy path (user-run). In the fixture repo on
      0.6.0, run a phase through `/phaser:blast`. Pass when the change's
      tasks name no file paths or internal names the plan did not pin, the
      implementer runs on Opus, its logged decisions appear in the archived
      design doc, the suite is green, and the phase reaches Complete.
- [ ] Fixture test K, pinned-category block (user-run). Run a blast phase
      whose implementation needs a dependency the spec does not name. Pass
      when the implementer blocks and the choice reaches the user as a
      picker, rather than being logged.
- [ ] Fixture test L, no test command (user-run). Run a blast phase whose
      change records `Command: none`. Pass when the run proceeds and the
      warning appears at apply and on the `**Apply notes:**` line.
- [ ] Fixture test M, track is sticky (user-run). On a phase that
      `/phaser:blast` has taken past Planned, run `/phaser:stun`. Pass when
      it stops and names the track without dispatching a step.
