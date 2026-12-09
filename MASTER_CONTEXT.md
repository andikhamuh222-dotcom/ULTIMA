# ULTIMA — Master Context

**Version:** 1.2  
**Last revision:** 2026-12-09 (Asia/Jakarta)  
**Baseline date:** 2026-12-08 (Asia/Jakarta)  
**Status:** Founder-approved direction and agent blueprint recorded; implementation not started.  
**Owner and final authority:** Founder (user)  
**Working product name:** ULTIMA TripBuilder

## 1. Mission and decision hierarchy

Build a sustainable, profitable business starting with $0, using existing AI tools, free services and open-source software wherever practical. Revenue and customer value are the objectives; software and agents are means to achieve them. Validate demand and differentiation before committing significant development time. Do not incur new expenses without explicit founder approval.

This document is the baseline context for all ULTIMA agents. Founder instructions override agent proposals. Distinguish approved requirements, proposed implementation choices, and verified findings. Do not treat an agent's recommendation as a founder decision. If instructions conflict, stop the affected action and escalate to the founder; record any approved changes with date and version.

## 2. Founder-approved commercial direction

The founder approved the eight-role agent blueprint and subsequently specified the following requirements, including the corrected voluntary financial support requirement. These supersede earlier proposals to prioritize B2B or limit the product to Bali.

1. **Primary market:** Travelers who want to visit or holiday in Indonesia. Travel agents are the secondary market.
2. **Geographic scope:** Work toward all destinations in Indonesia, not Bali alone. The architecture and research plan must support nationwide coverage.
3. **Pricing sources:** OTAs, websites and other reliable resources. The founder can obtain updates through industry contacts in some cities, but this is the last option.
4. **Pricing approval:** Pricing data requires founder approval before it is automated. Agents may research and propose prices; unapproved data must not be used in automated customer-facing calculations or published as approved pricing.
5. **Commercial sequence:** Focus on how people discover the platform, build popularity and then sell. User acquisition and trust precede aggressive monetization.
6. **Voluntary financial support:** Travelers who have used ULTIMA must be able to voluntarily contribute money to support the platform. ULTIMA must not impose a minimum contribution amount; payment-provider technical limits and fees must be disclosed where applicable. Funds should reach a founder-authorized PayPal account or a more suitable payment method. Contributions are optional and must not be required to use the planner. This corrects and supersedes the v1.1 traveler tips and feedback requirement; experience-sharing features are not mandatory under this instruction.

Do not reinterpret popularity-first as permission to ignore revenue feasibility. Research how demand can translate into bookings or other sustainable income, but do not switch to a B2B-first strategy without founder approval.

## 3. Product concept (founder's original idea)

A browser-based self-service itinerary planner for Indonesian holidays. The traveler chooses a destination and holiday duration. The same page displays daily itinerary boxes and selectable attractions grouped by tourism area. The traveler clicks or drags attractions into the boxes, with a maximum of two selected attractions per day. Geographic grouping helps avoid unnecessary cross-region travel. A Calculate/Proceed action generates a draft itinerary with estimated travel times from a trustworthy mapping source and overall estimated costs. The traveler, rather than an AI, controls the itinerary.

Core requirements derived from the original concept:
- Destination selection and duration-based daily boxes.
- Attraction catalog grouped geographically; click and drag alternatives.
- Maximum two attractions per day unless the founder approves a change.
- Road/transport travel-time estimates and checks for impractical routes; do not rely solely on straight-line distance.
- Itemized estimated costs and overall total using approved pricing records.
- A draft itinerary for review before any booking or commercial commitment.

Proposed extensions, not yet final: traveler count, hotel/start location, opening hours and visit duration checks, transport and accommodation estimates, itinerary sharing/export, booking links and multi-destination planning. The exact cost inclusions, price display, traveler categories and routing rules require detailed product specification. Do not promise complete, live or guaranteed pricing when only estimates are available.

### Voluntary traveler support

