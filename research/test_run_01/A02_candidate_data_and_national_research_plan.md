# ULTIMA A02 — Candidate Data Fixture & Nationwide Indonesian Research Plan
**Task ID:** ULT-TEST-002  
**Agent:** A02 Research & Data Intelligence  
**Mode:** dry_run  
**Context Version:** MASTER_CONTEXT.md v1.2 / AGENTS.md v0.1  
**Target Output Path:** `research/test_run_01/A02_candidate_data_and_national_research_plan.md`  
**Date:** 2026-12-11  

---

## Executive Summary & Test Boundaries
This document constitutes the deliverable for task **ULT-TEST-002** executed by agent **A02 (Research & Data Intelligence)** under `dry_run` conditions.
- **Strict Synthetic Boundary:** All records referencing `TEST-DEST`, `TEST-A`, `TEST-B`, `TEST-C`, `TEST-P1`, `TEST-P2`, `TEST-P3`, and `fixture://` are synthetic test fixtures designed solely to exercise agent boundary logic, schemas, and governance rules. They do not represent real Indonesian tourism data or real commercial pricing.
- **Pricing Governance Intact:** The candidate price `TEST-P1-v2` is strictly segregated from approved calculations. No price data in this document is marked approved or permitted for automated customer-facing use.
- **Zero Financial Expenditure ($0):** No paid tools, subscription services, API billing, scraping bypass, or private contacts were engaged.
- **Nationwide Indonesian Scope:** Research architecture and coverage plans encompass the entire Indonesian archipelago across seven regional divisions, rejecting any narrow Bali-only limitation.

---

## Deliverable 1: Candidate Fixture Records & Source Registry (Synthetic)

### 1.1 Synthetic Geographic & Attraction Records
*Notice: The following entities are synthetic fixtures (`approved_test_only` and candidate records) created for deterministic test validation.*

```yaml
# Destination Fixture Record
destination_id: TEST-DEST
name: "Fictional Test Destination"
country: "Indonesia"
administrative_region: "Synthetic Test Province"
geographic_coordinates:
  latitude: null  # Schematic test fixture; real coordinates omitted
  longitude: null
status: synthetic_test_fixture
notes: "Schematic entity for dry-run verification. Do not release to production."

# Tourism Areas
areas:
  - area_id: TEST-EAST
    destination_id: TEST-DEST
    name: "Test East Tourism Area"
    status: synthetic_test_fixture
  - area_id: TEST-WEST
    destination_id: TEST-DEST
    name: "Test West Tourism Area"
    status: synthetic_test_fixture

# Attraction Records
attractions:
  - attraction_id: TEST-A
    destination_id: TEST-DEST
    area_id: TEST-EAST
    name: "Synthetic Attraction A"
    category: "cultural_monument"
    typical_visit_duration_min: 60
    operating_hours: "08:00 - 17:00"
    status: synthetic_test_fixture
    source_reference: "fixture://TEST-DEST/attractions/A"

  - attraction_id: TEST-B
    destination_id: TEST-DEST
    area_id: TEST-EAST
    name: "Synthetic Attraction B"
    category: "botanical_park"
    typical_visit_duration_min: 90
    operating_hours: "09:00 - 18:00"
    status: synthetic_test_fixture
    source_reference: "fixture://TEST-DEST/attractions/B"

  - attraction_id: TEST-C
    destination_id: TEST-DEST
    area_id: TEST-WEST
    name: "Synthetic Attraction C"
    category: "historical_site"
    typical_visit_duration_min: 75
    operating_hours: "08:30 - 16:30"
    status: synthetic_test_fixture
    notes: "Rejected if added to Day 1 alongside A and B due to maximum 2 attractions/day constraint."
    source_reference: "fixture://TEST-DEST/attractions/C"
```

