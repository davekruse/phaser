## 1. Shared reference

- [x] 1.1 Create `reference/blast-track.md` containing exactly the text inside the outer fence of design.md § "Appendix A: `reference/blast-track.md` text" (without the fence lines). Verify: `grep -c "^## " reference/blast-track.md` returns 7.

## 2. Drivers

- [x] 2.1 Create `commands/blast.md` containing exactly the text inside the outer fence of design.md § "Appendix B: `commands/blast.md` text" (without the fence lines). Verify: `grep -c "disable-model-invocation: true" commands/blast.md` returns 1.
- [x] 2.2 In `commands/stun.md`, Step 2, insert directly after the bullet that ends `tell the
  user to run \`/phaser:plan\` to define the next one.` this bullet:
  ```
  - Track guard: read the target phase's header (between its `## Phase N` heading and its first `###` heading) from disk. If it carries
    `**Track:** blast` and its status is past Planned, stop without
    dispatching anything and tell the user the phase is on the blast track
    and to continue it with `/phaser:blast`. If it carries
    `**Track:** blast` and its status is Planned, delete that line, then
    continue.
  ```
  Verify: `grep -c "phaser:blast" commands/stun.md` returns 1.

- [x] 2.3 In each of `commands/propose.md`, `commands/scrutinize.md`, `commands/apply.md`, `commands/review.md` and `commands/archive.md`, make two replacements, each matching exactly once per file: in the frontmatter `description`, replace `driven by /phaser:stun)"` with `driven by /phaser:stun or /phaser:blast)"`; in the invocation note, replace `` `/phaser:stun`. Never invoke it on your own initiative.`` with `` `/phaser:stun` or `/phaser:blast`. Never invoke it on your own initiative.`` Change nothing else on those lines. Verify: `grep -c "or /phaser:blast)" commands/propose.md commands/scrutinize.md commands/apply.md commands/review.md commands/archive.md` prints 1 for each file.

## 3. Plan hand-off

- [x] 3.1 In `commands/plan.md`, Step 4, replace the two quoted lines
  ```
  > **Next step:** `/phaser:stun` — drive Phase N from Planned to Complete,
  > pausing only for your decisions.
  ```
  with
  ```
  > **Next step:** drive Phase N from Planned to Complete, pausing only for
  > your decisions, with either:
  > - `/phaser:stun` — the architected track: every decision is made up
  >   front and Sonnet does the coding.
  > - `/phaser:blast` — the outcome-only track: the spec pins what must be
  >   true, and Opus decides how to build it and logs its choices.
  ```
  Verify: `grep -c "phaser:blast" commands/plan.md` returns 1.

## 4. Propose

- [x] 4.1 In `commands/propose.md`, insert directly after the line `decision is made here, now, by you and the user.` a blank line and this paragraph:
  ```
  **On a blast-track phase** (its header (between its `## Phase N` heading and its first `###` heading) carries `**Track:** blast`; see
  Step 1), read `${CLAUDE_PLUGIN_ROOT}/reference/blast-track.md` before
  Step 2. Its Propose section replaces the paragraph above, the decision
  list in Step 2 and the "Every task is mechanical" bullet in Step 3.
  Everything else in this file applies as written.
  ```
  Verify: `grep -c "blast-track.md" commands/propose.md` returns 1.
- [x] 4.2 In `commands/propose.md`, Step 1, insert directly after the bullet `- If no such phase exists, stop and tell the user to run \`/phaser:plan\` first.` this bullet:
  ```
  - Note whether the target phase's header (between its `## Phase N` heading and its first `###` heading) carries a `**Track:** blast`
    line.
  ```
  Verify 4.1–4.2: `grep -c "Track:\*\* blast" commands/propose.md` returns 2.

## 5. Scrutinize

- [x] 5.1 In `commands/scrutinize.md`, Step 1, insert directly after the bullet that ends `"Proposed". If there is none, ask which phase to scrutinize.` this bullet:
  ```
  - Note whether the target phase's header (between its `## Phase N` heading and its first `###` heading) carries `**Track:** blast`.
    If it does, resolve the absolute path of
    `${CLAUDE_PLUGIN_ROOT}/reference/blast-track.md`; it is the
    `<blast track>` path.
  ```
- [x] 5.2 In `commands/scrutinize.md`, Step 2, insert directly after the closing fence of the prompt block (before `## Step 3`) a blank line and:
  ```
  On a blast-track phase, add the line `Track: <blast track>` after the
  `Phase:` line. Otherwise send the prompt exactly as shown.
  ```
  Verify 5.1–5.2: `grep -c "blast track" commands/scrutinize.md` returns 2 or more.
