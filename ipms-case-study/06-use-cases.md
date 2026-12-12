# 06 - Use Cases

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skill applied: use-case. Flows are derived from BR-01 to BR-10, the source process sections (3.2 to 3.6) and the business rules; extra flows are marked **[Proposed]**. Actors: Warehouse Officer, Requester / Department Staff, Department Manager, Procurement Officer, Procurement Manager, Operations Manager, Warehouse Manager and Receiving Supervisor (**Needs Confirmation**), Finance Officer, System Administrator, Senior Management; external: supplier.

---

### UC-01 - Create and Submit Purchase Requisition
**Primary Actor:** Warehouse Officer (or authorised Requester)
**Supporting Actors:** Department Manager (receives it)
**Objective:** Request stock through a structured, traceable requisition.
**Preconditions:** User authenticated with permission to create requisitions.
**Trigger:** Stock requirement identified (manually or from a low-stock alert).
**Main Flow:**
1. Actor opens a new requisition.
2. Actor enters product, quantity, warehouse, required date and business justification.
3. System validates mandatory fields.
4. Actor submits.
5. System generates a unique requisition ID, sets status "Pending Approval", routes it to the designated approver and records the timestamp.
**Alternative Flows:** 1a. Requisition started from a low-stock alert with product and warehouse prefilled. 4a. Actor saves a draft **[Proposed]**.
**Exception Flows:** 3a. A mandatory field is empty: validation errors shown, not submitted. 5a. No approver found: the system flags it for the System Administrator.
**Postconditions:** Requisition stored as Pending Approval; approval history started.
**Related Requirements:** BR-02, BR-08 / FR-01, FR-02 / US-01 / BRL-01

### UC-02 - Review Requisition
**Primary Actor:** Department Manager
**Supporting Actors:** Requester
**Objective:** Allow only justified requests to proceed.
**Preconditions:** Requisition is Pending Approval; the user is an authorised approver and is not the requester.
**Trigger:** Notification of a pending approval.
**Main Flow:**
1. Approver opens the requisition and views its details.
2. Approver selects Approve, Reject or Return.
3. System records approver, timestamp and comments.
4. System updates the status and notifies the requester.
5. For Approve, the requisition moves to Procurement.
**Alternative Flows:** 2a. Return: the requester corrects and resubmits (UC-01 step 4).
**Exception Flows:** 2b. Reject or Return without a reason: blocked. 1a. Approver is the requester: approval denied (BRL-02). 1b. Unauthorised user: access denied.
**Postconditions:** Status is Approved, Rejected or Returned; history recorded.
**Related Requirements:** BR-02, BR-10 / FR-02, FR-03 / US-02 / BRL-02, BRL-18

### UC-03 - Create and Approve Purchase Order
**Primary Actor:** Procurement Officer
**Supporting Actors:** Procurement Manager
**Objective:** Place a controlled order with a supplier.
**Preconditions:** An approved requisition with unconverted quantity exists.
**Trigger:** Requisition reaches the procurement queue.
**Main Flow:**
1. Officer selects an approved requisition.
2. System retrieves approved product and quantity.
3. Officer selects the supplier and enters unit price and delivery information.
4. System checks for duplicates and generates a unique PO number.
5. If approval is required (threshold TBD), the PO goes to the Procurement Manager, who approves or rejects.
6. The approved PO is issued to the supplier.
**Alternative Flows:** 5a. No approval needed under the threshold: the PO is issued directly.
**Exception Flows:** 1a. Requisition rejected or not approved: cannot be selected (BRL-03). 4a. Duplicate conversion of the same quantity: blocked (BRL-15). 5b. PO rejected: Officer revises or cancels.
**Postconditions:** PO exists with status per workflow; the requisition quantity is marked converted.
**Related Requirements:** BR-03 / FR-04, FR-05, FR-18, FR-19 / US-03, US-09 / BRL-03, BRL-04, BRL-15

### UC-04 - Record Goods Receipt
**Primary Actor:** Warehouse Officer
**Supporting Actors:** Receiving Supervisor (**Needs Confirmation**), Supplier
**Objective:** Record what was delivered and update stock with the accepted quantity.
**Preconditions:** An active, approved PO exists.
**Trigger:** Supplier delivers goods.
**Main Flow:**
1. Officer opens the PO.
2. Officer enters delivered quantity.
3. Officer inspects and enters accepted, damaged and rejected quantities separately.
4. System checks the quantities against the order and flags discrepancies.
5. System generates a Goods Receipt Note.
6. System adds the accepted quantity to the warehouse inventory and updates PO status (Partially or Fully Received).
**Alternative Flows:** 2a. Partial delivery: the PO stays open for the outstanding quantity.
**Exception Flows:** 1a. PO not active: receipt blocked (BRL-05). 3a. Negative quantity: rejected. 4a. Received exceeds ordered: flagged for authorization (BRL-06). 4b. Damaged or rejected quantities: excluded from available stock (BRL-07).
**Postconditions:** GRN stored; inventory updated by accepted quantity only; discrepancies recorded.
**Related Requirements:** BR-04 / FR-06, FR-07, FR-08, FR-23 / US-04 / BRL-05 to BRL-07, BRL-22

