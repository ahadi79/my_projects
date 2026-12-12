# 09 - User Stories and Acceptance Criteria

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skill applied: user-stories. **US-01 to US-08 keep the source IDs and wording**, with acceptance criteria rewritten in Given/When/Then and boundary cases added. **US-09 to US-15 are new**: they cover source requirements that had no story (FR-14, FR-16, FR-17), controls the source describes (PO approval, master data, access) and the split of US-05 (RR-14). Priorities are from the source FR priorities (Must = High, Should = Medium).

---

### EP-01 - Purchase Requisition and Approval (BR-02)
### US-01 - Create Purchase Requisition
**User Story:** As a Warehouse Officer, I want to create a purchase requisition, so that I can request additional stock when inventory is insufficient.
**Acceptance Criteria:**
1. Given I am an authenticated Warehouse Officer with permission to create requisitions, when I enter product, quantity, warehouse, required date and business justification and submit, then the system generates a unique requisition ID, sets the status "Pending Approval", routes it to the designated approver and records the submission timestamp.
2. Given I leave a mandatory field empty, when I submit, then validation errors are shown and the requisition is not submitted.
3. Given I enter a quantity of zero or less, when I submit, then the requisition is not submitted and the quantity field shows an error.
**Priority:** High
**Dependencies:** US-10, US-11
**Related Requirements:** BR-02 / UC-01 / FR-01, FR-02 / BRL-01
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-02 - Approve or Reject Requisition
**User Story:** As a Department Manager, I want to review purchase requisitions, so that only justified requests proceed to procurement.
**Acceptance Criteria:**
1. Given a requisition is pending and I am an authorised approver, when I open it, then I can see all its details.
2. Given I approve it, when I confirm, then the status becomes Approved and the approver, timestamp and comments are recorded and the requester is notified.
3. Given I reject or return it without a reason, when I confirm, then the action is blocked until a reason is entered.
4. Given I am the requester or not an authorised approver, when I try to approve, then access is denied.
**Priority:** High
**Dependencies:** US-01, US-13
**Related Requirements:** BR-02 / UC-02 / FR-02, FR-03 / BRL-02, BRL-18
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-02 - Purchase Order Management (BR-03)
### US-03 - Generate Purchase Order
**User Story:** As a Procurement Officer, I want to create purchase orders from approved requisitions, so that procurement activities are formally documented.
**Acceptance Criteria:**
1. Given an approved requisition, when I select it, then the system retrieves the approved product and quantity details.
2. Given I enter supplier, unit price and delivery information, when I save, then a unique PO number is generated and the PO follows the required approval workflow.
3. Given a requisition is rejected or not approved, when I try to select it, then it cannot be used.
4. Given the full approved quantity has already been converted, when I try to convert it again, then the system prevents it.
**Priority:** High
**Dependencies:** US-02, US-10
**Related Requirements:** BR-03 / UC-03 / FR-04, FR-05, FR-19 / BRL-03, BRL-04, BRL-15
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-09 - Approve Purchase Order (new)
**User Story:** As a Procurement Manager, I want to approve or reject purchase orders that need approval, so that spending on suppliers is controlled.
**Acceptance Criteria:**
1. Given a PO requires approval, when I approve it, then it can be issued to the supplier and my decision is recorded.
2. Given I reject it, when I enter a reason, then the PO returns to the Procurement Officer.
3. Given I created the PO, when I try to approve it, then the action is denied.
**Priority:** High
**Dependencies:** US-03; approval threshold TBD (OQ-01)
**Related Requirements:** BR-03 / UC-03 / FR-18 / BRL-18, BRL-20
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-03 - Goods Receiving (BR-04)
### US-04 - Record Goods Receipt
**User Story:** As a Warehouse Officer, I want to record received goods against a purchase order, so that inventory is updated accurately.
**Acceptance Criteria:**
1. Given I select an active purchase order, when I enter delivered 95, accepted 90 and damaged 5 and submit, then a GRN is generated, inventory increases by 90 and the damaged 5 are excluded from available stock.
2. Given the PO quantity is 100, when the receipt is saved, then the outstanding quantity is 5 and the PO status is Partially Received.
3. Given I enter a negative quantity, when I submit, then it is rejected.
4. Given the received quantity exceeds the ordered quantity, when I submit, then the receipt is flagged for authorization before stock is updated.
**Priority:** High
**Dependencies:** US-03, US-09
**Related Requirements:** BR-04 / UC-04 / FR-06, FR-07, FR-08, FR-23 / BRL-05 to BRL-07, BRL-22
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-04 - Inventory Transfers (BR-05)
### US-05 - Transfer Inventory Between Warehouses (request and dispatch)
**User Story:** As a Warehouse Officer, I want to request and dispatch a stock transfer between warehouses, so that inventory can be redistributed according to demand.
**Acceptance Criteria:**
1. Given source and destination are different warehouses, when I request a quantity not above the available stock at the source, then the request goes to the Operations Manager for approval.
2. Given the requested quantity exceeds available stock, when I submit, then the system blocks the request with a message.
3. Given the transfer is approved, when the source warehouse dispatches, then the source stock is reduced and the dispatched quantity is recorded as stock in transit.
4. Given source and destination are the same, when I submit, then the request is rejected.
**Priority:** High
**Dependencies:** US-12, US-11
**Related Requirements:** BR-05 / UC-05 / FR-09, FR-10, FR-22, FR-24 / BRL-08, BRL-14
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-15 - Confirm Transfer Receipt (new, split from US-05)
**User Story:** As a Warehouse Officer at the receiving warehouse, I want to confirm the quantity received, so that stock is added only for what actually arrived.
**Acceptance Criteria:**
1. Given a transfer is in transit, when I confirm 38 accepted of 40 dispatched, then the destination stock increases by 38 and the transit quantity is cleared.
2. Given received differs from dispatched, when I confirm, then a discrepancy of 2 is recorded for investigation.
3. Given the transfer has not been dispatched, when I try to confirm receipt, then the system blocks it.
**Priority:** High
**Dependencies:** US-05
**Related Requirements:** BR-05 / UC-05 / FR-10, FR-22 / BRL-14
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-05 - Stock Adjustments and Low-Stock Alerts (BR-06, BR-08)
### US-06 - Request Stock Adjustment
**User Story:** As a Warehouse Officer, I want to request inventory adjustments, so that physical stock discrepancies can be corrected.
**Acceptance Criteria:**
1. Given I select a product and warehouse, when I enter the quantity difference and a reason and submit, then the request is Pending and the stock does not change.
2. Given the reason is missing, when I submit, then the request is blocked.
3. Given the manager approves, when I check the stock, then the balance is updated and the audit trail shows the change.
4. Given the manager rejects it, when I check the stock, then the balance is unchanged.
**Priority:** High
**Dependencies:** US-11
**Related Requirements:** BR-06 / UC-06 / FR-11, FR-12 / BRL-09, BRL-12
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-07 - Receive Low-Stock Notifications
**User Story:** As a Procurement Officer, I want to receive alerts when inventory falls below its reorder threshold, so that replenishment can begin before stockouts occur.
**Acceptance Criteria:**
1. Given a product has a reorder level of 50, when available stock becomes 50, then an alert is generated showing product, warehouse and current stock.
2. Given available stock is 51, when I check alerts, then no alert exists.
3. Given an active alert already exists, when stock changes but remains below the level, then no duplicate alert is created.
4. Given I open an alert, when I choose to start a requisition, then the product and warehouse are prefilled.
**Priority:** High
**Dependencies:** US-10, US-13
**Related Requirements:** BR-08 / UC-07 / FR-13 / BRL-10, BRL-17
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-06 - Visibility, Reporting and Audit (BR-07, BR-09, BR-10)
### US-12 - View Stock Availability (new)
**User Story:** As a Warehouse Officer, I want to see on-hand, reserved, in-transit and available stock by product and warehouse, so that I do not promise stock that is committed elsewhere.
**Acceptance Criteria:**
1. Given on-hand 200 and reserved 30 for a product, when I view stock, then available shows 170.
2. Given stock is in transit, when I view either warehouse, then the in-transit quantity is not included in available.
3. Given I search a product with no stock record, when I search, then an empty-state message is shown.
**Priority:** High
**Dependencies:** US-04, US-10
**Related Requirements:** BR-07 / UC-08 / FR-14 / BRL-13, BRL-14
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-08 - Generate Inventory Reports
**User Story:** As an Operations Manager, I want to view inventory and procurement reports, so that I can monitor business performance and make informed decisions.
**Acceptance Criteria:**
1. Given I filter by warehouse, product and date range, when I run a report, then I see current stock levels, low-stock products, PO status and stock movement history.
2. Given I am an authorised user, when I export a report, then the file totals match the screen.
3. Given a report contains data outside my permissions, when I run it, then that data is not shown.
**Priority:** High
**Dependencies:** US-04, US-05, US-06
**Related Requirements:** BR-09 / UC-08 / FR-15
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-14 - View Audit Trail (new)
**User Story:** As an Operations Manager or Finance Officer, I want to see who changed what and when, so that inventory changes are traceable.
**Acceptance Criteria:**
1. Given a stock change was posted, when I open its history, then I see the user, timestamp, previous and new value and the transaction reference.
2. Given I try to edit or delete an audit entry, when I attempt it, then the system prevents it.
**Priority:** High
**Dependencies:** US-04, US-06
**Related Requirements:** BR-10 / UC-08 / FR-16 / BRL-11
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-13 - Receive Approval and Status Notifications (new)
**User Story:** As an approver or requester, I want to be notified of pending approvals and status changes, so that requests do not wait unnoticed.
**Acceptance Criteria:**
1. Given a requisition is submitted, when it is routed, then the approver sees a pending task and receives a notification.
2. Given a decision is made, when it is saved, then the requester is notified of the new status.
3. Given a notification cannot be delivered by a secondary channel, when this happens, then the in-app item remains and the failure is logged.
**Priority:** Medium (source Should); in-app notification for approvals and alerts is required by US-02 and US-07
**Dependencies:** US-01
**Related Requirements:** BR-10 / UC-02, UC-07 / FR-17
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-07 - Foundation: Master Data and Access (BR-01)
### US-10 - Manage Master Data (new)
**User Story:** As a System Administrator, I want to maintain products, suppliers, warehouses and reorder levels, so that all transactions use correct reference data.
**Acceptance Criteria:**
1. Given I add a product with a unique SKU, when I save, then it is available in transactions.
2. Given I enter a SKU that already exists, when I save, then the system rejects it.
3. Given I set a reorder level for a product and warehouse, when I save, then alerts use it from then on.
**Priority:** High
**Dependencies:** US-11
**Related Requirements:** BR-01 / UC-09 / FR-20 / DR-01, DR-03
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-11 - Sign In and Role-Based Access (new)
**User Story:** As a user, I want to sign in and see only the functions my role allows, so that data and approvals are protected.
**Acceptance Criteria:**
1. Given valid credentials, when I sign in, then I see only the functions permitted for my role.
2. Given I am not authorised for an action, when I try it, then access is denied and the attempt is logged.
3. Given invalid credentials, when I sign in, then access is refused.
**Priority:** High
**Dependencies:** None
**Related Requirements:** BR-01 / UC-09 / FR-21 / NFR-01
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

---

## Coverage
| Story | BR | UC | FR |
|---|---|---|---|
| US-01 | BR-02 | UC-01 | FR-01, 02 |
| US-02 | BR-02 | UC-02 | FR-02, 03 |
| US-03 | BR-03 | UC-03 | FR-04, 05, 19 |
| US-04 | BR-04 | UC-04 | FR-06, 07, 08, 23 |
| US-05 | BR-05 | UC-05 | FR-09, 10, 22, 24 |
| US-06 | BR-06 | UC-06 | FR-11, 12 |
| US-07 | BR-08 | UC-07 | FR-13 |
| US-08 | BR-09 | UC-08 | FR-15 |
| US-09 | BR-03 | UC-03 | FR-18 |
| US-10 | BR-01 | UC-09 | FR-20 |
| US-11 | BR-01 | UC-09 | FR-21 |
| US-12 | BR-07 | UC-08 | FR-14 |
| US-13 | BR-10 | UC-02, UC-07 | FR-17 |
| US-14 | BR-10 | UC-08 | FR-16 |
| US-15 | BR-05 | UC-05 | FR-10, 22 |
All BRs and all source FRs (FR-01 to FR-17) are covered. FR-20 to FR-24 are covered through US-10, US-11, US-05 and US-15.