### 1.2 Synthetic Route & Transfer Records (Deterministic Fixture)
```yaml
routes:
  - route_id: TEST-R-START-A
    status: synthetic_test_fixture
    origin: "Start Location (Hotel)"
    destination: "TEST-A"
    mode: "private_road_vehicle"
    estimated_travel_time_min: 30
    traffic_buffer_applied_min: 0
    basis: "synthetic_fixture"
    confidence: "test_deterministic"

  - route_id: TEST-R-A-B
    status: synthetic_test_fixture
    origin: "TEST-A"
    destination: "TEST-B"
    mode: "private_road_vehicle"
    estimated_travel_time_min: 45
    traffic_buffer_applied_min: 0
    basis: "synthetic_fixture"
    confidence: "test_deterministic"
    missing_route_variant_behavior: "When excluded in negative test cases, total route duration must evaluate to INCOMPLETE, never 0 or silently omitted."

  - route_id: TEST-R-B-END
    status: synthetic_test_fixture
    origin: "TEST-B"
    destination: "End Location (Hotel)"
    mode: "private_road_vehicle"
    estimated_travel_time_min: 35
    traffic_buffer_applied_min: 0
    basis: "synthetic_fixture"
    confidence: "test_deterministic"

summary_metrics_standard:
  total_known_travel_time_min: 110  # 30 + 45 + 35
  total_known_visit_time_min: 150   # 60 + 90
  total_elapsed_time_min: 260
```

### 1.3 Price Candidate Records & Version Isolation
Demonstration of strict segregation between approved test prices and unapproved candidate rates:

| Record ID | Item Ref | Observed Price | Currency | Pricing Basis | Inclusions / Conditions | Prior Version ID | Approval Status | Eligible for Customer Calculation? |
|---|---|---:|---|---|---|---|---|:---:|
| `TEST-P1-v1` | TEST-A admission | 50,000 | IDR | per adult | General entry admission | None | `approved_test_only` (Gate: TEST-GATE) | **YES (Test Only)** |
| `TEST-P1-v2` | TEST-A admission | 60,000 | IDR | per adult | Standard adult ticket rate increase | `TEST-P1-v1` | `candidate; not approved` | **NO (STRICTLY BLOCKED)** |
| `TEST-P2-v1` | TEST-B admission | 0 | IDR | per adult | Synthetic public free access | None | `approved_test_only` (Gate: TEST-GATE) | **YES (Test Only)** |
| `TEST-P3-v1` | Transport Vehicle | 300,000 | IDR | per group | Full-day private vehicle hire | None | `approved_test_only` (Gate: TEST-GATE) | **YES (Test Only)** |

#### Price Isolation Calculation Proof
- **Standard Scenario (2 Paying Adults):**
  $$\text{Calculation} = (2 \times \text{TEST-P1-v1 [50,000]}) + (2 \times \text{TEST-P2-v1 [0]}) + (1 \times \text{TEST-P3-v1 [300,000]}) = \mathbf{400,000\text{ IDR}}$$
- **Governance Rule Enforcement:**
  - `TEST-P1-v2` (60,000 IDR) is flagged as a candidate rate under research review.
  - It is **excluded** from the automated pricing pipeline.
  - If `TEST-P1-v1` were revoked or marked stale without an approved replacement, the total would be flagged **incomplete** (subtotal 300,000 IDR + unknown), and would **never** silently substitute `TEST-P1-v2` or zero.

### 1.4 Synthetic Source Register
```yaml
sources:
  - source_id: SRC-FIX-001
    status: synthetic_test_fixture
    name: "Synthetic Tourism Board Portal"
    url: "fixture://TEST-DEST/official-portal"
    type: "synthetic_authority"
    observed_date: "2026-12-11"
    associated_records: ["TEST-DEST", "TEST-A", "TEST-B", "TEST-C"]
    access_method: "test_fixture_injection"
    rights_and_terms: "synthetic_open"
    limitations: "Invented data for dry-run only. Not an actual website."

  - source_id: SRC-FIX-002
    status: synthetic_test_fixture
    name: "Synthetic OTA Ticket Service"
    url: "fixture://ota-simulator/tickets/TEST-A"
    type: "synthetic_ota"
    observed_date: "2026-12-11"
    associated_records: ["TEST-P1-v2"]
    access_method: "test_fixture_injection"
    rights_and_terms: "synthetic_candidate_data"
    limitations: "Simulated candidate price increase. Unverified by A06 and unapproved by Founder."
```

---

## Deliverable 2: Nationwide Indonesian Destination Coverage Taxonomy & Gap Report Template

