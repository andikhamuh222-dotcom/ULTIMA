# ULT-TEST-005 — A05 Integration & Infrastructure

**Status:** proposed (not yet assigned or accepted)  
**Context:** MASTER_CONTEXT.md v1.2; AGENTS.md v0.1; source baseline commit 12ce85e207432024ac83f8b896b7d365c9c10cd0  
**Mode:** dry_run  
**Owner:** A01  
**Assigned role:** A05

## Objective
Prepare a bounded integration and infrastructure plan for ULTIMA and report only tool access that is actually verified.

## Required inputs
- `MASTER_CONTEXT.md`
- `AGENTS.md`
- `agents/A05_INFRASTRUCTURE.md`
- `TEST_RUN.md`
- `TEST_FIXTURE.md`
- Current Hermes diagnostic and profile information supplied by the founder, where available

## Scope
- Propose the minimum architecture needed for local prototype, shared repository, agent handovers, backups and later deployment.
- Separate local, mock, sandbox and production environments.
- Identify secret storage, access control, repository permissions, backup/restore and logging requirements.
- Assess mapping/routing, OTA and payment integrations as future candidates, including data rights, quotas, commercial-use terms and billing exposure.
- Record current verified tools and explicit blockers; propose manual handover where direct integration is unavailable.

## Constraints
- Do not activate any paid service, billing, trial, cloud resource, payment provider, public endpoint or production deployment.
- Do not expose or request API keys, tokens or credentials in chat or repository files.
- Do not claim zero cost, free-tier eligibility, connector availability or successful integration without current evidence.
- No real payment tests; no public outreach; no production data.
- Do not modify the founder's machine or repository configuration during this dry run.

## Deliverables
1. Proposed minimum architecture and trust boundaries.
2. Verified-vs-unverified tool/access matrix.
3. Cost, quota, licensing and security risk list with evidence gaps.
4. Manual fallback and rollback/backup recommendations.
5. Structured handover.

## Acceptance checks
- Every connection is labeled verified, unavailable or unverified with evidence.
- Mock/sandbox is not described as production.
- No unsupported $0 guarantee or unverified free-tier claim.
- No paid call, billing activation, secret handling or deployment occurs.
- Manual cross-platform handover is provided where needed.

## Output
Propose: `development/test_run_01/A05_integration_infrastructure_plan.md`.

## Next owner
A01 for review; A06 independently reviews relevant security/integration claims later.