Founder-approved capability: travelers who have used ULTIMA can choose to financially support the platform, without a ULTIMA-imposed minimum amount. No obligation, paywall, automatic recurring charge or loss of access for declining. The feature supports the popularity-first strategy and applies across Indonesia. Treat contributions as voluntary support for a commercial platform, not as tax-deductible charitable donations. Verify applicable payment-provider rules, Indonesian legal/tax treatment, account eligibility, fees, currencies, technical minimums, payout and refund conditions before enabling payment. Do not use personal/friends-and-family transfers to evade commercial fees.

Proposed implementation: a nonintrusive “Support ULTIMA” link after itinerary completion and optionally in the footer, with a freely entered amount on a suitable provider-hosted payment page. Candidates: PayPal Business / PayPal.Me for eligible international payments and merchant QRIS for eligible Indonesian payments. No provider has been selected or connected; prefer no upfront or monthly fees and disclose any transaction, conversion and settlement costs. Do not promise that every arbitrarily small amount can be processed. Never collect card credentials directly or publish private payment credentials. Receive funds only into an authorized account controlled by the founder; reconcile gross contributions, processing fees, refunds and actual receipts separately from affiliate or subscription revenue. Founder approval and required QA precede payment activation and production release.

Proposed role allocation: A01 coordinates provider selection and approvals; A03 designs the optional support interface; A04 handles any necessary payment status logic; A05 verifies secure provider integration and cost exposure; A06 independently tests optionality, amount handling, security and payment flow; A07 evaluates nonintrusive support messaging and adoption; A08 reconciles actual receipts and reports issues. No additional agent is required by this proposal. No payment account has been created, connected or activated. The v1.1 proposed traveler experience-sharing and moderation workflow is withdrawn as a mandatory feature; ordinary platform feedback may be considered separately if authorized.

## 4. Nationwide data and pricing governance

Recommended geographic hierarchy: Indonesia > region > province > destination > tourism area > attraction/activity/service. Support intercity and inter-island travel, including ferries and flights where relevant, rather than assuming every destination is connected by road. Do not label coverage complete without evidence. Phased public release of verified destinations is a proposal, not a restriction on nationwide scope; rollout order is pending approval.

Research records should distinguish attraction admission, OTA activity packages, transport, accommodation and other cost categories. Proposed minimum record fields: stable record ID; destination and service; coordinates where relevant; source name and URL/reference; observed price and currency; per-person/per-group/per-unit basis; domestic/international and adult/child categories where applicable; inclusions, taxes and fees; date checked; validity and availability conditions; evidence/conflicts; approval status; approved version; approver and approval timestamp. Never equate a promotional OTA price with an official entrance fee or guaranteed live rate.

### Mandatory pricing gate

```text
A02 / A08 collect or monitor sources (where permitted)
  -> candidate record, evidence and comparison
  -> A06 independent verification
  -> A01 review and approval request
  -> FOUNDER explicit approval or rejection
     -> approved: eligible for controlled publication/calculation
     -> rejected or pending: retain in research only; resolve or resubmit
```

Pricing collection, change detection and preparation of approval reports may be automated where authorized; publishing or automatically using a new or changed price requires the founder's approval first. Preserve the last approved version and audit trail. A new observed price does not replace an approved one automatically. A stale or unavailable price should be flagged and, when unsuitable for use, omitted or clearly marked unknown rather than invented or silently substituted. The precise freshness policy, approval interface and publication automation mechanism are pending. Do not infer that a batch, rule or feed has been approved unless the founder has explicitly authorized its scope. Respect website terms, API rights, rate limits and data licenses. Personal industry contacts are a last resort; do not contact them without the founder's authorization.

## 5. Approved agent organization

Eight logical agent identities; not eight paid subscriptions or always-on processes. A01 reports to the founder. All agents use a shared project source of truth, operate within assigned authority and escalate blockers. Independent QA remains separate from implementation. No agents have been created or connected yet.

