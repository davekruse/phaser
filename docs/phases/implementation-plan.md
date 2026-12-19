# phaser — implementation plan

The numbered sequence of development phases for the phaser plugin itself.
Append-only: each `/phaser:plan` adds a phase; later steps update status lines.

## Phase 1: /phaser:stun harness and /phaser:aim alias

**Status:** Complete (2026-09-15, change add-stun-harness)
**Defined:** 2026-09-10

### Goal
A single command, `/phaser:stun`, drives a phase from Planned to Complete
inside one Claude Code session, pausing only for user decisions. Cold-read
steps run in isolated subagents so `/clear` leaves the workflow entirely.

### Requirements
- `/phaser:stun [scope | change id]` reads the phase status line from disk
  and dispatches the one matching `/phaser:*` command with `--stun`; each
  command then chains to the next at its hand-off without asking, until
  Complete. (Revised during scrutiny: stun cannot loop, because a
  Skill-invoked command never returns control to it — the chain is the
  driver and stun is a one-shot dispatcher.)
- Stops on: Complete (offer `/phaser:plan` for N+1), user says stop, or a
  step finishes without advancing the status line — each reported plainly by
  the step that stops, which simply does not chain.
- Every command stun can dispatch strips the literal `--stun` from
  `$ARGUMENTS` before parsing its own arguments, and accepts an optional
  resolved plan file path so no step re-resolves or re-guesses the scope
  (added during scrutiny).
- Scrutinize, apply and review each run their heavy work in a dedicated
  subagent with an exact model pin (opus / sonnet / opus) and return a
  fixed-shape block; the main session walks the user through items one at
  a time via the decision protocol.
- Apply's implementer subagent returns BLOCKED on spec ambiguity; main
  routes it through spec-advisor (RESOLVED → resume) or the user
  (ESCALATE → decide → resume), resuming the same subagent with context intact.
- Review "Fix now" edits are applied by the main session.
- Main session is the only writer of `docs/phases/`; subagents receive
  identifiers (change id, paths, base SHA) only — never main's own reading.
- Every hand-off block chains without `/clear`; both fresh-context checks
  and all "`/clear` then…" instructions are removed.
- `disable-model-invocation: true` remains only on plan, aim, stun; the
  other five carry a description guard allowing invocation when stun drives.
- `/phaser:aim` is a pointer command that reads `commands/plan.md` and
  follows it with the same arguments — plan's `disable-model-invocation`
  keeps it off the model's invocable list, so it cannot be Skill-invoked
  (corrected during scrutiny).
- Manual `/phaser:scrutinize|apply|review` and the stun-driven step are the
  same command text — no parallel implementations.

### Out of scope
- Agent SDK / headless harness, Workflow tool, `/loop`
- Running more than one phase per `/phaser:stun` invocation
- Changes to `/phaser:plan` beyond the alias
- Batching or auto-resolving findings without the user

### Dependencies
- Claude Code Agent tool with per-call `model`, SendMessage to resume a
  subagent, Skill tool for command invocation
- OpenSpec `/opsx:*` in the target project (propose, archive, verify)

### Acceptance criteria
- [x] On a throwaway fixture repo with OpenSpec initialized and one small
      Planned phase, `/phaser:stun` reaches Complete with every status
      transition recorded in the plan file.
- [x] One forced BLOCKED round-trip (ambiguous task) resolves via
      spec-advisor and the implementer resumes without re-reading tasks.
- [x] `/phaser:scrutinize <id>` run manually in a warm session produces
      findings from the subagent, not the conversation.
- [x] `grep -rn "/clear" commands/ README.md` returns nothing.
- [x] `/phaser:aim` behaves identically to `/phaser:plan`.

### Constraints / early decisions
- Approach A from design discussion: stun is a thin driver over the
  existing commands; cold reads move to `agents/`, commands become
  dispatch-and-walk.
- Subagents cannot spawn subagents — implementer↔advisor relay goes via main.
- stun pinned to `claude-fable-5-1`; main-session steps run on the session
  model under stun, subagent steps are exact.

### Scrutiny notes (2026-09-10)
Five findings resolved: the D13 loop was replaced by one-shot dispatch plus
the `--stun` chain; `/phaser:aim` now reads `plan.md` instead of invoking it;
all five dispatched commands strip `--stun` and accept a plan file path; the
README's between-phases tip is worded without the literal `/clear` so the
grep criterion holds at zero; `subagent_type` values are plugin-namespaced
and the advisor dispatch carries the change id.

### Review notes (2026-09-10)
Seven findings; six fixed in place (SendMessage now addresses the implementer
by the handle its Agent call returned; the implementer's Isolation paragraph
says "do the work, then return your verdict block" and D9 is amended to match;
apply Step 4 now applies the advisor's `SPEC UPDATES NEEDED` to the OpenSpec
artifacts; the subagent-steps delta says "identifiers only" instead of "only
the change id and base SHA"; stun states that `<id>` comes from the status
line's parenthetical; review's "do not read the diff" is scoped to before
dispatch). One accepted as-is: `agents/spec-advisor.md` still says the
implementer relays options to the user — left untouched to honor the phase's
"no changes needed" invariant.

Deferred: acceptance criteria 1, 2, 3 and 5 are unverified — they need the
fixture runs in tasks 6.1–6.4, which are user-run and require the plugin
reloaded at 0.5.0. Criterion 4 (`grep -rn "/clear" commands/ README.md`)
verified passing. Run 6.1–6.4 before `/phaser:archive`.

### Key code touchpoints
- `commands/{propose,scrutinize,apply,review,archive}.md` — hand-off blocks,
  guards, Step 0 checks
- `agents/spec-advisor.md` — confirm no changes needed
- `reference/decision-protocol.md` — confirm no changes needed

### Companion docs
- `README.md` — workflow table (stun row, aim row), model-pin paragraph,
  "after /clear" language, Layout tree

## Phase 2: Harden the apply/review/archive loop

