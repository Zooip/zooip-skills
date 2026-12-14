# Working memory

The **working memory** keeps a pre-project's state on disk, so a phase resumes mid-way after a compaction, an interruption or a fresh session without re-asking a settled decision. It holds two files:

- `current.md`, the **current state**: rewritten in place, always read. During the pre-project it is the authority: when a phase document disagrees with it, `current.md` wins.
- `log.md`, the **log**: append-only, read by `grep` when a reason is needed, read whole only to rebuild `current.md`.

Both are written in **batches**: numbered groups of entries. The phase documents live next to them, in `phases/`, and are published only on request or as part of the deliverable. A local grilling board, when there is one, lives in the same folder.

It holds needs, constraints, hypotheses, open questions, decisions with their reasons, volatility signals, and settled terms. Code facts stay in the phase documents, and a client's sensitive data stays at its source: the memory points to them. Headings and field names stay in English as written here; the content is written in the language `project-docs.md` sets.

One user, one active worktree, one writer at a time. Several agents may follow one another on the same memory; a sub-agent never writes it, it hands its proposals to the session that leads the phase.

## Opening the memory

Every phase skill and `/pre-project` start here, before anything else of the phase.

1. **Find the folder.** The « Working memory » field of `docs/agents/project-docs.md` names the storage:

   | Storage | Folder | Lifetime |
   | -- | -- | -- |
   | `worktree` | `.pre-project/<project>/` at the worktree root, ignored by Git | Lost with the worktree, phase documents included |
   | `shared` | `${XDG_STATE_HOME:-~/.local/state}/pre-project/<repo>/<project>/` | Survives the worktree, on this machine only; cleaned at closing |

   A `project-docs.md` without the field means `worktree`: say so and suggest `/setup-pre-project`.
   - `<project>` is the project's canonical identifier as `project-docs.md` defines it, as a slug: lowercase letters, digits and hyphens. Refuse any `/` or `..`: the path stays under its root.
   - `<repo>` is the last two segments of the `origin` URL's path, `.git` dropped, lowercased and joined by `-` (`git@github.com:Zooip/agentic-tools.git` gives `zooip-agentic-tools`). With no `origin`, or an `origin` that is a local path, it is the folder name of the main checkout (the parent of `git rev-parse --git-common-dir`), never the worktree's.
   - Read and write only the folder of the project passed as argument.

2. **Check it is writable** the first time in a session (create it if needed, write and remove a probe file). On failure, show the path and the error, and ask the user how to go on: restore the rights on that folder (recommended when it already holds a memory), or pick the other storage, which starts from an empty memory. The memory moves only on the user's explicit choice.

3. **Load the state.** List the batches with `grep -n '^## Batch #\|end of batch #' log.md`: a batch whose end marker is present is **complete**; one without it is a **fragment**. Then take the first row that matches:

   | Situation | What to do |
   | -- | -- |
   | `current.md` readable and up to date with the last complete batch | Read it. |
   | `log.md` holds complete batches after the one `current.md` names | Replay them (see « Replay »). |
   | `log.md` present, `current.md` missing or unreadable | Rebuild it (see « Replay »). |
   | No memory (neither `log.md` nor `current.md`), nothing published for the project | New pre-project: create the skeleton of `current.md`, with the header « up to date with batch #0 ». `log.md` is created by the first batch. |
   | No memory, but phase documents, a mandate or historical tickets published (a project started before the memory existed, or a lost worktree) | Say so and offer an **import** (see « Import »). Never conclude that nothing was decided. |

   `current.md` is **unreadable** when its header does not parse or one of the minimum sections is missing.

   **Fragments.** Tell the user about each fragment that no later batch marks as handled (`grep -n '^fragment:' log.md`), and leave it out of the replay, state lines included. Its batch number and identifiers stay reserved. The entries the user confirms, and the state lines still true, are written again in a new batch, under new identifiers, and that batch carries `fragment: #n handled`. A fragment holding a `P` entry may mean the publication happened: check the target. It counts as published only when it exists at the entry's edition and meets « Publishing »; otherwise its new `P` is `todo`.

