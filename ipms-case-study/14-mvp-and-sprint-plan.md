# 14 - Prioritization, MVP Scope and Sprint Plan

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skills applied: backlog-prioritization (MoSCoW and MVP) and agile-sprints (concise level). **Sprint length, team size, capacity, start date and estimates are `TBD`**; the plan sequences work and does not predict dates. No effort estimates are invented.

---

## 1. Priority challenge
The source marks 16 of 17 functional requirements as Must (only FR-17 is Should). When almost everything is Must, priority gives no help in sequencing. The test used here: **Must = the first release cannot deliver a controlled need-to-stock journey without it.** The rest is sequenced into later releases, in line with the source's own build order.

## 2. Feature assessment and classification
| Feature (stories) | Problem solved | Essential to core journey? | Dependency | Risk if excluded | Workaround | Release |
|---|---|---|---|---|---|---|
| Sign-in, roles, master data (US-10, US-11) | No single reference data; no access control | Yes | None | Nothing else can be built or controlled | None | **REL-01 MVP** |
| Requisition and approval, in-app notifications (US-01, US-02, US-13) | Unstructured requests, slow approvals | Yes | US-10, US-11 | Procurement stays on email | None | **REL-01** |
| PO creation and approval (US-03, US-09) | Manual POs, duplicates | Yes | US-02 | Orders stay manual | None | **REL-01** |
| Goods receipt, GRN, stock view (US-04, US-12) | Receiving not linked to orders; no stock visibility | Yes | US-03 | Inventory not centralised (BO-01) | None | **REL-01** |
| Stock adjustment with approval and opening stock load (US-06, PA-04) | Unexplained changes; wrong starting balances | Yes, to load and correct balances under control | US-04 | Spreadsheets continue for corrections, undermining BO-05 | Manual spreadsheet adjustments (weak) | **REL-01 (moved earlier than the source order; Proposed)** |
| Audit trail view (US-14) | Poor traceability | Recording is in REL-01 (FR-16); viewing screen can follow | FR-16 | Auditors cannot review | Database export | REL-01 recording; viewer REL-02 |
| Transfers and stock in transit (US-05, US-15) | Redistribution is manual; double counting | No (journey works within one warehouse) | US-12 | Manual transfers by phone and spreadsheet | Manual process, recorded as adjustments (not recommended) | **REL-02** |
| Low-stock alerts (US-07) | Stockouts | No for the first release; needs trusted stock and reorder levels first | US-10, US-12 | Stockouts continue to be spotted manually | Manual review of the stock view | **REL-02** |
| Dashboards, movement report, export (US-08) | Manual reporting | No; the stock view covers basic needs | US-04, US-05, US-06 | Reports stay semi-manual | Stock view and exports | **REL-03** |
| Goods issue / outbound (PA-01) | Stock never decreases on sale | Yes in practice if sales are not integrated | Decision needed | Balances drift upward | **Needs Clarification** | Needs Clarification |
| Supplier returns (PA-03), approval delegation (PA-02) | Exceptions and absence | No | US-03, US-02 | Slower exceptions | Manual | Next release (Proposed) |

**MVP definition (REL-01):** a user can raise a requisition, have it approved, issue an approved PO, receive goods against it and see accurate stock by warehouse, with every change approved, attributed and logged. **REL-01 does not** move stock between warehouses, raise alerts or provide dashboards.
**Why PA-01 matters:** with outbound stock undefined, REL-01 stock can only go up. This must be resolved (or a manual process named) before go-live.
**What REL-01 must prove:** stock accuracy and approval speed improve on the baselines (KPI-01, KPI-02 in [12](12-kpis-and-measurement.md)).

## 3. Releases
| Release | Content |
|---|---|
| REL-01 (MVP) | US-10, US-11, US-01, US-02, US-13 (in-app), US-03, US-09, US-04, US-12, US-06, FR-16 recording |
| REL-02 | US-05, US-15, US-07, US-14 viewer |
| REL-03 | US-08 dashboards and reports, exports, reporting polish |

## 4. Sprint plan (concise)
Sprint length: **TBD**. Story points: **TBD**. Each sprint ends with a reviewable increment. Testing is part of every sprint; UAT cycles follow each release.

### Sprint 1 - Foundation
**Sprint Goal:** Users can sign in and administrators can maintain reference data.
**Selected Backlog Items:** US-11, US-10
**Work Breakdown (key tasks):** TASK-01 define role and permission model (FR-21); TASK-02 sign-in and role-based access; TASK-03 master data for products, suppliers, warehouses, reorder levels (FR-20); TASK-04 audit log service (FR-16).
**Dependencies and Risks:** Role list and approval limits (OQ-01, STK-10, STK-11); master data cleansing (D-01).
**Expected Deliverables:** Working sign-in, master data screens, audit logging active.
**Sprint Acceptance Conditions:** US-11 and US-10 acceptance criteria pass; every master data change is logged.
**Carryover Items:** TBD.

### Sprint 2 - Requisition and approval
**Sprint Goal:** A requisition can be created, approved or rejected with history.
**Selected Backlog Items:** US-01, US-02, US-13 (in-app)
**Key tasks:** TASK-05 requisition form and validation; TASK-06 routing and decision with comments; TASK-07 in-app notifications.
**Dependencies and Risks:** Approver mapping per department (RR-02); approval limits (R-04).
**Expected Deliverables:** End-to-end requisition flow.
**Sprint Acceptance Conditions:** UAT-01 to UAT-04, UAT-13, UAT-22 scenarios pass in the test environment.
**Carryover Items:** TBD.

