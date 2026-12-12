# 01 - Problem Statement, Business Case and Stakeholders

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skills applied: business-case, stakeholders, root-cause-analysis logic. Source: the supplied draft case study "Inventory & Procurement Management System (IPMS)".

**Tag legend (all files):** **[Source]** stated in the supplied document · **[Illustrative]** hypothetical figure given in the source, not real performance · **[Derived]** calculated, arithmetic shown · **[Proposed]** my suggestion, not agreed · **[Needs Confirmation]** inferred, to be validated · **TBD** unknown.

---

## 1. Company background [Source]
Apex Distribution Ltd. (fictional) is a mid-sized wholesale distribution company with **three warehouses** across Bangladesh. It distributes about **500 SKUs** to retailers and corporate customers. Procurement and inventory are run through **spreadsheets, email and disconnected record-keeping**. Dhaka and Chattogram appear as example warehouses in the source; the third warehouse is not named (**TBD**).

## 2. Problem statement [Source]
Procurement, goods receiving and inventory management are not integrated into one system. Purchase requests arrive by email, warehouse staff keep separate stock records, and management relies on manually consolidated reports.

| Business problem | Operational consequence |
|---|---|
| Unstructured purchase requisitions | Missing information and delayed approvals |
| Manual purchase order creation | Duplicate orders and procurement errors |
| Disconnected receiving records | Discrepancies between ordered and received quantities |
| No centralized stock visibility | Inaccurate stock availability across warehouses |
| Manual stock adjustments | Unauthorized or unexplained inventory changes |
| No automated low-stock alerts | Delayed replenishment and potential stockouts |
| Manual reporting | Delayed management decisions and poor traceability |

## 3. Business impact: baseline figures [Illustrative]
These are hypothetical assumptions for the case study, not real company performance.
| Baseline | Value | Definition status |
|---|---|---|
| Monthly stock discrepancy rate | 12% | Definition needed (what is counted: SKU-warehouse lines, units or value?) |
| Average purchase approval time | 3 to 5 days | Start and end points needed (submission to decision?) |
| Monthly reporting preparation time | 2 to 3 days | Whose time and which reports? |
| Estimated monthly stockout incidents among tracked SKUs | 15% | "Tracked SKUs" and "incident" need definitions |

Targets are not given in the source. Everywhere in this pack they are written **"Target to be agreed"**.

## 4. Root-cause view
The seven problems share three underlying causes. Each is **Plausible** from the source and needs validation (see [02](02-as-is-to-be-process-analysis.md) questions):
- **RC-01 (Process):** no single structured path from need to receipt, so each step is handled in a different place (email, spreadsheet, personal record).
- **RC-02 (Data):** no single source of truth for stock, so every warehouse and report disagrees.
- **RC-03 (Control):** no enforced approval or traceability, so changes are unexplained.
Not yet evidenced: the volume of transactions, who currently approves what, and how discrepancies are found today.

## 5. Proposed solution and objective [Source]
A centralized **Inventory and Procurement Management System (IPMS)** covering: (1) purchase requisition and approval, (2) purchase order creation and management, (3) goods receiving and inventory updates, (4) inter-warehouse transfers, (5) stock adjustments and low-stock alerts, (6) reporting, monitoring and approval workflows.
**Business objective:** a controlled, transparent and traceable procurement and inventory process that improves stock accuracy, reduces manual work and supports timely operational decisions.

---

## 6. Business case
**Executive summary:** the problem is documented qualitatively and four illustrative baselines exist, but **no costs, volumes or financial benefits are given**, so no ROI is calculated. The case supports moving to a requirements baseline and cost estimate, not yet a funding decision. Confidence: medium on the problem, low on value.

| Section | Content |
|---|---|
| Business problem | Section 2 |
| Current impact | Four illustrative baselines (section 3); financial impact **Information Required** |
| Desired outcome | One system of record for stock, structured and approved procurement, traceable changes, real-time reports |
| Stakeholders affected | Section 7 |

### Options
| Option | Description | Basis |
|---|---|---|
| OPT-01 Do nothing | Keep email, spreadsheets and manual reports | Known state. Problems in section 2 continue; as the business expands (source: processes "increasingly difficult to manage"), they are expected to worsen. No evidence of rate |
| OPT-02 Minimum change | Standard requisition form, one shared stock sheet, approval by email template | [Proposed alternative] |
| OPT-03 Proposed solution | Build the IPMS described in the source | [Source] |
| OPT-04 Packaged alternative | Configure an existing inventory/ERP module | [Proposed alternative]; capabilities and costs **Needs verification** |

| Option | Business value | Cost | Risk | Complexity | Time to value | Strategic alignment |
|---|---|---|---|---|---|---|
| OPT-01 | Low (none of the 7 problems addressed) | TBD (no spend) | TBD | Low | n/a | Low |
| OPT-02 | Medium (structure, still manual) | TBD | TBD | Low | TBD | Medium |
| OPT-03 | High (addresses all 7 problems) | TBD | TBD | TBD | TBD | High |
| OPT-04 | TBD | TBD | TBD | TBD | TBD | TBD |
Ratings appear only where the problem table supports them; everything else is TBD.