**Status:** Complete (2026-09-15, change harden-apply-loop)
**Defined:** 2026-09-15
**Review notes:** 2026-09-15; verdict: yes; deferred: none (5 findings, all fixed in review; propose.md guard reworded at the user's choice)

### Goal
Close the six findings from the Phase 1 fixture run so that every decision
made during a phase is recorded where the next step will see it, every
acceptance criterion has an owner, and no step references a tool that does
not exist. Also bring the plan interview in line with the decision protocol the
other steps use. Hardening only: no new commands, agents, or capabilities.

### Requirements
- The implementer may resolve a task-level ambiguity from any artifact in
  the change (proposal, design, spec deltas). It blocks only when no
  artifact answers the question. Its agent definition states this contract
  explicitly.
- Any resolution the implementer makes on its own, and any resolution
  relayed to it from the advisor or the user, appears as a line under
  `DEVIATIONS` in its return block. "none" is only valid when every task was
  executed exactly as its text reads.
- The apply command reports every `DEVIATIONS` line to the user and records
  them in the plan file's phase section, so review and archive can see them.
- The archive step re-runs command-shaped acceptance criteria and ticks
  them on pass, asks the user about every other unticked criterion one at a
  time, and names any left unticked. (Revised during scrutiny: was "ticks
  what it can verify, trusting the review verdict for the rest".)
- The review step records its verdict and deferred items as a fixed
  `**Review notes:**` line; apply's `**Apply notes:**` line has the same
  shape. Both sit after `**Defined:**` (added during scrutiny).
- The reviewer no longer raises an unticked acceptance checkbox as a
  finding.
- The reviewer's spec-verification step invokes a tool that exists in
  OpenSpec 1.13 (`openspec validate`), and its `VERIFY` line summarises that
  tool's actual output.
- When a scrutinize or review finding is that a document makes a false
  claim about the codebase, the recommended option corrects the document.
- When a step reports a decision that the user made, it attributes the
  decision to the user, not to itself.
- `/phaser:plan` (and therefore `/phaser:aim`) interviews the way the other
  steps do: one question at a time, as selectable multiple-choice options
  via the decision protocol wherever the answer space can be enumerated,
  falling back to prose only for genuinely open-ended questions such as
  the opening "what should this phase accomplish?".
- When plan/aim finishes recording the phase, its hand-off names
  `/phaser:stun` as the next step, not `/phaser:propose`.

### Out of scope
- New commands, agents, subagent models, or plan-file formats.
- Changes to `/phaser:stun` or `/phaser:propose`.
- Changes to `/phaser:plan` beyond its question style and hand-off line.
- Changing the reviewer's severity scheme or the scrutinizer's angle list.
- Re-running the full Phase 1 verification suite; only the two tests below.

### Dependencies
- Phase 1 (the harness, agents, and return blocks this phase amends).
- OpenSpec 1.13 CLI (`openspec validate <id> --type change`; validate has no
  `--change` flag — corrected during propose).
- The fixture repo at `../temp` with Phase 4 (`version-script`) left at
  Scrutinized.

### Acceptance criteria
- [ ] Fixture test A (user-run). In `../temp`, install 0.5.1. Phase 4
      (`version-script`) is at Scrutinized: edit its `tasks.md` task 1.1 to
      name `bin/version` or `scripts/version` without choosing, leave
      design.md D1 at `bin/version`, run `/phaser:apply version-script`.
      Pass when the implementer returns DONE without BLOCKED, its
      `DEVIATIONS` names task 1.1, `bin/version` and design D1, and Phase
      4's section gains an `**Apply notes:**` line carrying it.
- [ ] Fixture test B (user-run). Append a trivial Phase 5 to the fixture
      plan and run `/phaser:stun` to Complete. Pass when the reviewer's
      `VERIFY` line quotes `openspec validate` output, the review raises no
      checkbox finding, a `**Review notes:**` line appears after Apply
      notes, archive ticks Phase 5's behavioral criterion silently if the
      reviewer marked it met, asks only if marked unverifiable, and the closing summary reads `Unverified criteria:
      none`.
- [ ] `grep -rn "opsx:verify" agents/ commands/` returns nothing.
- [ ] Fixture test C (user-run). Run `/phaser:aim` in the fixture. Pass
      when the opening message is a prose question, every later question
      with enumerable answers arrives as an AskUserQuestion, one per
      message, the closing line names `/phaser:stun`, and no
      `/phaser:propose` invocation follows.
- [ ] `.claude-plugin/plugin.json` reads `0.5.1`.

### Constraints / early decisions
- Blocking contract: lenient (resolve from any artifact, block only on
  spec-wide silence). Decided 2026-09-15.
- Checkbox owner: archive, not review. Decided 2026-09-15.
- Patch release, not minor.
- Plan cannot Skill-invoke `/phaser:stun` (stun carries
  `disable-model-invocation: true`), so the hand-off is a suggestion the
  user runs, not an automatic chain.

### Key code touchpoints
- `agents/implementer.md`: Block and Return sections carry the contract
  and the DEVIATIONS rule.
- `agents/reviewer.md`: Axis 1 verify step; findings rules.
- `agents/scrutinizer.md`, `agents/reviewer.md`: option-ordering guidance
  for false-claim findings.
- `commands/apply.md` Step 4: DEVIATIONS reporting and plan-file recording.
- `commands/archive.md`: new checkbox-ticking step before status update.
- `commands/scrutinize.md`: no change; confirm. `commands/review.md`: Step
  4 emits the Review notes line (added during scrutiny).
- `reference/decision-protocol.md`: attribution wording, if that is where
  it belongs.
- `commands/plan.md` Steps 2 and 4: interview style and hand-off.
  `commands/aim.md` needs no change; confirm.

### Companion docs
- `README.md`: "How decisions reach you" section, if the DEVIATIONS record
  or the checkbox ownership changes what the user sees, and its "`plan` is
  the exception" sentence, which stops being true.

### Scrutiny notes (2026-09-15)
Five findings, all resolved by the user: archive asks per behavioral
criterion instead of ticking on the review verdict; review emits a fixed
`**Review notes:**` line so archive has a verdict to read; task 7.3's grep
is scoped to Step 4; the user-run fixture tests moved from tasks.md into the
acceptance criteria above; Apply/Review notes anchor after `**Defined:**`.

## Phase 3: Archive ticks on evidence, asks only when there is none

**Status:** Complete (2026-09-22, change archive-ticks-on-evidence)
**Defined:** 2026-09-22
**Apply notes:** 2026-09-22; deviations: none
**Review notes:** 2026-09-22; verdict: yes; deferred: none; criteria: met 1,2,4; unverifiable 3

### Goal
`/phaser:archive` ticks every acceptance criterion the reviewer verified
without asking, and asks the user only about criteria the reviewer could
not verify from the diff. The evidence lives on disk: the reviewer reports a
per-criterion status, review records it in the Review notes line, archive
reads it.

### Requirements
- The reviewer's return block gains a `CRITERIA:` section listing every
  acceptance criterion of the phase by number with one of `met`,
  `not-met`, or `unverifiable` (needs a run the diff cannot show, such as a
  fixture or manual check), each with a one-line reason.
- The Review notes line records that list:
  `criteria: met 1,3; unverifiable 2`. (Revised during scrutiny: no
  `not-met` field, since a `no` verdict writes no line.)
- Archive Step 3 becomes: run command-shaped criteria as today; tick every
  criterion the Review notes line marks `met` without asking; ask via the
  decision protocol for `unverifiable` or unlisted ones. Numbering counts
  every criterion, ticked ones included. With nothing unverifiable, archive
  asks nothing.
- A `not-met` criterion is also a review finding (should-fix or blocker),
  so a yes verdict with a `not-met` criterion is inconsistent; the reviewer
  returns `no` in that case. After its Fix-now walk, review re-judges each
  `not-met` criterion (re-running command-shaped ones) and lifts the verdict
  to yes if none remain (added during scrutiny).
- Phase 2's fixture test B is amended: archive asks about Phase 5's
  criterion only if the reviewer marked it unverifiable; a criterion the
  reviewer marked met is ticked silently.

### Out of scope
- Any change to how command-shaped criteria are run.
- Changes to scrutinizer, implementer, apply, plan, stun, propose.
- Reviewer verifying criteria by running the app; it judges from the diff.

### Dependencies
- Phase 2 (Review notes line, archive Step 3).
- Phase 2's fixture tests A and C have not been run yet; run them on 0.5.1.
  Test B is superseded by this phase's test D (its wording was amended
  during propose and can no longer run on 0.5.1).

### Acceptance criteria
- [x] `grep -c "CRITERIA:" agents/reviewer.md` returns 1 or more.
- [x] `grep -c "unverifiable" commands/archive.md` returns 1 or more.
- [ ] Fixture test D (user-run). Run a phase through `/phaser:stun` to
      Complete in `../temp` whose acceptance criteria include at least one
      non-command criterion the reviewer can judge met from the diff. Pass
      when the reviewer block carries a `CRITERIA:` section, the Review
      notes line carries `criteria:`, and archive ticks that criterion
      without a picker.
- [x] `.claude-plugin/plugin.json` reads `0.5.2`.

### Constraints / early decisions
- Evidence source is the reviewer's per-criterion report, not a wording
  heuristic in archive (decided 2026-09-22).
- Patch release.

### Key code touchpoints
- `agents/reviewer.md`: Axis 1 acceptance-criteria bullet and the Return
  block.
- `commands/review.md` Step 4: Review notes line format.
- `commands/archive.md` Step 3: tick rule.
- `openspec/specs/phase-closeout/spec.md` and
  `openspec/specs/subagent-steps/spec.md`: MODIFIED deltas.

### Companion docs
- `README.md`: the sentence describing what archive ticks and asks.

### Scrutiny notes (2026-09-22)
Eight findings, all resolved by the user: the dead `not-met` field dropped
from the Review notes line and archive; task from-strings corrected to the
files' wrapped lines with wrap-safe greps; unlisted criteria ask, numbering
counts ticked items; fixture test D now needs a non-command criterion;
proposal and design corrected to say the Phase 2 test B edit was made during
propose; test B superseded by D, A and C still on 0.5.1; the risk text now
names archive's "Ticked on review evidence" line as the mitigation; review
re-judges `not-met` criteria after Fix-now and lifts the verdict.

## Phase 4: Repin to Opus 5.5

**Status:** Complete (2026-09-22, change repin-opus-5-5)
**Defined:** 2026-09-22
**Apply notes:** 2026-09-22; deviations: none
**Review notes:** 2026-09-22; verdict: yes; deferred: none; criteria: met 1,2,4; unverifiable 3

### Goal
Move every Fable and Opus pin in the plugin onto Claude Opus 5.5
(`claude-opus-5-5`, released 2026-09-22), which Anthropic's docs now
recommend as the default and which matches Fable 5.1 on most work at
lower cost. Every pin becomes an alias. (Revised during scrutiny: the
Agent tool's `model` parameter accepts only `sonnet|opus|haiku|fable` and
overrides agent frontmatter, so an exact id cannot bind on a subagent
dispatch; the user chose the alias everywhere.)

### Requirements
- `commands/plan.md`, `commands/aim.md`, `commands/propose.md`,
  `commands/stun.md`: frontmatter `model: claude-fable-5-1` becomes
  `model: opus`.
- Opus-pinned commands and agents stay on the `opus` alias (revised
  during scrutiny; was: exact `claude-opus-5-5`).
- The aim-alias spec's "Fable model pin" wording becomes tier-neutral
  (added during scrutiny).
- No file under `commands/`, `agents/` or `README.md` carries the string
  `claude-fable-5-1` afterwards; plan-file history and archived changes
  are left alone (scoped during scrutiny).
- README: workflow table model column, the pin paragraph (every pin is an
  alias), and the Layout tree comments all reflect the new pins.

### Out of scope
- Sonnet pins (implementer, apply, archive) stay `sonnet`.
- Any prompt-text tuning for Opus 5.5 behavior.
- Effort settings.

### Dependencies
- Claude Code resolving `opus` to Opus 5.5.

### Acceptance criteria
- [x] `grep -rn "claude-fable-5-1" commands/ agents/ README.md` returns
      nothing.
- [x] `grep -c "^model: opus$" commands/plan.md commands/aim.md
      commands/propose.md commands/stun.md` returns 1 for each.
- [ ] Fixture test E (user-run). Run one trivial phase through
      `/phaser:stun` in `../temp` on 0.5.3. Pass when the scrutinizer and
      reviewer dispatch lines show Opus 5.5 and the phase reaches
      Complete. The four repinned main-session steps bind only on direct
      invocation and are not covered.
- [x] `.claude-plugin/plugin.json` reads `0.5.3`.

### Constraints / early decisions
- Fable steps → `opus` alias (decided 2026-09-22). Opus steps → exact
  `claude-opus-5-5` was decided the same day and reversed at scrutiny:
  alias everywhere.
- Patch release.

### Key code touchpoints
- `commands/{plan,aim,propose,stun}.md` frontmatter. Everything else
  under `commands/`, `agents/` and `reference/` needs no change; confirm.
- `openspec/specs/aim-alias/spec.md`: MODIFIED delta.

### Companion docs
- `README.md` table, pin paragraph, Layout tree.

### Scrutiny notes (2026-09-22)
Six findings, all resolved by the user: the Agent tool cannot dispatch an
exact model id and overrides frontmatter, so Opus steps stay on the alias
(reversing the propose-time decision); the aim-alias spec gets a
tier-neutral MODIFIED delta instead of skip_specs; the README paragraph
and Layout task were corrected for the alias-only outcome (three Fable
comments, not four); fixture test E reworded to what a transcript can
show; the no-`claude-fable-5-1` requirement scoped to commands/, agents/,
README.

## Phase 5: Review auto-applies obvious fixes

**Status:** Complete (2026-09-22, change review-auto-apply)
**Defined:** 2026-09-22
**Apply notes:** 2026-09-22; deviations: none
**Review notes:** 2026-09-22; verdict: yes; deferred: none; criteria: met 1,2,4; unverifiable 3; auto-applied: 1

### Goal
`/phaser:review` applies a finding's recommended remedy without asking
when the reviewer marks it `[auto]`: severity nit or should-fix, the
recommended remedy has no con, confidence is high, and the edit is a
single obvious change. The user sees every auto-applied fix in the
summary but is asked only about findings that carry a real trade-off.

### Requirements
- The reviewer's findings block gains an optional `[auto]` tag after the
  severity tag, e.g. `1. [nit] [auto] <title>`. The reviewer sets it only
  when all hold: severity is nit or should-fix; the recommended remedy's
  con reads `none`; the fix is one localized edit with one defensible
  form; the reviewer is highly confident; the finding does not name a
  `not-met` criterion (added during scrutiny). Blockers are never
  `[auto]`.
- Review Step 3: before the walk, apply every `[auto]` finding's
  recommended remedy, then present the numbered summary with auto-applied
  findings marked "applied" and walk only the rest via the decision
  protocol. A finding with no remaining pickers means no picker at all.
  An `[auto]` remedy that cannot be applied as written is walked like any
  untagged finding (added during scrutiny).
- The Review notes line records the count: `auto-applied: <n|none>`.
- The decision protocol gains a general clause: a step may act without
  asking when the recommended option has no con and confidence is high,
  provided the action is reported. Scrutinize does not adopt it in this
  phase.

### Out of scope
- Auto-resolving scrutinize findings or apply escalations.
- Auto-applying blockers.
- Changing severity definitions.

### Dependencies
- Phase 3 (reviewer block shape, Review notes line).

### Acceptance criteria
- [x] `grep -c "\[auto\]" agents/reviewer.md` returns 2 or more.
- [x] `grep -c "auto-applied" commands/review.md` returns 1 or more.
- [ ] Fixture test F (user-run). Run one phase through `/phaser:stun` in
      `../temp` on 0.5.4 whose review yields at least one `[auto]`
      finding. Pass when that finding is applied with no picker, appears
      as "applied" in the summary, and the Review notes line carries
      `auto-applied: <n>`.
- [x] `.claude-plugin/plugin.json` reads `0.5.4`.

### Constraints / early decisions
- Signal is a reviewer-set `[auto]` tag, not main's judgment (decided
  2026-09-22).