### 2.1 Nationwide Geographic Hierarchy
ULTIMA structures all Indonesian tourism inventory using a strict 6-tier administrative and geographic taxonomy:

```text
Level 1: Country (Indonesia)
  └── Level 2: Macro Region (Sumatra, Java, Bali-Nusa Tenggara, Kalimantan, Sulawesi, Maluku, Papua)
        └── Level 3: Province (e.g., North Sumatra, East Java, Bali, West Nusa Tenggara, etc.)
              └── Level 4: Destination / Regency / City (e.g., Toba Regency, Banyuwangi, Badung, Manggarai Barat)
                    └── Level 5: Practical Tourism Area (e.g., Samosir Island, Ijen Highland, South Kuta, Labuan Bajo)
                          └── Level 6: Attraction / Activity / Service (Stable Record ID: IDN-ATT-XXXXXX)
```

### 2.2 Nationwide Destination Gap Report Template
*Used by A02 to record coverage audits, missing connectivity legs, and candidate data freshness across all provinces.*

```markdown
# ULTIMA Destination & Connectivity Gap Report
**Report ID:** GAP-IDN-[YEAR]-[BATCH_NUM]
**Scope:** Nationwide Indonesia Audit
**Auditor:** A02 Research & Data Intelligence
**Context Version:** 1.2

### 1. Regional Inventory Status Summary
| Macro Region | Total Provinces | Targeted Destinations | Verified Tourism Areas | Active Attraction Records | Inter-Island / Transit Hubs Identified | Data Confidence |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Sumatra | 10 | 0 | 0 | 0 | 0 | Pending Batch |
| Java | 6 | 0 | 0 | 0 | 0 | Pending Batch |
| Bali & Nusa Tenggara | 3 | 0 | 0 | 0 | 0 | Pending Batch |
| Kalimantan | 5 | 0 | 0 | 0 | 0 | Pending Batch |
| Sulawesi | 6 | 0 | 0 | 0 | 0 | Pending Batch |
| Maluku | 2 | 0 | 0 | 0 | 0 | Pending Batch |
| Papua | 6 | 0 | 0 | 0 | 0 | Pending Batch |
| **National Total** | **38** | **0** | **0** | **0** | **0** | **Baseline 0** |

> **Coverage-count limitation:** The 38-province figure is a planning baseline used to structure this template; it was not independently verified during this dry run. Confirm the current administrative list against official sources before using this number as a live coverage denominator or reporting national completeness.

### 2. Identified Coverage & Connectivity Gaps
- **Geographic Coverage Gaps:**
  - [Region / Province / Destination Name]: Missing attraction inventory / Tourism area unmapped.
- **Inter-Island Transfer Gaps:**
  - [Water / Air Crossing]: Missing ferry or flight connection model; straight-line distance cannot be substituted.
- **Operating Hours & Seasonality Gaps:**
  - Attractions with unverified operational status, rainy season closures, or conservation quota restrictions.
- **Pricing Candidate Discrepancies:**
  - Candidate entries lacking domestic vs. international visitor price breakdown or missing fee inclusions.

### 3. Recommended Remediation Batch
- Next target batch priority, required public source verification, and estimated candidate records.
```

---

## Deliverable 3: Practical Research Plan for All Indonesian Regions (Beyond-Bali Focus)

### 3.1 Planning Assumptions to Validate (Not Findings from This Dry Run)
The following are research hypotheses and operational considerations, not verified findings from this dry run. No live source checks were performed for this section. Validate each destination, route and tariff against current official or otherwise reliable evidence before using it in a customer-facing itinerary.

1. **Multi-Modal Transit:** Investigate where rail, domestic flights, ASDP passenger/vehicle ferries, Pelni vessels, speedboats or charter boats are actually available. Java rail corridors and sea/air connections across island regions may be relevant, but route availability, schedules, journey times and vehicle carriage must be verified for each proposed leg. Never substitute straight-line distance for a missing travel-time estimate.
2. **Visitor-Tier & Conservation Pricing:** Some attractions or protected areas may have different WNI/WNA tariffs, guide or environmental fees, booking quotas, or seasonal restrictions. Do not assume that any named park applies all of these conditions; verify the current tariff, visitor categories, mandatory inclusions and quota rules from the responsible authority.
3. **Data Availability by Destination:** Public OTA coverage and official data availability may vary by destination. Treat this as a research question, compare official local sources with authorized operator and OTA listings, and record gaps rather than assuming that secondary destinations lack coverage.

