# phaser

Phaser is a precision, spec-driven workflow for product creators. It manages
context: each feature moves through plan, spec, scrutiny, build, review and
archive, with every step starting fresh from the spec, so you make the
decisions and AI builds exactly what you decided.

A Claude Code plugin built on top of
[OpenSpec](https://github.com/Fission-AI/OpenSpec) (`/opsx` commands).

```
         ▄▄▄▄▄▄▄▄
     ▄▄▄▄█▓▓▓▓▓▓█▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄
    █▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓█        ▀▄▀▄▀▄▀▄▀▄▀▄▀▄▶
    █▓▓█▓▓█▓▓▓▓▓▓█▓▓▓▓▓▓█▓▓▓▓▓▓█▓▓▓▓▓▓▓▓▓█
    ▀▀▀▀█▓▓▓▓█▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀
        █▓▓▓▓█
        █▓▓▓█
       ▄█▓▓█
       ▀▀▀▀▀
```

`/phaser:aim` to plan a phase, then pick how it gets built:

- `/phaser:stun`: you decide the how. You and Opus fix every path, name and
  signature in a spec before any code, and a Sonnet implementer types it
  exactly.
- `/phaser:blast`: you decide the outcome. The spec fixes what must be true,
  and an Opus implementer works out the rest and logs its choices.

With both `stun` and `blast`, development follows your intent to build the current phase. Each phase also informs later ones. A decision you made three months ago will be considered in today's work. Change is intentional. Drift is avoided.

## Why

The one-shot prompt makes cool software demos, but it makes terrible products.

Good product development requires a careful balance between the speed of automation and human decision. It's not just human-in-the-loop. Phaser puts you at the points in the process where your decision shapes the outcome.

## Two tracks

Phaser builds a phase one of two ways. Both write the spec, the tests and
the review; they differ in who decides how the code is written.

|                      | `/phaser:stun`                          | `/phaser:blast`                              |
|----------------------|-----------------------------------------|----------------------------------------------|
| Track                | Architected                             | Outcome-only                                 |
| The spec pins        | Everything: paths, names, signatures    | What must be true: behaviour, contracts, invariants |
| Who decides the how  | You and the architect, before any code  | The implementer, as it builds                |
| Implementer          | Sonnet, types the spec exactly          | Opus, free to choose and to refactor         |
| Record of the how    | The spec itself                         | `## Implementation decisions` in design.md   |
| Review judges        | Code against the spec, paths and names included | Outcomes only                        |
| Pick it when         | You want control of the how             | You care about the result and want the model to solve it |

`/phaser:stun` runs the architected track: propose makes every decision
up front (paths, names, signatures) and a Sonnet implementer types it
exactly. Pick it when you want to control the how.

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

## The workflow

Each phase of application development moves through six commands. The
fresh-eyes steps (3 and 5) run their cold reads in isolated subagents, which
cannot see the conversation that produced the spec — so scrutiny and review
judge only the artifacts on disk, with nothing for you to remember to do first.

| Step | Command            | Model                          | What it does |
|------|--------------------|--------------------------------|--------------|
| 1    | `/phaser:plan`      | Opus (latest)                  | Interview -> append Phase N to the plan file |
|      | `/phaser:aim`       | Opus (latest)                  | Alias of `/phaser:plan` |
| 2    | `/phaser:propose`   | Opus (latest)                  | `/opsx:propose` with ALL architectural decisions made up front |
| 3    | `/phaser:scrutinize`| Opus (latest, subagent)         | Question the spec from multiple angles, item by item |
| 4    | `/phaser:apply`     | Opus test-writer + Sonnet subagent (Opus on the blast track) + Opus advisor | Tests written cold from the spec, then faithful execution held to them; spec conflicts go to the `spec-advisor` subagent |
| 5    | `/phaser:review`    | Opus (latest, subagent)         | Senior review of the phase's changes, item by item |
| 6    | `/phaser:archive`   | Sonnet (latest)                | `/opsx:archive` + tick acceptance criteria + write phase log + mark phase Complete |
|      | `/phaser:stun`      | Opus (latest)                  | Drives a phase Planned -> Complete, pausing only for your decisions |
|      | `/phaser:blast`     | Opus (latest)                  | Like stun, on the outcome-only track: the spec pins what must be true, an Opus implementer decides how and logs its choices |
|      | `/phaser:clean`     | Opus (latest)                  | One-time split of a bloated root CLAUDE.md into the doc-routing destinations, after you approve one plan |

`/phaser:stun` and `/phaser:blast` each dispatch one step — whichever the plan file's status line
calls for — and that step chains to the next itself, all the way to Complete.
The run stops when archive reports the phase complete, when a review comes back
`no` or a green gate is red, or when you answer any decision with a request to stop. Run either in
accept-edits or auto mode so the apply step doesn't stall on every file write.

Every pin is an alias — `opus` or `sonnet` — which resolves to the newest
model of its tier, so a new release needs no edit here. Where a
pin actually binds: the subagent steps (scrutinize's critic, apply's
implementer and test writer, review's reviewer, the advisor) run on their pinned alias every
time, because a subagent is dispatched with its model named, while the
main-session steps — propose, archive, and every decision walk — run on the
command's pin when you invoke the command yourself and on your session model
when `/phaser:stun` or `/phaser:blast` drives them.

For an extra check from a stronger model, start the session with
`claude --advisor fable` (or run `/advisor fable`). This is Claude Code's
built-in advisor tool, separate from phaser's `spec-advisor`. It is set per
session, not by the plugin, and every phaser subagent inherits it.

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

## How decisions reach you

Every point where a step needs *your* call — an architectural fork in
`propose`, a finding in `scrutinize` or `review`, a spec-vs-reality conflict
escalated by the advisor or a scenario the test writer could not test during `apply` — follows the same shape:

1. The issue is described in text: what's undecided, why it matters, and what
   each candidate buys and costs.
2. Then it's presented as **selectable options**, one question per item, with
   the recommendation first and the key pro *and* con of each path in the
   option itself.
3. One item at a time — no wall of findings, no bare free-text questions. The
   built-in "Other" is always there when none of the options fit.

`review` and `scrutinize` go one step further: when the recommended fix has
no downside — or only costs more work — and nothing else is as good, it is
applied before you are asked anything and named as applied in the summary,
and syncing specs and docs to what the code actually does is always applied.
An auto-applied review blocker, or a fix that clears a failed acceptance
criterion, is spelled out on its own: what was chosen, why, and what was
passed over. Pickers are reserved for real trade-offs.

`plan` opens with one prose question — what should this phase accomplish?
(including `/phaser:plan ats`, where `ats` is the plan scope, not the thing
to build) — and follows the protocol from there, with multi-select pickers
for lists like requirements and out-of-scope items. When the phase is saved
it names `/phaser:stun` and `/phaser:blast` as the next step.

Tip: start each phase in a fresh context. Only your decisions accumulate in
the main session — the spec reads and diffs stay inside the subagents — but a
clean context between phases keeps it that way.

The plan file (`docs/phases/` in the app you're building) is the append-only
memory of the project: one numbered section per phase, with a status line the
commands keep updated (Planned -> Proposed -> Scrutinized -> Implemented ->
Reviewed -> Complete). `Implemented` also records the base commit SHA so
`review` can diff the whole phase, including anything committed along the way.
`apply` leaves an `Apply notes` line recording the base, the tests written, the green gate and every deviation from the task
text and its source; `scrutinize` appends a `Scrutiny notes` subsection with
its findings and auto-applied counts; `review` leaves a `Review notes` line
with its verdict and deferred items; `archive` re-runs command-shaped
acceptance criteria, ticks the ones the reviewer verified, asks you only about
the ones it could not, names any left unticked, and records the phase in
docs/phase-log.md and the unticked criteria in docs/operator-todo.md, never
in root CLAUDE.md (see reference/doc-routing.md).

Plans can be **scoped**: `/phaser:plan ats 10` records Phase 10 in
`docs/phases/implementation-plan-ats.md` instead of the default
`docs/phases/implementation-plan.md`,
so one repo can carry several independent phase sequences. The number is
optional — `/phaser:plan ats` just means "next phase in the ats plan".
Downstream
commands take the same optional scope, or find the right plan file by which
one references the OpenSpec change id; with a single plan file nothing
changes.

Prerequisite: OpenSpec's `/opsx` commands in the target project —
`/phaser:propose` offers to run `openspec init` if they're missing.

## Install (on any machine)

```
/plugin marketplace add davekruse/phaser
/plugin install phaser@krusetech
```

Restart Claude Code; the `/phaser:*` commands should appear in the command
menu.

## Update

Bump `version` in `.claude-plugin/plugin.json` (`/plugin update` only picks
up new versions), push, then on each machine:

```
/plugin marketplace update krusetech
/plugin update phaser@krusetech
```

Upgrading from ≤0.3.3: plan files moved from the repo root to `docs/phases/`.
The next `/phaser:*` command you run will offer to `git mv` them for you.

## Layout

```
phaser/
├── .claude-plugin/
│   ├── plugin.json               # the plugin manifest
│   └── marketplace.json          # "krusetech" catalog pointing at "./"
├── commands/
│   ├── plan.md                   # /phaser:plan       (model: opus)
│   ├── aim.md                    # /phaser:aim        (alias of /phaser:plan)
│   ├── propose.md                # /phaser:propose    (model: opus)
│   ├── scrutinize.md             # /phaser:scrutinize (model: opus)
│   ├── apply.md                  # /phaser:apply      (model: sonnet)
│   ├── review.md                 # /phaser:review     (model: opus)
│   ├── archive.md                # /phaser:archive    (model: sonnet)
│   ├── clean.md                  # /phaser:clean      (model: opus)
│   ├── blast.md                  # /phaser:blast      (model: opus)
│   └── stun.md                   # /phaser:stun       (model: opus)
├── agents/
│   ├── spec-advisor.md           # Opus advisor consulted by /phaser:apply
│   ├── scrutinizer.md            # Opus cold read for /phaser:scrutinize
│   ├── implementer.md            # Sonnet executor for /phaser:apply (Opus on the blast track)
│   ├── test-writer.md            # Opus cold test writer for /phaser:apply
│   └── reviewer.md               # Opus cold read for /phaser:review
├── reference/
│   ├── blast-track.md            # rules of the outcome-only track
│   ├── decision-protocol.md      # shared describe-then-select protocol
│   ├── doc-routing.md            # where phase docs go
│   └── test-gate.md              # test command, snapshot and green gate
└── README.md
```