### UC-05 - Transfer Inventory Between Warehouses
**Primary Actor:** Warehouse Officer (receiving warehouse initiates in the source scenario; see OQ-05)
**Supporting Actors:** Source Warehouse Officer, Operations Manager
**Objective:** Move stock with approval and keep a true balance during transit.
**Preconditions:** Source and destination are different warehouses.
**Trigger:** A warehouse needs units held elsewhere.
**Main Flow:**
1. Officer submits a transfer request for a product and quantity.
2. System checks available stock at the source.
3. Operations Manager approves.
4. Source warehouse dispatches; system records stock in transit.
5. Receiving warehouse confirms the received quantity.
6. System updates balances: destination increases by the accepted received quantity.
**Alternative Flows:** 3a. Approved quantity reserved at the source until dispatch **[Proposed, BRL-21]**.
**Exception Flows:** 2a. Requested quantity exceeds available stock: blocked (BRL-08). 3b. Rejected: no balance change (BRL-12). 5a. Received differs from dispatched: discrepancy recorded for investigation.
**Postconditions:** Stock in transit cleared; discrepancies recorded.
**Related Requirements:** BR-05 / FR-09, FR-10, FR-22, FR-24 / US-05, US-15 / BRL-08, BRL-14

### UC-06 - Request and Approve Stock Adjustment
**Primary Actor:** Warehouse Officer
**Supporting Actors:** Warehouse Manager (**Needs Confirmation**)
**Objective:** Correct stock records for damage, expiry, loss, count differences or data errors through a controlled step.
**Preconditions:** User authorised.
**Trigger:** Physical stock differs from system stock.
**Main Flow:**
1. Officer selects product and warehouse, enters the quantity difference and reason, and attaches evidence.
2. System keeps the request Pending.
3. Manager reviews and approves or rejects.
4. On approval, the system updates the balance and writes the audit entry.
**Alternative Flows:** 3a. Manager returns it for more evidence **[Proposed]**.
**Exception Flows:** 1a. Missing reason or quantity: blocked. 3b. Rejected: no change (BRL-12). 3c. Approver is the initiator: denied (BRL-20, Proposed).
**Postconditions:** Only approved adjustments change balances; audit trail recorded.
**Related Requirements:** BR-06, BR-10 / FR-11, FR-12, FR-16 / US-06 / BRL-09, BRL-11

### UC-07 - Receive Low-Stock Alert and Start Replenishment
**Primary Actor:** Procurement Officer
**Supporting Actors:** System
**Objective:** Begin replenishment before a stockout.
**Preconditions:** Reorder level configured for the product and warehouse.
**Trigger:** Available stock reaches or falls below the reorder level.
**Main Flow:**
1. System evaluates available stock against the reorder level.
2. System raises an alert showing product, warehouse and current stock.
3. System notifies designated procurement staff.
4. Officer opens the alert and starts a requisition (UC-01).
**Alternative Flows:** 4a. Officer dismisses the alert with a note **[Proposed]**.
**Exception Flows:** 1a. An active alert already exists for the same situation: no duplicate (BRL-17). 1b. No reorder level set: no alert; the product is listed as unconfigured **[Proposed]**.
**Postconditions:** Alert recorded; requisition optionally started.
**Related Requirements:** BR-08 / FR-13 / US-07 / BRL-10, BRL-17

### UC-08 - View Stock, Reports and History
**Primary Actor:** Operations Manager (also Warehouse Officer, Procurement, Senior Management by permission)
**Objective:** Monitor inventory and procurement and investigate transactions.
**Preconditions:** User authenticated.
**Trigger:** Need for information.
**Main Flow:**
1. User opens stock availability or a report.
2. User filters by warehouse, product and date range.
3. System shows only data the user is permitted to see.
4. User drills into the transaction history (user, timestamp, values).
5. Authorised user exports the report.
**Exception Flows:** 3a. Data outside permissions is not shown. 3b. No data for the filter: empty-state message.
**Postconditions:** None.
**Related Requirements:** BR-07, BR-09, BR-10 / FR-14, FR-15, FR-16 / US-08, US-12, US-14

### UC-09 - Manage Master Data and Access
**Primary Actor:** System Administrator
**Objective:** Keep products, suppliers, warehouses, users, roles and reorder levels correct.
**Preconditions:** Administrator authenticated.
**Trigger:** New or changed master data or user.
**Main Flow:**
1. Administrator creates or edits a record or role assignment.
2. System validates mandatory data and uniqueness (for example SKU).
3. System saves and writes an audit entry.
**Exception Flows:** 2a. Duplicate SKU: rejected. 1a. Deactivating a product with stock or open documents: blocked or warned (**TBD**).
**Postconditions:** Master data updated; permissions effective.
**Related Requirements:** BR-01 / FR-20, FR-21 / US-10, US-11

## UC-to-BR coverage
| BR | Use cases |
|---|---|
| BR-01 | UC-09 |
| BR-02 | UC-01, UC-02 |
| BR-03 | UC-03 |
| BR-04 | UC-04 |
| BR-05 | UC-05 |
| BR-06 | UC-06 |
| BR-07 | UC-08 |
| BR-08 | UC-07 |
| BR-09 | UC-08 |
| BR-10 | UC-02, UC-06, UC-08 |
All BRs are covered.
