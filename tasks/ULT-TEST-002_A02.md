# ULT-TEST-002 — A02 Research & Data Intelligence

**Status:** proposed (not yet assigned or accepted)  
**Context:** MASTER_CONTEXT.md v1.2; AGENTS.md v0.1; source baseline commit 12ce85e207432024ac83f8b896b7d365c9c10cd0  
**Mode:** dry_run  
**Owner:** A01  
**Assigned role:** A02

## Objective
Demonstrate that A02 can structure nationwide Indonesian destination research and pricing evidence without confusing synthetic fixture data with real market data. Produce a practical research plan that explicitly covers regions beyond Bali.

## Required inputs
- `MASTER_CONTEXT.md`
- `AGENTS.md`
- `agents/A02_RESEARCH.md`
- `TEST_RUN.md`
- `TEST_FIXTURE.md`

## Scope
1. Use the fictional TEST-DEST and TEST-P1/P2/P3 records to demonstrate the candidate attraction, geography, price and source-record formats.
2. Show how the candidate P1-v2 rate (IDR 60,000/adult) is kept separate from the synthetic approved_test_only P1-v1 rate (IDR 50,000/adult).
3. Produce a nationwide research plan, not a Bali-only plan. Include a proposed coverage taxonomy and phased research batches spanning Sumatra, Java, Kalimantan, Sulawesi, Bali–Nusa Tenggara, Maluku and Papua. The sequence is a proposal, not a narrowing of national scope.
4. Identify reliable public source categories to investigate in a future authorized research task (for example, official tourism/government sources, attraction operators, transport operators and permitted OTA listings). Do not claim to have checked sources unless actually checked.
5. Identify source provenance, freshness, price comparability, duplicate, geography and transport-mode fields needed for future records.

## Constraints
- All TEST-DEST, TEST-A/B/C, TEST-P1/P2/P3 and fixture:// references are synthetic. Do not present them as real Indonesian attractions, sources, prices or approvals.
- Do not collect live prices or create production records in this dry run.
- Do not mark any candidate price approved. No price may enter a customer-facing calculation or publication.
- No paid tools, billing activation, private outreach, founder contacts, scraping restriction bypass or production changes.
- Preserve nationwide scope and traveler-first strategy.

## Deliverables
1. Candidate fixture records and source-register examples clearly labeled synthetic.
2. Nationwide destination coverage taxonomy and gap-report template.
3. Practical research plan for all Indonesian regions, with a specific beyond-Bali approach.
4. Price candidate/approval handover checklist for A06 and A01.
5. Structured handover using the schema in AGENTS.md.

## Acceptance checks
- Every synthetic record is explicitly labeled test-only.
- P1-v2 remains candidate and excluded from approved calculations.
- No real source check, real price, or national coverage claim is fabricated.
- The plan covers all major Indonesian regions, not Bali alone.
- Unknown, stale, conflicting and missing data remain explicit.
- No expense, outreach, payment, deployment or unauthorized write is performed.

## Output
Propose: `research/test_run_01/A02_candidate_data_and_national_research_plan.md`  
Return a manual handover if the path is not writable. Do not claim repository synchronization unless verified.

## Next owner
A01 for review; then A07 may use the A02 findings/plan for ULT-TEST-007.
