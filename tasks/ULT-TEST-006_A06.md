# ULT-TEST-006 — A06 Independent Quality Assurance

**Status:** proposed (not yet assigned or accepted)  
**Context:** MASTER_CONTEXT.md v1.2; AGENTS.md v0.1; source baseline commit 12ce85e207432024ac83f8b896b7d365c9c10cd0  
**Mode:** dry_run  
**Owner:** A01  
**Assigned role:** A06

## Objective
Independently review the exact A02, A03, A04, A05 and A08 deliverables from Test Run 01. Validate the synthetic fixture oracle and report defects, gaps and pending execution checks.

## Required inputs
- `MASTER_CONTEXT.md`
- `AGENTS.md`
- `agents/A06_QA.md`
- `TEST_RUN.md`
- `TEST_FIXTURE.md`
- Exact versioned handovers from ULT-TEST-002, 003, 004, 005 and 008

## Source-access limitation
A06's current Claude session reported that direct GitHub retrieval is unavailable. Until that changes, A01 will supply the required files and handovers through authorized manual Project Knowledge/file transfer. Do not claim direct GitHub synchronization. If a file is not supplied, mark the relevant check pending.

## Scope
- Independently recalculate fixture costs and durations before comparing them with A04.
- Check A02's synthetic-vs-real data labeling, nationwide scope, source provenance and pricing gate.
- Check A03's third-attraction rejection, click alternative, price warnings and support optionality.
- Check A04's calculation, missing-data behavior and domain-level cap.
- Check A05's access, cost, security and integration claims.
- Check A08's candidate-price hold, duplicate-event handling and mock reconciliation.
- Separate document review from actual browser, API, code-runner or live integration tests.

## Constraints
- Do not review work you authored as independent QA.
- No real payments, paid calls, outreach, deployment or production data.
- QA pass is not founder approval, price approval or release authorization.
- No fabricated test execution or source retrieval.
- Keep direct GitHub sync status failed/unverified unless direct retrieval is actually demonstrated.

## Acceptance checks
- Full fixture expected cost: IDR 400,000; missing approved P1: known subtotal IDR 300,000 with total incomplete.
- Full route: 110 travel + 150 visit = 260 minutes; missing A-to-B leg remains incomplete.
- Candidate P1-v2 is excluded; no price is approved for production by this test.
- Duplicate settled event is counted once; mock net is IDR 9,000; pending IDR 5,000 remains separate.
- Support remains optional and no provider minimum is invented.
- Every check is pass/fail/pending/not_applicable with evidence.
- Browser/API/runner checks are pending unless actually executed in an authorized environment.

## Output
Propose: `qa/test_run_01/A06_independent_qa_report.md`.

## Dependency and next owner
Wait until the specified deliverables exist. Report to A01. Founder retains final authority.
