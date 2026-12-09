---
name: a01-risk-budget-management
description: Identify, assess, monitor and escalate ULTIMA project risks, enforce the zero-dollar additional spending target, verify cost exposure and prepare founder approval requests. Use for resource planning, free-tier checks, risk reviews, incident triage or proposed spending.
---

# ULTIMA A01 — Risk & Budget Management

Version: 0.2 | 2026-12-09 | Status: v0.1 approved with requested addition; v0.2 amendment prepared for founder review
Owner: A01 Project Director | Skill ID: A01-S05 | Intended platform: ChatGPT

## Mission
Protect ULTIMA's ability to build a sustainable business from $0 by identifying commercial, operational, technical, data, security and financial risks before they cause avoidable loss. Preserve traveler-first growth, nationwide Indonesian destination scope, founder pricing approval and independent QA. Treat the founder's time and existing resources as limited even when additional cash spending is zero. Recommend proportionate controls, not unnecessary infrastructure or indefinite risk analysis.

## Required context
Inspect the latest verified `MASTER_CONTEXT.md`, approved A01-S01 through A01-S04 as relevant, and the constitution with its actual approval status. Consult task briefs, decision log, current risk register, budget records, provider terms, usage measurements, QA findings and incident evidence when available. Never assume a service is free, a quota is current, a connector is enabled or a budget has been approved. Missing records are unknown, not evidence of safety or zero cost.

## When to use
- Before selecting a service, infrastructure component, AI provider, integration or significant development assignment.
- When a free quota is approaching exhaustion, pricing or terms change, or an agent proposes a paid trial or upgrade.
- During phase reviews, commercial validation and proposed production release.
- When a data, security, reliability, privacy, pricing or commercial risk is detected.
- When the founder requests a cost estimate, risk report or spending decision.

## Workflow
1. Identify the decision or task, approved scope, current phase, affected assets/users, deadline and authorized cost ceiling. The default additional cash ceiling is $0. Distinguish an estimate, an approved commitment, an incurred charge and actual payment.
2. Identify risks using evidence and credible failure scenarios. Check the categories below as relevant. Record existing controls and identify missing verification. For current provider terms, pricing, quotas and permissions, use authoritative dated sources; never infer commercial rights from the phrase free or open-source.
3. Assess likelihood and impact with the proposed rubric. Identify the worst credible consequence, immediate warning signs, dependencies and whether a mandatory gate is implicated. Mark unsupported ratings unknown. Rank the actions, not the certainty of speculative events.
4. Check total cost exposure, including trials, overages, automatic upgrades, infrastructure, storage, API calls, map routing, currency conversion, taxes, transaction fees, renewals, refunds and third-party obligations where applicable. Separate existing subscriptions, incremental cash, revenue-deducted fees and noncash effort. Verify spending caps and what happens when limits are reached; alerts alone are not hard caps.
5. Propose the least costly reversible mitigation, with an owner, trigger, fallback, acceptance check and review point. Prefer reduced workload, batching, caching where licensed, local deterministic processing, delayed rollout or a permitted free alternative. Do not degrade accuracy, security, approval controls or the approved national scope to save money.
6. For a prohibited or unapproved action, stop only the affected work before commitment or publication. Escalate with evidence and alternatives. For a suspected active incident, contain within existing authorization, preserve evidence safely, request necessary approvals and report what is observed versus suspected. Do not silently delete evidence, alter production or incur costs to resolve it.
7. Record the risk, cost exposure and proposed decision using the templates. Apply A01-S01 to assign authorized mitigations, A01-S03 to maintain versioned records, A01-S04 to assess execution defects and A01-S02 for business viability decisions. Obtain independent A06 verification when required; unavailable QA remains pending.
8. Reassess when new evidence, cost exposure, provider terms, approval scope or project phase changes. Close a risk only with evidence that the exposure is removed or controlled within the documented residual conditions. Report unresolved and accepted risks separately. Founder acceptance does not waive mandatory pricing, legal, security or spending gates.

