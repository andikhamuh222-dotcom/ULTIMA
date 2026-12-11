# ULT-TEST-004 — A04 Backend & Algorithm

**Status:** proposed (not yet assigned or accepted)  
**Context:** MASTER_CONTEXT.md v1.2; AGENTS.md v0.1; source baseline commit 12ce85e207432024ac83f8b896b7d365c9c10cd0  
**Mode:** dry_run  
**Owner:** A01  
**Assigned role:** A04

## Objective
Produce a deterministic calculation and routing result, negative test cases and a proposed frontend/backend contract using TEST_FIXTURE.md only.

## Required inputs
- `MASTER_CONTEXT.md`
- `AGENTS.md`
- `agents/A04_BACKEND.md`
- `TEST_RUN.md`
- `TEST_FIXTURE.md`

## Required expected results
1. Full fixture cost: 2 × IDR 50,000 + 2 × IDR 0 + IDR 300,000 = **IDR 400,000**.
2. P1-v2 at IDR 60,000/adult is candidate only and must not replace P1-v1.
3. If no suitable approved P1 exists, known subtotal is IDR 300,000 and the overall total is **incomplete**, not zero and not IDR 300,000 presented as final.
4. Complete route: 30 + 45 + 35 = **110 minutes travel**; visits 60 + 90 = **150 minutes**; fixture elapsed total = **260 minutes**.
5. If A-to-B route duration is missing, route duration is incomplete/unknown; never substitute zero.
6. Reject a third attraction in a day at the domain/API layer, not only in the UI.

## Scope and deliverables
- Deterministic cost calculation with explicit units, quantity and currency.
- Route/visit duration calculation and missing-leg behavior.
- Positive and negative test cases, including candidate price, missing approved price, third attraction, invalid quantities and unknown route legs.
- Proposed request/response contract for A03, including error and incomplete-estimate states.
- Structured handover with expected vs observed results.

## Constraints
- Synthetic fixture only; no real Indonesian pricing, geography, coordinates, routing API or production records.
- Do not use candidate or missing prices as zero.
- No paid calls, live API integration, deployment or production changes.
- Clearly distinguish arithmetic performed on fixture data from code or automated tests actually executed.

## Acceptance checks
- The five expected results above are correct and reproducible.
- Candidate P1-v2 is excluded from the calculation.
- Missing price and missing route remain incomplete/unknown.
- Server/domain rule enforces no more than two attractions per day.
- Contract is usable by A03 and documents validation/error states.
- Unexecuted code/browser/API tests are marked pending.

## Output
Propose: `development/test_run_01/A04_calculation_routing_contract.md`.

## Next owner
A01 reviews the contract, then passes the exact contract to A03 for ULT-TEST-003. A06 independently reviews the final A04 output later.
