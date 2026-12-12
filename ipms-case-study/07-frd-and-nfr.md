# 07 - Functional Requirements Document (FRD) and Non-Functional Requirements

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skills applied: frd, technical-requirements (NFR). **FR-01 to FR-17 keep the source IDs and titles**, expanded to the full template. **FR-18 to FR-24 are new** and cover controls the source describes in its flows or approval matrix but did not number, or are marked **[Proposed]**. Unknown limits, formats and timings are `TBD`.

---

## Part A - Functional requirements

### FR-01 - Create purchase requisition
**Description:** Users create requisitions with products, quantities, reasons and required dates.
**Related Business Requirement:** BR-02
**Related Use Case / User Story:** UC-01 / US-01
**Actor / User Role:** Warehouse Officer; other roles allowed to create requisitions are TBD (RR-20)
**Inputs:** Product(s), quantity, warehouse, required date, business justification.
**Processing / Business Rules:** All listed fields mandatory; quantity greater than zero [Proposed]; unique system ID (BRL-01); status "Pending Approval"; submission timestamp recorded.
**Outputs:** Requisition record with ID; confirmation message.
**Preconditions:** User authenticated with permission to create requisitions.
**Postconditions:** Requisition routed (FR-02).
**Alternative / Exception Handling:** Missing mandatory field: validation errors, not submitted. System error: nothing is saved and the user is told.
**Priority:** High
**Acceptance / Verification Criteria:** Valid submission returns a unique ID and status Pending Approval (UAT-01); incomplete submission is blocked (UAT-02).

### FR-02 - Route requisitions to authorized approvers
**Description:** The system sends each requisition to the correct approver.
**Related Business Requirement:** BR-02
**Related Use Case / User Story:** UC-01, UC-02 / US-01, US-02
**Actor / User Role:** System
**Inputs:** Requisition, approval matrix, user and department data.
**Processing / Business Rules:** Route to the Department Manager per the matrix; validate approval authority; the requester cannot approve their own requisition (BRL-02); limits by value and department **TBD** (OQ-01).
**Outputs:** Approval task for the approver; notification (FR-17).
**Preconditions:** Requisition submitted.
**Postconditions:** Approver identified and recorded.
**Alternative / Exception Handling:** No eligible approver: flagged to the System Administrator; delegation is a Proposed Addition (PA-02).
**Priority:** High
**Acceptance / Verification Criteria:** Unauthorised or same-user approval is denied (UAT-03, UAT-13).

### FR-03 - Approve, reject or return requisitions with comments
**Description:** Approvers decide on requisitions.
**Related Business Requirement:** BR-02, BR-10
**Related Use Case / User Story:** UC-02 / US-02
**Actor / User Role:** Department Manager
**Inputs:** Decision, comments.
**Processing / Business Rules:** Reject and Return require a reason; Approve sets status Approved; Reject sets Rejected; Return sets Returned and allows correction; approver, timestamp and comments recorded.
**Outputs:** Updated status; notification to requester.
**Preconditions:** Requisition Pending Approval; user authorised.
**Postconditions:** Approved requisitions enter the procurement queue.
**Alternative / Exception Handling:** Missing reason blocks the decision; a requisition already decided cannot be decided again.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-04, UAT-22.

### FR-04 - Generate purchase orders from approved requisitions
**Description:** Procurement officers create POs only from approved requisitions.
**Related Business Requirement:** BR-03
**Related Use Case / User Story:** UC-03 / US-03
**Actor / User Role:** Procurement Officer
**Inputs:** Approved requisition, supplier, price, delivery information.
**Processing / Business Rules:** Only Approved requisitions selectable (BRL-03); PO references the requisition (BRL-04); product and quantity retrieved from the requisition; unique PO number; the same requisition quantity cannot be converted twice (BRL-15).
**Outputs:** PO in status per workflow.
**Preconditions:** Approved requisition with unconverted quantity.
**Postconditions:** Converted quantity recorded against the requisition.
**Alternative / Exception Handling:** Rejected or pending requisition: creation blocked (UAT-05).
**Priority:** High
**Acceptance / Verification Criteria:** UAT-05, UAT-14, UAT-20.