- Severity cap: nit and should-fix only (decided 2026-09-22).
- Patch release.

### Key code touchpoints
- `agents/reviewer.md`: Return section and block placeholder.
- `commands/review.md` Step 3 and Step 4 (Review notes line).
- `reference/decision-protocol.md`: new clause.
- `openspec/specs/subagent-steps/spec.md`: MODIFIED delta;
  `openspec/specs/decision-protocol/spec.md`: ADDED requirement
  (corrected during scrutiny).
- `commands/scrutinize.md`, `agents/scrutinizer.md`: no change; confirm.

### Companion docs
- `README.md`: "How decisions reach you" section.

### Scrutiny notes (2026-09-22)
Five findings, resolved by the user: an `[auto]` remedy that doesn't apply
cleanly falls back to a picker; a finding naming a `not-met` criterion is
never `[auto]`, so a `no` verdict only flips with a user decision (re-judge
keeps "Fix now" only); task 2.3 now names the rewrap point and the count's
source; the README sentence is a new paragraph and the Review notes summary
line is left alone; fixture test F left as written.

## Phase 6: Auto-decide no-brainers in review and scrutinize

**Status:** Complete (2026-09-24, change auto-decide-no-brainers)
**Defined:** 2026-09-24
**Apply notes:** 2026-09-24; deviations: none
**Review notes:** 2026-09-24; verdict: yes; deferred: none; criteria: met 1,2,3,4,6; unverifiable 5; auto-applied: 2

