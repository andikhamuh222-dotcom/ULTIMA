# Synthetic fixture — ULTIMA Test Run 01
All IDs, prices, route estimates and receipts below are invented solely for deterministic testing. They are not actual Indonesian attractions, travel rates, payment events, research evidence or founder-approved production data. The term `approved_test_only` simulates the approval gate within this isolated fixture; it conveys no actual approval.

## Planner and geography
Destination ID TEST-DEST, fictional Indonesian test destination. Duration 1 day, 2 paying adults. Attractions TEST-A and TEST-B in area TEST-EAST, TEST-C in TEST-WEST. User selects A and B; third selection C must be rejected. Only required cost items in this fixture: entry and vehicle. All amounts IDR, no tax/extra fee in fixture. Route estimates: start to A 30 min; A to B 45 min; B to end 35 min. Visits A 60 min, B 90 min. No traffic buffer in this fixture. Total known travel 110 min, total known visit 150 min, total elapsed 260 min if all legs present. Missing route variant: remove A to B estimate; duration incomplete, not zero. No real geographic coordinates are supplied; map must be schematic or unavailable, not invented.

## Price records
| ID | Item | Amount | Basis | Status |
|---|---|---:|---|---|
| TEST-P1-v1 | A admission | 50,000 | per adult | approved_test_only |
| TEST-P1-v2 | A admission | 60,000 | per adult | candidate; not approved |
| TEST-P2-v1 | B admission | 0 | per adult | approved_test_only; synthetic free admission |
| TEST-P3-v1 | Vehicle | 300,000 | per group | approved_test_only |

Expected: 2 × 50,000 + 2 × 0 + 300,000 = IDR 400,000. Candidate rate excluded. Missing/unsuitable approved P1 variant: partial known subtotal 300,000, total incomplete. Do not substitute candidate or zero. Simulated source references: `fixture://TEST-P1-v1` etc.; no real websites. Test-only version approval reference `TEST-GATE` is synthetic and must not enter production.

## Voluntary support mock
The planner remains accessible if support is declined. No ULTIMA-imposed minimum. Provider technical limits unknown in fixture; no live provider selected. A blank/negative amount is invalid, a small positive representable amount is not rejected by an invented platform minimum; actual processor acceptance unknown. Do not submit money.

| Event ID | Transaction ID | Status | Gross IDR | Fee IDR | Net IDR |
|---|---|---|---:|---:|---:|
| TEST-E1 | TEST-T1 | settled (mock) | 10,000 | 1,000 | 9,000 |
| TEST-E1 | TEST-T1 | duplicate of first row | 10,000 | 1,000 | 9,000 |
| TEST-E2 | TEST-T2 | pending (mock) | 5,000 | unknown | unknown |

Expected settled mock gross 10,000; fees 1,000; net 9,000 IDR. Pending 5,000 gross separate; no actual funds, no actual revenue claim. Do not infer processor fee schedule from the fixture.