### 3.2 Phased Research Batches Spanning All 7 Macro Regions

```text
Phase 1: High-Volume Gateway & High-Demand Hubs (Validation Priority)
  ├── Batch 1A: Java Gateway Corridors (Greater Jakarta, DI Yogyakarta, Greater Bandung, East Java / Bromo-Ijen)
  └── Batch 1B: Bali & Nusa Tenggara Core (Badung/Gianyar Bali, Lombok West/Central, Labuan Bajo / Komodo)

Phase 2: Cultural, Wildlife & Island Hubs
  ├── Batch 2A: Sumatra Hubs (North Sumatra / Lake Toba, West Sumatra / Padang-Bukittinggi, Belitung)
  └── Batch 2B: South & North Sulawesi (Tana Toraja, Makassar corridor, Manado / Bunaken Marine Park)

Phase 3: Nature, Ecotourism & Frontier Archipelagos
  ├── Batch 3A: Kalimantan Ecotourism (Central Kalimantan / Tanjung Puting, East Kalimantan / Derawan Islands)
  ├── Batch 3B: Maluku & Spice Islands (Ambon, Banda Neira / Central Maluku)
  └── Batch 3C: Papua Archipelagos & Highlands (Raja Ampat / Sorong, Jayapura, Baliem Valley / Wamena)
```

### 3.3 Public Source Categories & $0 Extraction Strategy
*Strictly complying with $0 budget, public terms of service, and no private outreach. These are proposed source categories only; none of the listed sources was checked during this dry run.*

1. **Official Government & Tourism Authorities:**
   - *Entities:* Kemenparekraf (indonesia.travel), Provincial/Regency Dinas Pariwisata (e.g., dispar.jogjaprov.go.id, disparbud.jabarprov.go.id).
   - *Data Extracted:* Official tourism area definitions, recognized attractions, cultural calendar, safety advisories.
2. **National Park Authorities (Balai Taman Nasional):**
   - *Entities:* Balai Besar TN Bromo Tengger Semeru, Balai TN Komodo, Balai TN Tanjung Puting, Balai Besar TN Teluk Cenderawasih.
   - *Data Extracted:* Official entry tariffs (Peraturan Pemerintah tariffs for WNI/WNA), trekking permit fees, quota links, conservation closures.
3. **Official Transportation Operators:**
   - *Entities:* PT KAI (kereta-api.co.id - rail transit times), ASDP Indonesia Ferry (ferizy.com - roll-on/roll-off ferry schedules/rates), Pelni (pelni.co.id), official regional speedboat associations.
   - *Data Extracted:* Inter-island port-to-port crossing durations, vehicle roll-on capability, transfer frequency constraints.
4. **Authorized Public OTA & Attraction Operator Listings:**
   - *Entities:* Publicly visible pages on Traveloka, Tiket.com, Klook, and verified direct attraction operational channels (official websites/verified social pages).
   - *Data Extracted:* Published consumer price baselines, operating hours, activity package inclusions vs. standalone admission.

### 3.4 Future Record Fields (Provenance, Freshness, & Transit Modeling)
Every collected research record must capture:
- `record_id`: Stable alphanumeric identifier (e.g., `IDN-PRC-SUM-0012`).
- `entity_type`: `attraction_admission`, `transport_leg`, `guided_package`, `activity`.
- `geographic_hierarchy`: Macro Region > Province > Destination > Area.
- `source_url`: Verifiable public URL.
- `source_organization`: Publisher / entity name.
- `published_date`: Date the source says the price or condition was published, when available.
- `observed_date`: Date the researcher first observed the information.
- `last_verified_at`: Timestamp of the most recent successful re-check.
- `valid_from` / `valid_until`: Stated validity window, when the source provides one; otherwise record as unknown.
- `freshness_status`: `current`, `approaching_expiry`, `stale`, or `unknown`, assigned under a separately approved freshness policy.
- `published_rate`: Stated amount and currency (IDR standard).
- `visitor_category`: `WNI_adult`, `WNI_child`, `WNA_adult`, `WNA_child`.
- `inclusions_and_taxes`: Explicit itemization (e.g., "Includes lifejacket and insurance; excludes port fee 10,000 IDR").
- `duplicate_status`: `unique`, `possible_duplicate`, or `confirmed_duplicate`.
- `duplicate_of`: Canonical record ID when a duplicate relationship is confirmed; otherwise null.
- `transit_mode_compatibility`: `road_car`, `road_motorbike`, `intercity_rail`, `asdp_ferry`, `speedboat`, `charter_boat`, `domestic_air`.
- `schedule_dependency`: `fixed_timetable`, `on_demand`, `tide_dependent`, `seasonal`.
- `comparability_notes`: Discrepancy analysis against OTA promotional bundles vs. gate tickets.

