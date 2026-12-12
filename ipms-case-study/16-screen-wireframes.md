# 16 - Low-Fidelity Wireframes: Requisition, Approval and Goods Receipt

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company)

Skill applied: wireframes-funnel (Flow and Wireframes). The three screens follow the core journey of the system: raise a requisition, approve it, and receive goods against the order. Wireframes show layout, content hierarchy, controls and states only. They are text sketches that can be redrawn in Figma, Balsamiq or Whimsical. The dashboard screens are SCR-01 and SCR-02 in [11](11-dashboard-mockups.md).

---

## FLW-01 - Requisition to receipt
1. Warehouse Officer opens **SCR-03 Create Purchase Requisition**, completes the fields and submits.
2. System assigns a unique requisition ID, sets the status to Pending Approval and notifies the Department Manager.
3. Department Manager opens **SCR-04 Review Requisition** and chooses Approve, Reject or Return, with comments.
4. Approved requisition moves to Procurement, which creates the purchase order (PO screens are not wireframed here).
5. Supplier delivers. Warehouse Officer opens **SCR-05 Record Goods Receipt** for the PO and enters delivered, accepted, damaged and rejected quantities.
6. System flags discrepancies, generates the Goods Receipt Note (GRN), adds the accepted quantity to stock and updates the PO status.

**Branches:** missing mandatory field (SCR-03 stays open with errors); Reject or Return (requester is notified and can correct and resubmit); over-receipt (flagged for authorization before stock changes); partial delivery (PO stays open for the outstanding quantity).

```mermaid
flowchart TD
    A([Stock needed]) --> B["SCR-03 Create requisition"]
    B --> C{Mandatory fields complete?}
    C -->|No| B
    C -->|Yes| D[Status Pending Approval, approver notified]
    D --> E["SCR-04 Review requisition"]
    E --> F{Decision}
    F -->|Reject or Return| G[Requester notified, can correct and resubmit]
    G --> B
    F -->|Approve| H[Procurement creates PO]
    H --> I["SCR-05 Record goods receipt"]
    I --> J{Quantities match and accepted?}
    J -->|No| K[Discrepancy recorded, resolve with supplier]
    J -->|Yes| L[GRN created, stock updated, PO status updated]
    K --> L
    L --> M([Done])
```

---

## SCR-03 - Create Purchase Requisition
**Purpose:** let a Warehouse Officer request stock in a structured form so nothing is missing when the approver sees it.
**Related:** BR-02 / UC-01 / US-01 / FR-01, FR-02 / BRL-01 / UAT-01, UAT-02

```
+--------------------------------------------------------------------+
| New purchase requisition                                       [x] |
| Requisition ID: assigned on submit        Status: Draft            |
|                                                                    |
| (1) Warehouse        [ Dhaka                               v ]     |
| (2) Required date    [ dd / mm / yyyy ]                            |
|                                                                    |
| (3) Items                                                          |
|     +----+----------------------------+----------+------+          |
|     | #  | Product (SKU / name)       | Quantity | Unit |          |
|     +----+----------------------------+----------+------+          |
|     | 1  | [ search product      v ]  | [  100 ] | pcs  | (x)      |
|     | 2  | [ search product      v ]  | [      ] |      | (x)      |
|     +----+----------------------------+----------+------+          |
|     [ + Add item ]                                                 |
|                                                                    |
| (4) Business justification                                         |
|     [ Stock below reorder level for Product A         ]            |
|                                                                    |
| (5) Approver: Department Manager (assigned automatically)          |
|                                                                    |
| (6) [ Submit requisition ]   ( Save draft )   ( Cancel )           |
+--------------------------------------------------------------------+
```
**Callouts:**
1. Warehouse is the one the stock is requested for; defaults to the user's own warehouse.
2. Required date tells procurement the urgency.
3. One row per product with quantity and the unit taken from product master data; the unit is read-only.
4. The justification is mandatory, so the approver can judge the request.
5. The approver is shown so the requester knows who will decide; it cannot be edited.
6. The primary action is named by its result; the requisition ID, status "Pending Approval" and timestamp are created on submit.

