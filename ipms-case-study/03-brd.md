# 03 - Business Requirements Document (BRD)

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)
## Inventory & Procurement Management System, Apex Distribution Ltd. (fictional)

Skill applied: brd (fixed BR-01 format). **Source used:** the supplied draft BRD v1.0 (objectives BO-01 to BO-06, functional requirement catalogue FR-01 to FR-17, business rules, scope). **Detail level:** Detailed. The draft's catalogue is regrouped into business requirements; source IDs are kept in each BR so nothing is lost. **Priority mapping:** source "Must" = High, "Should" = Medium.
**ID note:** the source labels its business rules "BR-01 to BR-12". In this pack **BR-xx means Business Requirement** (the standard chain BR → UC → US → FR). The source rules are re-labelled **BRL-01 to BRL-12** in [04](04-business-rules-catalogue.md).

---

## Business objectives [Source]
| ID | Objective | Success indicator |
|---|---|---|
| BO-01 | Centralize inventory records | All warehouse stock recorded in one system |
| BO-02 | Improve procurement efficiency | Reduced requisition-to-approval time |
| BO-03 | Improve stock accuracy | Reduced discrepancy rate from the illustrative 12% baseline |
| BO-04 | Prevent stockouts | Automated low-stock notifications |
| BO-05 | Improve operational transparency | Complete transaction and approval history |
| BO-06 | Improve reporting efficiency | Real-time inventory and procurement reports |
Targets: **Target to be agreed.** Measured after implementation against an agreed baseline.

## Scope [Source]
**In scope:** authentication and role-based access; product and supplier master data; multi-warehouse inventory; requisition submission and approval; PO generation; goods receipt; inter-warehouse transfers; stock adjustments with approval; minimum stock level configuration; low-stock notifications; inventory and procurement reporting; audit trails and approval history.
**Out of scope (initial release):** supplier payment processing; full accounting and general ledger integration; automated supplier marketplace integration; advanced demand forecasting; transportation and fleet management; customer order and sales management.

---

### BR-01 - Master Data and Role-Based Access
**Details:** The business needs one authoritative set of products, suppliers, warehouses, users and reorder levels, and every user must see and do only what their role allows (BO-01, BO-05).
**Functional Requirements:** Maintain product, supplier, warehouse and user master data; authenticate users; role-based permissions; configure reorder levels per product and warehouse.
**Stakeholders:** System Administrator, Procurement Officer, Warehouse Officer, Operations Manager, Senior Management.
**Priority:** High (scope list; source NFR-01). *Source FR: none in the catalogue (gap, see FR-20, FR-21).*

### BR-02 - Purchase Requisition and Approval
**Details:** Purchase needs must be raised in a structured form and approved before procurement, replacing email requests (BO-02).
**Functional Requirements:** Create requisitions with products, quantities, reasons and required dates; route to authorised approvers; approve, reject or return with comments; record approval history. *Source FR-01, FR-02, FR-03.*
**Stakeholders:** Requester / Department Staff, Warehouse Officer, Department Manager, Procurement Officer.
**Priority:** High

### BR-03 - Purchase Order Management
**Details:** Orders to suppliers must come only from approved requisitions, carry complete supplier, price and delivery information, and not be duplicated (BO-02, BO-05).
**Functional Requirements:** Generate POs from approved requisitions; record supplier, item, quantity, price and delivery information; PO approval where required; duplicate detection; controlled amendment after approval. *Source FR-04, FR-05; added FR-18, FR-19 from source sections 3.3 and 5.*
**Stakeholders:** Procurement Officer, Procurement Manager, Finance Officer.
**Priority:** High

### BR-04 - Goods Receiving and Inventory Update
**Details:** Received goods must be checked against the PO, and only accepted quantities may increase stock (BO-03).
**Functional Requirements:** Record received quantities against a PO; record accepted, damaged and rejected quantities separately; identify discrepancies; generate a Goods Receipt Note; update inventory with accepted quantity; update PO status. *Source FR-06, FR-07, FR-08; added FR-23.*
**Stakeholders:** Warehouse Officer, Receiving Supervisor (**Needs Confirmation**), Procurement Officer, Suppliers.
**Priority:** High

### BR-05 - Inter-Warehouse Transfers
**Details:** Stock must move between warehouses with approval, and stock in transit must not be counted as available in both places (BO-03).
**Functional Requirements:** Initiate transfer requests; check available stock at the source; approve; record dispatch and receipt; track stock in transit; record discrepancies. *Source FR-09, FR-10; added FR-22, FR-24.*
**Stakeholders:** Warehouse Officers (source and destination), Operations Manager.
**Priority:** High

### BR-06 - Stock Adjustments with Approval
**Details:** Physical differences must be corrected only through reasoned, approved and traceable adjustments (BO-03, BO-05).
**Functional Requirements:** Submit adjustment requests with reason and supporting evidence; managers approve or reject; only approved adjustments change balances. *Source FR-11, FR-12.*
**Stakeholders:** Warehouse Officer, Warehouse Manager (**Needs Confirmation**), Operations Manager.
**Priority:** High