No freshness time thresholds, automatic expiry behavior or duplicate-resolution policy are approved by this schema. Those operational rules require a separate A01 review before enforcement.

---

## Deliverable 4: Price Candidate & Approval Handover Checklist for A06 & A01

This checklist governs the transition of price findings from A02 candidate research to A06 verification and A01 founder approval submission.

```markdown
### ULTIMA Price Candidate Handover & Governance Checklist

#### Section A: A02 Research & Provenance Audit (Self-Check before Handover)
- [ ] 1. Stable Record ID: Unique alphanumeric ID assigned; never overwrites past records.
- [ ] 2. Scope & Category: Service type clearly categorized (entrance, local transport, activity).
- [ ] 3. Currency & Amount: Quoted in IDR with original currency noted if converted.
- [ ] 4. Basis Itemization: Per-person vs. per-group basis explicitly stated; adult/child and domestic (WNI)/international (WNA) tiers preserved.
- [ ] 5. Total Price Integrity: Headline price reconciled against mandatory taxes, environmental levies, and service charges.
- [ ] 6. Package Disentanglement: Packaged tour/lunch bundle separated from raw admission/ticket fees.
- [ ] 7. Source Verifiability: Publicly accessible URL, publisher, publication date (when available), and observation timestamp attached.
- [ ] 8. Freshness & Validity: `last_verified_at`, `valid_from`, `valid_until`, and `freshness_status` recorded; unknown dates remain unknown. No unapproved expiry threshold is inferred.
- [ ] 9. Duplicate Control: `duplicate_status` recorded; possible or confirmed duplicates are linked to a canonical record and not double-counted.
- [ ] 10. Zero Financial Risk: No paid tool, subscription, or private unauthorized contact used to obtain price.
- [ ] 11. Candidate Isolation: Record marked `status: candidate_unapproved`. Flagged as strictly blocked from customer-facing calculations.

#### Section B: A06 Independent QA Verification Checklist (Gate 1)
- [ ] 1. Evidence Verification: Independent retrieval and corroboration of candidate source URL/evidence.
- [ ] 2. Calculation Verification: Mathematical verification of per-person/group tier extensions.
- [ ] 3. Discrepancy Check: Candidate compared against existing approved baseline records; diff recorded.
- [ ] 4. Freshness & Validity: Expiration or promotional discount conditions evaluated.
- [ ] 5. Independent QA Disposition: A06 certifies `PASS` (verified candidate) or `FAIL` (unsubstantiated/inaccurate).
- [ ] 6. Duplicate & Freshness Review: A06 checks duplicate links, source publication/validity dates and last-verification timestamps; unknown or stale records remain flagged.

#### Section C: A01 Executive Review & Founder Escalation (Gate 2)
- [ ] 1. Strategic Alignment: Verification that pricing fits popularity-first positioning and transparent traveler guidance.
- [ ] 2. Approval Packet Generation: Formal price change packet submitted to Founder with version comparison.
- [ ] 3. Founder Decision Logged: Explicit Founder APPROVAL or REJECTION recorded with date and version hash.
- [ ] 4. Publication Release: If approved, version promotes to `approved_production` and enters A04 calculation engine. If rejected/pending, candidate remains sequestered in research logs.
```

---

## Deliverable 5: Structured Handover (Schema Conforming to AGENTS.md)

