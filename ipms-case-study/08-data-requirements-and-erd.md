# 08 - Data Requirements, Data Dictionary and ERD

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skill applied: technical-requirements (Data mode). Business definitions come from the source. **System field names, data types, lengths and source-to-target mappings are `TBD`** (technical team); none are invented. Entities marked **added** are needed to support requirements the source states (traceability, reconciliation) but did not model.

---

## 1. Conceptual ERD
```mermaid
erDiagram
    ROLE ||--o{ USER : assigned_to
    USER ||--o{ PURCHASE_REQUISITION : creates
    USER ||--o{ APPROVAL : decides
    PURCHASE_REQUISITION ||--|{ PR_DETAIL : contains
    PRODUCT ||--o{ PR_DETAIL : requested_in
    PURCHASE_REQUISITION ||--o{ PURCHASE_ORDER : converted_to
    SUPPLIER ||--o{ PURCHASE_ORDER : receives
    PURCHASE_ORDER ||--|{ PO_DETAIL : contains
    PRODUCT ||--o{ PO_DETAIL : ordered_in
    PURCHASE_ORDER ||--o{ GOODS_RECEIPT : fulfilled_by
    GOODS_RECEIPT ||--|{ GRN_LINE : contains
    WAREHOUSE ||--o{ GOODS_RECEIPT : receives_at
    WAREHOUSE ||--o{ INVENTORY : stores
    PRODUCT ||--o{ INVENTORY : tracked_in
    INVENTORY ||--o{ INVENTORY_TRANSACTION : changed_by
    INVENTORY ||--o{ LOW_STOCK_ALERT : triggers
    WAREHOUSE ||--o{ INVENTORY_TRANSFER : "is source of"
    WAREHOUSE ||--o{ INVENTORY_TRANSFER : "is destination of"
    INVENTORY_TRANSFER ||--|{ TRANSFER_LINE : contains
    PRODUCT ||--o{ TRANSFER_LINE : moved_in
    WAREHOUSE ||--o{ STOCK_ADJUSTMENT : adjusted_at
    PRODUCT ||--o{ STOCK_ADJUSTMENT : adjusted
    USER ||--o{ AUDIT_LOG : performs
    USER ||--o{ NOTIFICATION : receives
```
Notes: APPROVAL refers to a requisition, PO, receipt exception, transfer or adjustment through a transaction type and ID. INVENTORY_TRANSACTION, GRN_LINE, TRANSFER_LINE, LOW_STOCK_ALERT, AUDIT_LOG, NOTIFICATION and ROLE are **added**. This is a conceptual starting point; a production design needs more detailed relationships.

## 2. Data dictionary (business level)
| Entity | Attributes (business names) | Notes |
|---|---|---|
| USER | User ID, name, role, department | Source. Status (active or inactive) added |
| ROLE | Role ID, role name, permissions | Added; ties to the permission matrix in [07](07-frd-and-nfr.md) |
| PRODUCT | Product ID, SKU, name, category, unit | Source. About 500 SKUs [Source] |
| WAREHOUSE | Warehouse ID, name, location | Source. 3 warehouses [Source]; third name TBD |
| SUPPLIER | Supplier ID, name, contact information | Source. Status added |
| INVENTORY | Product ID, warehouse ID, on-hand, reserved, reorder level | Source. Available is calculated (on-hand - reserved), not stored |
| INVENTORY_TRANSACTION | Transaction ID, product, warehouse, type, quantity, reference document, user, timestamp | Added; every movement (receipt, issue, transfer, adjustment) |
| PURCHASE_REQUISITION | PR ID, requester, date, status | Source. Also warehouse, required date, justification (FR-01) |
| PR_DETAIL | PR ID, product, requested quantity | Source |
| PURCHASE_ORDER | PO ID, supplier, PR reference, status | Source. Also delivery information, order date |
| PO_DETAIL | PO ID, product, ordered quantity, unit price | Source |
| GOODS_RECEIPT | GRN ID, PO reference, warehouse, received date | Source |
| GRN_LINE | GRN ID, product, delivered, accepted, damaged, rejected quantity | Added; supports BRL-22 |
| INVENTORY_TRANSFER | Transfer ID, source, destination, status | Source |
| TRANSFER_LINE | Transfer ID, product, requested, dispatched, received, accepted quantity | Added; supports in-transit and discrepancies |
| STOCK_ADJUSTMENT | Adjustment ID, product, quantity, reason | Source. Also warehouse, status, attachments |
| APPROVAL | Transaction ID, approver, decision, timestamp | Source. Also transaction type and comments |
| LOW_STOCK_ALERT | Alert ID, product, warehouse, available at trigger, status, created time | Added |
| NOTIFICATION | Notification ID, recipient, event, status, time | Added |
| AUDIT_LOG | Entry ID, user, timestamp, entity, previous value, new value | Added; NFR-05 |