### BR-07 - Stock Visibility Across Warehouses
**Details:** Users need one reliable view of stock by product and warehouse, distinguishing on-hand, reserved, in-transit and available stock (BO-01).
**Functional Requirements:** View stock availability by product and warehouse; calculate available stock as on-hand minus reserved. *Source FR-14.*
**Stakeholders:** Warehouse Officer, Procurement Officer, Operations Manager, Senior Management.
**Priority:** High

### BR-08 - Low-Stock Alerts and Replenishment
**Details:** The business needs early warning before stockouts so replenishment starts in time (BO-04).
**Functional Requirements:** Configurable reorder level; alert when available stock reaches or falls below it; notify designated procurement staff; allow starting a requisition from the alert; control duplicate active alerts. *Source FR-13.*
**Stakeholders:** Procurement Officer, Warehouse Officer, Operations Manager.
**Priority:** High

### BR-09 - Reporting and Dashboards
**Details:** Management needs current inventory and procurement information without manual consolidation (BO-06).
**Functional Requirements:** Inventory overview and procurement dashboards; inventory movement report; filters by warehouse, product and date range; export for authorised users. *Source FR-15 and source section 6.*
**Stakeholders:** Operations Manager, Senior Management, Finance Officer.
**Priority:** High

### BR-10 - Audit Trail, Approval History and Notifications
**Details:** Every inventory change and approval must be traceable, and users must be told when action is needed (BO-05).
**Functional Requirements:** Audit trail of transactions and approvals (user, timestamp, previous and new values); notifications of pending approvals and status changes. *Source FR-16 (Must), FR-17 (Should).*
**Stakeholders:** All users, Finance Officer, Internal audit (**Needs Confirmation**), Senior Management.
**Priority:** High for the audit trail; Medium for notifications as stated in the source (see the conflict noted in [05](05-requirements-review-and-change-log.md), RR-04).

---

## Assumptions, Open Questions and Proposed Additions
### Assumptions
- A-01 The illustrative baselines are indicative only.
- A-02 Each warehouse has users and devices able to use the system at the point of work (**TBD**).
- A-03 Roles named in the approval matrix (Warehouse Manager, Receiving Supervisor) exist or will be created (**Needs Confirmation**).

### Proposed Additions (not agreed)
| ID | Addition | Reason |
|---|---|---|
| PA-01 | Goods issue (outbound stock reduction) | Customer orders are out of scope, yet stock must decrease when goods leave; the source's movement report has "Other Issues" |
| PA-02 | Approval delegation and escalation | Approval time is a stated pain point; absence of an approver would stall requests |
| PA-03 | Supplier return or credit for rejected and damaged goods | The flow says "Resolve with Supplier" but no requirement supports it |
| PA-04 | Opening stock load and initial stock count | The phases mention data migration; opening balances are essential to stock accuracy |
| PA-05 | Alert logic that also considers quantity already on open POs | Prevents repeated alerts and over-ordering |

### Open Questions
| ID | Question | Owner |
|---|---|---|
| OQ-01 | What are the approval limits (value, department, warehouse, transaction type)? | TBD (Finance, Operations) |
| OQ-02 | What creates reserved stock when customer orders are out of scope? | TBD (Operations) |
| OQ-03 | What over-receipt tolerance applies? | TBD (Procurement) |
| OQ-04 | When is a PO "Fully Received" if some units are damaged (are they replaced)? | TBD (Procurement) |
| OQ-05 | Who initiates a transfer: source or destination warehouse? | TBD (Operations) |
| OQ-06 | Who are the designated recipients of low-stock alerts? | TBD (Procurement) |
| OQ-07 | Is the Warehouse Manager a separate role from the Operations Manager? | TBD |
| OQ-08 | How should "stock discrepancy rate" and "stockout incident" be defined? | TBD (Operations) |

## Priority summary
| BR | Title | Priority | Source FR |
|---|---|---|---|
| BR-01 | Master Data and Role-Based Access | High | none (gap) |
| BR-02 | Purchase Requisition and Approval | High | FR-01, 02, 03 |
| BR-03 | Purchase Order Management | High | FR-04, 05 |
| BR-04 | Goods Receiving and Inventory Update | High | FR-06, 07, 08 |
| BR-05 | Inter-Warehouse Transfers | High | FR-09, 10 |
| BR-06 | Stock Adjustments with Approval | High | FR-11, 12 |
| BR-07 | Stock Visibility Across Warehouses | High | FR-14 |
| BR-08 | Low-Stock Alerts and Replenishment | High | FR-13 |
| BR-09 | Reporting and Dashboards | High | FR-15 |
| BR-10 | Audit Trail, Approval History and Notifications | High / Medium | FR-16, FR-17 |

**Sign-off (template):** Senior Management sponsor (TBD), Operations Manager (TBD), Procurement Manager (TBD), Finance Officer (TBD), Mirza Anto Ahadi Nur (Business Analyst, author).