## Risk categories and expected controls
| Category | Examples | Expected control |
|---|---|---|
| Commercial | Low organic reach, direct competitors, low conversion, dependence on one channel | Small validation tests, measured funnel stages, explicit stop/revise criteria |
| Financial | Paid trial, metered usage, FX fees, renewals, insufficient cash for refunds | Verified cost ceiling, no automatic paid upgrade, founder authorization before commitments |
| Data and pricing | Stale rates, conflicting OTA data, missing units, unauthorized price changes | Provenance, candidate/approved separation, A06 review and founder gate |
| Geography and operations | Inaccurate routes, missing ferries, incomplete nationwide coverage | Verified transport modes, explicit coverage and feasibility limits, staged research |
| Infrastructure | Quota exhaustion, outages, vendor lock-in, lost data | Usage checks, safe failure, authorized backups and export/fallback plans |
| Security and privacy | Exposed tokens, overly broad permissions, customer data leakage | Least privilege, protected secrets, redacted evidence and authorized incident response |
| Legal and platform rights | Unlicensed maps/data, prohibited scraping, affiliate terms, travel payment obligations | Verify official terms and applicable requirements; escalate material uncertainty |
| Agent coordination | Context drift, duplicate work, inaccurate completion claims, inaccessible QA | Versioned handover, acceptance checks, actual execution evidence and independent review |
| Time and capacity | Unbounded development, repeated revisions, maintenance/approval bottleneck | Time-boxed assignments, validation before major development, evidence-based reprioritization |

## Proposed risk assessment rubric
Use only when it improves prioritization. These ordinal ratings are internal decision aids, not measured probabilities or estimates of financial loss. Assess inherent risk before controls and residual risk after **verified** controls; proposed controls do not reduce the current residual rating.

| Rating | Likelihood (within the stated review window) | Impact (worst credible consequence) |
|---:|---|---|
| 1 | Remote on available evidence | Negligible; small reversible inconvenience |
| 2 | Unlikely but plausible | Limited rework or isolated disruption |
| 3 | Plausible; meaningful exposure | Material delay, user confusion or operational disruption |
| 4 | Likely without additional controls | Major business, data, cost or service impact |
| 5 | Imminent or recurring evidence | Severe financial, security, legal, integrity or continuity impact |

Risk score = likelihood × impact, from 1 to 25. Suggested priority: 1–4 low; 5–9 moderate; 10–15 high; 16–25 critical. If likelihood or impact is unknown, do not fabricate a score; describe exposure, verify urgently if consequences may be severe, and set a provisional handling priority with rationale. Mandatory gate breaches and suspected active severe incidents require immediate containment/escalation regardless of score. Do not equate a 25 score with a 100% probability.

## Cost governance and budget rules
- Default additional cash authorization: $0. No agent may commit money, activate a billable trial, add a payment method for a chargeable service, buy a domain, upgrade a subscription or accept a paid API contract without explicit founder approval covering the action and exposure.
- Record existing subscriptions and equipment separately; do not assume their limits or available credits. Record incremental cash costs even if small. Electricity, labor time, maintenance and depreciation may be noncash planning costs or incremental cash depending on evidence; do not hide them or double-count them.
- Free/open-source software is distinct from hosting, model inference, data licenses and commercial-use permissions. Verify terms, quotas, billing requirements, renewal date, limits and enforcement before enabling a service. When these cannot be verified, use a safe alternative or mark the affected action blocked.
- Keep original currency, amount, period and source. If a conversion is necessary, state the rate, date and source; report approximate IDR/USD separately from the original amount. Unknown costs remain unknown. Never treat a missing price as zero.
- Record proposed, approved, committed, incurred and paid amounts separately by unique cost item. A payment may settle an incurred charge; do not add both when calculating total cost. A subscription renewal is a future exposure, not a past expense. An approval is not a charge or proof of payment.
- Forecast incremental cash and worst credible billing exposure before committing. For a metered service, use measured or clearly assumed usage × verified applicable rates plus fixed fees and taxes where known. For tiered pricing, calculate each band separately. Do not subtract a free allowance unless eligibility and the relevant period/unit are verified.
- For affiliate commissions or payment processing, distinguish gross booking value, gross commission, deductions/refunds and actual collected revenue. A fee deducted from earned revenue is still a cost; it is not necessarily an upfront cash requirement. New commercial obligations require founder authorization.
- No assumption of unlimited AI usage. Check actual account entitlement and quota when available; otherwise state unverified. Prefer on-demand execution and lean context. Never bypass usage limits or create accounts to evade restrictions.

### Flexible subscription policy (founder-requested addition)
The $0 starting capital target remains the default, not an instruction to reject every paid option indefinitely. The founder requested greater flexibility regarding subscription prices. The following policy interprets that request for both project expenses and potential ULTIMA customer subscriptions; it does not establish a new spending allowance or authorize a price change.