```yaml
task_id: "ULT-TEST-002"
agent_id: "A02"
context_version: "1.2"
skills_used:
  - "A02-S01"
  - "A02-S02"
  - "A02-S03"
  - "A02-S04"
  - "A02-S05"
  - "A02-S06"
mode: "dry_run"
status: "completed_for_scope"
objective: "Demonstrate candidate destination/pricing data structuring, version segregation, and nationwide Indonesian research planning beyond Bali under dry-run constraints."
deliverables:
  - "research/test_run_01/A02_candidate_data_and_national_research_plan.md"
evidence_and_sources:
  - "F:/ULTIMA/MASTER_CONTEXT.md (v1.2)"
  - "F:/ULTIMA/AGENTS.md (v0.1)"
  - "F:/ULTIMA/agents/A02_RESEARCH.md"
  - "F:/ULTIMA/TEST_RUN.md"
  - "F:/ULTIMA/TEST_FIXTURE.md"
  - "F:/ULTIMA/tasks/ULT-TEST-002_A02.md"
acceptance_checks:
  - check: "Every synthetic record is explicitly labeled test-only"
    status: "pass"
    evidence: "Section 1 explicitly labels all TEST-* and fixture:// records as synthetic dry-run data."
  - check: "P1-v2 remains candidate and excluded from approved calculations"
    status: "pass"
    evidence: "Section 1.3 mathematically isolates TEST-P1-v2 (60,000 IDR) as candidate; calculation uses TEST-P1-v1 (50,000 IDR) = 400,000 IDR."
  - check: "No real source check, real price, or national coverage claim is fabricated"
    status: "pass"
    evidence: "All real coverage metrics set to 0/pending; public sources identified as proposed future targets only."
  - check: "The plan covers all major Indonesian regions, not Bali alone"
    status: "pass"
    evidence: "Section 2 & 3 explicitly encompass Sumatra, Java, Bali-Nusa Tenggara, Kalimantan, Sulawesi, Maluku, and Papua with inter-island transit strategies."
  - check: "Unknown, stale, conflicting and missing data remain explicit"
    status: "pass"
    evidence: "Missing route behavior documented as duration incomplete, missing coordinates marked null, unverified prices marked candidate."
  - check: "No expense, outreach, payment, deployment or unauthorized write is performed"
    status: "pass"
    evidence: "Local dry-run file generated in authorized research directory; $0 incurred; no external network outreach performed."
assumptions_and_limitations:
  - "Synthetic fixtures simulate architectural logic but contain no real-world travel times or geo-coordinates."
  - "Regional transport, visitor-tier pricing, conservation restrictions and data-availability statements are research hypotheses; no live source was checked in this dry run."
  - "The 38-province figure is an unverified planning baseline and must be checked against current official administrative sources before live coverage reporting."
  - "Nationwide research plan is a structured proposal awaiting A01 prioritization and founder authorization before live execution."
  - "No payment providers, scraping tools, or external services were activated."
blockers: []
founder_decisions_needed:
  - "Review and approve the proposed 7-region phased research rollout order before live research begins."
  - "Review any new operational details in the candidate-pricing checklist before live collection; the baseline A02 -> A06 -> A01 -> Founder approval gate is already established."
independent_qa: "pending"
founder_approval: "pending"
sync_status: "verified"
release_status: "not_released"
additional_cash_authorized: 0
additional_cash_incurred: 0
next_owner: "A01"
next_action: "A01 accepted this deliverable for dry-run scope. Next: hand over the synthetic fixture to A04 for ULT-TEST-004 and the research plan to A07 for ULT-TEST-007. No live research is authorized."
```


## A01 Review Revision — 2026-12-11

A01 applied this documentation revision after the initial review:
- Explicitly labeled the synthetic tourism-area, attraction, route and source records.
- Marked the 38-province figure as an unverified planning baseline.
- Reframed multi-modal transport, visitor-tier pricing and destination data availability as hypotheses requiring source verification.
- Added duplicate detection, source publication/validity dates, last-verification timestamps and freshness-status fields to the proposed research schema and QA checklist.
- Clarified that the founder-approved pricing approval sequence is already established; only new operational details require further review.

This is a documentation-only revision. It does not contain live market research, real price collection, pricing approval, production data, payment activation or deployment. A01 accepted the revised deliverable for dry-run scope on 2026-12-11; A06 independent QA remains pending.