## 3. Key data requirements
| DR ID | Business field | Business definition | Mandatory? | Validation or business rule | Open question |
|---|---|---|---|---|---|
| DR-01 | SKU | Unique product code | Yes | Unique across products | Code format TBD |
| DR-02 | Unit | Unit of measure of the product | Yes | One unit per SKU; transactions use the product's unit | Conversion between units needed? |
| DR-03 | Reorder level | Available quantity at or below which an alert fires | Needed for alerts | Per product and warehouse; zero or positive | Who sets it? Default? |
| DR-04 | On-hand | Physical accepted quantity in a warehouse | Yes | Changed only by posted transactions (BRL-11) | Opening balances (PA-04) |
| DR-05 | Reserved | Quantity committed and not usable | Yes | Not above on-hand | What creates it (OQ-02) |
| DR-06 | Available (calculated) | On-hand - Reserved | Calculated | Never negative | Show negative as error |
| DR-07 | Requested, ordered quantity | Units requested or ordered | Yes | Greater than zero | Decimal quantities allowed? |
| DR-08 | Delivered, accepted, damaged, rejected | Receipt line quantities | Yes | Not negative; Delivered = Accepted + Damaged + Rejected | Treatment of rejected stock (PA-03) |
| DR-09 | Adjustment reason | Reason for a stock change | Yes | One of: damaged, expired, missing, counting discrepancy, data entry error (source 3.6); other values TBD | Free text allowed? |
| DR-10 | Status values | See section 4 | Yes | Only allowed transitions | Confirm lists |
| DR-11 | Approver, decision, timestamp | Approval record | Yes | Approver authorised; not the initiator | Delegates (PA-02) |
| DR-12 | Required date | Date stock is needed | Yes | Not before the submission date [Proposed] | Business rule on lead time |
| DR-13 | Attachment | Evidence for adjustments | Optional | Type and size limits TBD | Retention |
| DR-14 | Unit price | Price per unit on the PO | Yes | Greater than zero; currency TBD | Currency (BDT assumed? **TBD**) |

## 4. Status lists (source values in bold; others Proposed)
| Document | Statuses |
|---|---|
| Requisition | **Pending Approval**, **Approved**, **Rejected**, Returned, Cancelled |
| Purchase order | Draft, Pending Approval, Approved, Issued, **Partially Received**, **Fully Received**, Cancelled |
| Transfer | Requested, Approved, Rejected, Dispatched (in transit), Received, Closed with discrepancy |
| Stock adjustment | Pending, Approved, Rejected |
| Alert | Active, Resolved |

## 5. Checks and risks
- **Missing definitions:** discrepancy rate and stockout incident (see [12](12-kpis-and-measurement.md)); "reserved".
- **Possible duplicates in meaning:** "rejected" and "damaged" goods; "Other Issues" and "Adjustments".
- **Data quality risks:** spreadsheets with inconsistent SKU codes, units and warehouse names; multiple sources of truth today; free-text reasons.
- **Volume:** at most 500 SKUs × 3 warehouses = **1,500 inventory lines** if every SKU is stocked everywhere [Derived]; actual TBD.
- **Reference data owners:** products, suppliers, warehouses, users: owner TBD (suggest System Administrator for maintenance, business owners for content).
- **Sensitive information:** supplier contact data and user details; link to NFR-09.
- **Reconciliation:** every on-hand balance must equal opening stock plus the sum of posted inventory transactions; the movement report formula in [04](04-business-rules-catalogue.md) must balance.
- **Migration:** opening stock from warehouse spreadsheets needs a cleansing step and a physical count (PA-04); history to migrate TBD.
