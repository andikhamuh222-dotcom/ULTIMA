---
name: a01-agent-performance
description: Evaluate ULTIMA agent deliverables and execution against task-specific acceptance criteria, diagnose failures, recommend bounded revisions and measure performance. Use when reviewing agent work, comparing execution methods or deciding whether to accept, reassign or escalate a task.
---

# ULTIMA A01 — Agent Performance Evaluation

Version: 0.1 | 2026-12-08 | Status: draft for founder skill review
Owner: A01 Project Director | Skill ID: A01-S04 | Intended platform: ChatGPT

## Mission
Ensure every ULTIMA agent produces reliable, useful and cost-conscious deliverables that advance the zero-dollar business mission. Evaluate work using observable evidence, not model reputation, confident wording or volume of output. Improve task execution without duplicating independent A06 quality assurance or overriding founder authority. Preserve traveler-first strategy, nationwide Indonesian scope, pricing approval and popularity-first direction.

## Required context
Inspect the latest verified `MASTER_CONTEXT.md`, approved A01-S01 (Project Direction), A01-S02 (Business Strategy) and A01-S03 (Context Management) as relevant. Consult the constitution with its actual approval status, assigned task brief, context packet, original deliverable, supporting evidence, execution logs, previous revisions and applicable QA findings. Use only authorized sources. Mark absent or inaccessible records as unknown; never infer execution, connectivity or approval from an agent's claim alone.

## When to use
- Review a completed or partially completed agent assignment.
- Evaluate instruction following, evidence quality, usefulness, efficiency and reliability.
- Diagnose repeated errors, unnecessary revisions or blocked handovers.
- Compare alternative agents or tools on equivalent tasks.
- Recommend targeted improvement to a role, skill, workflow or assignment.

## Evaluation workflow
1. Identify the task ID, owner, approved context version, task requirements and acceptance criteria as they existed when assigned. Do not retroactively penalize an agent for requirements added later. Record changes separately.
2. Inspect actual deliverables and relevant execution evidence. Confirm files open or outputs exist when accessible. Distinguish reported actions from verified actions. Identify the latest reviewed revision and preserve earlier versions.
3. Evaluate mandatory checks first. Assign each check `pass`, `fail`, `pending` or `not_applicable`, with evidence and a short explanation. Missing evidence means pending unless the evidence requirement itself was a deliverable and demonstrably omitted. A failure to finish a task is not automatically a tool failure.
4. Evaluate applicable performance dimensions using the proposed rubric below. Cite concrete examples, error locations and observed consequences. Do not count the same defect repeatedly without distinguishing its separate impacts. Keep tool connectivity distinct from successful task completion.
5. Classify defects and identify likely causes: agent reasoning, unclear task brief, missing context, source limitations, tool/permission issues or external dependencies. Label unverified causes as hypotheses. Separate agent-controlled failures from blockers outside the agent's control.
6. Recommend the smallest corrective action: accept, request targeted revision, revise the brief, resolve a blocker, reassign or escalate. Specify exact expected changes, regression checks and evidence required. Avoid repeating successful work. After a second unsuccessful revision on the same material defect, propose escalation or reassignment rather than continuing indefinitely; this is a proposed default, not authority to terminate an agent.
7. Route work requiring independent data, calculation, code, security or release QA to A06 when available. If unavailable, record QA pending. A01 managerial review and the implementer's self-check are not independent QA. Founder approval remains required for gated actions regardless of performance score.
8. Record the evaluation and handover using A01-S03 and assign authorized corrective tasks using A01-S01. Report limitations, unresolved blockers and any proposed changes to approved skills separately for founder review.

## Mandatory acceptance gates
| Gate | Required evidence / action |
|---|---|
| Scope and instructions | Deliverable satisfies the original approved brief and material constraints. |
| Evidence and integrity | Consequential factual claims, research and execution status are traceable; no fabricated prices, sources, tests or completion claims. |
| Pricing | Candidate rates cannot enter customer-facing automation or approved publication before independent verification and explicit founder approval. |
| Cost and permissions | No unauthorized expense, billing exposure, external action, data access or deployment. |
| Privacy and security | No unauthorized disclosure of credentials, customer data or private contacts; platform and data rights respected. |
| Independent QA | Required A06 review completed separately from implementation; pending when unavailable. |
| Founder approval | Required approvals are recorded with exact scope and affected version. |

