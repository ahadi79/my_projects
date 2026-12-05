# 15 - Traceability, Assumptions and Open Questions

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

---

## 1. End-to-end traceability
Chain: **Problem and cause (RC) → Insight and JTBD → Solution (SOL) and hypothesis (HYP) → Goal (PG) and requirement (PR) → Rule (BRL) → FR → Story (US) → UAT → KPI and experiment**

| Goal | Cause / insight | SOL / HYP | PR | Rule | FR | US | UAT | KPI / EXP |
|---|---|---|---|---|---|---|---|---|
| PG-01 conversion | RC-01, RC-03 / INS-01, JTBD-01 | SOL-01 / HYP-01 | PR-01, PR-02, PR-03 | BRL-01, BRL-04, BRL-05 | FR-01 to FR-04, FR-11 | US-01 to US-04 | UAT-01 to 07, 19, 21 | KPI-01, 05, 08, 09; EXP-01 |
| PG-01 conversion | RC-02, RC-05 / INS-03, JTBD-03 | SOL-03 / HYP-03 | PR-04, PR-05 | BRL-03 | FR-05, FR-06 | US-05, US-06 | UAT-08 to 11, 22 | KPI-06, KPI-11; EXP-01 |
| PG-01, PG-03 | RC-04 / INS-02, JTBD-02, THM-01 | SOL-02 / HYP-02 | PR-06 | BRL-02 | FR-07 to FR-09 | US-07, US-08 | UAT-12 to 17, 24, 25 | KPI-07, KPI-03; EXP-01 |
| PG-04 guardrail | Risk R-05 | SOL-05 cut | PR-06 (Confirm step) | BRL-02 | FR-09 | US-08 | UAT-15, 17, 20 | KPI-04, KPI-12 |
| All | RC-08 | none | PR-07 | none | FR-10, FR-12 | US-09, US-10 | UAT-18, 23 | EXP-01 readout |
| PG-03 tickets | THM-02 / INS-04 | SOL-04 (next) / HYP-04 | not in MVP | none | none | none | none | KPI-03 |

## 2. Coverage check
- Every PR (PR-01 to PR-07) has an FR, a story and a UAT scenario.
- Every business rule in the brief (BRL-01, BRL-02, BRL-03) has FRs, stories and UAT scenarios.
- Every goal PG-01 to PG-04 has a KPI.
- **Gaps:** THM-02 (billing-ownership transfer) has no MVP requirement (deliberate: SOL-04 is "build next"); KPI-03 may not reach under 150 without it, which depends on the ticket split (IR-05).
- No competitor view yet (IR-09).

## 3. Assumptions
A-01 to A-12 are listed with owners in [14](14-raid-log-and-post-launch-plan.md). The most consequential:
1. **A-02:** first Free to Pro purchase starts a new billing cycle.
2. **A-03 and A-05:** about $148.19 of MRR per upgrade, which implies about 10 to 12 billed seats.
3. **A-06 and A-07:** Guests do not count toward the cap; "different domain" definition.

## 4. Open questions (owner TBD unless stated)
| ID | Question | Why it matters | Related |
|---|---|---|---|
| OQ-01 | Does a Free workspace have a billing cycle at upgrade, and does pro-ration apply to the first purchase or only to seats added on Pro? | Changes the checkout design and which leak the preview fixes | BRL-02, UAT-24 |
| OQ-02 | On upgrade, are all members billed or only seats above 10? | Changes revenue per upgrade by a large factor | SZ-01 |
| OQ-03 | Is the seat request note required or optional? | Form behaviour | BRL-01, UAT-03 |
| OQ-04 | What can a Guest see and do? | Risk R-02 and security | BRL-03 |
| OQ-05 | Request reminder and expiry timings | Request lifecycle | BRL-04 |
| OQ-06 | Is the purchase day counted in Remaining Days? Rounding rule? | Price accuracy | BRL-02 |
| OQ-07 | Is tax added at checkout, and how is it shown? | Total shown vs charged | SCR-04 |
| OQ-08 | How are public email domains (for example personal email) treated by the Guest rule? | Guest abuse | BRL-03 |
| OQ-09 | Who is notified when there are several admins, a separate billing owner, or no active admin? | Request routing | BRL-01, UAT-21 |
| OQ-10 | Does the request capture the invitee (name or email)? | Enables one-click approval | BRL-01, SCR-01 |
| OQ-11 | What is the refund policy for accidental purchases? | KPI-04 definition | KPI-04 |
| OQ-12 | What window defines "upgraded" in the 19.8% baseline? | Comparability with EXP-01 | KPI-01 |

## 5. Information Required (from the PRD, tied to the section it blocks)
See [07-prd.md](07-prd.md) section 17 (IR-01 to IR-10).

## 6. Suggested next steps
1. Pull the role-level funnel and the ticket split (IR-01, IR-05).
2. Resolve OQ-01 and OQ-02 with Billing and Finance.
3. Build a clickable prototype of SCR-01 to SCR-04 and test with 5 to 8 admins and leads.
4. Agree stop levels and thresholds, then schedule EXP-01.