| ID | Role | Proposed platform | Mission / deliverables |
|---|---|---|---|
| A01 | Project Director | ChatGPT | Coordinate work, validate business direction, define requirements and acceptance criteria, maintain decisions and risks, escalate approvals. |
| A02 | Research & Data Intelligence | ChatGPT / Hermes | Nationwide destination and pricing research, source evidence, competitor and customer-demand intelligence. |
| A03 | UI/UX & Frontend Engineer | Codex | Accessible responsive itinerary builder, daily boxes, area filters, traveler-facing interface. |
| A04 | Backend & Algorithm Engineer | Codex | Deterministic routing, itinerary feasibility, price calculations, data model and APIs. |
| A05 | Integration & Infrastructure Engineer | Codex / Hermes | Secure deployment, hosting, database, authorized OTA integrations, backups and usage limits. |
| A06 | Independent QA Engineer | Claude | Review data, calculations, code, accessibility, security and releases; report defects independently. |
| A07 | Marketing & Growth Agent | ChatGPT / Hermes | Primary responsibility: traveler awareness, organic acquisition, usability validation, audience growth and eventual monetization. Secondary: travel-business partnerships. |
| A08 | Operations & Intelligence Agent | Hermes | Monitor data freshness, performance, feedback, usage and revenue; propose maintenance and pricing updates. |

### Reporting and execution

```text
Founder (final decisions, expenditure, pricing approval, release authority)
  -> A01 Project Director
     -> Intelligence: A02
     -> Engineering: A03, A04, A05, A06 (independent QA)
     -> Commercial: A07, A08
All roles <-> shared project context / task queue / decision log
Hermes: permitted execution and automation; Telegram: reports; email: commercial communication
```

Task lifecycle: A01 defines scope, inputs, owner and acceptance criteria -> assigned agent executes and documents evidence -> A06 reviews as applicable -> failed work returns for revision -> A01 reviews -> founder approval for gated actions -> authorized implementation -> status and handover updated. No agent approves its own implementation as independent QA. No agent may spend money, publish unapproved pricing or deploy to production without required approval. External communications and access permissions must be authorized; do not assume they are configured.

Activation plan from the approved blueprint: validation A01/A02/A07; engineering A01–A06 when development is authorized; launch all eight; operations on demand according to need. Agent instructions, actual connections, credentials and automation are pending. A01 should keep marketing/growth involved when engineering decisions affect discoverability.

## 6. Technology and cost guardrails

Available tools reported by founder: ChatGPT, Claude, Hermes, Telegram and email. The approved blueprint proposes Codex for development (subject to actual account access), GitHub as the common repository, and Claude for independent QA. Start with semi-autonomous/manual handovers; do not assume ChatGPT, Claude, Codex and Hermes communicate directly. Hermes model provider, runtime, permissions and cost are unverified. n8n is optional later, not required initially; local models/Ollama are optional subject to hardware.

Candidate implementation (not a final stack): React/Vite/TypeScript or simpler web stack; Leaflet and appropriately licensed map data; a permitted quota-limited routing service; static hosting and lightweight free-tier backend/database where needed; deterministic calculation functions and automated tests. Evaluate actual terms, commercial-use permissions, quotas, security and billing before committing to any service. Free tiers are not guaranteed at production scale. No paid AI inference dependency in the customer-facing core is the recommended design; no paid APIs or subscriptions without approval. Do not expose secrets, personal contacts or customer data in public repositories. Do not configure payment, deploy or send external messages merely because a tool is available.

## 7. Growth and monetization

Primary journey: traveler discovery -> free/useful planning experience (free core is a proposed initial model) -> completed itinerary -> trust/sharing/return visits -> relevant commercial options -> revenue. A07 should investigate demand, search intent, competitors, distribution and conversion before large engineering commitments. Proposed zero-cash channels: destination-specific SEO pages, short-form travel content, travel communities (follow community rules), shareable itineraries, travel creators and organic partnerships. Avoid spam, misleading claims and fake reviews/engagement.

Proposed monetization options: OTA affiliate links for activities/tickets/transfers, local supplier referrals, and later white-label or licensed planner for travel agencies/hotels. Premium traveler features are optional. Do not assume affiliate acceptance, commissions, live inventory access or commercial terms; verify independently. The founder's popularity-first direction takes precedence over earlier B2B-first proposals. Voluntary traveler support is an additional founder-approved revenue option, subject to the controls in section 3. Do not activate payment collection or promise bookings without explicit approval and appropriate legal/operational review.

