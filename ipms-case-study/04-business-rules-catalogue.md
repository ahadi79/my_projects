# 04 - Business Rules Catalogue and Inventory Quantity Model

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skills applied: brd, frd and process-analysis logic. Rules BRL-01 to BRL-12 are the source's business rules (source IDs BR-01 to BR-12) re-labelled to avoid a clash with Business Requirement IDs. BRL-13 to BRL-18 are rules the source states elsewhere (sections 2.6, 3.3 to 3.6, 4, 5). BRL-19 to BRL-22 are **[Proposed]**.

---

## Part A - Rules catalogue
| Rule | Rule statement | Origin | Enforced by | Exception or note | Verified by |
|---|---|---|---|---|---|
| BRL-01 | Every purchase requisition has a unique system-generated ID | Source BR-01 | FR-01 | None | UAT-01 |
| BRL-02 | A requester cannot approve their own requisition | Source BR-02 | FR-02, FR-03 | Applies to every approval step (see BRL-20) | UAT-13 |
| BRL-03 | Only approved requisitions can become purchase orders | Source BR-03 | FR-04 | None | UAT-05 |
| BRL-04 | Every PO references an approved requisition | Source BR-04 | FR-04, FR-05 | None | UAT-14 |
| BRL-05 | Goods received are recorded against a valid purchase order | Source BR-05 | FR-06 | "Valid" = active PO; closed or cancelled POs excluded (Proposed definition) | UAT-15 |
| BRL-06 | Received quantity above ordered quantity is flagged for authorization | Source BR-06 | FR-07 | Tolerance **TBD** (see BRL-19) | UAT-16 |
| BRL-07 | Rejected or damaged goods do not increase available inventory | Source BR-07 | FR-08 | Where they are held is **TBD** (PA-03) | UAT-07 |
| BRL-08 | A transfer requires sufficient available stock at the source | Source BR-08 | FR-09 | Available means on-hand minus reserved (BRL-13) | UAT-08 |
| BRL-09 | A stock adjustment requires a reason and approval by an authorised manager | Source BR-09 | FR-11, FR-12 | None | UAT-09 |
| BRL-10 | A low-stock alert fires when available stock is at or below the reorder level | Source BR-10 | FR-13 | Boundary: equal to reorder level fires | UAT-10, UAT-24 |
| BRL-11 | Every inventory change is traceable to a user and a transaction | Source BR-11 | FR-16 | None | UAT-12 |
| BRL-12 | Cancelled or rejected transactions do not update inventory balances | Source BR-12 | FR-08, FR-10, FR-12 | None | UAT-17 |
| BRL-13 | Available Stock = On-hand Stock - Reserved Stock | Source 2.6 | FR-14, FR-24 | See Part B | UAT-18 |
| BRL-14 | Stock in transit is not counted as available at either warehouse | Source 3.5 | FR-10, FR-22 | None | UAT-19 |
| BRL-15 | The same requisition quantity cannot be converted into a PO twice; duplicate POs are detected | Source 3.3, US-03 | FR-19 | Detection criteria **TBD** | UAT-20 |
| BRL-16 | Changes to an approved PO follow a controlled amendment process | Source 3.3 | FR-19 | Amendment approval **TBD** | UAT-21 |
| BRL-17 | Duplicate active low-stock alerts are controlled until the stock situation changes | Source US-07 | FR-13 | "Changes" needs a definition (see PA-05) | UAT-25 |
| BRL-18 | Each transaction type has a defined approver (matrix below); limits by value, department, warehouse and transaction type are defined later | Source section 5 | FR-02, FR-12, FR-18 | Limits **TBD** | UAT-03 |
| BRL-19 | [Proposed] Over-receipt tolerance: up to a percentage or number of units agreed with Procurement may be accepted without authorization | Proposed | FR-07 | Value **TBD** | UAT-16 |
| BRL-20 | [Proposed] Segregation of duties: the initiator of a PO, transfer or adjustment cannot approve it | Extends BRL-02 | FR-12, FR-18 | Needs smaller-site exception rule | UAT-13 |
| BRL-21 | [Proposed] Approving a transfer reserves the quantity at the source until dispatch | Proposed | FR-24 | Resolves OQ-02 for transfers only | UAT-26 |
| BRL-22 | [Proposed] Receipt identity: Delivered = Accepted + Damaged + Rejected; Outstanding = Ordered - Delivered | Source 3.4 example | FR-07, FR-23 | Confirm treatment of damaged units (OQ-04) | UAT-06 |