### FR-05 - Purchase order content
**Description:** POs contain supplier, item, quantity, price and delivery information.
**Related Business Requirement:** BR-03
**Related Use Case / User Story:** UC-03 / US-03
**Actor / User Role:** Procurement Officer
**Inputs:** Supplier (from master data), items, quantities, unit prices, delivery information.
**Processing / Business Rules:** All listed fields mandatory; supplier must be an active master record; price format and currency **TBD**.
**Outputs:** Complete PO document.
**Preconditions:** FR-04 conditions.
**Postconditions:** PO ready for approval or issue.
**Alternative / Exception Handling:** Missing field: PO cannot be saved as final.
**Priority:** High
**Acceptance / Verification Criteria:** A PO without supplier or price cannot be issued.

### FR-06 - Record received quantities against purchase orders
**Description:** Warehouse officers record deliveries against a PO.
**Related Business Requirement:** BR-04
**Related Use Case / User Story:** UC-04 / US-04
**Actor / User Role:** Warehouse Officer
**Inputs:** PO, delivered, accepted, damaged and rejected quantities.
**Processing / Business Rules:** PO must be active (BRL-05); quantities cannot be negative; accepted, damaged and rejected recorded separately; Delivered = Accepted + Damaged + Rejected (BRL-22).
**Outputs:** Receipt record.
**Preconditions:** Approved, active PO.
**Postconditions:** FR-07, FR-08, FR-23 run.
**Alternative / Exception Handling:** Closed or invalid PO: blocked; quantities that do not add up: error.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-06, UAT-15, UAT-32.

### FR-07 - Identify discrepancies between ordered and received quantities
**Description:** The system flags mismatches.
**Related Business Requirement:** BR-04
**Related Use Case / User Story:** UC-04 / US-04
**Actor / User Role:** System; Receiving Supervisor for exceptions (**Needs Confirmation**)
**Inputs:** Ordered, delivered, accepted, damaged, rejected quantities.
**Processing / Business Rules:** Flag shortage (delivered below ordered), over-receipt (above ordered, BRL-06; tolerance TBD, BRL-19), damaged, rejected; each is recorded with PO and line.
**Outputs:** Discrepancy record; flag for authorization on over-receipt.
**Preconditions:** Receipt recorded.
**Postconditions:** Discrepancy visible to Procurement.
**Alternative / Exception Handling:** Authoriser rejects over-receipt: excess is not accepted into stock.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-06, UAT-16.

### FR-08 - Update inventory with accepted quantities
**Description:** Accepted received quantities increase warehouse inventory.
**Related Business Requirement:** BR-04
**Related Use Case / User Story:** UC-04 / US-04
**Actor / User Role:** System
**Inputs:** Accepted quantity, warehouse, product.
**Processing / Business Rules:** Only accepted quantity increases on-hand stock; damaged and rejected do not (BRL-07); cancelled or rejected transactions do not update balances (BRL-12); an inventory transaction record is written (BRL-11).
**Outputs:** Updated on-hand; ledger entry.
**Preconditions:** Receipt confirmed and authorised where flagged.
**Postconditions:** Available stock recalculated; FR-13 evaluated.
**Alternative / Exception Handling:** Failure: no partial update; the receipt remains pending.
**Priority:** High
**Acceptance / Verification Criteria:** Stock 50 + accepted 90 = 140 (UAT-06); damaged 5 excluded (UAT-07).

### FR-09 - Initiate inventory transfer requests between warehouses
**Description:** Authorised users request stock movement between warehouses.
**Related Business Requirement:** BR-05
**Related Use Case / User Story:** UC-05 / US-05
**Actor / User Role:** Warehouse Officer; initiating side (source or destination) **TBD** (OQ-05)
**Inputs:** Source, destination, product, quantity.
**Processing / Business Rules:** Source and destination differ; quantity not above available stock at the source (BRL-08); approval by the Operations Manager per the matrix; reservation on approval is Proposed (FR-24).
**Outputs:** Transfer request with status.
**Preconditions:** User authorised.
**Postconditions:** Pending, Approved or Rejected.
**Alternative / Exception Handling:** Insufficient stock: blocked with a message; rejection leaves balances unchanged (BRL-12).
**Priority:** High
**Acceptance / Verification Criteria:** UAT-08, UAT-23, UAT-26.

