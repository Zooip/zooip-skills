# Pre-project conventions

Shared by every phase skill: `preliminary-study`, `exploration`, `ux-design`, `architecture`, `consolidation`. Each one points here; nothing below is repeated in them.

Every phase keeps its state in the **working memory**, described in [working-memory.md](working-memory.md): where it lives, how it is opened, read and written. Open it before anything else of the phase, right after checking the configuration.

## Dependencies

The phases build on two skills from [mattpocock-skills](https://github.com/mattpocock/skills): `grilling` and `codebase-design`. Check that each one is in your available skills before anything else. If one is missing, stop and tell the user which, with the line that installs it for the way they installed these skills:

- Claude Code plugin: `/plugin marketplace add mattpocock/skills`, then `/plugin install mattpocock-skills@mattpocock`;
- rulesync: add `{ "source": "mattpocock/skills", "path": "skills/engineering", "skills": ["codebase-design", "prototype"] }` and `{ "source": "mattpocock/skills", "path": "skills/productivity", "skills": ["grilling"] }` to `sources` in `rulesync.jsonc`, then run `rulesync install && rulesync generate`;
- anything else (a Codex plugin, a copy): install them through rulesync, or copy their folders next to these skills.

The UX design phase also calls `prototype`, from the same repo, when it builds a prototype in the app. Check it only then; it installs the same way (it is already in the rulesync line above).

The exploration phase also needs `visual-grilling`, from the `visual-grilling` plugin of this marketplace. Check it the same way; if it is missing, give the line for the way the user installed the pre-project:

- Claude Code plugin: `/plugin install visual-grilling@zooip`;
- Codex plugin: `codex plugin add visual-grilling`;
- rulesync: add `{ "source": "Zooip/zooip-skills", "path": "plugins/visual-grilling/skills" }` to `sources` in `rulesync.jsonc`, then run `rulesync install && rulesync generate`.

## Configuration

The repo's configuration should have been provided to you, in `docs/agents/` (summarised in the `## Agent skills` block of `CLAUDE.md` or `AGENTS.md`):

- `project-docs.md`: what a project is here, where its documents are published, their language and titles, how diagrams and agent notes are written, and where the working memory lives;
- `issue-tracker.md` and `triage-labels.md`: optional settings for existing ticket reports;
- `domain.md`: optional pointers to the glossary and ADRs when the project uses them;
- `ux.md`: who the end users are and how to test with them, the success criteria, the friction baseline, the design system, where mockups live. Read it when preparing a UX plan in exploration and when running an applicable UX phase.

If `project-docs.md` is missing, stop and tell the user to run `/setup-pre-project` to locate the project and its documents.

For an existing ticket report, check tracker access and any configured labels needed by that report. A missing setting leaves only that report pending. Mandate publication uses the destination in `project-docs.md`.

## Open questions never stall the pre-project

The pre-project moves faster than peers can read and answer. An unanswered question blocks only when its answer would change the direction. Classify every open question as one of two kinds:

- A **pivot**: a different answer would change which modules exist, the shape of the data model, where a seam goes, or the scope the developer can safely deliver. A pivot blocks the phase that builds on it. Say so plainly, name who must answer, and stop that phase there.
- A **setting**: a different answer would land in one place (a policy rule, a guard, a default, a label) while preserving both the architecture and the scope the developer can safely deliver. A setting never blocks. Record it with three things:
  - the **working hypothesis** the work proceeds on;
  - **who** answers it (a role: product owner, lead developer, support, the people who define access rights);
  - **where** the answer will land (the module, the guard). Consolidation also records the event that will trigger reconsideration.

Architecture checks that each setting has a single point of application. Before delivery, recheck all open questions, including inherited settings, against the pivot definition. Reclassify any scope-changing answer as a pivot.

When answers arrive later, record them in the working memory as decisions, with who answered and when (a decision with no source reads as unconfirmed), then follow « Propagation » in working memory for the affected mandate and any existing reports. An answer often raises a smaller follow-up question (a conflict the hypothesis hid); classify it the same way.

## Volatility signals

A **volatility signal** is a hint that a settled decision may change later: the decision it bears on, the plausible change, the evidence, and the trigger when known. It is neither a certainty nor a requirement to make the design extensible; the architecture phase qualifies the signals with the user and decides what, if anything, the design does about them. An open setting is not a signal: it already has its single landing place.

Most hints are already in the working memory (a decision that replaced another, an active hypothesis), and the architecture derives them from there. Record a `V` entry, state `candidate`, only at two moments, in the batch you are writing anyway:

- the user decides **against a recommendation you still hold**: the signal bears on their decision, your objection is the evidence;
- the user or a source **says a decision may change** (« this threshold will be renegotiated next year »): their words are the evidence, and the trigger when they name it.

Mention it in one sentence (« I'm noting this as a possible volatility signal ») and carry on; the user may correct it at once.

## Facts are found, decisions are asked

Finding a fact in the code, the tracker or the docs is the agent's job; asking the user for something it could look up wastes their time. Decisions are the user's: put each one to them with a recommendation, and wait.

**Reality check.** A recommendation that rests on how the code behaves is checked in the code before it is made. When a fact found later contradicts a recommendation already accepted, say what changed and replace it as the working memory's « A decision changes » describes, re-asking the decisions downstream of it. Cite `file:line` for every fact the documents rely on.

## Phase documents

- One document per phase, written in the working memory's `phases/` folder, under the titles `project-docs.md` gives for the preliminary study, the exploration, the UX design, the architecture and the mandate; it is published where `project-docs.md` says only on request or as part of the deliverable (see the working memory). A `project-docs.md` written before the UX design phase existed has no title for it: tell the user to run `/setup-pre-project` again, which adds it. Use “Implementation mandate” in the configured language when an older configuration omits its title. Replaying a phase writes a new edition of its document.
- Documents are written in the language `project-docs.md` sets, for people first: short sentences, one term per concept throughout, tables for comparisons, diagrams wherever a structure or a flow is the point. The phase skills name sections in English; translate them when writing.
- Diagrams are Mermaid, unless `project-docs.md` gives a fallback for a system that cannot render them.
- Detail aimed at agents (file lists, code facts with `file:line`, conventions to follow) goes in a collapsible « Agent notes » section at the end, in the syntax `project-docs.md` gives, so the human part stays readable.
- Each document opens with its edition, then one paragraph saying what it covers and the date of the survey, and names the documents before it.
- Before writing a document, give the user a summary of what it will state (decisions, hypotheses, edge cases) and get their go-ahead. The document is written from that confirmed summary.
- When a document is long and diagram-heavy, offer an HTML page alongside it for reading (an Artifact where the agent has one); the document stays the source of truth over the page.

## Vocabulary

Use the project's domain vocabulary from `project-docs.md` or the glossary `domain.md` points to. When there is no shared glossary, define settled terms in the project documents. A new term settled during the pre-project is recorded as a `T` entry of the working memory and in the document that settles it, with the terms considered and rejected, and goes into the shared glossary in the first implementation change when the project maintains one.
