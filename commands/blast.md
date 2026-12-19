---
description: "Drive the current phase from Planned to Complete on the outcome-only track: the spec pins what must be true, Opus decides how to build it and logs its choices (run in accept-edits or auto mode for unattended apply)"
argument-hint: "[optional: scope] [optional: openspec change id]"
model: opus
disable-model-invocation: true
---

# phaser:blast — Drive the phase to Complete, outcome-only

You dispatch ONE step, exactly as `/phaser:stun` does, after putting the
phase on the blast track. The step you dispatch chains to the next one
itself until the phase is Complete or something stops the run. The track
rules live in `${CLAUDE_PLUGIN_ROOT}/reference/blast-track.md`; each step
reads them from there.

> The apply step runs unattended. For the run to proceed without stopping at
> every file write, the user should be in accept-edits or auto mode.

**The plan file is the state machine. Never decide the next step from memory.**

## Step 1: Resolve the plan file and the target phase

Read `${CLAUDE_PLUGIN_ROOT}/commands/stun.md` and follow its Step 1 and
Step 2 exactly, treating `$ARGUMENTS` as its arguments, except its Track
guard bullet, which Step 2 below replaces.

## Step 2: Put the phase on the blast track

Read the target phase's header (between its `## Phase N` heading and its first `###` heading) from disk now.

- If it carries `**Track:** blast`, go to Step 3.
- If it has no Track line and its status is Planned, insert the line
  `**Track:** blast` directly after its `**Defined:**` line, then go to
  Step 3.
- If it has no Track line and its status is past Planned, stop without
  dispatching anything. Tell the user the phase is on the stun track and
  to continue it with `/phaser:stun`.

## Step 3: Dispatch once

Follow Step 3 of `stun.md` exactly: read the status line from disk, invoke
the single matching command from its table via the Skill tool with
`--stun` and the resolved plan file path, then stop. Print nothing after
the dispatch. Stop conditions are owned by the steps, as in `stun.md`.
