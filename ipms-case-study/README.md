# Inventory & Procurement Management System (IPMS)

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)
## Business Requirements and Process Analysis Case Study for a Fictional Distribution Company

---

## 1. Summary
**Company:** Apex Distribution Ltd. (fictional), a mid-sized wholesale distributor with 3 warehouses across Bangladesh and about 500 SKUs.
**Problem:** requisitions arrive by email, purchase orders are manual, receiving and stock records are disconnected, adjustments are unexplained, there are no low-stock alerts, and reports are compiled by hand. Illustrative baselines: 12% monthly stock discrepancy, 3 to 5 days approval time, 2 to 3 days of reporting work per month, 15% stockout incidents among tracked SKUs.
**Solution:** a centralized system for requisition and approval, purchase orders, goods receiving, inter-warehouse transfers, stock adjustments with approval, low-stock alerts and reporting, all with an audit trail.
**What this pack adds to the supplied draft:** the draft was reviewed with the BA plugin skills. It found **20 requirement issues**, added the missing controls as **FR-18 to FR-24**, **7 stories**, **20 UAT scenarios** and **5 Proposed Additions**, and kept every source ID.

## 2. Key findings from the requirements review (see 05)
1. **ID clash:** the draft calls business rules "BR-xx", which is also the prefix for business requirements. Rules are re-labelled BRL-01 to BRL-12 with a mapping.
2. **No outbound stock process:** customer orders are out of scope, yet stock must fall when goods are sold. Without it, balances only go up (PA-01).
3. **Reserved stock is undefined:** "Available = On-hand - Reserved" cannot be built or tested until something creates a reservation (OQ-02).
4. **Approval roles are inconsistent:** the matrix names a Warehouse Manager and a Receiving Supervisor that the stakeholder list lacks; no approval limits exist.
5. **Controls without requirements:** PO approval, controlled amendment and duplicate detection appear in the process but not in the requirement list.
6. **Receiving terms are loose:** "outstanding", "damaged", "rejected" and when a PO is fully received need definitions (BRL-22, OQ-04).
7. **Priority conflict:** notifications are "Should" while alerts and approvals that depend on them are "Must".
8. **Worked numbers verified:** receipt example 50 + 90 = 140 stock, outstanding 100 - 95 = 5; movement example 500 + 90 + 40 - 25 - 60 - 5 = 540.

## 3. Contents
| # | File | BA plugin skills used |
|---|---|---|
| 01 | [Problem statement, business case, stakeholders](01-problem-statement-and-business-case.md) | business-case, stakeholders |
| 02 | [AS-IS and TO-BE process analysis](02-as-is-to-be-process-analysis.md) | process-analysis |
| 03 | [Business Requirements Document](03-brd.md) | brd |
| 04 | [Business rules catalogue and inventory quantity model](04-business-rules-catalogue.md) | brd, frd |
| 05 | [Requirements review and change log](05-requirements-review-and-change-log.md) | requirements-review |
| 06 | [Use cases](06-use-cases.md) | use-case |
| 07 | [FRD and non-functional requirements](07-frd-and-nfr.md) | frd, technical-requirements |
| 08 | [Data requirements, dictionary and ERD](08-data-requirements-and-erd.md) | technical-requirements |
| 09 | [User stories and acceptance criteria](09-user-stories.md) | user-stories |
| 10 | [UAT scenarios](10-uat-test-cases.md) | uat |
| 11 | [Management dashboard mockup](11-dashboard-mockups.md) | wireframes-funnel, kpis |
| 12 | [KPIs and measurement](12-kpis-and-measurement.md) | kpis |
| 13 | [RAID log](13-raid-log.md) | raid-log |
| 14 | [MVP scope and sprint plan](14-mvp-and-sprint-plan.md) | backlog-prioritization, agile-sprints |
| 15 | [Traceability matrix and gaps](15-traceability-matrix.md) | requirements-review |
| 16 | [Low-fidelity wireframes: requisition, approval, goods receipt](16-screen-wireframes.md) | wireframes-funnel |
| assets | [Dashboard mockup image](assets/01-dashboard-mockup.png) | n/a |

Diagrams use Mermaid (renders on GitHub, GitLab, Obsidian and VS Code with an extension).

## 4. ID scheme and traceability
Chain: **BO → BR → UC → US → FR → UAT.** Other prefixes: BRL business rule, NFR, DR data requirement, STK stakeholder, AS/TB process steps, RR review finding, PA proposed addition, OQ open question, KPI, TASK, REL release, R/A/I/D RAID item.

**Source ID mapping (nothing renumbered except business rules):**
| Source | In this pack |
|---|---|
| BO-01 to BO-06 | Same |
| FR-01 to FR-17 | Same, expanded in 07 |
| BR-01 to BR-12 (business rules) | BRL-01 to BRL-12 |
| NFR-01 to NFR-08 | Same, with status in 07 |
| US-01 to US-08 | Same; US-05 split into US-05 and US-15 |
| UAT-01 to UAT-12 | Same; UAT-13 to UAT-32 added |

**Tags:** [Source] from the supplied draft · [Illustrative] hypothetical baseline figure · [Derived] calculated · [Proposed] my suggestion, not agreed · Needs Confirmation · TBD. Targets are never invented: they read "Target to be agreed".

## 5. What is not included
- **Real data:** the company and baselines are fictional and illustrative.
- **Effort, cost and dates:** none were supplied, so the business case and sprint plan leave them TBD.
- **Clickable prototype:** the draft recommends one (for example in Figma). The wireframes in file 16 and the dashboard mockup can be redrawn as one if wanted.

## 6. Suggested portfolio description
**Inventory & Procurement Management System: Business Requirements and Process Analysis** (self-initiated conceptual case study, fictional company).
Reviewed and structured a draft requirements set for a multi-warehouse distributor: AS-IS and TO-BE process analysis, a BRD with 10 business requirements, a rules catalogue with worked inventory examples, a 20-point requirements review, 24 functional requirements, 15 user stories with acceptance criteria, a data model, three low-fidelity screen wireframes, 32 UAT scenarios, KPIs, a RAID log and an MVP sprint plan, all traced end to end.