### Sprint 3 - Purchase orders
**Sprint Goal:** Approved requisitions become controlled purchase orders.
**Selected Backlog Items:** US-03, US-09
**Key tasks:** TASK-08 PO creation, duplicate check and amendment control (FR-04, 05, 19); TASK-09 PO approval workflow (FR-18).
**Dependencies and Risks:** PO approval threshold (OQ-01).
**Expected Deliverables:** PO with supplier, price and delivery details.
**Sprint Acceptance Conditions:** UAT-05, UAT-14, UAT-20, UAT-21 pass.
**Carryover Items:** TBD.

### Sprint 4 - Goods receipt and stock
**Sprint Goal:** Goods are received against POs and accurate stock is visible.
**Selected Backlog Items:** US-04, US-12
**Key tasks:** TASK-10 receipt, GRN and discrepancy flags (FR-06, 07, 23); TASK-11 inventory ledger and balances (FR-08); TASK-12 stock view with on-hand, reserved, available.
**Dependencies and Risks:** Over-receipt tolerance and damaged-goods closure rule (OQ-03, OQ-04); reserved-stock definition (OQ-02).
**Expected Deliverables:** Receipt flow and stock view.
**Sprint Acceptance Conditions:** UAT-06, UAT-07, UAT-15, UAT-16, UAT-18, UAT-32 pass (stock 50 + 90 = 140).
**Carryover Items:** TBD.

### Sprint 5 - Adjustments and opening stock (completes REL-01)
**Sprint Goal:** Balances can be loaded and corrected under approval; REL-01 ready for UAT.
**Selected Backlog Items:** US-06 (audit recording completed)
**Key tasks:** TASK-13 adjustment request and approval (FR-11, 12); TASK-14 opening stock load and reconciliation (PA-04); TASK-15 REL-01 UAT cycle and defect fixing.
**Dependencies and Risks:** Physical count and cleansed data (R-01); outbound process decision (I-03).
**Expected Deliverables:** REL-01 increment with sign-off decision.
**Sprint Acceptance Conditions:** UAT-09, UAT-17, UAT-27 pass; no open Critical or High defects; opening balances reconcile to the physical count.
**Carryover Items:** TBD.

### Sprint 6 - Transfers (REL-02)
**Sprint Goal:** Stock moves between warehouses with approval and an in-transit state.
**Selected Backlog Items:** US-05, US-15
**Key tasks:** TASK-16 transfer request, approval, dispatch (FR-09, 10, 22); TASK-17 receipt confirmation and discrepancy; TASK-18 reservation (FR-24, Proposed).
**Dependencies and Risks:** Transfer initiator (OQ-05); reservation rule (OQ-02).
**Expected Deliverables:** Transfer flow.
**Sprint Acceptance Conditions:** UAT-08, UAT-19, UAT-23, UAT-26 pass.
**Carryover Items:** TBD.

### Sprint 7 - Alerts and audit viewer (REL-02)
**Sprint Goal:** Low stock is detected and replenishment can start from the alert.
**Selected Backlog Items:** US-07, US-14
**Key tasks:** TASK-19 alert engine at reorder level and duplicate control (FR-13); TASK-20 alert-to-requisition prefill; TASK-21 audit viewer.
**Dependencies and Risks:** Alert recipients and reset rule (OQ-06, PA-05).
**Expected Deliverables:** Alerts and audit view.
**Sprint Acceptance Conditions:** UAT-10, UAT-12, UAT-24, UAT-25 pass.
**Carryover Items:** TBD.

### Sprint 8 - Reporting and go-live readiness (REL-03)
**Sprint Goal:** Management dashboards and reports available; release ready for go-live.
**Selected Backlog Items:** US-08
**Key tasks:** TASK-22 dashboards and movement report (FR-15); TASK-23 exports and permissions; TASK-24 regression, UAT, training and go-live checklist.
**Dependencies and Risks:** KPI and report definitions (12); user availability for UAT (D-05).
**Expected Deliverables:** Dashboards, reports, UAT sign-off.
**Sprint Acceptance Conditions:** UAT-11, UAT-28, UAT-31 pass; sign-off recorded.
**Carryover Items:** TBD.

## 5. Dependency map (summary)
US-11 and US-10 → all stories; US-01 → US-02 → US-03 → US-09 → US-04 → US-12; US-04 → US-06; US-12 → US-05 → US-15; US-10 and US-12 → US-07; US-04, US-05, US-06 → US-08.

## 6. Carryover rule
Unfinished stories return to the backlog and are re-ranked in sprint planning. A story is never counted as done unless its acceptance criteria pass.

## 7. Roadmap summary
| Sprint | Deliverable |
|---|---|
| 1 | Sign-in, roles, master data, audit logging |
| 2 | Requisition and approval |
| 3 | Purchase orders |
| 4 | Goods receipt and stock view |
| 5 | Adjustments, opening stock, REL-01 UAT |
| 6 | Transfers |
| 7 | Alerts, audit viewer |
| 8 | Dashboards, reports, go-live readiness |
**Unresolved items:** sprint length, team capacity, start date, estimates; outbound stock (PA-01); approval limits; reserved stock; roles for Warehouse Manager and Receiving Supervisor.

## 8. Mapping to the source phases
The source's six phases (Discovery, Requirements, Solution Design, Development, Testing, Deployment) and its build order are kept. The only change is moving stock adjustments earlier, so opening balances can be loaded and corrected under control (Proposed).
