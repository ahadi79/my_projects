# 10 - UAT Scenarios

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skill applied: uat. UAT confirms **business acceptance** before go-live; it is not technical testing. **UAT-01 to UAT-12 are the source scenarios** (kept, with UAT-06 wording aligned to its detailed steps, see RR-19). UAT-13 to UAT-32 are added to cover business rules, boundaries and controls. Test data is described by characteristic; concrete numbers come from the source examples. Where an expected result cannot be derived, it is marked **Needs Clarification**.

---

## Entry and exit criteria
**Entry:** build deployed to the UAT environment; test data loaded (3 warehouses, sample products and suppliers, users for each role); scenarios reviewed by the business; testers available; known defects triaged.
**Exit:** all Critical and High scenarios executed; agreed pass rate (**TBD**); no open Critical or High defects; Needs Clarification items resolved or accepted; sign-off obtained.
**Defect severity:** Critical = blocks a core process or corrupts stock or approval control, no workaround; High = major function impaired; Medium = minor function or data issue; Low = cosmetic.
**Roles:** testers from Warehouse, Procurement, Operations and Finance; approvers **TBD**.

## Scenarios
| UAT ID | Business scenario | Preconditions | Test steps | Test data | Expected business result | Requirement reference | Priority |
|---|---|---|---|---|---|---|---|
| UAT-01 | Submit valid requisition | Warehouse Officer signed in with permission | Enter product, quantity, warehouse, required date, justification; submit | One valid product | Unique requisition ID; status Pending Approval; routed to approver; timestamp recorded | US-01 AC1, BRL-01 | Critical |
| UAT-02 | Submit incomplete requisition | Same | Leave a mandatory field empty; submit | Missing justification | Validation error shown; not submitted | US-01 AC2 | High |
| UAT-03 | Unauthorized user attempts approval | A pending requisition; a user without approver rights | Try to approve | Non-approver account | Access denied | US-02 AC4, BRL-18, FR-21 | Critical |
| UAT-04 | Approve requisition | Pending requisition; authorised approver who is not the requester | Approve with a comment | Department Manager | Status Approved; approver, timestamp, comment recorded; requester notified | US-02 AC2 | Critical |
| UAT-05 | Create PO from rejected requisition | A rejected requisition | Try to select it for a PO | Rejected requisition | System prevents creation | US-03 AC3, BRL-03 | Critical |
| UAT-06 | Receive goods: 100 ordered, 95 delivered, 90 accepted, 5 damaged | Approved PO for 100 units; warehouse stock 50 | Enter delivered 95, accepted 90, damaged 5; submit | PO quantity 100, stock 50 | Previous stock 50, accepted 90, damaged 5, **new stock 140**, outstanding 5, PO status Partially Received, GRN generated | US-04 AC1-AC2, BRL-07, BRL-22 | Critical |
| UAT-07 | Record damaged goods | Receipt in progress | Enter damaged quantity | 5 damaged | Damaged quantity excluded from available stock | US-04 AC1, BRL-07 | Critical |
| UAT-08 | Transfer more stock than available | Source warehouse with on-hand 200 and reserved 30 | Request a transfer of 180 | Available 170 | Request blocked with a message | US-05 AC2, BRL-08 | Critical |
| UAT-09 | Approve stock adjustment | Pending adjustment with reason | Manager approves | Adjustment of a few units with reason | Inventory balance updates; audit entry written | US-06 AC3, BRL-09 | Critical |
| UAT-10 | Stock reaches reorder threshold | Reorder level 50 | Post a transaction that brings available stock to 50 | Reorder level 50 | Low-stock alert generated with product, warehouse, current stock | US-07 AC1, BRL-10 | Critical |
| UAT-11 | Generate inventory report | Stock in all three warehouses | Run the report filtered by warehouse | Known stock figures | Correct warehouse stock displayed | US-08 AC1, FR-15 | High |
| UAT-12 | Review transaction history | Several posted transactions | Open the history of a product | Any posted transaction | User and timestamp displayed with previous and new values | US-14 AC1, BRL-11 | High |
| UAT-13 | Requester cannot approve own requisition | A user who is both requester and approver by role (if any) | Submit then try to approve own | Same user | Approval denied | US-02 AC4, BRL-02, BRL-20 | Critical |
| UAT-14 | PO references an approved requisition | Approved requisition | Create a PO | Approved requisition | PO shows the requisition reference; PO cannot be saved without one | US-03 AC1, BRL-04 | High |
| UAT-15 | Receipt against invalid PO | A cancelled or closed PO | Try to record receipt | Closed PO | Blocked: receipt requires a valid PO | US-04, BRL-05 | High |
| UAT-16 | Over-receipt flagged | PO for 100 units | Enter delivered 105 | Delivered above ordered | Receipt flagged for authorization; stock not updated for the excess until authorised. **Needs Clarification:** tolerance and authoriser (OQ-03) | US-04 AC4, BRL-06, BRL-19 | High |
| UAT-17 | Rejected or cancelled transactions do not change stock | Pending transfer and adjustment | Reject the transfer; cancel the adjustment | Pending items | Balances unchanged; reason recorded | BRL-12 | Critical |
| UAT-18 | Available stock calculation | Product with on-hand 200 and reserved 30 | View stock | 200 and 30 | Available shows 170 | US-12 AC1, BRL-13 | High |
| UAT-19 | In-transit stock not available anywhere | Approved transfer of 40 | Dispatch; view both warehouses | 40 units | In transit 40; source on-hand reduced; not counted as available at either warehouse | US-05 AC3, US-12 AC2, BRL-14 | Critical |
| UAT-20 | Duplicate conversion blocked | Requisition fully converted to a PO | Try to create a second PO for the same quantity | Same requisition | Blocked; duplicate warning | US-03 AC4, BRL-15 | High |
| UAT-21 | Amend an approved PO | Approved PO | Change quantity | Approved PO | Change goes through the amendment process and is recorded; direct edit not allowed. **Needs Clarification:** who approves an amendment | BRL-16, FR-19 | Medium |
| UAT-22 | Return a requisition and resubmit | Pending requisition | Approver returns with a comment; requester corrects and resubmits | Returned requisition | Status Returned, then Pending Approval again with history kept | US-02, FR-03 | High |
| UAT-23 | Transfer end to end with a discrepancy | Dhaka stock available, transfer approved | Dispatch 40; destination confirms 38 accepted | 40 dispatched, 38 accepted | Destination +38; in transit cleared; discrepancy of 2 recorded for investigation | US-05, US-15 AC1-AC2, FR-10 | Critical |
| UAT-24 | Alert boundary | Reorder level 50 | Bring available to 51, then 50, then 49 | Three stock levels | No alert at 51; alert at 50; at 49 no second alert while the first is active | US-07 AC1-AC3, BRL-10, BRL-17 | High |
| UAT-25 | Duplicate alert control | Active alert exists | Post another sale-type reduction, then restore stock above the level, then fall below again | Alert lifecycle | One active alert at a time; a new alert after the situation has cleared. **Needs Clarification:** when an alert is "cleared" (PA-05) | BRL-17 | Medium |
| UAT-26 | Transfer approval reserves stock [Proposed] | Dhaka available 170 | Approve a transfer of 40 | Available 170 | Reserved +40 and available 130 until dispatch | BRL-21, FR-24 | Medium |
| UAT-27 | Adjustment without reason, and rejection | Adjustment form | Submit without reason; then submit with reason and reject | Missing reason | First blocked; second rejected with no balance change | US-06 AC2, AC4, BRL-09, BRL-12 | High |
| UAT-28 | Report access follows permissions | Users in different roles | Run the same report as a Warehouse Officer and as Operations Manager | Two roles | Officer sees only own-warehouse data; manager sees all | US-08 AC3 | High |
| UAT-29 | Notifications | Requisition submitted | Check approver and requester notifications | Two users | Approver sees a pending task; requester notified of the decision | US-13 AC1-AC2, FR-17 | Medium |
| UAT-30 | Master data and access | Administrator signed in | Add a product with a unique SKU; try a duplicate SKU; assign a role | New and duplicate SKU | First saved; duplicate rejected; role permissions take effect | US-10, US-11 | High |
| UAT-31 | Movement reconciliation | A month of test transactions | Run the movement report | Opening 500, receipts 90, transfer in 40, transfer out 25, other issues 60, adjustment -5 | Closing stock 540; report equals the sum of posted transactions. **Needs Clarification:** how "Other Issues" are recorded (PA-01) | FR-15, BRL-11 | High |
| UAT-32 | Partial deliveries to full receipt | PO for 100 units | Receive 60 accepted; then receive 40 accepted | Two deliveries | After the first: Partially Received, outstanding 40; after the second: Fully Received. **Needs Clarification:** closure when units were damaged (OQ-04) | US-04, FR-23 | High |

