---
name: pre-project
description: Run the pre-project of a project, from first study to a reviewed mandate: tells you which phase comes next and which skill runs it.
disable-model-invocation: true
metadata:
  author: zooip
  plugin: pre-project
---

A **pre-project** turns a project (a need, a feedback, a loose spec) into a reviewed implementation mandate through five **phases**. Throughout, the **working memory** keeps the state on disk, so any phase — often in a fresh session, sometimes after a compaction — resumes from what was written, not from a conversation.

| Phase | Skill | Leaves behind |
| -- | -- | -- |
| 1. Preliminary study | `/preliminary-study` | the preliminary study document |
| 2. Exploration | `/exploration` | the exploration document |
| 3. UX design | `/ux-design` | the UX design document |
| 4. Architecture | `/architecture` | the architecture document |
| 5. Consolidation | `/consolidation` | the implementation mandate, cleared by Spec Review before delivery |

Every phase follows the shared rules in [references/conventions.md](references/conventions.md): the configuration it needs, the open-question policy, the reality check, the document conventions. Read it first, and check the configuration before anything else. The working memory is described in [references/working-memory.md](references/working-memory.md).

## Process

1. **Locate the project.** Take it from the argument, in the form `docs/agents/project-docs.md` describes, or ask for it. Open its working memory (« Opening the memory »): this replays a late batch, rebuilds `current.md`, starts a new pre-project or offers an import. For a new pre-project, read the need (description, comments, linked tickets and feedback).
2. **Find the current phase.** Take it from `current.md`: its header, « Next action », « Round in progress » and the « Phases » states. The current phase is the first one not done, skipping the UX design when working memory records the interface as « not applicable »; use « Mandate state » in working memory to distinguish draft, review, pending publication and delivery. A header `phase: closed` means the pre-project is over unless its mandate is stale; report the delivered edition or historical handoff and any pending reports. Apply « Historical projects » when old phase states are present. Open **pivots** (see the conventions) mean the phase that builds on them is not finished: say which pivots, and who is meant to answer them.
3. **Report the state** in a few lines, from `current.md`: what each done phase settled (its salient points), the **settings** still waiting for an answer and the working hypothesis standing in for each, the reports still `todo`, the targets marked stale, and the next action.
4. **Hand over.** Tell the user which skill to run next, with the project as its argument. If answers to open questions arrived, record them and their reports first (the conventions describe how). If the user changes a settled decision (a stakeholder's request, a peer's review), apply the working memory's « A decision changes » first, then hand over.

An explicit replay of a completed phase writes a new edition. Resuming Consolidation follows its recorded edition and next action.