- [x] 5.3 In `agents/scrutinizer.md`, replace `You receive: a change id, a plan file path, and a phase number.` with `You receive: a change id, a plan file path, a phase number, and on the blast track a \`Track:\` path.`, and insert directly before the line `## Examine` this paragraph and a blank line:
  ```
  When your prompt carries a `Track:` line, read that file. Its
  Scrutinizer section changes the angles under Examine for this phase.
  ```
  Verify: `grep -c "Track:" agents/scrutinizer.md` returns 2.

## 6. Apply

- [x] 6.1 In `commands/apply.md`, Step 1, insert after the last bullet (the one ending `the \`<test gate>\` you pass to both\n  subagents.`) this bullet:
  ```
  - Note whether the target phase's header (between its `## Phase N` heading and its first `###` heading) carries `**Track:** blast`.
    If it does, read `${CLAUDE_PLUGIN_ROOT}/reference/blast-track.md` and
    resolve its absolute path; it is the `<blast track>` path, and Steps 3,
    4 and 6 follow its Apply section where they say so.
  ```
- [x] 6.2 In `commands/apply.md`, Step 3, insert directly after the closing fence of the implementer prompt block (before `## Step 4`) a blank line and:
  ```
  On a blast-track phase, dispatch with `model: opus` instead, and add the
  line `Track: <blast track>` after the `Test gate:` line. When the change
  has no test command, first give the user the warning the Apply section
  of `blast-track.md` gives. On the stun track send the prompt exactly as
  shown.
  ```
- [x] 6.3 In `commands/apply.md`, Step 4, insert directly after the closing fence of the spec-advisor prompt block a blank line and:
  ```
  On a blast-track phase, add the line `Track: <blast track>` after the
  `Change id:` line.
  ```
- [x] 6.4 In `commands/apply.md`, Step 6, insert directly after the paragraph that ends `already carries an \`**Apply notes:**\` line, replace it rather than adding\na second.` a blank line and:
  ```
  On a blast-track phase, before writing that line, append the
  implementer's `DECISIONS:` lines to design.md and report them as the
  Apply section of `blast-track.md` says. Use its `<tests>` wording when
  the change has no test command, end the Apply notes line with
  `; decisions: <n>`, and name `/phaser:blast` in place of `/phaser:stun`
  in the red-gate message below.
  ```
  Verify 6.1–6.4: `grep -c "blast" commands/apply.md` returns 4 or more.
- [x] 6.5 In `agents/implementer.md`, replace `You receive: a change id, a plan file path, a phase number, a base SHA, and a test gate path.` with `You receive: a change id, a plan file path, a phase number, a base SHA, a test gate path, and on the blast track a \`Track:\` path.`, and append to the end of the `## Read` section (directly before `## Work`) a blank-line-separated paragraph:
  ```
  When your prompt carries a `Track:` line, read that file too. Its
  Implementer section replaces the two rules of engagement under Work,
  limits Block's first paragraph to pinned items, adds to when you block,
  and adds a `DECISIONS:` section to your return block.
  ```
  Verify: `grep -c "Track:" agents/implementer.md` returns 2.
- [x] 6.6 In `agents/spec-advisor.md`, insert directly before the line `Classify the situation as exactly one of:` this paragraph and a blank line:
  ```
  When the prompt carries a `Track:` line, read that file. Its Spec
  advisor section governs how you classify on that track.
  ```
  Verify: `grep -c "Track:" agents/spec-advisor.md` returns 1.

## 7. Review

