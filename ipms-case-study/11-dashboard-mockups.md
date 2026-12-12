# 11 - Management Dashboard Mockup

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skills applied: wireframes-funnel (low-fidelity layout), kpis. Screens for requisition, approval and goods receipt are in [16](16-screen-wireframes.md). The image and text wireframes show layout, hierarchy and controls only. **All numbers are illustrative sample data**, not the company's performance. The source KPI lists (sections 6.1 and 6.2) are used as written.

![Dashboard mockup](assets/01-dashboard-mockup.png)

---

## SCR-01 - Inventory overview dashboard
```
+----------------------------------------------------------------------+
| Inventory overview    (1) Warehouse [All v]  Product [All v]  Dates [..]|
|                                                                      |
| (2) [Total SKUs] [On-hand] [Available] [Low-stock] [Stockout]        |
|     [Adjustments] [In transit]                                       |
|                                                                      |
| (3) Stock by warehouse (bar)      (4) Low-stock watchlist (table)    |
|     on-hand vs available              SKU | WH | Avail | Reorder     |
|                                                                      |
| (5) [ Export ]   (visible to authorised users only)                  |
+----------------------------------------------------------------------+
```
**Callouts:** (1) filters by warehouse, product and date range [Source US-08]. (2) the seven KPI tiles in section 6.1. (3) comparison of on-hand and available per warehouse. (4) products at or below the reorder level, linked to a new requisition. (5) export limited to authorised users.
**States:** loading (tiles show placeholders); empty (no stock data for the filter); error (data could not load, retry); restricted (a Warehouse Officer sees only their warehouse).
**Trade-off:** one dashboard with filters (chosen) versus a separate page per warehouse (simpler per page, harder to compare).
**Accessibility:** tile labels as text; colours never the only signal of low stock.

## SCR-02 - Procurement dashboard
```
+----------------------------------------------------------------------+
| Procurement          Dates [..]  Supplier [All v]                    |
| (1) [Total requisitions] [Pending approvals] [Approved]              |
|     [Open POs] [Avg approval time] [Supplier on-time delivery]       |
| (2) Requisitions by status (bar)   (3) Open POs list (age, supplier) |
| (4) Pending approvals (click to open the approval task)              |
+----------------------------------------------------------------------+
```
**Callouts:** (1) six KPI tiles in section 6.2. (2) status mix. (3) open orders with age. (4) quick path to approve (for approvers).
**Trade-off:** show averages (simple) versus distributions of approval time (shows outliers; better for BO-02).

## KPI definitions used on the dashboards
| KPI | Definition | Source |
|---|---|---|
| Total SKUs | Number of active products | Source 6.1 |
| Total on-hand stock | Physical recorded stock | Source 6.1 |
| Available stock | On-hand less reserved stock | Source 6.1, BRL-13 |
| Low-stock items | Products at or below reorder level | Source 6.1 |
| Stockout items | Products with no available stock | Source 6.1 |
| Stock adjustments | Total adjustment transactions | Source 6.1 |
| Stock in transit | Inventory currently being transferred | Source 6.1 |
| Total requisitions | Number of submitted purchase requests | Source 6.2 |
| Pending approvals | Requisitions awaiting decisions | Source 6.2 |
| Approved requisitions | Requests cleared for procurement | Source 6.2 |
| Open purchase orders | Orders not yet fully received | Source 6.2 |
| Average approval time | Average time between submission and decision | Source 6.2 (calendar or working time **TBD**) |
| Supplier delivery performance | On-time deliveries against expected dates | Source 6.2 (expected date field needed, see DR) |

## Measurement notes
Supplier delivery performance needs an **expected delivery date** on the PO (included in "delivery information"). Average approval time needs the submission and decision timestamps recorded by FR-03. Both depend on FR-16 data.

## Movement report layout (source section 6.3)
| Opening stock | Accepted receipts | Transfer in | Transfer out | Other issues | Adjustments | Closing stock |
|---|---|---|---|---|---|---|
| 500 | +90 | +40 | -25 | -60 | -5 | **540** (illustrative) |