### Goal
`/phaser:review` and `/phaser:scrutinize` stop asking about choices with an
obvious answer. A remedy qualifies when it has no cons, or when its only con
is extra work. A remedy with no cons also qualifies when the other remedies
are clearly worse. Changes that sync specs, docs or CLAUDE.md to what the
code actually does are always applied without asking. The user is asked only
about real trade-offs.

### Requirements
- `[auto]` eligibility (reviewer, and now scrutinizer) is broadened. A
  finding qualifies when (a) the recommended remedy's con reads `none` or
  names only extra effort or work, or (b) the recommended remedy has no con
  and the subagent is confident every alternative is clearly worse. The
  "one defensible form" condition is dropped.
- A remedy that only brings OpenSpec specs, README or other docs, or
  CLAUDE.md into line with the actual code is always `[auto]`.
- The severity cap is removed: blockers can be `[auto]`.
- A finding that names a `not-met` criterion can be `[auto]`. After it is
  applied, the Step 4 re-judge counts it as addressed, so the verdict can
  move to `yes` without a user decision.
- Auto-applied blockers and auto-applied `not-met` fixes are each reported
  as a separate information point in the summary: the choice made, why it
  was obvious, and the alternatives. They are never a bare "applied" line.
- Scrutinize: the scrutinizer tags `[auto]` under the same rules. Step 3
  applies `[auto]` resolutions to the change artifacts before the walk and
  walks only the rest. A resolution that cannot be applied as written falls
  back to a picker.
- The Scrutiny notes subsection's first sentence records the count,
  `<n> findings; auto-applied: <n|none>.` (reworded during scrutiny).
- The decision protocol's "obvious choices" clause is updated to the
  broadened rule and names both review and scrutinize.
- Version bump to 0.5.5.

### Out of scope
- Apply escalations and spec-advisor, plan and propose. These keep asking.
- Changing severity definitions.
- Changes to stun's own chaining behavior.

### Dependencies
- Phase 5 (the `[auto]` tag, Review notes `auto-applied` field, the
  decision-protocol clause).

