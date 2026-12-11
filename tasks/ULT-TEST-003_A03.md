# ULT-TEST-003 — A03 UI/UX & Frontend

**Status:** proposed (not yet assigned or accepted)  
**Context:** MASTER_CONTEXT.md v1.2; AGENTS.md v0.1; source baseline commit 12ce85e207432024ac83f8b896b7d365c9c10cd0  
**Mode:** dry_run  
**Owner:** A01  
**Assigned role:** A03

## Objective
Produce a local UI wireframe or authorized mock for the traveler-controlled itinerary planner, using the synthetic fixture and A04's proposed contract.

## Required inputs
- `MASTER_CONTEXT.md`
- `AGENTS.md`
- `agents/A03_FRONTEND.md`
- `TEST_RUN.md`
- `TEST_FIXTURE.md`
- A04 deliverable from ULT-TEST-004

## Scope
Show the core traveler journey:
- destination and duration selection;
- one-day itinerary box for the fixture;
- attractions grouped by TEST-EAST and TEST-WEST;
- click-to-add and drag-and-drop alternatives;
- maximum two attractions per day;
- visible cost estimate and incomplete/unapproved-price warning;
- draft itinerary review;
- optional Support ULTIMA message that can be declined without blocking planner access.

## Constraints
- Use only synthetic fixture data. No real coordinates exist; use a schematic illustration or no map.
- Do not invent real travel times, prices, attraction names or provider capabilities.
- Do not create a live payment flow, collect payment details, publish content or deploy.
- The support feature has no ULTIMA-imposed minimum, no paywall, no recurring default and no penalty for declining. Do not imply that an arbitrarily small amount will be accepted by an unknown payment provider.
- If no authorized frontend runner or local write access exists, provide a precise Markdown wireframe/spec and label code/browser execution as not performed.

## Deliverables
1. UI wireframe or local mock showing the required journey.
2. Interaction and validation rules, including the third-attraction rejection.
3. Cost-state behavior for approved_test_only, candidate and missing prices.
4. Accessibility/mobile considerations and test cases.
5. Structured handover.

## Acceptance checks
- A third attraction is rejected and the reason is understandable.
- Click/tap remains available as an alternative to drag.
- Candidate P1-v2 is never used as an approved price.
- Missing approved price displays a partial/incomplete total, not a fabricated zero.
- Declining support leaves the planner fully usable.
- No live map, payment, external publication or deployment is claimed without evidence.

## Output
Propose: `development/test_run_01/A03_ui_wireframe_or_mock.md` (or a clearly documented mock file if an authorized local runner is available).

## Dependency and next owner
Wait for A04's proposed contract (ULT-TEST-004). Return to A01 for review; A06 receives the exact output later.
