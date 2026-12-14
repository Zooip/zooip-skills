---
name: exploration
description: Phase 2 of a pre-project — widen the field of solutions, converge through a visual grilling session, then write the exploration document.
disable-model-invocation: true
metadata:
  author: zooip
  plugin: pre-project
---

The exploration turns the questions of the preliminary study into decisions. It **diverges** first, so the obvious solution is not the only one considered, then **converges** through a grilling session until every branch is decided or parked.

Read [../pre-project/references/conventions.md](../pre-project/references/conventions.md) first, check the configuration it lists, and open the working memory.

## Process

On a resume, start at the first step `current.md` does not show as done: the framing is in « Framing », the families are settled once their discards are decisions, a round is in progress or closed.

1. **Load the ground.** Read `current.md` and the preliminary study document. Its open questions seed the design tree. Ask the user for any framing they want to add (a direction to challenge, a constraint from a discussion with peers); record it as context (an `N` entry, section « Framing »), not as a decision.
2. **Diverge.** Before any question about details, name the **solution families**: distinct shapes the solution could take. Work in two passes, your own families first:
   - **Invent.** Set the existing solutions aside and draft families from the need, the study's findings and the knowledge of the problem (its norms and theory). Every family respects the binding norms. Include at least one that breaks the spec's own framing (the spec says "edit X"; a family that never edits X counts), and at least one built on what only this project has (a piece the study tagged Existing, a constraint, the way its users work), which no outside product could offer.
   - **Confront.** Then read the existing solutions against your families. An idea worth borrowing (a mechanism, a data shape, a workflow) enriches the family it fits; an approach none of them covers becomes a family of its own, and an off-the-shelf solution or a library counts as one.

   For each family: one diagram of its structure, what it makes easy, what it makes hard, and its origin (invented here, or the prior art it draws on). Let the user discard families, each discard a decision with its reason; keep the survivors as branches of the tree. Done when the user agrees the families on the table cover the plausible field, with invented families beside the borrowed ones.
3. **Converge.** Call the Skill tool with `visual-grilling` and run it on the tree, round after round, until its frontier is empty. Run the reality check of the conventions on every recommendation that rests on code. Classify every question the user cannot answer now as a pivot or a setting. Settle UX applicability last and record the decision and its reason: « Interface: not applicable » when the project changes no end-user interaction, otherwise « Interface: applicable » with the affected users and tasks. A generated PDF or email may be content settled in the tree. Revisit applicability if a new branch changes which interactions are affected.

   Each round leaves **checkpoints** in the working memory, so an interrupted round resumes without re-asking:
   - **Opening**, before posting the round: a batch whose header carries `round: N open (board: <link>)` and `questions:` with each `Qn` and a short title.
   - **Each merge** of terminal and board answers (the one-line-per-question echo of `visual-grilling`): a batch with the decisions settled, each with the source `round N, Qn`, and the terms settled (`T`). The echo confirms those answers. A checkpoint validates neither the phase summary nor the document: the final confirmation `visual-grilling` asks for still comes before the document.
   - **Closing**: the confirmed answers not written yet (skip every `Qn` already in a `source` of the round), an `O-n` for each question parked or left unanswered, and `round: N closed`. When the last merge settles the whole round, merge and closing are one batch.

   A local board (no Artifact tool) is written in the working memory's folder.

   To resume an interrupted round, read the board's `answers` collection and the conversation still available, and confirm only the uncertain answers. Without board or transcript, the round's `questions:` line and the sources of its decisions tell what is left.
4. **Summarize.** From `current.md`, give the user the list of decisions, the vocabulary settled, the accepted edge cases and the open questions, and get their confirmation. When UX applies and the facts suffice, use [the UX plan guide](../ux-design/references/plan.md) and include explicit approval of the recommended plan in that same exchange. Record it before handing over. When UX applies but the facts or UX configuration are missing, leave plan approval as the first UX action. A pivot still open ends the phase here: the document is written, marked as waiting on it.
5. **Write the document** in the working memory's `phases/`:

   | Section | Content |
   | -- | -- |
   | Introduction | What was explored, link to the preliminary study |
   | Vocabulary | Each concept: the term kept, its other-language and technical names, the terms rejected and why |
   | Decisions | Table by their memory identifiers (D-1, D-2…): question, decision, short reason |
   | Findings in the code | The facts that drove decisions, with the diagrams that show them |
   | Options compared | For each structural decision, the diagrams of the options side by side and the comparison that settled it |
   | Accepted edge cases | Each edge case the design accepts knowingly, with its consequence |
   | Open questions | Each setting: working hypothesis, who answers, where it lands |
   | Out of scope | What was set aside but must stay possible later, and why the design does not close it off |
   | To check | Doubts about current code found on the way, to become investigation tickets |
   | Agent notes | Files read, code facts with `file:line` |

Completion: every branch of the tree is a decision, a parked setting, or a pivot named as blocking, all of them in `current.md`, with the branches, UX applicability and, when applicable, the agreed plan pointer or pending approval as the phase's salient points. Then point the user to `/ux-design`, or to `/architecture` when the interface is not applicable.