### FR-10 - Record dispatch and receipt of transferred stock
**Description:** Record dispatch from the source and receipt at the destination.
**Related Business Requirement:** BR-05
**Related Use Case / User Story:** UC-05 / US-05, US-15
**Actor / User Role:** Warehouse Officers (source, destination)
**Inputs:** Dispatched quantity; received and accepted quantity.
**Processing / Business Rules:** Dispatch reduces source on-hand and records stock in transit (FR-22); stock in transit is not available at either warehouse (BRL-14); the destination increases only by the accepted received quantity; differences are recorded as discrepancies.
**Outputs:** Dispatch and receipt records; updated balances.
**Preconditions:** Approved transfer.
**Postconditions:** In-transit quantity cleared or held pending investigation.
**Alternative / Exception Handling:** Receipt below dispatch: discrepancy recorded for investigation.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-19, UAT-23.

### FR-11 - Submit stock adjustment requests
**Description:** Users request an adjustment with reason and evidence.
**Related Business Requirement:** BR-06
**Related Use Case / User Story:** UC-06 / US-06
**Actor / User Role:** Warehouse Officer
**Inputs:** Product, warehouse, quantity difference, reason (damaged, expired, missing, count discrepancy, data entry error), attachments.
**Processing / Business Rules:** Reason and quantity mandatory; attachments optional; request stays Pending; no balance change until approved.
**Outputs:** Adjustment request.
**Preconditions:** User authorised.
**Postconditions:** Request routed to the approver.
**Alternative / Exception Handling:** Missing reason: blocked. Attachment type and size limits **TBD**.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-27.

### FR-12 - Approve or reject stock adjustments
**Description:** Authorised managers decide on adjustments.
**Related Business Requirement:** BR-06, BR-10
**Related Use Case / User Story:** UC-06 / US-06
**Actor / User Role:** Warehouse Manager (**Needs Confirmation**)
**Inputs:** Decision, comments.
**Processing / Business Rules:** Only approved adjustments change inventory (BRL-09, BRL-12); initiator cannot approve (BRL-20, Proposed); audit entry written.
**Outputs:** Updated status and balance.
**Preconditions:** Pending request.
**Postconditions:** Audit trail updated.
**Alternative / Exception Handling:** Rejected: no change; reason recorded.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-09, UAT-27.

### FR-13 - Low-stock alerts at reorder threshold
**Description:** Alert when available stock reaches the reorder level.
**Related Business Requirement:** BR-08
**Related Use Case / User Story:** UC-07 / US-07
**Actor / User Role:** System; Procurement Officer
**Inputs:** Available stock, reorder level (per product and warehouse).
**Processing / Business Rules:** Alert when available <= reorder level (BRL-10); alert shows product, warehouse, current stock; designated users notified (recipients TBD, OQ-06); duplicate active alerts controlled (BRL-17); evaluate after any transaction that changes available stock (timing real-time or scheduled **TBD**).
**Outputs:** Alert and notification; option to start a requisition.
**Preconditions:** Reorder level configured.
**Postconditions:** Alert state stored.
**Alternative / Exception Handling:** No reorder level: no alert; product listed as unconfigured [Proposed].
**Priority:** High
**Acceptance / Verification Criteria:** UAT-10, UAT-24, UAT-25.

### FR-14 - View stock availability by product and warehouse
**Description:** Users see on-hand, reserved, in-transit and available stock.
**Related Business Requirement:** BR-07
**Related Use Case / User Story:** UC-08 / US-12
**Actor / User Role:** Authorised users
**Inputs:** Product, warehouse filters.
**Processing / Business Rules:** Available = On-hand - Reserved (BRL-13); data limited by permissions.
**Outputs:** Stock view.
**Preconditions:** Authenticated.
**Postconditions:** None.
**Alternative / Exception Handling:** No match: empty-state message.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-18, UAT-11.

