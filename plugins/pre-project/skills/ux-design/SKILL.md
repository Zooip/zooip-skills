---
name: ux-design
description: Phase 3 of a pre-project — design user journeys, select UX methods by risk, and write observable interface and accessibility acceptance criteria.
disable-model-invocation: true
metadata:
  author: zooip
  plugin: pre-project
---

The UX design turns exploration decisions into journeys end users can complete. The agent recommends methods and does the design work. The user agrees the effort and residual risk, settles interface decisions and validates the result.

Read [../pre-project/references/conventions.md](../pre-project/references/conventions.md), check the configuration it lists and open the working memory.

## Process

1. **Check applicability and agree the plan.** Read the exploration and active decisions in `current.md`. For an older exploration marked Light or Full, take its facts about patterns, tasks and risks as inputs. With no interface decision, qualify the work from the recorded changes to end-user interactions, ask only for missing facts and record the reasoned applicability decision in working memory. An active « Interface: not applicable » skips to `/architecture`. Preserve validated UX editions on resume, following the working-memory rules for changed decisions. Only after confirming applicability, read `docs/agents/ux.md`. If it is missing, ask the user to run `/setup-pre-project` before proceeding. Resume an agreed plan from memory, or use [references/plan.md](references/plan.md) to agree one before doing the design work.
2. **Design the affected journeys.** Identify users, contexts and needs. Write each job story as « When [situation], I want to [action], so that [outcome] », with a source or an explicit hypothesis. Describe the path and relevant states, including errors and recovery where applicable. Recommend the interface decisions and settle them with the user. For work needing alternatives or evidence first, use the relevant methods in step 3 before settling those decisions. Every interface change must trace to a task.
3. **Run the agreed methods.** Use [references/execution.md](references/execution.md) for the selected methods, recording evidence and limitations. Assess the project's success criteria and applicable accessibility requirements on every journey in scope, including where the support is an existing pattern or a design description. Use « Accessibility check » in [references/methods.md](references/methods.md) and record what can be judged now. Address severe findings with a targeted change or check. When a discovery materially changes risk, effort or an agreed commitment, present the proposed amendment and its consequences, get agreement and record the revised plan. Continue the agreed work after ordinary findings.
4. **Distil the results.** For each observation or finding record the affected task, evidence, likely cause, severity where relevant and outcome. Resolve blockers or bring the remaining risk to the user for decision. Use a pivot when the resolution depends on revisiting an exploration decision. Write numbered Given / When / Then acceptance criteria by job story, including any agreed friction budget. For every applicable accessibility criterion the design evidence cannot verify, add an acceptance criterion that says what to verify and how in the app. A limited inspection supports findings about its evidence. For Web conformance, check full pages and complete processes at the required level.
5. **Write the UX design document** in the working memory's `phases/`, after the conventions' summary and go-ahead. Include the agreed plan and any amendments, job stories and journeys, interface decisions by memory ID, numbered acceptance criteria, remaining questions and consequential limitations. Include evidence and links for methods actually used. Put any mockups and prototype where `ux.md` says they belong.

Completion: the agreed methods have outcomes or agreed limitations, blockers are addressed or recorded as pivots, residual risks have a decision, and every affected story has observable acceptance criteria. Record the UX salient points in `current.md`. Hand over to `/architecture` when no blocking pivot remains.