**States:**
- *Default:* one empty item row.
- *Error:* a message under each missing or invalid field (empty product, quantity of zero or less, empty justification) and a summary at the top; nothing is submitted.
- *Loading:* the button shows a spinner and is disabled to prevent double submission.
- *Success:* confirmation with the new ID and status "Pending Approval".
- *Triggered from a low-stock alert:* product and warehouse are prefilled.
- *No approver found:* message that the System Administrator has been notified.

**Trade-off:** several items in one requisition (chosen) versus one product per requisition. One document is faster for the requester and gives the approver the whole need at once; the cost is that a single item cannot be rejected without returning the whole requisition. Partial approval per line was considered and left out to keep the approval step simple.
**Accessibility:** every field has a visible label; errors are written next to the field and not shown by colour alone; focus moves to the first error on submit; the item table is usable by keyboard (add and remove rows).
**Open questions:** which roles besides the Warehouse Officer may create requisitions (OQ list in [03](03-brd.md)); whether drafts are kept (shown as Save draft).

---

## SCR-04 - Review Requisition (Approval)
**Purpose:** let the Department Manager decide quickly with the information in front of them, and record the decision.
**Related:** BR-02, BR-10 / UC-02 / US-02 / FR-02, FR-03 / BRL-02, BRL-18 / UAT-03, UAT-04, UAT-13, UAT-22

```
+--------------------------------------------------------------------+
| Review requisition                                             [x] |
| (1) Requisition ID: ______   Status: Pending Approval              |
|     Requested by: Warehouse Officer, Dhaka    Submitted: dd/mm/yy  |
|     Required by: dd/mm/yy                                          |
|                                                                    |
| (2) Items                                                          |
|     # | Product        | Qty requested | Available now (Dhaka)     |
|     1 | Product A      | 100           | 40                        |
|     2 | Product B      | 20            | 5                         |
|                                                                    |
| (3) Business justification                                         |
|     Stock below reorder level for Product A                        |
|                                                                    |
| (4) History                                                        |
|     dd/mm  Submitted by Warehouse Officer                          |
|     dd/mm  Returned by Department Manager: "Add required date"     |
|     dd/mm  Resubmitted                                             |
|                                                                    |
| (5) Comments (required for Reject or Return)                       |
|     [                                                  ]           |
|                                                                    |
| (6) [ Approve ]   ( Return for correction )   ( Reject )           |
+--------------------------------------------------------------------+
```
**Callouts:**
1. Header with ID, status, requester and dates.
2. Item list with the current available stock beside the requested quantity, so the approver sees the need without opening another report.
3. The requester's justification, read-only.
4. Approval history, so returns and resubmissions are visible.
5. Comment box; it becomes mandatory when Reject or Return is chosen.
6. Three decisions. Approve changes the status to Approved and moves the requisition to Procurement. Return sends it back to the requester. Reject closes it.

**States:**
- *Default:* Approve, Return and Reject enabled.
- *Error:* choosing Reject or Return with an empty comment shows "A reason is required" next to the comment box and blocks the action.
- *Not allowed:* if the viewer is the requester or has no approval authority, the decision buttons are hidden and a message explains why; access is denied if attempted directly.
- *Already decided:* another approver has decided; the screen shows the outcome and no buttons.
- *Success:* confirmation and return to the approval list; the requester is notified.
- *Empty (approval list):* "No requisitions waiting for your approval".

**Trade-off:** show current available stock inside the review (chosen) versus show only the request. It speeds up the decision and reduces unnecessary requests, but it needs live stock data on this screen and adds a column to maintain. A separate stock link was considered and rejected because it sends the approver away from the task.
**Accessibility:** decision buttons are labelled with text, not icons; the status is written, not only coloured; the mandatory comment is announced when it becomes required; focus returns to the list after the decision.
**Open questions:** approval limits by value, department or warehouse (OQ-01); delegation when the approver is absent (PA-02).

---

## SCR-05 - Record Goods Receipt
**Purpose:** record exactly what arrived against the PO, separate good from damaged or rejected goods, and update stock by the accepted quantity only.
**Related:** BR-04 / UC-04 / US-04 / FR-06, FR-07, FR-08, FR-23 / BRL-05 to BRL-07, BRL-22 / UAT-06, UAT-07, UAT-15, UAT-16, UAT-32