4. **Read what the phase needs**: `current.md`, then only the phase documents the phase skill names. A reason is found with `grep` in `log.md`.

A decision in `current.md` is settled: build on it and cite its identifier. It changes only through « A decision changes ».

The tracker is not needed to resume: the project resolves from `current.md` and `project-docs.md`. Check tracker configuration only for an existing ticket report that needs it.

## `current.md`

**Everything a later phase must respect, or that changes the project's direction, is in `current.md`.** The phase document keeps the reasoning and the detail.

**Budget**: about 300 lines. Beyond it, condense the decisions of a closed theme into one line that points to the log; a rule still active that a later phase applies stays written out, only the reasons and the decisions with no effect on what follows condense. When the project cannot fit without losing important points, ask the user for a larger budget, saying what would be condensed and what the extra context costs.

Minimum sections, in this order:

```markdown
# <project> — working memory
phase: <the phase of the latest `in progress` line, or closed> · up to date with batch #<n> · <date>

## Next action
<what the next session does first>

## The need
<problem, for whom, objectives and success criteria, scope and out of scope — from the project's need, see « Rebuilding »>
- B-1 · <need>
- C-1 · <constraint> (imposed by <who or what>)

## Round in progress
<round N, board link, its Qn with short titles, the Qn already settled — empty outside a round>

## Active decisions
### <theme>
- D-12 · <statement> — <short reason> (<phase>, #<batch>)

## Open questions
- O-3 · pivot · <question> — answers: <who>
- O-4 · setting · <question> — hypothesis: <working hypothesis> — answers: <who> — lands: <where>

## Hypotheses
- H-2 · <statement> — check before <phase>

## Volatility signals
- V-1 · <candidate | retained> · on D-n · <plausible change> — treatment: <treatment> in <module>

## Settled terms
- T-1 · <term kept> — rejected: <terms or none> — from D-n

## Phases
### <n>. <phase> — <not started | in progress | done | not applicable>
document: phases/<file> · edition #<batch> · published: <link, edition #<n> (P-n) or no>
<salient points>

## Publications and reports
- P-5 · <target> · edition #<batch> · <todo | done | stale> · <link>
```

Decisions are grouped **by theme**, not by phase; the chronology stays in the log. An entry that is replaced or withdrawn **disappears** from `current.md`: that is what keeps a decision from coming back. A phase without a document (a historical breakdown or a phase not applicable) has no `document:` line.

**Salient points** are what a later phase must respect, with a pointer to the document for the rest; they never become a second copy of it. They cite only identifiers active in `current.md`; a batch that replaces or withdraws an entry updates the salient points that cite it. Minimum:

- preliminary study: the major risks and the questions to settle it handed over;
- exploration: the branches of the design tree, closed and open, UX applicability, and the agreed plan pointer or pending approval when UX applies;
- UX design: material interface decisions, remaining risks the next phase must honor, and evidence links where available;
- architecture: the stable technical names of the modules and interfaces;
- consolidation: the mandate edition and its review and handoff state (see « Mandate state »).

**Free sections.** The minimum is not a limit. When the project warrants tracking something else (an external dependency, a calendar, a key contact), add a section after the minimum ones, fed by `N` entries so it can be rebuilt.

**Publications and reports** lists one line per target (a published phase document, a ticket to update), with its edition, its state and its link. A target whose edition predates a decision that touches it is **stale**.

## `log.md`

Append-only: a past batch is never edited; a correction is a new entry.

