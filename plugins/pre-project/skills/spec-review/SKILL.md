---
name: spec-review
description: Review an implementation mandate for implementation readiness and fidelity to its source requirements before handoff.
metadata:
  author: zooip
  plugin: pre-project
---

Review a mandate from Pre-project or any other workflow. Prepare two briefs for the same edition. Identify missing inputs explicitly: insufficient evidence leaves the affected axis pending.

## Review briefs

- **Implementation readiness.** Give the reviewer exactly the package the developer gets, including its access paths and conventions. Ask them to derive significant behaviours, acceptance checks and delegated choices from it. Check coherence, observable outcomes, edge cases, open questions and access to required artefacts. Where the observation point affects what a check proves, verify that the package identifies where to observe the evidence. Check that any prototype excerpt makes its binding behaviour understandable on its own. Ask which missing answers would change a plausible implementation.
- **Fidelity.** Give the reviewer the same package plus the original need, applicable constraints, relevant feedback and evidence, and active decisions with their sources. Ask them to find omissions, distortions, unsupported additions, unvalidated hypotheses treated as rules, and unresolved doubts about whether the solution meets the need. Check each apparent deviation against applicable decisions.

## Run and resolve

1. **Commission two independent fresh contexts.** Use peer review sessions, sub-agents or an available orchestration workflow. Give each only its brief and authorised inputs. Keep the extra fidelity sources out of the implementation readiness context. The reviews can run in parallel. Each submits its findings before seeing the other's. If only one context is available, retain its report and mark the other axis pending.
2. **Record separate verdicts.** For each axis, record the edition, verdict (clear, blocked or pending), and findings with the behaviour or artefact, evidence and plausible implementation impact. A blocker would materially change the implementation or handoff. Mark preferences and optional improvements as suggestions.
3. **Verify dispositions.** The author fixes consolidation errors. The decision owner resolves a new question, a change to an approved decision or a reduction in delivery scope. Track findings across editions. Ask each affected axis to recheck the corrected area and dependent behaviour with its original input boundary. Carry forward unaffected findings and verdicts to the new edition only after checking their inputs were unaffected. When a blocker needs an owner or evidence, record the next action and stop the review cycle there. Clear handoff once both axes are clear for the edition and every blocker is fixed or excluded by an explicitly approved scope change. Reopen affected checks when substantive new evidence changes their inputs.