```
+--------------------------------------------------------------------+
| Record goods receipt                                           [x] |
| (1) Purchase order [ PO number                     v ]  Status: Approved |
|     Supplier: ______    Warehouse: Dhaka    Received date: dd/mm/yy |
|                                                                    |
| (2) Receive items                                                  |
|  Product  | Ordered | Delivered | Accepted | Damaged | Rejected | Outstanding |
|  Product A|   100   | [  95  ]  | [  90  ] | [  5  ] | [  0  ]  |     5       |
|                                                                    |
| (3) Check: Delivered 95 = Accepted 90 + Damaged 5 + Rejected 0     |
|     Discrepancy: shortage of 5 units                               |
|                                                                    |
| (4) Stock effect                                                   |
|     Current stock 50   +  Accepted 90   =  New stock 140           |
|     Damaged 5 and rejected 0 are not added to available stock      |
|                                                                    |
| (5) Notes / reason for discrepancy                                 |
|     [ 5 damaged in transit                              ]          |
|                                                                    |
| (6) [ Submit receipt ]      ( Cancel )                             |
+--------------------------------------------------------------------+
```
**Callouts:**
1. Only active, approved POs can be selected; the supplier, warehouse and status come from the PO.
2. One row per PO line. Ordered is fixed; delivered, accepted, damaged and rejected are entered. Outstanding is calculated as ordered minus delivered.
3. A live check that delivered equals accepted plus damaged plus rejected, and a plain statement of any shortage, over-receipt or damage.
4. The effect on stock before the user submits: current stock, accepted quantity and new stock. Damaged and rejected goods are shown as excluded.
5. A note for the reason of any discrepancy, supporting follow-up with the supplier.
6. Submit creates the GRN, adds the accepted quantity to stock and updates the PO to Partially Received or Fully Received.

**States:**
- *Default:* quantity fields empty, check area hidden until values are entered.
- *Error:* a negative quantity, or quantities that do not add up, show a message beside the row and block submit.
- *Over-receipt:* delivered above ordered shows a notice "Received more than ordered: authorization required" and sends the receipt for authorization before stock changes.
- *Not allowed:* a closed, cancelled or unapproved PO cannot be selected.
- *Partial delivery:* after submit the PO shows Partially Received with the outstanding quantity.
- *Success:* GRN number, new stock and PO status are shown.

**Trade-off:** showing the stock effect before submit (chosen) versus showing it only after posting. It lets the officer catch a typing error before stock changes and builds trust in the numbers; it adds a calculation area to the screen. Separate fields for damaged and rejected were kept because the process treats them separately; one combined "not accepted" field would be simpler but loses that detail.
**Accessibility:** each quantity field is labelled by product and column; errors are text beside the row; the stock effect is plain text so it is read by assistive technology; the table can be completed using only the keyboard.
**Open questions:** over-receipt tolerance and who authorizes it (OQ-03); when a PO counts as Fully Received if units were damaged (OQ-04); where rejected and damaged goods are held (PA-03).

---

## Cross-screen notes
- **Consistency:** the same terms appear on all three screens: requisition, approved, delivered, accepted, damaged, rejected, outstanding.
- **Status words:** requisition statuses Pending Approval, Approved, Rejected, Returned; PO statuses Partially Received and Fully Received.
- **Permissions:** buttons that a role may not use are hidden or disabled with a reason.
- **Not in these screens:** PO creation and approval, transfers, adjustments and alerts follow the same layout pattern and can be wireframed next.

## Measurement hooks
| Screen | Events |
|---|---|
| SCR-03 | `requisition_started`, `requisition_validation_error` (field), `requisition_submitted` (items count), `requisition_from_alert` |
| SCR-04 | `approval_opened`, `approval_decision` (approve, return, reject), time from submission to decision, `approval_blocked_reason_missing` |
| SCR-05 | `receipt_opened`, `receipt_quantity_error`, `receipt_over_receipt_flagged`, `receipt_submitted` (ordered, delivered, accepted, damaged), time to complete |
All events carry user, role, warehouse and timestamp. The decision time feeds KPI-02 in [12](12-kpis-and-measurement.md) and receipt discrepancies feed KPI-07.

## Next steps
Stories for these screens are US-01, US-02 and US-04 in [09](09-user-stories.md); their acceptance criteria and UAT scenarios are listed above under each screen. The same sketches can be redrawn as a clickable prototype if wanted.
