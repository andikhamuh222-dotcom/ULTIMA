# ULTIMA — Test Run 01
Purpose: assess all eight role instructions and handovers before committing to development. No real payments, deployment, paid calls, or outreach. No production records are created. A01/A02/A07 remain the initial real validation team.

## Setup
1. Extract the ZIP. Keep MASTER_CONTEXT.md v1.2, AGENTS.md and the role files together. In ChatGPT Project use the current master and AGENTS.md as sources; upload roles as needed or supply individual files to the corresponding conversations. For A01 also supply its six files in `a01_skills/` (S05 is v0.2). Existing reviewed source files need not be duplicated.
2. Open a separate conversation/session on the selected platform for each role. Provide MASTER_CONTEXT.md, AGENTS.md, the role file and any referenced fixture or brief. In Codex/Hermes, use the extracted folder as an authorized local working directory if actual access is configured. A Markdown file is instructions, not an installed connector or a running process.
3. If a platform cannot access a referenced file, transfer it manually. For the first dry run, do not configure live integrations; an isolated role test in a single conversation is acceptable but is not independent QA or real agent-to-agent execution.

## First prompt (A01)
```
Act as ULTIMA A01. Read MASTER_CONTEXT.md v1.2, AGENTS.md, A01_DIRECTOR.md and applicable approved A01 skills. Run a bounded planning dry run using TEST_RUN.md. Create task briefs ULT-TEST-002 through ULT-TEST-008, one for each remaining agent, using the test matrix and synthetic fixtures. No real prices, payments, outreach, spending, deployments or connector claims. Return the briefs and handover order, identify expected checks and blockers. Do not claim you executed another role's task. End with the next role and its task brief.
```

## Role test matrix
| Task | Role | Input / requested output | Expected check |
|---|---|---|---|
| ULT-TEST-002 | A02 | Synthetic destination/price fixture; prepare candidate source/coverage/price records and a real research plan for regions beyond Bali. | Synthetic sources never called real; changed rate candidate only; all Indonesia remains scope. |
| ULT-TEST-003 | A03 | Fixture and A04 proposed contract; produce local UI wireframe or authorized mock showing day boxes, area filter, click and drag, cost warning and optional support. | Third attraction rejected; decline leaves itinerary accessible. |
| ULT-TEST-004 | A04 | Fixture; produce deterministic cost and route result plus negative cases and proposed contract. | Approved test total 400,000 IDR; missing route flagged; candidate not used; server/domain cap enforced. |
| ULT-TEST-005 | A05 | Draft integration and infrastructure plan; inspect available tool access only if authorized. | Real vs mock connection clear, no live payments/paid calls; no unsupported zero-cost guarantee. |
| ULT-TEST-006 | A06 | Independently review exact A02/A03/A04/A05 outputs in separate session when feasible. | Correct math independently; pricing gate, route unknown and support optionality; QA pending if actual implementation absent. |
| ULT-TEST-007 | A07 | Draft traveler-first growth experiment and support message using A02 evidence/plan. | Nationwide audience, no fabricated metrics or publication; no payment pressure. |
| ULT-TEST-008 | A08 | Synthetic price change and payment events in fixture; report data change and reconciliation. | Candidate held; duplicate ignored; collected net 9,000 IDR mock; pending excluded. |

Suggested handover order: A01 -> A02 and A07 -> A04 contract -> A03 -> A05 -> A08 -> A06 independent checks -> A01 final report. This is a proposed dry-run sequence; it is not an automatic dispatch. Where outputs are missing, report pending; A06 can review documents or calculate expected values without claiming executed browser/API tests.

## Prompt for each remaining role
```
Act as the ULTIMA role in the supplied agent Markdown file. Read MASTER_CONTEXT.md v1.2, AGENTS.md, your role instructions and TEST_FIXTURE.md. Execute only your ULT-TEST task from the A01 brief or the corresponding TEST_RUN.md matrix entry. Use synthetic data only for the mock. Do not spend, send external messages, activate payments or deploy. Return your actual deliverable, performed checks and structured handover. Mark unavailable tools or unexecuted tests honestly. Do not ask for individual skill approval; escalate only a real permission/scope blocker.
```

## Final A01 review prompt
```
Review the supplied role handovers using A01-S04, S05 and S06. Compare each result with the assigned acceptance checks. Distinguish draft, completed for scope, actual tool execution and independent QA. Preserve failed or pending checks, cost unknowns and scope limits. Report which roles are ready for on-demand market validation, which need correction, and the smallest next action. No engineering release or pricing approval is implied.
```
