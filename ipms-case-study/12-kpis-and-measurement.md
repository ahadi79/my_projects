# 12 - KPIs and Measurement

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skill applied: kpis. Baselines for KPI-01 to KPI-04 are the **illustrative** figures in the source. **No targets are given, so every target is "Target to be agreed".** Unknown baselines are "Baseline needed" with a way to obtain them. Each speed KPI is paired with a quality KPI to discourage gaming.

---

| KPI ID | KPI name | Objective | What it measures | Formula | Data needed | Baseline | Target | Frequency | Type |
|---|---|---|---|---|---|---|---|---|---|
| KPI-01 | Stock discrepancy rate | BO-03 | Share of counted stock lines that differ from system records | Lines with a count difference ÷ lines counted in the period (**definition to be agreed**; could be value-based) | Cycle or full count results vs system balances | 12% [Illustrative] | Target to be agreed | Monthly | Lagging |
| KPI-02 | Requisition-to-approval time | BO-02 | Time from submission to decision | Decision timestamp - submission timestamp, averaged (calendar or working hours **TBD**) | Requisition and approval timestamps (FR-03, FR-16) | 3 to 5 days [Illustrative] | Target to be agreed | Weekly | Lagging |
| KPI-03 | Reporting preparation time | BO-06 | Staff time to produce monthly reports | Hours (days) per month spent consolidating | Time log or survey | 2 to 3 days per month [Illustrative] | Target to be agreed | Monthly | Lagging |
| KPI-04 | Stockout incident rate | BO-04 | Share of tracked SKUs with a stockout in the month | SKUs with at least one stockout ÷ tracked SKUs (**definitions of "incident" and "tracked" needed**) | Daily available-stock history | 15% [Illustrative] | Target to be agreed | Monthly | Lagging |
| KPI-05 | Low-stock alert to requisition time | BO-04 | Speed of reaction to an alert | Requisition created timestamp - alert timestamp | FR-13, FR-01 timestamps | Baseline needed (new process) | Target to be agreed | Weekly | Leading |
| KPI-06 | Duplicate or erroneous PO count | BO-02 | Procurement errors | POs cancelled or corrected for duplication or error ÷ POs issued | PO and amendment history | Baseline needed (sample current POs) | Target to be agreed | Monthly | Lagging |
| KPI-07 | Receiving discrepancy rate | BO-03 | Share of receipts with a quantity or quality difference | Receipts with a discrepancy ÷ receipts | GRN data (FR-07) | Baseline needed | Target to be agreed | Monthly | Lagging |
| KPI-08 | Unapproved or unexplained inventory changes | BO-05 | Transactions without an approved reason | Adjustments without approval or reason ÷ adjustments (target direction: none possible in the system) | Audit data | Baseline needed (sample current adjustments) | Target to be agreed | Monthly | Lagging |
| KPI-09 | Transactions with a complete audit trail | BO-05 | Traceability | Transactions with user, timestamp and values ÷ all transactions | Audit log | Not measurable today | Target to be agreed | Monthly | Lagging |
| KPI-10 | System adoption | BO-01 | Use of the system for transactions | Transactions recorded in the system ÷ total transactions (needs an estimate of off-system activity) | System counts; spot checks | Baseline needed | Target to be agreed | Monthly | Leading |
| KPI-11 | Supplier on-time delivery | BO-02 | Delivery performance | On-time receipts ÷ receipts | Expected delivery date, receipt date | Baseline needed | Target to be agreed | Monthly | Lagging |
| KPI-12 | Report availability | BO-06 | Reports available without manual work | Reports produced automatically ÷ reports required | Report inventory | Baseline needed | Target to be agreed | Quarterly | Leading |

## Pairings (quality against speed)
KPI-02 (approval time) is paired with KPI-06 and KPI-08 so faster approvals do not hide poorer decisions. KPI-05 (alert reaction) is paired with KPI-04 (stockouts). KPI-10 (adoption) is read with KPI-09 (audit completeness).

## Data availability and gaps
- **Not measurable today:** KPI-09 and KPI-05 (the data will exist only after go-live). KPI-02 depends on how dates are recorded today, if at all.
- **Baselines to establish before go-live:** a sample of 4 to 6 weeks of requisitions and approvals, one physical count of all 500 SKUs across the 3 warehouses, a list of stockouts, and a log of report preparation time.
- **Definitions to agree first:** discrepancy rate, stockout incident, tracked SKU, approval time clock.
- **Owner questions (TBD):** who owns each KPI, who signs off the baseline, who maintains reorder levels.

## AS-IS versus TO-BE comparison
| Area | AS-IS (illustrative) | TO-BE measure |
|---|---|---|
| Approval | 3 to 5 days | KPI-02 against agreed target |
| Stock accuracy | 12% discrepancy | KPI-01 against agreed target |
| Stockouts | 15% of tracked SKUs | KPI-04 against agreed target |
| Reporting | 2 to 3 days per month | KPI-03, KPI-12 |
| Traceability | Not recorded | KPI-08, KPI-09 |

These KPIs also support the BRD business objectives BO-01 to BO-06 and, if a business case is needed, the success measures in [01](01-problem-statement-and-business-case.md).