## Part B - Approval matrix [Source section 5]
| Transaction | Initiator | Approver | Result |
|---|---|---|---|
| Purchase Requisition | Warehouse Officer | Department Manager | Approved / Rejected |
| Purchase Order | Procurement Officer | Procurement Manager | Approved / Rejected |
| Goods Receipt | Warehouse Officer | Receiving Supervisor, for exceptions | Accepted / Discrepancy |
| Inventory Transfer | Warehouse Officer | Operations Manager | Approved / Rejected |
| Stock Adjustment | Warehouse Officer | Warehouse Manager | Approved / Rejected |
**Gaps:** the source stakeholder list has no Warehouse Manager or Receiving Supervisor (STK-10, STK-11 **Needs Confirmation**); source FR-02 says "authorized approvers" without naming them; approval limits are not defined (OQ-01); the source flow says the PO is reviewed "if required" without a condition.

### Generic approval logic [Source section 5]
```mermaid
flowchart TD
    A([Transaction submitted]) --> B{User authorised?}
    B -->|No| C[Access denied]
    B -->|Yes| D[Route to approver]
    D --> E{Approver decision}
    E -->|Approve| F[Update status, execute action]
    E -->|Reject| G[Record rejection reason]
    F --> H[Notify initiator]
    G --> H
    H --> I[Record audit trail]
```

## Part C - Inventory quantity model
The source distinguishes physical, reserved and available stock and mentions stock in transit. The model below makes the states explicit so formulas and tests agree.

| State | Meaning | Source or proposed |
|---|---|---|
| On-hand | Physical accepted stock in a warehouse | Source |
| Reserved | Stock committed elsewhere and not free to use | Source term; **what creates a reservation is open** (OQ-02). BRL-21 proposes approved transfers |
| Available | On-hand - Reserved | Source (BRL-13) |
| In transit | Dispatched but not yet received; counted at neither warehouse as available | Source (BRL-14) |
| Damaged / rejected | Not part of available stock; location **TBD** | Source (BRL-07) |

### Worked example 1: goods receipt (source numbers)
Ordered 100; delivered 95; accepted 90; damaged 5. Opening stock 50.
- Check BRL-22: 90 + 5 + 0 = 95 delivered. ✓
- Outstanding = 100 - 95 = **5**.
- New on-hand = 50 + 90 = **140**. Damaged 5 do not enter available stock (BRL-07).
- PO status: **Partially Received** (outstanding 5 > 0).

### Worked example 2: transfer (illustrative numbers, Proposed reservation rule BRL-21)
Dhaka on-hand 200, reserved 30. Chattogram requests 40.
| Step | Dhaka on-hand | Dhaka reserved | Dhaka available | In transit | Chattogram on-hand |
|---|---|---|---|---|---|
| Start | 200 | 30 | 170 | 0 | 0 |
| Request 180 (more than available 170) | blocked by BRL-08 | | | | |
| Transfer of 40 approved | 200 | 70 | 130 | 0 | 0 |
| Dispatched | 160 | 30 | 130 | 40 | 0 |
| Received: 38 accepted, 2 damaged | 160 | 30 | 130 | 0 | 38 |
The 2 missing units are recorded as a **discrepancy for investigation** [Source US-05]; how they are written off is via an approved adjustment (Proposed).

### Worked example 3: movement reconciliation (illustrative numbers)
Closing = Opening + Accepted Receipts + Transfer In - Transfer Out - Other Issues + Adjustments
= 500 + 90 + 40 - 25 - 60 + (-5) = **540**.
"Other Issues" needs a process (PA-01).

### Worked example 4: low-stock alert
Reorder level 50. Available 52: no alert. Available 50: **alert** (equal triggers, BRL-10). Available 48: alert. A second alert for the same product and warehouse is held back until the situation changes (BRL-17; definition of "changes" is open, PA-05).