- [x] 7.1 In `commands/review.md`, Step 2, insert directly after the closing fence of the reviewer prompt block (before `## Step 3`) a blank line and:
  ```
  If the target phase's header (between its `## Phase N` heading and its first `###` heading) carries `**Track:** blast`, add the line
  `Track: <absolute path of ${CLAUDE_PLUGIN_ROOT}/reference/blast-track.md>`
  after the `Base SHA:` line. Otherwise send the prompt exactly as shown.
  ```
  Verify: `grep -c "blast-track.md" commands/review.md` returns 1.
- [x] 7.2 In `agents/reviewer.md`, replace `(may be absent — fall back to \`git diff HEAD\`, per Read).` with `(may be absent — fall back to \`git diff HEAD\`, per Read), and on the blast track a \`Track:\` path.`, and insert directly before the line `## Examine` this paragraph and a blank line:
  ```
  When your prompt carries a `Track:` line, read that file and
  `openspec/changes/<id>/design.md`'s `## Pinned outcomes` and
  `## Implementation decisions` sections. The file's Reviewer section
  changes Axis 1 for this phase.
  ```
  Verify: `grep -c "Track:" agents/reviewer.md` returns 2.

## 8. Archive

- [x] 8.1 In `commands/archive.md`, Step 4, in the first bullet, insert directly after the sentence `Compose the one-paragraph summary of what this phase delivered (Step 5\n  repeats it verbatim).` this sentence: `If the phase's header (between its `## Phase N` heading and its first `###` heading) carries \`**Track:** blast\`, end the summary with "Ran on the blast track with <n> implementer decisions.", where <n> counts the lines under \`## Implementation decisions\` in the archived change's design.md (0 when the heading is absent).` Verify: `grep -c "Implementation decisions" commands/archive.md` returns 1.

## 9. Docs and version

- [x] 9.1 In `README.md`, insert directly after the table row starting `|      | \`/phaser:stun\`` this row:
  `|      | \`/phaser:blast\`     | Opus 5.5                       | Like stun, on the outcome-only track: the spec pins what must be true, an Opus implementer decides how and logs its choices |`
- [x] 9.2 In `README.md`, insert directly before the line `## How decisions reach you` this section and a blank line:
  ```
  ## Two tracks

  `/phaser:stun` runs the architected track: propose makes every decision
  up front (paths, names, signatures) and a Sonnet implementer types it
  exactly. Pick it when you want to control the how, or to keep coding
  cheap.

  `/phaser:blast` runs the outcome-only track. The spec pins only what must
  be true: behaviour, external contracts, the public entry point each
  scenario is tested through, irreversible data changes, new dependencies,
  security boundaries, invariants, and anything you wrote under the phase's
  "Constraints / early decisions". An Opus implementer decides the rest,
  may refactor what it touches, and logs each significant choice. Apply
  writes those choices into the change's design.md under
  `## Implementation decisions`. It still blocks and asks you before adding
  a dependency, changing data irreversibly, crossing a security boundary or
  changing an external contract the spec does not pin. Tests, the green
  gate, scrutiny and review all run; review judges outcomes, not paths and
  names. With no test command it warns that review is the only check, and
  carries on.

  Both drivers take a phase written by `/phaser:plan`. The first one you run
  on a phase sets its track (blast writes `**Track:** blast` under
  `**Defined:**`), and every later step, by hand or driven, follows it. Each
  driver refuses a phase the other has taken past Planned.
  `reference/blast-track.md` holds the blast rules.
  ```
- [x] 9.3 In `README.md`, replace `it names \`/phaser:stun\` as the next step.` with `it names \`/phaser:stun\` and \`/phaser:blast\` as the next step.`; in the layout tree insert `│   ├── blast.md                  # /phaser:blast      (model: opus)` directly before the `stun.md` line, and `│   ├── blast-track.md            # rules of the outcome-only track` directly before the `decision-protocol.md` line. Verify 9.1–9.3: `grep -c "phaser:blast" README.md` returns 4 or more.
- [x] 9.4 In `.claude-plugin/plugin.json`, change `"version": "0.5.9"` to `"version": "0.6.0"`. Verify: `grep -c '"0.6.0"' .claude-plugin/plugin.json` returns 1.
- [x] 9.5 In `brainstorm.md` (repo root, untracked and git-ignored, never commit it), append a line `Landed as Phase 10 (/phaser:blast, change add-blast-track), 2026-12-17.` at the end. Verify: `git status --short brainstorm.md` prints nothing.

## 10. Invariants

- [x] 10.1 Confirm `git diff --quiet -- agents/test-writer.md reference/test-gate.md commands/aim.md commands/clean.md` exits 0 (these files must not change).
- [x] 10.2 Run `openspec validate add-blast-track --type change` and confirm it reports the change valid.
