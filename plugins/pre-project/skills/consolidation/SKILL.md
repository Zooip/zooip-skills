---
name: consolidation
description: Consolidate a pre-project into a reviewed implementation mandate.
disable-model-invocation: true
metadata:
  author: zooip
  plugin: pre-project
---

Read the [conventions](../pre-project/references/conventions.md) and open the working memory. Follow its « Mandate state », « Propagation » and « Closing » rules for this phase. Resume the next recorded action for the current edition: collect its missing reports, handle its findings or finish its pending publication. Start a new draft only for a new mandate or a change that invalidates the current edition.

1. **Establish the baseline.** Read the need, exploration, applicable UX, architecture and open questions against `current.md`. Trace significant decisions to their sources in the log. When a later decision changes a referenced contract, replay the affected phase and use its new edition. Return active contradictions and pivots affecting the delivery scope to the relevant decision owner. Hold delivery until resolved or explicitly excluded from the approved scope.
2. **Draft the mandate.** Confirm the summary with the responsible user, then write `phases/5-consolidation.md` as the project's canonical entry point, with project identity and edition. Synthesize the following:
   - Need, intended outcome, scope and exclusions.
   - Significant behaviours, rules, constraints and edge cases. Link each behaviour to observable acceptance criteria, including failure paths and invariants where applicable. Carry forward all applicable UX and accessibility criteria. Apply the same coverage check to projects without an interface.
   - Where the observation point affects what a criterion proves, name the highest existing interface that exposes the required result and cite a relevant existing test when available. Specify the evidence to observe there and leave test organisation to the developer.
   - Binding decisions with source and short rationale. Point to the applicable architecture modules, interfaces and invariants in the selected edition. List required artefacts with edition or stable snapshot, role and verification limits. Check recipient access and include an equivalent accessible fallback for any indispensable artefact they cannot open.
   - When a prototype expresses an approved decision more precisely than prose, include the smallest self-contained excerpt beside that decision, such as a transition table, schema fragment or type shape. Cite the prototype and its edition or stable snapshot. Include the relevant behaviour and invariants so the excerpt can be understood on its own.
   - Delegated decisions, open investigations and settings. Give each setting its provisional value, single point of application, owner and revisit trigger. Route an investigation that could change the contract to its owner before delivery. Record other investigations with the work they affect and who takes them over.

   Check coverage against the active need, constraints, decisions and criteria. Leave execution order, refactorings, ticketing, PRs and delegation to the developer. The reviewed entry point and the editions it designates govern implementation. Earlier snapshots and provenance explain the contract.
3. **Review the edition.** Prepare the two briefs and run [Spec Review](../spec-review/SKILL.md). Record each report and finding disposition against the edition in working memory. Keep the fidelity brief and review reports outside the developer package.
4. **Resolve and deliver.** Correct consolidation errors. Send changes to validated decisions or scope to the responsible decision owner, then update working memory and issue a new edition. When a blocker needs an answer, record the owner and next action and pause delivery. Once both axes clear the scope, use « Closing » to publish the reviewed edition with its indispensable artefacts and record the handoff. Carry forward candidate durable knowledge with its provenance when useful.
