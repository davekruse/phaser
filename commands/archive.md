---
description: "Step 6 of 6 — Archive the completed OpenSpec change (/opsx:archive) and mark the phase complete in the plan file (invoke only when the user asks, as the user-confirmed hand-off from /phaser:review, or when driven by /phaser:stun or /phaser:blast)"
argument-hint: "[optional: openspec change id, defaults to the phase's active change] [optional: plan file path]"
model: sonnet
---

> Invocation note: this command is only ever run by the user directly, as a
> user-confirmed hand-off from `/phaser:review`, or when driven by
> `/phaser:stun` or `/phaser:blast`. Never invoke it on your own initiative.

# phaser:archive — Close out the phase

You are closing the loop on a phase of the phased iteration workflow.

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
  "Reviewed". If there is none, ask which phase to archive.
- If the phase status is not "Reviewed", warn the user and confirm they want
  to archive anyway.
- Check `git status`: if the phase's changes are still uncommitted, point that
  out before archiving (archiving the spec should not orphan uncommitted
  work).

## Step 2: Archive

Invoke the `/opsx:archive` command (via the Skill tool) for the change
so its spec deltas are merged into the main specs and the change is moved to
the archive.

## Step 3: Tick acceptance criteria

Walk every unticked `- [ ]` item under the phase's `### Acceptance criteria`:

- If it contains a backticked shell command and a stated expected result, run
  the command from the repo root and tick it (`- [x]`) if the output matches
  the stated result. Skip and report any such command that would write
  (anything beyond a read-only check like a grep or a version read) rather
  than running it.
- Otherwise read the `criteria:` field of the phase's `**Review notes:**`
  line and find this criterion's number, counting every item under
  `### Acceptance criteria` in order, ticked ones included (first is 1).
  Listed under `met`: tick it without asking. Listed under `unverifiable`,
  listed nowhere, or the Review notes line is absent or has no `criteria:`
  field: put it to the user via the **decision protocol** in
  `${CLAUDE_PLUGIN_ROOT}/reference/decision-protocol.md` (read it first),
  quoting the criterion's text, with options "Verified — tick it
  (Recommended)" and "Not verified — leave it"; tick only on "Verified"; one
  criterion per question.

Collect the text of every criterion left unticked (failed command, declined,
or otherwise not verified). Also collect the numbers of every criterion
ticked from `met`.

## Step 4: Record completion

In the plan file, update the phase's status line to:

`**Status:** Complete (<YYYY-MM-DD>, change <change id>)`

Then record the phase in the project's docs. Read
`${CLAUDE_PLUGIN_ROOT}/reference/doc-routing.md` first for the default
paths and the "Recording a phase" override.

- Compose the one-paragraph summary of what this phase delivered (Step 5
  repeats it verbatim). If the phase's header (between its `## Phase N` heading and its first `###` heading) carries `**Track:** blast`, end the summary with "Ran on the blast track with <n> implementer decisions.", where <n> counts the lines under `## Implementation decisions` in the archived change's design.md (0 when the heading is absent). Append it to the phase log under the heading
  `## Phase N — <phase title> (<YYYY-MM-DD>, <change id>)`, where the title
  is the text after `Phase N: ` in the plan file. For a scoped plan file
  (`implementation-plan-<scope>.md`), put `<scope> ` before `Phase`.
  Create the file with the line `# Phase log` first if it does not exist.
  If the file already has a section whose heading starts with the same
  `## Phase N — ` (with the same scope prefix, if any), replace that whole
  section, heading included, instead of appending; the same applies to
  the operator to-do file below.
- If any criterion was left unticked in Step 3, append to the operator
  to-do file a section with the same heading, listing each unticked
  criterion's text as a `- [ ]` item. Create the file with the line
  `# Operator to-do` first if it does not exist. If none was left
  unticked, do not touch the file.
- If root `CLAUDE.md` has exactly one list-item line mentioning `Phase N`
  (N not followed by another digit) that also contains `<scope>` for a
  scoped plan file, or, for the unscoped plan, contains no scope of any
  other `docs/phases/implementation-plan-<scope>.md`, replace any of the words Planned,
  Proposed, Scrutinized, Implemented or Reviewed on that line with
  `Complete`. Otherwise leave root CLAUDE.md untouched. Never add a line
  to it.

## Step 5: Hand off

Confirm completion and give the summary paragraph from Step 4, then name
each file Step 4 wrote or edited (phase log at docs/phase-log.md by
default, operator to-do at docs/operator-todo.md by default, root
CLAUDE.md). Then list `Unverified criteria: <each unticked criterion, or
none>`. Then list `Ticked on review evidence: <numbers, or none>`. End with:

> **Phase N complete.** The cycle restarts with `/phaser:plan` whenever you're
> ready to define the next phase.