### Acceptance criteria
- [x] `grep -c "\[auto\]" agents/scrutinizer.md` returns 2 or more.
- [x] `grep -c "auto-applied" commands/scrutinize.md` returns 1 or more.
- [x] `agents/reviewer.md` no longer excludes blockers or `not-met`
      findings from `[auto]`, and its eligibility text treats extra effort
      as not a con.
- [x] `reference/decision-protocol.md` names both `/phaser:review` and
      `/phaser:scrutinize` as adopting the clause, and includes the always
      rule for syncing specs, docs and CLAUDE.md.
- [x] Fixture test G (user-run). Run one phase through `/phaser:stun` in
      `../temp` on 0.5.5. Pass when at least one scrutinize finding and one
      review finding are auto-applied with no picker, and any auto-applied
      blocker appears as an information point.
- [x] `.claude-plugin/plugin.json` reads `0.5.5`.

### Constraints / early decisions
- Scope is review and scrutinize (user, 2026-09-24).
- Blockers are eligible, and each one is reported as an information point
  (user, 2026-09-24).
- `not-met` fixes are eligible, and the re-judge can move the verdict
  (user, 2026-09-24).
- The signal stays a subagent-set `[auto]` tag, following Phase 5.
- Patch release.
- Two equally good no-con options still go to a picker (user, scrutiny
  2026-09-24).
- The sync-to-code rule applies only when the sync is the recommended remedy
  and the code is confidently correct; scrutinize may auto-correct Key code
  touchpoints but never Requirements, Constraints or Acceptance criteria
  (scrutiny 2026-09-24).

### Key code touchpoints
- `agents/reviewer.md`: the `[auto]` eligibility paragraph and the block.
- `agents/scrutinizer.md`: Return section; add the `[auto]` tag.
- `commands/review.md`: Step 3 (information points) and Step 4 (the re-judge
  accepts auto-applied fixes).
- `commands/scrutinize.md`: Step 3 (auto-apply before the walk) and Step 4
  (the count in Scrutiny notes).
- `reference/decision-protocol.md`: clause 5.
- `openspec/specs/subagent-steps/spec.md`,
  `openspec/specs/decision-protocol/spec.md`: MODIFIED deltas.
- `commands/{apply,plan,propose,archive,stun}.md`, `agents/{implementer,
  spec-advisor}.md`: no change; confirm.

### Companion docs
- `README.md`: the "How decisions reach you" section.

### Scrutiny notes (2026-09-24)
7 findings; auto-applied: 5. I applied five no-downside fixes: the always-sync
rule applies only when the sync is the recommended remedy and the code is
confidently right; the Scrutiny notes wording in the phase now matches the
subsection format; multi-word verify greps join lines first; scrutinize Step 4
now also lists spec deltas; README gains a Scrutiny notes clause. The user
chose that scrutinize may auto-correct Key code touchpoints but never
Requirements, Constraints or Acceptance criteria, and that ties between equally
good options still go to a picker.

## Phase 7: Route phase documentation out of root CLAUDE.md

**Status:** Complete (2026-11-03, change route-phase-docs)
**Defined:** 2026-11-02
**Apply notes:** 2026-11-03; deviations: none
**Review notes:** 2026-11-03; verdict: yes; deferred: none; criteria: met 1,2,3,4,5,6,8; unverifiable 7; auto-applied: none

### Goal
Phaser stops growing root CLAUDE.md one block per phase. Archive writes the
phase summary and unverified criteria to dedicated files, propose and plan
send each kind of document to its proper home, and review and scrutinize
catch narrative added to root CLAUDE.md at the first pass.

### Requirements
- Default doc locations, used when the project has no "Recording a phase"
  rule (in its CLAUDE.md): `docs/phase-log.md`, `docs/operator-todo.md`,
  `docs/runbook.md`, `docs/decisions.md`. A project's "Recording a phase"
  rule always overrides these defaults.
- Archive appends Step 5's delivery paragraph to the phase log under
  `## Phase N — <name> (<YYYY-MM-DD>, <change id>)`, creating the file if
  absent.
- Archive writes the unticked criteria from Step 3 to the operator to-do
  file under a heading for the phase; nothing is written when none are
  unticked.
- Archive updates the phase's existing line in root CLAUDE.md's index if
  one exists; it never adds a line or an index.
- Propose Step 3 gains a routing rule: a root CLAUDE.md task may only add
  an index line or a rule that breaks things when ignored; how an area
  works now goes in the nearest folder CLAUDE.md; recipes go in the
  runbook; the reasons behind choices go in the decisions log; never "add a
  block under Phase N status"; a project's "Recording a phase" rule wins.
- Plan's Companion docs guidance suggests the phase log, runbook, to-do
  file, decisions log and area CLAUDE.md by default, not root CLAUDE.md.
- Reviewer and scrutinizer flag a task or diff that adds narrative to root
  CLAUDE.md as should-fix `[auto]`, remedy: reroute it per the routing
  rule.
- Reviewer and scrutinizer flag root CLAUDE.md over about 25 KB as a nit,
  report only (not `[auto]`), recommending a split.
- Version bump to 0.5.7.

### Out of scope
- A one-time command that splits an already-bloated CLAUDE.md (candidate
  Phase 8).
- Creating a per-phase index in CLAUDE.md.
- Auto-detecting existing TODO/runbook/ADR files with other names.
- Rewriting existing project CLAUDE.md content.

