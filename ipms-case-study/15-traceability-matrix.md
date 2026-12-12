# 15 - Requirements Traceability Matrix and Gap Analysis

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skill applied: requirements-review (RTM mode). Status is **TBD** for every row because nothing has been built. Links are only shown where the documents support them.

---

## 1. Objective to requirement to story to test
| Requirement ID | Requirement | Business objective | Source / stakeholder | User story | Test case | Status | Gap |
|---|---|---|---|---|---|---|---|
| BR-01 | Master data and role-based access | BO-01, BO-05 | System Administrator, Operations Manager | US-10, US-11 | UAT-03, UAT-30 | TBD | No source FR in the draft (added FR-20, FR-21) |
| BR-02 | Purchase requisition and approval | BO-02 | Dept Manager, Warehouse Officer | US-01, US-02, US-13 | UAT-01 to 04, 13, 22, 29 | TBD | Approval limits TBD |
| BR-03 | Purchase order management | BO-02, BO-05 | Procurement Officer and Manager | US-03, US-09 | UAT-05, 14, 20, 21 | TBD | No dedicated PO approval test (US-09) |
| BR-04 | Goods receiving and inventory update | BO-03 | Warehouse Officer, Receiving Supervisor | US-04 | UAT-06, 07, 15, 16, 32 | TBD | Closure rule and tolerance TBD |
| BR-05 | Inter-warehouse transfers | BO-03 | Warehouse Officers, Operations Manager | US-05, US-15 | UAT-08, 19, 23, 26 | TBD | Initiator TBD |
| BR-06 | Stock adjustments with approval | BO-03, BO-05 | Warehouse Officer, Warehouse Manager | US-06 | UAT-09, 17, 27 | TBD | Approver role Needs Confirmation |
| BR-07 | Stock visibility | BO-01 | All users | US-12 | UAT-11, 18 | TBD | Reserved stock source open |
| BR-08 | Low-stock alerts | BO-04 | Procurement Officer | US-07 | UAT-10, 24, 25 | TBD | Recipients and reset rule TBD |
| BR-09 | Reporting and dashboards | BO-06 | Operations Manager, Senior Management | US-08 | UAT-11, 28, 31 | TBD | KPI definitions TBD |
| BR-10 | Audit trail and notifications | BO-05 | Finance, audit, all users | US-13, US-14 | UAT-12, 29 | TBD | Retention TBD |

## 2. Functional requirement level
| FR | BR | Story | UAT | Gap |
|---|---|---|---|---|
| FR-01 | BR-02 | US-01 | UAT-01, 02 | none |
| FR-02 | BR-02 | US-01, US-02 | UAT-03, 13 | limits TBD |
| FR-03 | BR-02 | US-02 | UAT-04, 22 | none |
| FR-04 | BR-03 | US-03 | UAT-05, 14, 20 | none |
| FR-05 | BR-03 | US-03 | none dedicated | **no test** for mandatory PO content |
| FR-06 | BR-04 | US-04 | UAT-06, 15, 32 | none |
| FR-07 | BR-04 | US-04 | UAT-06, 16 | tolerance TBD |
| FR-08 | BR-04 | US-04 | UAT-06, 07, 17 | none |
| FR-09 | BR-05 | US-05 | UAT-08, 23, 26 | initiator TBD |
| FR-10 | BR-05 | US-05, US-15 | UAT-19, 23 | none |
| FR-11 | BR-06 | US-06 | UAT-27 | attachment limits TBD |
| FR-12 | BR-06 | US-06 | UAT-09, 27 | approver role |
| FR-13 | BR-08 | US-07 | UAT-10, 24, 25 | recipients TBD |
| FR-14 | BR-07 | US-12 | UAT-18, 11 | none |
| FR-15 | BR-09 | US-08 | UAT-11, 28, 31 | none |
| FR-16 | BR-10 | US-14 | UAT-12 | none |
| FR-17 | BR-10 | US-13 | UAT-29 | channels TBD |
| FR-18 | BR-03 | US-09 | none dedicated | **no test** for PO approve and reject |
| FR-19 | BR-03 | US-03 | UAT-20, 21 | criteria TBD |
| FR-20 | BR-01 | US-10 | UAT-30 | none |
| FR-21 | BR-01 | US-11 | UAT-03, 30 | method TBD |
| FR-22 | BR-05 | US-05, US-15 | UAT-19, 23 | none |
| FR-23 | BR-04 | US-04 | UAT-06, 32 | closure rule TBD |
| FR-24 | BR-05, BR-07 | US-05 | UAT-26 | Proposed only |

## 3. Gap analysis
**Requirements with no business objective:** none. Every BR traces to BO-01 to BO-06.
**Objectives with no supporting requirement:** none. BO-01 (BR-01, BR-07), BO-02 (BR-02, BR-03), BO-03 (BR-04 to BR-06), BO-04 (BR-08), BO-05 (BR-01, 03, 06, 10), BO-06 (BR-09).
**Requirements with no user story:** none after the additions. In the source draft FR-14, FR-16 and FR-17 had none (RR-13).
**Requirements with no test coverage:** FR-05 (mandatory PO content) and FR-18 (PO approval); NFR-02, 03, 06, 07, 08 (belong to technical testing).
**Duplicate or overlapping requirements:** BRL-02 and BRL-20 overlap on purpose (BRL-20 extends it to POs, transfers, adjustments); FR-06 and FR-23 touch the same receipt but have different outcomes (record vs GRN and status).
**Missing traceability information:** BR-01 has no source FR in the draft; PA-01 to PA-05 have no requirement, story or test because they are **Proposed Additions**; UAT-26 traces only to Proposed rule BRL-21.
**Forward gaps (objective to test):** BO-04 relies on alert tests that cover the rule but not the stockout rate; this is a measurement, not a test (see KPI-04).
**Backward gaps (test to objective):** UAT-31 depends on an undefined outbound process (PA-01); a signal of possible scope growth if PA-01 is accepted.

## 4. Next actions
1. Add a PO approval scenario and a PO content scenario to UAT once the threshold and mandatory fields are confirmed.
2. Resolve OQ-01, OQ-02 and PA-01 before design freeze.
3. Confirm Proposed items (BRL-19 to BRL-22, FR-24, PA-01 to PA-05) or drop them.
4. Handle any scope growth through a change request.