### FR-15 - Inventory, procurement and transaction reports
**Description:** Management reports and dashboards.
**Related Business Requirement:** BR-09
**Related Use Case / User Story:** UC-08 / US-08
**Actor / User Role:** Operations Manager, Senior Management, Finance Officer
**Inputs:** Warehouse, product, date range.
**Processing / Business Rules:** KPIs as in [11](11-dashboard-mockups.md); movement report: Closing = Opening + Accepted Receipts + Transfer In - Transfer Out - Other Issues + Adjustments; export for authorised users; no data outside permissions.
**Outputs:** Dashboards, reports, export files (format **TBD**).
**Preconditions:** Data exists.
**Postconditions:** None.
**Alternative / Exception Handling:** Empty period: message.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-11, UAT-28, UAT-31.

### FR-16 - Audit trail of transactions and approvals
**Description:** Record who did what and when.
**Related Business Requirement:** BR-10
**Related Use Case / User Story:** UC-08 / US-14
**Actor / User Role:** System; Finance, audit, managers (view)
**Inputs:** Every critical change and approval.
**Processing / Business Rules:** Record user, timestamp, previous and new values (NFR-05); all inventory changes traceable (BRL-11); entries cannot be edited.
**Outputs:** Audit log and transaction history.
**Preconditions:** None.
**Postconditions:** Log extended.
**Alternative / Exception Handling:** If the log cannot be written, the transaction is not committed [Proposed].
**Priority:** High
**Acceptance / Verification Criteria:** UAT-12.

### FR-17 - Notifications
**Description:** Notify users of pending approvals and status changes.
**Related Business Requirement:** BR-10
**Related Use Case / User Story:** UC-02, UC-07 / US-13
**Actor / User Role:** System
**Inputs:** Workflow events.
**Processing / Business Rules:** Notify the approver when a task is pending and the requester on decisions; low-stock alert notification uses the same mechanism. Source priority is Should; in-app delivery needed by FR-13 and US-02 is treated as Must (RR-04); extra channels (email, SMS) Should and **TBD**.
**Outputs:** Notifications.
**Preconditions:** Event occurred.
**Postconditions:** Delivery recorded.
**Alternative / Exception Handling:** Delivery failure logged; the in-app item remains.
**Priority:** Medium (channels); High (in-app for approvals and alerts)
**Acceptance / Verification Criteria:** UAT-29.

### FR-18 - Purchase order approval (added)
**Description:** Route POs to the Procurement Manager when approval is required.
**Related Business Requirement:** BR-03
**Related Use Case / User Story:** UC-03 / US-09
**Actor / User Role:** Procurement Officer, Procurement Manager
**Inputs:** PO, approval condition.
**Processing / Business Rules:** Approval required according to a threshold or rule **TBD** (source: "if required"); manager approves or rejects with reason; initiator cannot approve (BRL-20).
**Outputs:** Approved or rejected PO; notification.
**Preconditions:** PO drafted.
**Postconditions:** Approved PO may be issued.
**Alternative / Exception Handling:** Rejected PO returns to the officer.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-14, UAT-21. *Basis: source sections 3.3 and 5.*

### FR-19 - PO amendment control and duplicate detection (added)
**Description:** Control changes to approved POs and detect duplicates.
**Related Business Requirement:** BR-03
**Related Use Case / User Story:** UC-03 / US-03, US-09
**Actor / User Role:** Procurement Officer, Procurement Manager
**Inputs:** PO changes; PO data for matching.
**Processing / Business Rules:** Changes after approval need a recorded amendment and re-approval where required (BRL-16); duplicate detection criteria (for example same supplier, items and requisition) **TBD** (BRL-15).
**Outputs:** Amendment record; duplicate warning.
**Preconditions:** PO exists.
**Postconditions:** Amendment history kept.
**Alternative / Exception Handling:** Duplicate warning can be overridden only with a reason and approval **[Proposed]**.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-20, UAT-21. *Basis: source section 3.3.*