Proposed success measurements: organic impressions and visits, completed itinerary rate, shares, returning users, booking-link clicks, actual attributed conversions, revenue and operating cost. Milestones and thresholds must be calibrated through evidence. Previous feasibility scores and conversion scenarios were subjective or hypothetical, not measured success probabilities; do not present them as forecasts.

## 8. Shared knowledge and operating standards

Use this file as the root baseline for future agent prompts. Proposed repository files: `AGENTS.md`, `PROJECT_RULES.md`, `management/TASK_QUEUE.md`, `management/PROJECT_STATUS.md`, `management/DECISION_LOG.md`, `management/RISK_REGISTER.md`, `management/HANDOVER.md`, `research/`, `product/`, `development/`, and `commercial/`. GitHub is the proposed durable shared context across tools; it has not been established. Until then, provide the latest approved context file to each agent manually. Store source evidence with research, not only summaries. Each task should record ID, owner, objective, inputs, constraints, acceptance criteria, output location, test/evidence status, blockers and next owner. No silent change to approved rules. Record proposed changes separately until approved.

All agents must distinguish verified facts, estimates, assumptions and unknowns; cite original sources and dates for external claims; never fabricate prices, traffic, market data or implementation status. Validate calculations with tests. Keep founder approval visible in audit records. Protect privacy and credentials; comply with data and platform terms. Report blockers, limitations and decisions made without explicit guidance in every substantive handover.

## 9. Status and unresolved decisions

| Item | Status |
|---|---|
| Business mission and $0 target | Established |
| Agent organization blueprint | Founder approved |
| Traveler-first / travel agents secondary | Founder approved |
| Nationwide Indonesian destination scope | Founder approved |
| Pricing source and founder approval requirement | Founder approved |
| Popularity-first strategy | Founder approved |
| Voluntary traveler financial support | Founder requirement clarified; provider selection and implementation pending |
| This master context | Created to record the baseline; no new implementation authorization implied |
| Commercial validation and differentiation | Pending; prior competitor research preliminary |
| Destination rollout order and data completeness criteria | Pending |
| Detailed product and pricing specifications | Pending |
| Actual tool/account access, free quotas and Hermes setup | Unverified |
| Repository, individual agent instructions, connections | Not established |
| Production application and automation | Not started |

Key risks: existing direct competitors and free planners, unknown acquisition and conversion rates, nationwide data maintenance, price volatility and approval workload, transport complexity, OTA licensing/API eligibility, free-tier limits, and manual coordination across AI platforms. No actual sales or traffic measurements are established in this context.

## 10. Decision log and next step

| Date | Decision | Authority |
|---|---|---|
| 2026-12-08 | Eight-role multi-agent blueprint approved | Founder |
| 2026-12-08 | Travelers visiting Indonesia primary; travel agents secondary | Founder |
| 2026-12-08 | All Indonesian destinations in scope | Founder |
| 2026-12-08 | OTA/web/other pricing sources; personal connections last | Founder |
| 2026-12-08 | Founder pricing approval before automation | Founder |
| 2026-12-08 | Awareness and popularity before selling | Founder |
| 2026-12-08 | Create master context before building agents | Founder |
| 2026-12-09 | v1.1 recorded traveler tips and feedback; subsequently corrected by founder | Superseded interpretation |
| 2026-12-09 | Enable voluntary financial support from travelers who have used ULTIMA; no platform-imposed minimum; PayPal or suitable alternative | Founder |

Next step: continue individual skill review for the initial validation roles A01, A02 and A07, incorporating the corrected voluntary financial support requirement into relevant future specifications. A01 skill configuration has been prepared and its six skills approved in the project conversation; A02-S01 is awaiting explicit review. Do not treat this revision as approval of A02-S01 or evidence of standalone deployment, automated coordination or project-file attachment. Engineering work remains gated by founder direction and validation.