### Dependencies
- Phase 6 (`[auto]` eligibility and the sync-docs-to-code rule).
- Phase 3 (archive's Step 3 criteria collection).

### Acceptance criteria
- [x] `grep -c "phase-log.md" commands/archive.md` returns 1 or more.
- [x] `grep -c "operator-todo.md" commands/archive.md` returns 1 or more.
- [x] `grep -c "Recording a phase" commands/propose.md` returns 1 or more.
- [x] `grep -c "Phase N status" commands/propose.md` returns 1 or more.
- [x] `grep -c "25 KB" agents/reviewer.md agents/scrutinizer.md` reports
      1 or more for each file.
- [x] `commands/plan.md`'s Companion docs guidance names the phase log
      and runbook, and does not suggest root CLAUDE.md.
- [x] Fixture test H (user-run). Run one phase through `/phaser:stun` in
      `../temp` on 0.5.7. Pass when no task adds a block to root CLAUDE.md,
      `docs/phase-log.md` gains the phase heading, and any unticked
      criterion lands in `docs/operator-todo.md`.
- [x] `.claude-plugin/plugin.json` reads `0.5.7`.

### Constraints / early decisions
- Scope is items 1–4; the split command is deferred (user, 2026-11-02).
- Flat `docs/` defaults (user, 2026-11-02).
- Archive updates a CLAUDE.md index line only if present (user,
  2026-11-02).
- Narrative: should-fix `[auto]`; size: nit, report only (user,
  2026-11-02).
- Narrative content the phase itself explicitly asks to put in root
  CLAUDE.md is raised without `[auto]` (user, scrutiny 2026-11-03).
- The CLAUDE.md index-line match is scope-aware (user, scrutiny
  2026-11-03).
- An archive re-run replaces its phase-log and to-do sections rather than
  appending (user, scrutiny 2026-11-03).
- Patch release.

### Key code touchpoints
- `commands/archive.md`: Steps 3–5 (collected criteria and summary now
  written to files).
- `commands/propose.md`: Step 3, the "Companion docs" sentence.
- `commands/plan.md`: Step 2 Companion docs line and the template
  placeholder.
- `agents/reviewer.md`, `agents/scrutinizer.md`: findings checklist and
  `[auto]` paragraph.
- `openspec/specs/phase-closeout`, `plan-interview`, `subagent-steps`:
  ADDED deltas; new `doc-routing` capability; new
  `reference/doc-routing.md` (corrected during scrutiny).
- `commands/{apply,review,scrutinize,stun}.md`: no change; confirm.

### Companion docs
- `README.md`: archive row in the steps table and the archive description.

### Scrutiny notes (2026-11-03)
6 findings; auto-applied: 3. I applied three no-downside fixes: Key code
touchpoints now say ADDED deltas plus the new `doc-routing` capability and
reference file; the narrative check also covers a change that creates root
CLAUDE.md, with only the size check skipped when the file is absent; task 4.1
quotes the exact two-line anchor in `commands/plan.md` (and task 4.2's verify
grep no longer collides with it). The user chose that narrative a phase
explicitly asks for in root CLAUDE.md is raised without `[auto]`, that the
index-line match is scope-aware, and that an archive re-run replaces its
phase-log and to-do sections instead of appending.

## Phase 8: /phaser:clean splits a bloated root CLAUDE.md

**Status:** Complete (2026-11-05, change add-clean-command)
**Defined:** 2026-11-03
**Apply notes:** 2026-11-05; deviations: none
**Review notes:** 2026-11-05; verdict: yes; deferred: none; criteria: met 1,2,3,4,6; unverifiable 5; auto-applied: none

### Goal
A one-time `/phaser:clean` command moves the phase narrative, recipes,
reasoning and area detail out of an existing bloated root CLAUDE.md into
the destinations Phase 7 defined. Root CLAUDE.md keeps only index lines and
rules that break things when ignored.

### Requirements
- New command `commands/clean.md` (`/phaser:clean`), runnable in any
  project, independent of the plan file and of `/phaser:stun`.
- It sorts every block of root CLAUDE.md into one destination from
  `reference/doc-routing.md` (phase log, operator to-do, runbook, decisions
  log, nearest folder CLAUDE.md), keep, or drop. A project's "Recording a
  phase" section overrides the defaults.
- It presents one migration plan (a table of each block → destination,
  with drops listed separately) and writes nothing until the user approves
  it or edits it and then approves.
- Clean-tree guard: it refuses to run if root CLAUDE.md or any destination
  file has uncommitted changes.
- No silent loss: every block is moved or kept. Drop is allowed only when
  the same text already exists in the plan file or another doc, and each
  drop names where the text exists. Destination files are appended to,
  never overwritten.
- After the split, root CLAUDE.md carries a short "Recording a phase"
  section naming the destinations, unless one already exists.
- It reports root CLAUDE.md's size before and after, and how many blocks
  went to each destination.
- README lists the command; version bump to 0.5.8.

### Out of scope
- Cleaning up folder CLAUDE.md files (they are only appended to).
- Rewording or condensing content that stays or moves.
- Auto-commit.
- Plan-file status or `/phaser:stun` integration.

### Dependencies
- Phase 7 (`reference/doc-routing.md`, the destinations, the "Recording a
  phase" override).

### Acceptance criteria
- [x] `test -f commands/clean.md` exits 0.
- [x] `grep -c "doc-routing.md" commands/clean.md` returns 1 or more.
- [x] `grep -c "Recording a phase" commands/clean.md` returns 1 or more.
- [x] `grep -c "phaser:clean" README.md` returns 1 or more.
- [ ] Fixture test I (user-run). In `../temp`, seed a root CLAUDE.md over
      25 KB with phase-status blocks, a recipe and a rationale paragraph,
      commit it, then run `/phaser:clean`. Pass when one plan is shown
      before any write, root CLAUDE.md ends under 25 KB with a "Recording a
      phase" section, every block is found in its destination, and
      `git diff` shows no deleted text missing from the plan's drop list.
- [x] `.claude-plugin/plugin.json` reads `0.5.8`.

### Constraints / early decisions
- One-plan approval, not per-block pickers (user, 2026-11-03).
- Standalone utility (user, 2026-11-03).
- Content moves verbatim (user, 2026-11-03).
- Moved phase blocks use archive's heading only when it is safe;
  otherwise `## Phase N (from CLAUDE.md) — <title>`, appended at the end
  (user, scrutiny 2026-11-05).
- Phase matching mirrors archive's scope handling (user, scrutiny
  2026-11-05).
- Patch release.

### Key code touchpoints
- `reference/doc-routing.md`: the routing table clean applies; confirm it
  needs no change.
- `commands/archive.md` Step 4: the phase-log heading format clean should
  reuse for moved phase blocks.
- `reference/decision-protocol.md`: the approval picker.
- `commands/{plan,propose,scrutinize,apply,review,archive,stun}.md`,
  `agents/*.md`: no change; confirm.

### Companion docs
- `README.md`: the command table and repo layout tree.

### Scrutiny notes (2026-11-05)
6 findings; auto-applied: 3. I applied three no-downside fixes: when a `##`
section is split at `###`, its heading and intro text become their own
block; a section headed "Recording a phase" is always kept; `##`/`###` lines
inside fenced code blocks are not treated as headings. The user chose that
moved phase blocks use archive's heading only when one plan file matches,
the phase is Complete and the log has no section for it, and otherwise get
`## [<scope> ]Phase N (from CLAUDE.md) — <title>` appended at the end of the
log; that phase matching mirrors archive's scope prefix; and that the guard
stays as is, with no check for a gitignored CLAUDE.md.

## Phase 9: Spec test writer step

**Status:** Complete (2026-12-16, change add-test-writer)
**Defined:** 2026-12-15
**Apply notes:** 2026-12-16; deviations: none
**Review notes:** 2026-12-16; verdict: yes-with-deferred; deferred: none (criteria 6-8 are user-run fixture tests); criteria: met 1,2,3,4,5; unverifiable 6,7,8; auto-applied: 2

### Goal
Before implementation starts, a cold subagent writes tests from the
scrutinized spec, so a phase's behaviour is checked by tests the implementer
did not write, and a phase cannot advance with those tests failing. The step
tests observable behaviour only, so a later move to outcome-only specs can
build on it unchanged.

### Requirements
- New `test-writer` subagent, dispatched by `/phaser:apply` after the
  preflight and before the implementer. It receives identifiers only and
  reads the plan file, the OpenSpec change and the code from disk.
- It writes one test per OpenSpec scenario and per behavioural acceptance
  criterion, through public interfaces only: user-visible behaviour,
  external contracts, edge cases the spec states, and stated invariants.
- It returns a map of each test to the scenario or criterion it covers, and
  a list of scenarios it could not test with the reason. `/phaser:apply`
  walks the untestable ones with the user via the decision protocol before
  the implementer is dispatched.
- Red check: before implementation the writer runs the test command and
  reports each new test as failing for the right reason, failing on a
  harness error, already passing, or not run.
- Assertion ownership: the implementer may fix harness mechanics (imports,
  fixtures, setup) in the writer's tests, but any changed assertion is a
  `DEVIATIONS` line. The writer's test files are snapshotted at hand-off and
  the reviewer diffs them against the snapshot, reporting any assertion
  change the implementer did not declare.
- Green gate: `/phaser:apply` runs the test command after the implementer
  returns `DONE`, and `/phaser:review` re-runs it after its fixes. A red
  suite leaves the status line where it was, and the step says why.
- Conditional: `/phaser:propose` records the project's test command in the
  change. With none recorded, the test-writer step and the green gate are
  skipped and the skip is recorded on the `**Apply notes:**` line.
- README describes the step; version bump to 0.5.9.

### Out of scope
- Outcome-only propose: no change to how propose pins paths and names, or
  to the implementer's no-improvise rule (parked in `brainstorm.md`).
- Any new status line value or `/phaser:*` command; `/phaser:stun`'s
  dispatch table is unchanged.
- Setting up a test framework in a project that has none.
- A second cold review of review fixes; the green gate is their only check.
- Reviewer checks for scenario coverage or for code that special-cases a
  test.
- Tests of internals, performance, load or visuals by the test writer.

### Dependencies
- Phase 1 (subagent steps, `--stun` chaining) and Phase 2 (`DEVIATIONS`,
  `**Apply notes:**` line), which this phase extends.
- A fixture repo with a real, runnable test suite and OpenSpec initialised,
  for the user-run acceptance tests. This repo has no suite.

### Acceptance criteria
- [x] `test -f agents/test-writer.md && echo ok` prints `ok`.
- [x] `grep -c "phaser:test-writer" commands/apply.md` returns 1 or more.
- [x] `grep -ci "test command" commands/propose.md` returns 1 or more.
- [x] `grep -c "test-writer" README.md` returns 1 or more.
- [x] `.claude-plugin/plugin.json` reads `0.5.9`.
- [x] Fixture test G, happy path (user-run). In the fixture repo on 0.5.9,
      run a phase whose change records a test command through
      `/phaser:stun`. Pass when the test writer is dispatched before the
      implementer, its block carries the test-to-scenario map, the red check
      shows the new tests failing before implementation, the suite is green
      after, and the phase reaches Complete.
- [x] Fixture test H, skip path (user-run). Run a phase whose change records
      no test command. Pass when no test writer is dispatched and the
      `**Apply notes:**` line records the skip.
- [ ] Fixture test I, tamper path (user-run). Run a phase in which the
      implementer changes an assertion in a writer-authored test. Pass when
      the change appears as a `DEVIATIONS` line or, if undeclared, as a
      reviewer finding naming the test file.

### Constraints / early decisions
- The step lives inside `/phaser:apply`; it is not a seventh step.
- The test writer runs cold, like the scrutinizer and reviewer.
- The user's control point is the scenario list, not the test code: the
  writer may not invent behaviour the spec does not state, and a silent
  spec is a finding.

### Key code touchpoints
- `commands/apply.md` (preflight, dispatch, Apply notes), `agents/implementer.md`
  (Work, Block and DEVIATIONS rules), `commands/propose.md` (Step 2 testing
  approach, Step 3 task rules), `agents/reviewer.md` and `commands/review.md`
  (Read, Step 4 verdict).
- Invariant: `commands/stun.md` and `commands/archive.md` need no changes.
- Invariant: nothing in the plugin commits; the snapshot must not rely on a
  commit.

### Companion docs
- `README.md` (workflow table, layout tree, plan-file notes paragraph).
- `docs/phase-log.md` entry at archive.

### Scrutiny notes (2026-12-16)
12 findings; auto-applied: 5. I applied five no-downside fixes: the
writer's `FILES` list (and so the snapshot) includes fixtures; the red check
gained the per-test `not run` class the phase requires; a task now adds the
red-gate stop to the README's stun paragraph; task 7.1 checks HEAD against
the Base SHA in the implementer's prompt; and the delta now modifies "Fixed
return blocks" to name the test-writer block and let a `harness` deviation
cite the code it adapts to. The user resolved seven: the test writer reads
proposal.md and all of design.md but never tasks.md; the implementer passes
a writer test only through code its tasks describe and otherwise blocks
(the spec-advisor is told the tests exist, so `agents/spec-advisor.md` is
now also edited); declared edits to writer files accumulate in a
`## Declared edits` section of `test-snapshot.md`, which the reviewer
checks instead of the Apply notes line; a `not run` at the red check or
either gate is put to the user (stop or proceed, recorded) instead of
passing silently; the writer creates new test files only; an untestable
item's behaviour option names the spec delta and requirement it is written
under, and unreachable items offer only "Accept untested" and "Stop"; and
apply passes the absolute path of `reference/test-gate.md` to the test
writer and implementer as a `Test gate:` prompt line. One spec claim failed
verification (design decision 5 said agents already read shared references
through the plugin root; only commands do) and was corrected by that last
resolution. No phase requirement, scope item or acceptance criterion
changed.

## Phase 10: /phaser:blast outcome-only track

**Status:** Complete (2026-12-18, change add-blast-track)
**Defined:** 2026-12-17
**Apply notes:** 2026-12-18; deviations: none
**Review notes:** 2026-12-18; verdict: yes-with-deferred; deferred: none (criteria 6-9 are user-run fixture tests); criteria: met 1,2,3,4,5; unverifiable 6,7,8,9; auto-applied: 3

### Goal
Add `/phaser:blast`, a second driver that takes a Planned phase to Complete
like `/phaser:stun` does, but controls the outcome only: the spec pins what
must be true, an Opus implementer decides how to build it, and the run still
leaves behind specs, tests and a record of the decisions made.
`/phaser:stun` keeps working exactly as it does today.

### Requirements
- New `/phaser:blast` command with the same arguments, target-phase
  resolution and stop conditions as `/phaser:stun`. It drives the phase
  through propose, scrutinize, apply, review and archive in outcome-only
  mode, pausing only for the user's decisions.
- The track is chosen when a driver is started, not at plan time, and it is
  recorded with the phase so a re-run of either driver, or of a single step,
  continues on the track the phase started on. Starting the other driver on
  a phase already past Planned stops and says which track it is on.
- Outcome-only propose pins only: behaviour (spec scenarios), external
  contracts, irreversible data changes, new dependencies, security
  boundaries, stated invariants, and every entry under the phase's
  "Constraints / early decisions". It does not pin file paths, internal
  names, internal signatures or module layout, and it puts no such choice
  to the user. Tasks state outcomes to reach, not mechanical edits.
- Outcome-only scrutinize judges whether the spec pins the outcome well
  enough to test and review against: vague or unjudgeable scenarios and
  acceptance criteria, and missing pins in the categories above. It does
  not flag a task for leaving the implementer a choice.
- Outcome-only apply dispatches the implementer on Opus. The implementer
  owns every choice the spec does not pin and returns each significant one
  as a logged decision with a one-line reason, instead of blocking on it.
  It still blocks when a pinned outcome cannot be met, when the work would
  cross a pinned category the spec is silent on (a new dependency, an
  irreversible data change, a security boundary, an external contract), or
  when a writer-authored test can only pass by changing its assertion.
- The test writer, snapshot, assertion ownership and green gate from
  Phase 9 apply unchanged on this track. When the change records no test
  command, blast runs anyway and warns, at the start of apply and in the
  Apply notes, that the reviewer's judgement is the only check on the
  implementer.
- Outcome-only review judges the diff against scenarios, acceptance
  criteria, tests, invariants and the pinned categories, plus ordinary code
  quality. It does not report a path, name or structure as a deviation, and
  it reports an unlogged crossing of a pinned category as a blocker.
- Decision record: the implementer's logged decisions are written into the
  change's design doc before review, so they are archived with the change,
  and the phase log entry notes the track and the count.
- `/phaser:plan` hand-off names both drivers with a one-line description of
  each. No other change to plan or aim.
- README describes the two tracks and when to pick each; version bump to
  0.6.0.

### Out of scope
- Any change to what `/phaser:stun` or the six steps do on the existing
  track.
- Changing the test writer, the test gate or the decision protocol.
- Switching a phase from one track to the other mid-flight.
- A per-project or per-plan default track.
- Asking for the track during `/phaser:plan`.
- Making plan stricter about acceptance criteria.
- Setting up a test framework in a project that has none.

### Dependencies
- Phase 1 (`/phaser:stun` chaining), Phase 2 (`DEVIATIONS`, Apply and Review
  notes lines), Phase 6 (auto-applied findings) and Phase 9 (test writer and
  green gate), all of which this phase reuses.
- A fixture repo with a runnable test suite and OpenSpec initialised, for
  the user-run acceptance tests.

### Acceptance criteria
- [x] `test -f commands/blast.md && echo ok` prints `ok`.
- [x] `grep -c "phaser:blast" commands/plan.md` returns 1 or more.
- [x] `grep -c "phaser:blast" README.md` returns 1 or more.
- [x] `.claude-plugin/plugin.json` reads `0.6.0`.
- [x] `/phaser:stun` behaviour is unchanged: with no track recorded on a
      phase, every step reads and acts as it did on 0.5.9 (review evidence:
      the stun-track text of each step is untouched or reached unchanged).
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

### Constraints / early decisions
- `/phaser:stun` stays the heavily architected track with Sonnet doing the
  coding; blast is the track where Opus builds with less prescribed.
- Blast still produces OpenSpec specs, tests and a decision record.
- One plan step feeds both tracks; the plan file stays the single state
  machine.
- A "how" the user cares about is pinned by writing it under the phase's
  "Constraints / early decisions"; anything not pinned is the implementer's
  call.
- No test command means warn and continue, never refuse.
- Blast also pins the public entry point each scenario is tested through,
  and for an exported function the module path it is imported from (the
  user, in propose 2026-12-17 and scrutiny 2026-12-18).

### Key code touchpoints
- `commands/stun.md` (dispatch table, `--stun` flag handling the steps
  share), `commands/propose.md` (Step 2 decision list, Step 3 "every task is
  mechanical"), `commands/scrutinize.md` and `agents/scrutinizer.md`,
  `commands/apply.md` (implementer model, BLOCKED relay, Apply notes),
  `agents/implementer.md` (no-improvise and block rules),
  `agents/spec-advisor.md`, `commands/review.md` and `agents/reviewer.md`
  (the "as specified" axis), `commands/plan.md` (Step 4 hand-off).
- Invariant: `agents/test-writer.md` and `reference/test-gate.md` need no
  changes.

### Companion docs
- README (workflow table, new section on the two tracks), `brainstorm.md`
  (local, uncommitted: note that the idea landed here).

### Scrutiny notes (2026-12-18)
8 findings; auto-applied: 5. I applied five: steps recognise the Track line
anywhere in the phase header, because apply inserts its notes line directly
after `**Defined:**`; the implementer's Block rule is limited to pinned
items on blast; a user-approved crossing of a pinned category is written
into design.md's `## Pinned outcomes` so it survives a re-apply;
`DECISIONS` carries across a block and resume; and the red-gate message
names `/phaser:blast` on a blast phase. The user chose to name
`/phaser:blast` as a driver in the descriptions and invocation notes of the
five step commands, to record the test-entry-point pin under this phase's
Constraints (changed above), and to pin an exported-function entry point
together with its module path.