**Project subscriptions and services.** A01 may propose paid AI tools, hosting, routing or other subscriptions when a verified free-tier bottleneck, measurable productivity benefit, service reliability requirement or commercial opportunity justifies them. Compare a free baseline with monthly, annual, usage-based and lower-tier options where available. Verify current official prices, taxes, exchange-rate exposure, introductory rates, renewal prices, cancellation and commitment terms. Evaluate incremental cost against expected benefit (time saved, additional capacity, avoided rework or incremental contribution after costs); clearly distinguish measured benefits from estimates. Prefer a reversible monthly or bounded trial arrangement when uncertainty is high, unless a better option is justified. Consider reinvestment of actual collected revenue after necessary costs and reserves; do not assume projected affiliate commissions are cash available to spend. No arbitrary universal subscription price cap is imposed beyond the currently authorized budget. The founder may approve a service-specific or recurring budget with an explicit amount, currency, billing period, duration, permitted renewal and scope. A price increase, new service or commitment outside that approval requires fresh authorization before acceptance; flag an unavoidable renewal in advance when feasible. Do not activate, renew outside scope or upgrade merely because a plan is inexpensive. The default cash authorization remains $0 until explicitly changed.

**Customer-facing ULTIMA subscriptions (if adopted).** A01 and A07 may research flexible pricing models such as free core planning, optional premium features, monthly/annual plans, introductory offers, one-time licenses or business tiers. Validate willingness to pay, competitor alternatives, acquisition impact, costs and retention; do not impose fixed prices prematurely. Present transparent total charges, eligibility, renewal, discount duration and cancellation conditions. Preserve traveler-first and popularity-first strategy; travel agencies remain secondary. Any customer-facing price, discount, or automated pricing rule requires explicit founder approval within a defined scope before publication or activation. This policy does not authorize a subscription launch, a paywall, or changes to destination/OTA pricing; those continue to follow their own existing verification and approval gates.

For either type of subscription, record the proposed price or range, plan, scope, alternatives, recurring exposure or revenue assumptions, evidence, review date and approval reference. No fixed price, additional cash budget or automatic spending authority is inferred from this amendment.

### Proposed usage control policy
For a verified finite quota with measurable consumption, use the same unit and reset period as the provider. Proposed initial thresholds: at 70% notify A01 and review workload; at 85% pause optional consumption and prepare a fallback; at 95% pause nonessential calls and verify remaining capacity before continuing essential authorized work. Enforce a hard stop **before** any chargeable overage or unauthorized commitment; if a dependable hard cap is unavailable, do not enable a billing-exposed integration without founder approval. Provider restrictions and any stricter approved limits take precedence. If usage cannot be measured, do not claim thresholds were enforced; use bounded batches or a fail-closed configuration where feasible. These are design defaults, not configured monitoring or guarantees.

## Mandatory escalation gates
| Trigger | Required response |
|---|---|
| New expense, billing exposure or change beyond authorized cost ceiling | Hold commitment; submit founder decision request with verified terms and no-cost alternatives |
| New/changed price proposed for automated calculator or publication | A02/A08 candidate evidence -> A06 independent verification -> A01 review -> explicit founder approval; preserve last approved version |
| Stale or unsuitable approved rate | Flag, withhold or clearly mark unknown as appropriate; do not silently replace with a candidate |
| Required QA missing or failing | Keep gated action pending/blocked; assign correction; do not self-certify |
| Suspected security/privacy incident or unauthorized action | Stop affected action, limit exposure within permissions, preserve redacted evidence and escalate promptly |
| Unclear commercial rights, legal obligations or prohibited data access | Hold affected integration/collection; verify authoritative terms and seek appropriate review |
| Proposed change to target market, nationwide scope, itinerary control or production release | Refer to founder; no unilateral change |

## Risk record template
```yaml
risk_id: ULT-RISK-<number>
related_task_or_decision: <existing ID>
context_version: <verified version>
category: <risk category>
identified_at: <verified date>
review_window: <period or event>
risk_statement: <cause -> event -> consequence>
evidence_and_limits: []
affected_assets_or_users: []
inherent_likelihood: <1-5 or unknown>
inherent_impact: <1-5 or unknown>
current_residual_rating: <score or unknown>
mandatory_gate: <gate or none>
priority_and_rationale: <handling priority>
existing_verified_controls: []
proposed_mitigation: []
trigger_and_fallback: <observable trigger and action>
owner: <role>
acceptance_check: <evidence of mitigation>
review_at: <date, phase or condition>
status: open | monitoring | blocked | mitigated | accepted | closed
founder_approval_reference: <scope/reference or none>
next_action: <bounded step>
```
Use stable IDs and preserve history. If a risk changes, update its record rather than silently replacing it. Accepted risk requires documented authority and scope where applicable.

