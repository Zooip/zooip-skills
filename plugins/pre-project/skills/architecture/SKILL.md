---
name: architecture
description: Phase 4 of a pre-project — turn the exploration's and UX design's decisions into modules, interfaces and stable technical names, checked against the code, and write the architecture document for peer review.
disable-model-invocation: true
metadata:
  author: zooip
  plugin: pre-project
---

The architecture makes the decisions concrete enough for other developers to review and for agents to implement: which modules exist, what each one's interface is, what it hides, and what every concept is called in code.

Read [../pre-project/references/conventions.md](../pre-project/references/conventions.md) first, check the configuration it lists, and open the working memory.

## Process

1. **Load the decisions.** Read `current.md`, the exploration document, and the UX design document when the project has one: its interface decisions and acceptance criteria are requirements the design must meet, not suggestions. Call the Skill tool with `codebase-design`: its vocabulary (module, interface, seam, adapter, depth, leverage, locality) is the language of this phase and of its document.
2. **Qualify the volatility signals**, before any module is proposed (the conventions' « Volatility signals »).
   - **Derive the candidates** from the working memory: the `V` entries still `candidate`, the active decisions that replaced another (follow the `replaces:` chain in `log.md`; a decision replaced twice is a strong hint), the active hypotheses `H`. Skip a decision or hypothesis a `V` already qualified (`retained` or `discarded`), unless evidence has appeared since: a qualification stands until something new questions it.
   - **Present them** in one table: the decision, the evidence, the plausible change, and the kind you propose: `signal` (a plausible change with a credible trigger), `disagreement` (contested, with no plausible change in sight), `resolved ambiguity` (a misunderstanding or a vocabulary question, now settled) or `required variation` (a variation the project must already support).
   - **Ask**, even when the table is empty: « Which decisions do you know to be fragile for reasons we never discussed? » Regulation, a client's habits, a negotiation underway reach you only this way.
   - The user confirms, discards, nuances or adds. Write one batch: each candidate `retained` or `discarded` with its `kind` and reason, each addition as a new `V`. A `required variation` is discarded as a signal and becomes, in the same batch, a need `B` or a decision `D`: it is behaviour to deliver. Qualifying judges how stable a decision is, never the decision itself; a user who wants the decision changed goes through the working memory's « A decision changes ».

   Done when every candidate is `retained` or `discarded` and the question has been answered.
3. **Read the code the design lands in.** The models, services, entry points and readers the decisions touch, so every interface is drawn against real signatures. Done when each module you propose can name the existing code it wraps or replaces, with `file:line`.
4. **Draft the modules.** For each one: its interface (signature, invariants, error modes), what it hides, the deletion test, and whether its seam is real (two adapters) or hypothetical (one). Settle the technical names here; they stay fixed from now on, and each one becomes a settled term (`T`).
5. **Map the blast radius.** Find every reader and writer of the concepts the design changes (search the code, database views and raw queries included), and assign each to the module or entry point it must go through. Readers that must move first become **prefactoring**: a change that leaves behaviour identical and makes the feature an easy change.
6. **Place the open questions.** Put each setting from the exploration in the one module where its answer will land. A setting that fits no single place is a pivot: raise it before going on.
7. **Treat the retained signals.** For each one, walk its plausible change through the draft: the readers, writers, tests and migrations it would touch, from the blast-radius map. Compare three treatments:
   - `existing boundary`: a module of the draft, or of the code, already keeps the change local;
   - `minimal isolation`: gather the decision in one place (a function, a named rule, a simple interface) so the change stays local;
   - `deferred`: leave the design as it is, and let the change be made when it comes, with better knowledge then.

   Pick the cheapest one that keeps the change proportionate to its plausibility; at equal benefit, defer. Anticipate mostly when a late change would hit a fundamental or widely used part of the system. Build for the variants that exist: an extension point or a rules engine for a variant nobody asked for is the cost this step avoids. Record the treatment on the `V` entry (`treatment`, `lands`, `reason`).
8. **Review in conversation.** Present the design, then iterate with the user on each point they challenge, writing each decision taken in a batch. A `V` candidate recorded during the review (the conventions' two moments) goes through steps 2 and 7 on its own before the document: qualified with the user, then treated if retained. Run the reality check of the conventions on every claim. Offer an HTML page of the design for reading.
9. **Write the document** in the working memory's `phases/`:

   | Section | Content |
   | -- | -- |
   | Introduction | What the design covers, links to the earlier documents |
   | Overview | One Mermaid diagram: modules, transports, the main data paths |
   | Modules | Per module: interface (code block), what it hides, deletion test, seam |
   | Data | Which source each column or field is read from, as a table |
   | Sequences | The main write path as a Mermaid `sequenceDiagram` |
   | Readers | The blast-radius map: reader, entry point it goes through, what it reads |
   | Acceptance criteria | Each criterion of the UX design document (without one, each need `B-n` and constraint `C-n`) and the module or entry point that realises it |
   | Decisions | Every active decision the design rests on, by memory identifier (D-n), with source and short reason; the ones this phase settled are marked |
   | Open questions | Each setting and the module where it lands; becomes « Decisions » once answered |
   | Volatility | Per retained signal: the decision, the plausible change, where it would land today (readers, writers, tests, migrations), the treatments compared, the one chosen and why. One line per discarded signal with its reason |
   | Tests | What is tested through which interface; which existing tests prove the seam by passing unchanged |
   | Agent notes | Files read, conventions to follow (the repo's rules on migrations, docs, errors, front-end patterns) |

Completion: every decision of the exploration and every acceptance criterion of the UX design is realised by a module, every reader of a changed concept is mapped, every open question has a single landing place, no `V` is still `candidate`, every retained volatility signal has a treatment with its reason. The names of the modules and interfaces are the phase's salient points in `current.md`. For the peers' review, offer to publish an edition now (the working memory's « Phase documents »); their feedback comes back as new entries. Then point the user to `/consolidation`.
