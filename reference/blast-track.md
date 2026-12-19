# Blast track

The outcome-only track. A phase is on it when its header in the plan file
(between the `## Phase N` heading and the first `###` heading) carries the
line `**Track:** blast`. With no
such line the phase is on the stun track and nothing in this file applies.
Only `/phaser:blast` and `/phaser:stun` write or remove the line.

The spec pins what must be true. The implementer, on Opus, decides how to
build it and logs its significant choices.

## Pinned categories

On this track the spec pins exactly these, and nothing else:

1. Behaviour: the spec scenarios and the phase's acceptance criteria.
2. External contracts: APIs, CLI interfaces, file formats, stored data
   shapes and any other surface outside callers rely on.
3. Test entry points: the public entry point (CLI command, endpoint,
   exported function) each scenario is tested through. An exported
   function is pinned together with the module path it is imported from.
4. Irreversible data changes.
5. New dependencies.
6. Security boundaries: authentication, authorization, visibility rules,
   secrets.
7. Invariants the phase states.
8. Every entry under the phase's "Constraints / early decisions".

Internal file layout, internal names and signatures, module structure and
algorithms belong to the implementer.

## Propose

- Make, and put to the user, only decisions in the pinned categories.
  Never decide or ask about internal paths, names, signatures or module
  layout.
- Write each task as an outcome to reach plus how to verify it, naming
  only pinned items: "`app export --csv` writes one row per order with
  the columns in the spec; verify by running it on the fixture data" —
  not "add `exportCsv()` to `src/export.ts`".
- Add a `## Pinned outcomes` section to design.md listing every pinned
  item as `- <category>: <item>`, with each test entry point named, and
  for an exported function the module path it is imported from.
- Record rejected alternatives for pinned decisions only.
- Write the `## Test command` section as on the stun track.

## Scrutinizer

- Do not apply the angle "Is every task truly decision-free for a
  smaller implementing model?" and never flag a task for leaving the
  implementer a choice.
- Instead flag: a scenario or acceptance criterion too vague to test or
  review against; a pinned category the change touches but the spec
  leaves silent; a scenario with no pinned public entry point to test it
  through; a task or design decision that pins an internal choice outside
  the pinned categories (recommend dropping it).
- Every other angle applies as written.

## Implementer

- Two rules of engagement under Work, "Follow the spec exactly" and "Do NOT
  improvise", do not apply. Meet every pinned outcome exactly. Everything
  else is your call: where code lives, internal names, structure, approach.
  You may refactor code your work touches. Do not add behaviour the spec
  does not ask for.
- Before the first task, read the `## Implementation decisions` section
  of every `openspec/changes/archive/*/design.md` that has one. Where
  your work touches the same code, keep to those earlier choices; a
  departure from one is a significant choice to log.
- The first paragraph of Block applies only to pinned items. An
  ambiguity or a collision with the code over something the spec does not
  pin is your choice to make and log under `DECISIONS`.
- Never block on an unpinned choice. Log each significant one under
  `DECISIONS:` as `- <task id>: <choice> — because <one-line reason>`.
  Significant means where new code lives, a new internal interface or
  data shape, an approach chosen over a plausible alternative, or reuse
  versus new code. Local names and formatting are not logged. List every
  significant choice made since you were dispatched, including those made
  before an earlier `BLOCKED` reply.
- Return `BLOCKED` when a pinned outcome cannot be met; when your work
  would add a dependency, change data irreversibly, cross a security
  boundary or change an external contract that the spec does not pin; or
  when a writer-authored test can pass only by changing its assertion.
  Name which on the `Needed:` line.
- `DEVIATIONS` still records departures from pinned items and edits to
  writer-authored tests. Choices go under `DECISIONS`, not there.
- Add this section to your return block, directly after `DEVIATIONS:`:

  ```
  DECISIONS:
  - <task id>: <choice> — because <one-line reason>
  (none only when you made no significant choice)
  ```

## Spec advisor

- A block that names an unpinned dependency, irreversible data change,
  security boundary or external contract is always `ESCALATE`. Under
  `SPEC UPDATES NEEDED`, list a `- <category>: <item>` line to add to
  design.md's `## Pinned outcomes` for the option the user picks, so the
  approval survives a re-apply.
- Any other block is `RESOLVED` only when the spec answers it. When the
  question is an implementation choice the spec does not pin, return
  `RESOLVED` telling the implementer the choice is its own, to make and
  log under `DECISIONS`. Never pick the choice for it.

## Reviewer

- In place of the bullet "Is every task in the spec actually implemented,
  and implemented as specified (paths, names, contracts, behaviors)?",
  judge whether every item in design.md's `## Pinned outcomes` is met.
  Then judge each scenario and acceptance criterion against the diff,
  together with the writer-authored tests and the invariants.
- Never report an internal path, name or structure as a deviation from
  the spec.
- An added dependency, irreversible data change, security boundary
  crossing or external contract change is a blocker when
  `## Pinned outcomes` does not cover it.
- A significant choice visible in the diff with no line under design.md's
  `## Implementation decisions` is a should-fix. Its recommended remedy
  adds that line.
- Axis 2, code quality, applies as written.

## Apply

- Dispatch the implementer with `model: opus`.
- When the change has no test command, tell the user before dispatching
  the implementer: "This change has no test command, so on the blast track
  the reviewer's judgement is the only check on the implementer." Record
  `<tests>` on the Apply notes line as `skipped (no test command —
  reviewer is the only check)`.
- After the implementer returns `DONE`, append each `DECISIONS:` line,
  prefixed with today's date, under a `## Implementation decisions`
  heading at the end of the change's design.md. Create the heading if it
  is absent; on a re-apply, append below the earlier lines. Report the
  lines to the user. End the Apply notes line with `; decisions: <n>`,
  where `<n>` is this apply's count.
- When the green gate is red, name `/phaser:blast` in place of
  `/phaser:stun` in the message about the next run.