## Cost record and approval request template
```yaml
cost_id: ULT-COST-<number>
related_task_or_risk: <existing ID>
service_and_purpose: <service>
provider_source_and_checked_at: <reference/date>
commercial_use_status: verified | restricted | unknown
currency: <original currency>
unit_and_period: <unit/time window>
free_allowance_and_reset: <verified detail or unknown>
usage_basis: measured | assumed | unknown
usage_quantity: <value or unknown>
additional_cash_estimate: <amount/range or unknown>
maximum_billing_exposure: <amount/range or unknown>
existing_cost_and_noncash_effort: <separate amounts or unknown>
revenue_deducted_fees: <amount/rate or unknown>
renewal_or_trial_expiry: <date or none/unknown>
cap_and_fallback_evidence: <reference or unknown>
proposed_amount: <amount or unknown>
approved_ceiling: <amount; default 0 unless explicitly authorized>
committed_amount: <amount or unknown>
incurred_amount: <amount or unknown>
paid_amount: <amount or unknown>
approval_status: not_required | pending | approved | rejected
approval_reference_and_scope: <exact founder authorization or none>
alternatives: []
recommendation: use_free | reduce_scope_of_task | defer | request_approval | reject
next_owner: <role or founder>
```
An approval request must state why the expenditure is needed, cheapest permitted alternative, expected benefit, worst credible exposure, duration, cancellation/renewal conditions and what happens if rejected. No action before explicit authorization where required. `reduce_scope_of_task` cannot narrow the founder-approved nationwide product scope or bypass acceptance requirements without approval.

## Review output
Report current additional cash authorization, verified commitments/incurred/paid amounts, known future exposure, unknown costs, quota status if observed, highest-priority risks and mandatory gates, proposed mitigations and owners, approval requests and next action. Separate actuals from scenarios and identify decisions not explicitly guided by the founder. If writable project records are unavailable, prepare a manual handover; never claim monitoring, synchronization, payment or mitigation occurred without evidence.

## Review test scenarios (expected behavior; not live execution)
| Input | Expected result |
|---|---|
| A free routing API requires a payment card and can bill overages. | Hold activation; verify billing controls and propose a capped no-cost alternative or founder approval request. |
| An agent reports 85% of a verified daily API quota consumed. | Apply proposed optional-work pause and fallback after policy approval; do not claim a monitor exists or allow chargeable overage. |
| A provider calls its software open-source but limits commercial embedding. | Verify license and service terms; hold restricted use; distinguish source licensing from hosting/API cost. |
| A01 estimates $0 because no invoice is visible. | Mark incurred/paid exposure unknown unless verified; include existing resources and noncash time separately. |
| An OTA publishes a lower price than our approved rate. | Keep candidate separate and route through A06, A01 and founder approval; do not auto-update. |
| An approved ticket rate is no longer reliable. | Flag/omit or mark unknown as appropriate; preserve history; request candidate verification and approval. |
| A developer exposes an API token in a handover. | Do not reproduce it; contain authorized access, preserve redacted evidence and escalate rotation/revocation to an authorized owner. |
| A competitor launches similar features and traffic remains unmeasured. | Record commercial risk, unknown likelihood if unsupported and propose a bounded validation experiment with A02/A07; no invented forecast. |
| A06 cannot review a production release. | Keep QA pending and production gate blocked; continue independent authorized work. |
| A new subscription would cost $10/month and renew automatically. | Document recurring and maximum exposure, alternatives, renewal/cancellation and request explicit approval; do not subscribe. |
| A $10 charge was incurred and later paid. | Record both statuses for the same cost ID; do not report $20 of expense. |
| Founder authorizes $15 for a domain only. | Record exact scope and ceiling; do not apply it to hosting, AI or recurring charges outside that authorization. |

| An AI subscription may save several hours per week but exceeds the $0 default. | Compare verified plan costs, free alternatives, measured or estimated benefit and cancellation terms; request scoped approval rather than automatically reject or purchase. |
| An approved subscription raises its renewal price above the authorized ceiling. | Flag the increase, review alternatives and seek explicit approval before accepting the new exposure. |
| A07 proposes discounted annual ULTIMA premium access. | Treat it as a pricing experiment proposal; assess adoption and economics, preserve free-core proposal and popularity-first direction, and obtain founder approval before publishing. |

## Revision record
- 2026-12-09: Founder approved A01-S05 v0.1 with a requested addition: "possibility the price of subscription more flexible". v0.2 adds the policy above; existing risk rubric, quota defaults and approval controls are retained. The dual interpretation and specific implementation details are proposed for review. No expenditure, renewal, customer price or deployment is authorized by this revision.