### Benefits, costs, risks
- **Quantified benefits:** none can be quantified from the data supplied.
- **Qualitative:** BEN-01 fewer ordering errors; BEN-02 faster approvals; BEN-03 one view of stock; BEN-04 traceable changes; BEN-05 less manual reporting.
- **Strategic:** supports growth to more warehouses and SKUs (source NFR-07).
- **Costs (categories, amounts TBD):** one-time (design, build, data migration, training, testing) and recurring (hosting, support, licences); internal and external split TBD.
- **Key risks:** see [13](13-raid-log.md).
- **Dependencies:** master-data cleansing, approval limits from Finance, hosting decision.
- **Implementation considerations:** phased delivery (see [14](14-mvp-and-sprint-plan.md)), opening stock load, training.
- **Success measures:** [12](12-kpis-and-measurement.md).

### Known Facts / Assumptions / Estimates / Information Required
- **Known Facts:** 3 warehouses, about 500 SKUs, spreadsheet/email operations, 7 listed problems, scope list (source).
- **Assumptions:** illustrative baselines are indicative; warehouse staff have network access at the point of use (**TBD**).
- **Estimates:** none provided.
- **Information Required:** transaction volumes per month; users per role; costs and budget; approval thresholds; current tools; baseline definitions.

**Data to collect before a final recommendation:** volumes, baseline definitions, cost quotes for OPT-03 and OPT-04, and the owner of each approval step. A recommendation for OPT-03 would change if OPT-04 meets the in-scope list at lower cost.

---

## 7. Stakeholders (STK register)
"Confirmed" = listed in the source stakeholder table. "Needs Confirmation" = appears in the source flows or approval matrix but not in the stakeholder list, or inferred.

| ID | Stakeholder / Role | Why important | Info needed | Decisions / approvals | Influence | Engagement approach | Status |
|---|---|---|---|---|---|---|---|
| STK-01 | Requester / Department Staff | Initiates requests | Current request habits, data they have | Creates requisitions | Low | Interviews, walkthrough | Confirmed |
| STK-02 | Department Manager | Approves requisitions | Approval criteria and limits | Approves, rejects, returns | Medium | Interviews | Confirmed |
| STK-03 | Procurement Officer | Creates purchase orders | Supplier selection practice, quotation handling | Selects supplier, creates PO | Medium | Interviews, workshops | Confirmed |
| STK-04 | Procurement Manager | Supervises procurement | PO approval thresholds | Approves purchase orders | High | Workshops | Confirmed |
| STK-05 | Warehouse Officer | Daily user of stock, receipt, transfer, adjustment | Current stock records and counting practice | Records receipts, transfers, adjustments | Medium | Observation, interviews, UAT | Confirmed |
| STK-06 | Finance Officer | Monitors procurement spend | Approval limits, accounting boundary | Financial review (scope TBD) | High | Review sessions | Confirmed |
| STK-07 | Operations Manager | Oversees inventory operations | Exception policy | Approves designated exceptions, transfers | High | Workshops | Confirmed |
| STK-08 | System Administrator | Configures users and master data | Role model, master data ownership | Permissions, configuration | Medium | Technical sessions | Confirmed |
| STK-09 | Senior Management | Sponsor, uses KPIs | Targets, reporting needs | Scope, budget, targets | High | Steering updates | Confirmed |
| STK-10 | Warehouse Manager | Appears as stock adjustment approver in the matrix | Adjustment authority | Approves stock adjustments | Medium | Interviews | Needs Confirmation |
| STK-11 | Receiving Supervisor | Appears as approver for receipt exceptions | Exception rules | Accepts or resolves discrepancies | Medium | Interviews | Needs Confirmation |
| STK-12 | Suppliers (external) | Deliver goods, resolve discrepancies | Delivery documents, return practice | None in system (scope: no marketplace) | Low | Via Procurement | Needs Confirmation |
| STK-13 | IT / hosting and support | Runs the system | Hosting, backup, support model | Technical approval | Medium | Technical sessions | Needs Confirmation |
| STK-14 | Internal audit / compliance | Uses audit trail | Audit expectations, retention | Control acceptance | Medium | Review | Needs Confirmation |

**Top 5 to engage first:** (1) Procurement Manager and Operations Manager: they define approval authority; (2) Warehouse Officers: they define what stock states exist on the floor; (3) Finance Officer: approval limits and the accounting boundary; (4) System Administrator / IT: master data and permissions; (5) Senior Management: targets and sponsorship.
**Unknowns to confirm:** whether STK-10 and STK-11 are separate roles from STK-07 and STK-05; who owns master data; who is the sponsor.