## Coverage summary
- **Stories:** every story from US-01 to US-15 has at least one scenario except US-09 (PO approval), which is only partly covered by UAT-14 and UAT-21; a dedicated approve and reject scenario is listed as uncovered below.
- **Rules:** BRL-01 (UAT-01); BRL-02 (UAT-13); BRL-03 (UAT-05); BRL-04 (UAT-14); BRL-05 (UAT-15); BRL-06 (UAT-16); BRL-07 (UAT-06, 07); BRL-08 (UAT-08); BRL-09 (UAT-09, 27); BRL-10 (UAT-10, 24); BRL-11 (UAT-12); BRL-12 (UAT-17); BRL-13 (UAT-18); BRL-14 (UAT-19); BRL-15 (UAT-20); BRL-16 (UAT-21); BRL-17 (UAT-24, 25); BRL-18 (UAT-03); BRL-21 (UAT-26); BRL-22 (UAT-06).
- **Uncovered:** a PO approval approve/reject scenario for US-09 (add once the threshold is defined); non-functional checks (performance, availability, backup) belong to technical testing.

## Needs Clarification list
| Item | Question | Owner |
|---|---|---|
| UAT-16 | What over-receipt tolerance and who authorises? | TBD (Procurement, Receiving Supervisor) |
| UAT-21 | Who approves a PO amendment? | TBD (Procurement Manager) |
| UAT-25 | When does an alert reset? | TBD (Procurement) |
| UAT-31 | How are outbound issues recorded? | TBD (Operations) |
| UAT-32 | When is a PO fully received if units are damaged? | TBD (Procurement) |

## Execution log (template)
| UAT ID | Tester | Date | Result (Pass / Fail / Blocked) | Defect ID | Comments |
|---|---|---|---|---|---|

## Sign-off (template)
| Business area | Approver (role) | Decision | Conditions | Date |
|---|---|---|---|---|
| Warehouse | TBD | | | |
| Procurement | TBD | | | |
| Operations | TBD | | | |
| Finance | TBD | | | |

UAT checks business acceptance before release; to validate business impact after go-live, use the KPIs in [12](12-kpis-and-measurement.md).