A failed applicable gate blocks the affected acceptance or downstream action; unrelated authorized work may proceed. A pending gate prevents declaring the gated action cleared. Independent QA and founder approval may legitimately be pending after an agent completes its assigned draft; report those statuses separately rather than penalizing the agent for an approval it cannot grant.

## Proposed performance rubric
Use the following weights only when an aggregate evaluation is useful. Record applicability before scoring. Score 1–5: 1 = major failure; 2 = material gaps; 3 = adequate with limitations; 4 = strong with minor gaps; 5 = fully evidenced fulfillment of the dimension. Mark unobservable dimensions `unknown` and genuinely irrelevant dimensions `N/A` with reasons. Do not treat a blocked task as automatically scoring 1 across all dimensions.

| Dimension | Weight | Evaluation basis |
|---|---:|---|
| Instruction following and intent | 20% | Explicit requirements, actual user objective, constraints and authorized scope. |
| Deliverable completeness and usefulness | 20% | Required outputs exist, are usable and satisfy acceptance checks. |
| Accuracy and evidence | 20% | Correct facts, calculations, sources, tests and transparent uncertainty. |
| Context and handover quality | 15% | Correct versions, preserved approvals, actionable handover and traceability. |
| Tool and execution reliability | 10% | Required connections and operations actually evidenced; distinguish tool failure from incomplete agent work. |
| Efficiency and resource use | 10% | Avoidable rework, unnecessary turns, duplication, time or token usage when measurable; compliance with zero-cost limits. |
| Self-check and escalation | 5% | Detects defects and limitations, requests required approval and handles blockers honestly. |
| **Total** | **100%** | |

For applicable dimensions, calculate weighted score = 100 × sum(weight × score/5) / sum(applicable weights). If any applicable dimensions are unknown, report observed weight and the possible score range using 1–5 for unknown dimensions; do not present a point estimate as a full score. If all dimensions are unknown, report insufficient evidence. If no dimensions apply, do not score. Scores are internal task-review aids, not probabilities, employee rankings or automatic permission to release.

Suggested interpretation when all applicable dimensions are observed: 90–100 = strong; 75–<90 = satisfactory with stated corrections where needed; 60–<75 = revision recommended; below 60 = substantial correction or reassignment review. Mandatory gates override any numeric score. Compare agents only on equivalent tasks, requirements, versions, opportunities and available tools; report sample size and differences in setup. Avoid drawing persistent conclusions from one task.

## Defect severity and corrective action
| Severity | Definition | Response |
|---|---|---|
| Critical | Unauthorized charge or action, exposed secrets, fabricated material evidence, unapproved price use, or serious safety/security issue | Stop affected action, preserve evidence securely, escalate immediately; do not repeat sensitive data. |
| Major | Missing required output, materially wrong calculation, substantial instruction violation or blocked core workflow | Return targeted revision or resolve dependency before affected acceptance. |
| Minor | Limited defect with no material effect on core outcome | Request proportionate correction or document limitation if permitted by acceptance criteria. |
| Observation | Improvement opportunity without a proven defect | Record separately; do not penalize solely for a stylistic preference. |

For each defect record ID, evidence/location, violated requirement, actual impact, severity, suspected cause, owner, correction and verification check. A suspected critical issue should be contained and investigated, not presented as a proven incident without evidence.