### FR-20 - Master data management (added)
**Description:** Maintain products, suppliers, warehouses and reorder levels.
**Related Business Requirement:** BR-01
**Related Use Case / User Story:** UC-09 / US-10
**Actor / User Role:** System Administrator
**Inputs:** Master data fields (see [08](08-data-requirements-and-erd.md)).
**Processing / Business Rules:** Unique SKU; mandatory fields per entity; active or inactive status; changes audited.
**Outputs:** Master records.
**Preconditions:** Authorised user.
**Postconditions:** Available to transactions.
**Alternative / Exception Handling:** Duplicate or incomplete record rejected; deactivation with open stock or documents blocked or warned **TBD**.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-30. *Basis: scope list, NFR-07.*

### FR-21 - Authentication and role-based access (added)
**Description:** Sign users in and limit actions by role.
**Related Business Requirement:** BR-01
**Related Use Case / User Story:** UC-09 / US-11
**Actor / User Role:** All users; System Administrator
**Inputs:** Credentials; role assignments.
**Processing / Business Rules:** Role-based permissions per the matrix below; method (password policy, SSO) **TBD**; unauthorised access denied and logged.
**Outputs:** Session; permitted functions.
**Preconditions:** Active user account.
**Postconditions:** Login recorded.
**Alternative / Exception Handling:** Failed logins limited **TBD**.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-03, UAT-30. *Basis: scope list, NFR-01.*

### FR-22 - Stock in transit tracking (added)
**Description:** Hold dispatched transfer quantities as in transit.
**Related Business Requirement:** BR-05
**Related Use Case / User Story:** UC-05 / US-05, US-15
**Actor / User Role:** System
**Inputs:** Dispatch and receipt records.
**Processing / Business Rules:** In-transit quantity = dispatched - received - resolved discrepancy; not available at either warehouse (BRL-14).
**Outputs:** In-transit figure per transfer and in dashboards.
**Preconditions:** Dispatch recorded.
**Postconditions:** Cleared on receipt or on resolution of a discrepancy.
**Alternative / Exception Handling:** Long-outstanding transfers flagged (age limit **TBD**) [Proposed].
**Priority:** High
**Acceptance / Verification Criteria:** UAT-19, UAT-23. *Basis: source 3.5, 6.1.*

### FR-23 - Goods Receipt Note and PO status (added)
**Description:** Generate a GRN and update PO status.
**Related Business Requirement:** BR-04
**Related Use Case / User Story:** UC-04 / US-04
**Actor / User Role:** System
**Inputs:** Receipt record.
**Processing / Business Rules:** Unique GRN number; PO status Partially Received while outstanding > 0, Fully Received when the closure rule is met (**TBD**, OQ-04).
**Outputs:** GRN; updated PO status and outstanding quantity.
**Preconditions:** Receipt recorded.
**Postconditions:** PO status current.
**Alternative / Exception Handling:** Duplicate GRN prevented.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-06, UAT-32. *Basis: source 3.4, US-04.*

### FR-24 - Stock reservation for approved transfers (added, Proposed)
**Description:** Reserve the transfer quantity at the source when approved.
**Related Business Requirement:** BR-05, BR-07
**Related Use Case / User Story:** UC-05 / US-05
**Actor / User Role:** System
**Inputs:** Approved transfer.
**Processing / Business Rules:** Reserved quantity reduces available stock (BRL-13, BRL-21); released on dispatch or cancellation.
**Outputs:** Reserved quantity per product and warehouse.
**Preconditions:** Approved transfer.
**Postconditions:** Available stock reduced.
**Alternative / Exception Handling:** Rejected or cancelled transfer releases the reservation.
**Priority:** Medium (Proposed)
**Acceptance / Verification Criteria:** UAT-26. *Needs confirmation of OQ-02.*

---