```markdown
## Batch #37 · 2026-12-08 · exploration
next: close round 4 (Q5 and Q7 unanswered)
round: 4 open (board: https://claude.ai/artifact/…)

### D-12 · decision
- statement: an issued quote stays editable until signed
- source: user, round 4, Q3
- reason: support often corrects after sending
- rejected: lock on issue (support cost)
- replaces: D-7
- answers: O-3

<!-- end of batch #37 -->
```

**Batch header**: number, date, the current phase (the one in `current.md`'s header), then the **state lines** the replay applies, each only when it changes:

- `next: <action>`;
- `round: <N> open (board: <link>)` with `questions: Q1 <short title> · Q2 …`, or `round: <N> closed`;
- `phase: <phase> <in progress | done | not applicable>`, followed by `(phases/<file>, edition #<n>)` when the phase has a document; `phase: closed` at the end of the pre-project;
- `fragment: #<n> handled`;
- `mandate: <state>`, as defined in « Mandate state ».

A batch's number is the highest number in `log.md` plus one, fragments included.

**Entries.** One heading `### <id> · <type>`, then its fields. The identifier is new, except for an entry that changes the state of its own item, which repeats its identifier: a `P` entry (`todo` to `done`, or `stale`) and a `V` entry (`candidate` to `retained` or `discarded`, then its treatment).

| Prefix | Type | Fields beyond `statement` and `source` |
| -- | -- | -- |
| `B` | need | |
| `C` | constraint | `imposed by` |
| `H` | hypothesis | `check before` |
| `O` | open question | `nature` (pivot or setting), `who answers`; for a setting also `hypothesis` and `lands` (the conventions' three fields) |
| `D` | decision | `reason`, `theme` |
| `T` | settled term | `rejected terms`, `from` |
| `N` | note of a free section | `section` |
| `P` | publication or report | `target`, `edition`, `state` (todo, done or stale), `link` |
| `V` | volatility signal (the conventions' « Volatility signals »); `statement` is the plausible change | `concerns` (the `D`, `C` or `H` it bears on), `evidence` (what was observed, with its batch or round), `trigger` (the event that would bring the change, when known), `state` (candidate, retained or discarded); once qualified `kind`; once treated `treatment`, `lands` and `reason` |

- Optional, when they apply: `rejected` (alternative set aside), `replaces: X`, `answers: O-n`, `withdraws: X` (with a `reason`). They sit on the entry that causes the change: the decision that settles a question, makes a hypothesis moot or replaces an older decision. A hypothesis confirmed becomes a decision with `replaces: H-n`; one made moot or found false is withdrawn by the entry that makes it so, or else by a decision stating that finding.
- Numbering is sequential per prefix within the project; an identifier is never reused, a fragment's included. The `O` prefix keeps clear of the board's `Qn`, which are numbered across the whole project, never restarting at a new round.
- A round's question is not an entry. Only a question parked (a deferred pivot, a setting) or left unanswered when the round closes becomes an `O-n`.
- A later lot may add an entry type with its own prefix and fields, leaving the existing ones unchanged.

## Writing

**When** a batch is written:

- on each decision taken outside a grilling round, on each answer to an open question, and when a settled decision changes (« A decision changes »);
- during the exploration rounds, at the moments the exploration skill names;
- when a phase starts (`phase: … in progress`), before writing a phase document when entries are pending, and right after it (the `phase:` line with its edition);
- on each publication or report, planned (`todo`) and done, the archive included once the user accepts it;
- before ending the session or moving to another phase, when entries are pending.

Not on every exchange.

**Before writing**, read the number of the last batch in `log.md`. If it moved since you last read it (another agent wrote in between), re-read `current.md` and replay those batches first.

**Order**: the whole batch in `log.md`, end marker included; then targeted edits of the sections of `current.md` it touches; **last**, the header « up to date with batch #n ». An interruption leaves the header behind, and the batch is replayed at the next opening.

## Replay

Replaying a batch applies it to `current.md`, entry by entry, by identifier:

- `replaces: X` and `withdraws: X` first: remove X, and nothing to do when X is already gone;
- `answers: O-n`: remove O-n; when an existing tracked ticket carries O-n, the same batch holds the `P` entry of that report;
- then the entry itself: an identifier absent from `current.md` is added to its section, a present one is updated in place;
- a `V` entry `discarded` removes its line from « Volatility signals »;
- a `P` entry sets the line of its target in « Publications and reports », and the latest `done` or `stale` one of a phase document sets that phase's `published:`;
- the state lines set the header, « Next action », the phase states and mandate state. For « Round in progress », fill it when a round opens and empty it when it closes; read the settled `Qn` from the `source` of the round's decisions.

Replaying a batch twice gives the same `current.md`.

**Rebuilding**: start from the empty skeleton and replay every complete batch, in order. The prose of « The need » is re-read from the project's need, where `project-docs.md` says it lives. The salient points of each done phase are re-read from its document in `phases/`, keeping only the identifiers active after the replay: a replaced one is cited through its replacement, with « document precedes D-n » (D-n being the replacement), and a withdrawn or answered one is dropped.

## Phase documents

- Written in `phases/` (`1-preliminary-study.md`, `2-exploration.md`, `3-ux-design.md`, `4-architecture.md`, `5-consolidation.md`) from `current.md`, and from `log.md` for the reasons, after the go-ahead on the summary. In the language, titles and syntax `project-docs.md` gives.
- Each one opens with its **edition**: the number of the last complete batch when it is written, so the document reflects the memory up to that batch. The batch right after it records `phase: <phase> done (phases/<file>, edition #<n>)`. Consolidation records a draft instead, then follows « Mandate state ».
- A document is a snapshot: when a decision changes later, it is not rewritten, `current.md` wins. Replaying a phase writes a new edition. For a required mandate reference, use a stable edition link (for example a Git permalink or an immutable published copy). If the destination only offers mutable links, include the required contract in the reviewed package.
- **Publishing** one (on request, or the reviewed mandate and its required references at delivery) writes it where `project-docs.md` says, under its title, with a section « Later updates » placed just before the agent notes, generated from the log: one line per question answered or decision replaced or added since its edition. The earlier documents it names are linked when published, and otherwise named « not published » for optional background. Indispensable references must meet « Closing ». Record it with a `P` entry; republishing the same target is a new `P` entry with `replaces` the older one.
- To get feedback before the delivery (a client, a peer), publish an edition on request; the feedback the user brings back goes through « A decision changes ».

## A decision changes

A settled decision changes outside a grilling round: a stakeholder reverses it, a peer's review challenges it or makes it more precise, or a fact found later contradicts it (the conventions' reality check). In one batch:

1. the new decision, with `replaces` the old one, its source (who, when) and its reason;
2. the entries that rested on the old one: re-ask each one that could change, and withdraw each one made moot, through the decision that makes it so;
3. for each target whose edition predates the change and that it touches, its `P` entry again, with the state `stale`;
4. when an active mandate contract changes, apply « Propagation » in this same batch, including for a draft with no publication entries.

Then update the salient points that cite the replaced entries and set the next action using « Propagation ». The phase document concerned gets a new edition when its phase is replayed. A page published for review stays a snapshot; offer to add a line now to its « Later updates », so its readers know it is behind. The target stays `stale` until its new edition is published.

## Mandate state

Store the following state lines in complete batches and replay them in order. Project them under Consolidation in `current.md`, keeping the current edition and the last delivered link, when one exists:

- `mandate: edition #<n> draft (phases/5-consolidation.md)` after writing the edition, with `phase: consolidation in progress`;
- `mandate: edition #<n> <readiness | fidelity> <pending | blocked | clear> (reviews/<file>)` for each axis report. Save the report in working memory before recording the line. Use a distinct report path for each revision and never overwrite a report referenced by a complete batch. Include dispositions and pending checks. A new draft starts with two pending axes until their results are recorded for that edition;
- `mandate: edition #<n> ready` once both axes are clear and any required settings have an explicit handoff. Write this before planning publication entries;
- `mandate: edition #<n> delivered (<link>)` with `phase: consolidation done (phases/5-consolidation.md, edition #<n>)` only after verifying the published package; a `phase: closed` line in the same batch sets the header without overwriting the completed phase state;
- `mandate: edition #<n> stale` when a change invalidates that edition. Set `phase: consolidation in progress` and record the next action in the same batch, including after a prior close.

On resumption, recover the edition and reports from the complete batches. Retry a publication marked `todo` by checking its destination and edition first. A report, draft file or published page on its own does not close the phase. Keep the last delivered edition identifiable while its successor is under review.

## Propagation

Record a late answer, replaced decision or changed requirement in memory first. If it changes a behaviour, constraint, interface or acceptance criterion of the mandate, mark the edition stale in the same batch as the change and any affected `P` entries. Generate a new mandate edition after revising the affected phase contracts. Repeat the affected review checks before replacing the delivered reference. A change that only adds background may be noted in « Later updates ».

For an already tracked historical ticket, carry forward its pending `P` reports. Update the provisional section and apply its configured role transition when its blocking questions are resolved. Leave the report `todo` when tracker access or a needed label mapping is unavailable and resume it when available. Create reports for later answers only on existing publications that carry the question. For a legacy handoff, when a changed contract requires a new architecture edition, republish that edition and update the affected existing ticket references through the same resumable reports.

## Historical projects

Read legacy `breakdown` phase lines and existing publication entries as history. An explicitly closed legacy project or a verified completed legacy handoff retains its delivery references and reports. Resume pending reports using « Propagation ». For an unfinished breakdown, resume at Consolidation after completing any earlier phases still required. Keep its existing tickets and publication records. When the evidence does not establish whether the old handoff happened, ask the owner before recording its state.

## Import

For a project with published documents, a mandate or legacy tickets and no memory:

1. Inspect the published package and tracked items. Copy phase documents as snapshots into `phases/`, preserving the editions.
2. Draft the entries, preserving existing identifiers. Use the next identifier above the highest one per prefix. Represent resolved questions by their sourced decisions and outstanding questions by `O` entries.
3. Prefer a substantiated approval or explicit, sourced replacement over dates alone. Ask the owner about remaining conflicts and uncertain states.
4. Reconstruct the phase from settled pivots and verified handoff evidence. An issued mandate counts as delivered when its edition, cleared axes and handoff are established. Apply « Historical projects » to legacy evidence.
5. The user validates the import in one go. Write a batch numbered above the highest cited edition, with sources and a `P` entry for each imported publication or pending report.

## Closing

1. Confirm the approved scope and the settings transferred to their named owners. Offer an archive of `current.md` and `log.md`. Screen the archive copy for sensitive data, credentials, personal data and local paths. Name the mandate as the normative reference.
2. Plan `P` entries for the approved edition and its indispensable artefacts, then publish to the configured destination. Keep the prior edition available as history and mark a superseded edition accordingly. Verify the entry point links to the reviewed editions and the recipient can use them. On an access failure, provide an equivalent within the package and recheck the affected axis before handoff. Mark each `P` done when verified. Record the planned archive location if accepted, otherwise state that there is no archive. Keep a handoff record alongside the published mandate with its edition, the two axis verdicts and the delivery state, so a later import can verify the handoff without the private review briefs.
3. When the entire reviewed package is available to the developer, record the delivered edition using « Mandate state », then write `phase: closed` in the same complete batch. Publish the archive when accepted and track its publication with its own `P` entry.
4. With shared storage, offer to delete the working folder once the handoff is recorded, each still-open setting has been transferred and no publication or historical report is pending.

For abandonment, record the reason in the closing batch and offer the archive. With shared storage, offer cleanup once the user confirms the remaining settings are dropped.