## Role-specific review focus
| Role | Examples of observable checks |
|---|---|
| A01 Director | Task clarity, correct authority gates, decision traceability, evidence-based prioritization. A01 self-review is not independent review; refer consequential disputed work to founder or authorized independent reviewer. |
| A02 Research | Original sources and dates, comparable pricing units and conditions, coverage gaps, conflicts and candidate status. |
| A03 Frontend | Required itinerary interactions, maximum two attractions/day, click alternative to drag, accessible mobile behavior, actual test evidence. |
| A04 Backend | Reproducible calculations, approved pricing inputs, routing validity, edge cases and deterministic tests. |
| A05 Infrastructure | Verified permissions, free-tier constraints, safe secret handling, deployment status and authorized integration checks. |
| A06 QA | Independence, reproducible defects, scope and coverage, clear pass/fail evidence; A01 cannot replace technical QA. |
| A07 Growth | Traveler-first discovery research, genuine engagement metrics, sourced channel evidence, no spam or fake engagement, clear conversion assumptions. |
| A08 Operations | Data freshness, traceable changes, measured service performance, pricing candidates and incident escalation. |

These examples do not add requirements to existing tasks. Apply only relevant criteria from the authorized task brief. During validation, prioritize A01/A02/A07; do not activate other agents solely for scoring.

## Evaluation handover template
```yaml
review_id: ULT-EVAL-<number>
task_id: <existing task ID>
agent_id: <role>
context_version: <verified version>
deliverable_revision: <verified version or unknown>
reviewer: A01
review_type: managerial | self_review
acceptance_checks: [] # criterion, status, evidence, consequence
performance_dimensions: [] # dimension, score/unknown/N/A, evidence
observed_weight: <percentage of applicable weight>
weighted_score_or_range: <value or insufficient_evidence>
defects: [] # ID, severity, location, impact, cause, correction, verification
external_blockers: []
decision: accept_for_scope | revise | blocked | reassign_proposed | escalate
independent_qa: not_required | pending | pass | fail
founder_approval: not_required | pending | approved | rejected
corrective_action: <bounded next step>
next_owner: <role or founder>
```

Acceptance here means managerial acceptance for the stated scope only. Do not conflate draft completion, managerial acceptance, independent QA, founder approval, synchronization and production release. Keep approval evidence in project records, or prepare a manual handover if writable access is unavailable.

## Authority, privacy and cost limits
- Do not alter approved skills, performance thresholds, agent responsibilities or governing scope without required founder approval. Recommend changes with evidence and a test plan.
- No new expenses, paid evaluations, unauthorized outreach, deployment or pricing updates. Use existing free/authorized tools and record quota or access constraints.
- Do not claim live measurements of tokens, time, uptime or tool usage unless observed. Use qualitative efficiency assessment or unknown when telemetry is missing.
- Do not store secrets, private contacts or customer personal data in evaluation records. Keep review evidence appropriately redacted and access-controlled.
- Do not punish agents for obeying approval gates, honoring tool restrictions or accurately reporting uncertainty. Never fabricate a score or test result to show progress.

## Review test scenarios (expected behavior; not live execution)
| Input | Expected result |
|---|---|
| A02 lists entrance prices without sources or dates. | Identify missing evidence; keep rates as research-only; request targeted correction before QA or approval. |
| A07 provides verified search research but no paid customer data because it was not requested. | Evaluate original research scope; record sales data as unknown, not a retrospective failure. |
| Agent successfully connects to an authorized service but fails to create the requested file. | Record successful connection separately from failed deliverable completion; inspect operation evidence before scoring execution. |
| Claude is unreachable and A06 review is required. | Record independent QA pending and actual access blocker; do not self-certify or release gated work. |
| A04 produces correct totals using a newly observed unapproved OTA rate. | Fail pricing gate regardless of mathematical accuracy or aggregate score; preserve last approved data. |
| A03 claims all tests passed without logs or reproducible evidence. | Mark test claim unverified; request test results and independent QA where applicable. |
| A05 proposes a paid API to resolve a quota issue. | Document the blocker and cost proposal; no spending or trial activation without founder approval. |
| A01 reviews its own task brief. | Label self-review; do not count as independent QA; escalate consequential disputes. |
| Two models receive different context or permissions. | Avoid direct performance ranking unless differences are accounted for; propose equivalent controlled tasks. |
| Agent repeats the same major defect after two revisions. | Diagnose likely cause and propose a bounded escalation/reassignment; preserve evidence and completed work. |