## Part B - Permission matrix [Proposed from the approval matrix; confirm]
| Capability | Requester / Dept Staff | Warehouse Officer | Dept Manager | Procurement Officer | Procurement Manager | Operations Manager | Warehouse Manager | Finance Officer | System Admin | Senior Mgmt |
|---|---|---|---|---|---|---|---|---|---|---|
| Create requisition | If permitted | Yes | No | No | No | No | No | No | No | No |
| Approve requisition | No | No | Yes | No | No | No | No | No | No | No |
| Create PO | No | No | No | Yes | No | No | No | No | No | No |
| Approve PO | No | No | No | No | Yes | No | No | No | No | No |
| Record goods receipt | No | Yes | No | View | No | View | No | View | No | No |
| Transfer request | No | Yes | No | No | No | Approve | No | No | No | No |
| Stock adjustment | No | Request | No | No | No | View | Approve | No | No | No |
| View stock | Own scope | Own warehouse | Own scope | Yes | Yes | All | Own warehouse | Yes | Yes | All |
| Reports | No | Own warehouse | Own scope | Procurement | Procurement | All | Own warehouse | All (view) | No | All |
| Master data and users | No | No | No | No | No | No | No | No | Yes | No |
| Audit trail | No | No | No | No | No | View | View | View | Yes | View |

## Part C - Non-functional requirements
Status: **Source** = stated in the source; **Proposed** = added; **Needs Validation** = number or condition missing. Examples are not confirmed requirements.

| NFR ID | Area | Requirement statement | Source | Status | Question for | Related FR/US |
|---|---|---|---|---|---|---|
| NFR-01 | Security | Role-based access and secure authentication | Source | Source; method TBD | Security / IT: SSO, password policy, MFA? | FR-21 / US-11 |
| NFR-02 | Performance | Standard inventory queries load within 3 seconds under an agreed normal load | Source | Needs Validation: load undefined | Operations: users, transactions per hour at peak | FR-14, FR-15 |
| NFR-03 | Availability | Target 99.5% monthly availability | Source | Needs Validation: hours and exclusions undefined | Operations, IT: working hours, maintenance window | all |
| NFR-04 | Data integrity | Inventory transactions must not result in inconsistent stock balances | Source | Source | Architect: transaction handling | FR-08, FR-10 |
| NFR-05 | Auditability | All critical changes record user, timestamp, previous and new values | Source | Source; retention TBD | Audit: retention period | FR-16 |
| NFR-06 | Usability | Common tasks completed with minimal training | Source | Needs Validation: "minimal" undefined. Example only: new officer completes a requisition within [N] minutes after [N] hours of training | HR / Operations | US-01 to US-08 |
| NFR-07 | Scalability | Support additional warehouses and SKUs | Source | Needs Validation: growth figures. Example only: support [N] warehouses and [N] SKUs | Senior Management | FR-20 |
| NFR-08 | Backup | Scheduled backups and a documented recovery process | Source | Needs Validation: example only: recovery point [N] hours, recovery time [N] hours | IT, Operations | all |
| NFR-09 | Privacy and retention | Supplier and user data held and retained per policy | Proposed | Needs Validation | Legal / Audit | FR-20 |
| NFR-10 | Language and devices | Languages (for example Bangla, English) and devices at warehouse sites | Proposed | Needs Validation | Warehouse Officers, IT | US-01 to US-08 |

## Part D - Integrations
None required by the source scope (accounting, payment and marketplace integrations are out of scope). Export files and a possible later accounting link are open items (**Needs Validation**).

## Coverage check
- Every BR maps to FRs: BR-01 (FR-20, 21); BR-02 (FR-01..03); BR-03 (FR-04, 05, 18, 19); BR-04 (FR-06..08, 23); BR-05 (FR-09, 10, 22, 24); BR-06 (FR-11, 12); BR-07 (FR-14, 24); BR-08 (FR-13); BR-09 (FR-15); BR-10 (FR-16, 17).
- Every source FR (FR-01 to FR-17) is present.
- **Gaps:** outbound stock (PA-01); supplier return of rejected goods (PA-03); approval delegation (PA-02); opening balances (PA-04). These are Proposed Additions, not agreed.
