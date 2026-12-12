# 02 - AS-IS and TO-BE Process Analysis

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skill applied: process-analysis. The source describes the current state only as a problem table, so the AS-IS flow below is **derived** from it. Steps the source does not document are marked **Unclear** or **Not documented**, never filled in.

---

## Part A - AS-IS

**Trigger:** a department or warehouse needs stock. **Start:** a request is emailed to procurement. **End:** goods are recorded and reports are compiled. **Actors:** requesters, procurement team, warehouse personnel, management. **Systems:** email, spreadsheets, separate warehouse records.

| Step | Actor | Action | System | Input → Output | Notes |
|---|---|---|---|---|---|
| AS-01 | Requester | Sends a purchase request by email | Email | Need → unstructured request | Missing information is common (source) |
| AS-02 | Procurement team | Reviews request and obtains approval | Email (assumed in source: "email communication") | Request → approval | **Unclear:** who approves and how; approval takes 3 to 5 days [Illustrative] |
| AS-03 | Procurement team | Creates a purchase order manually | Spreadsheet / documents (**unclear**) | Approved need → PO | Duplicate orders and errors (source) |
| AS-04 | Procurement team | Sends PO to supplier | **Unclear** | PO → supplier | Channel not documented |
| AS-05 | Warehouse personnel | Receives goods and records them in their own stock record | Warehouse record | Delivery → local record | Not linked to the PO |
| AS-06 | Unknown | Compares ordered with received quantities | **Unclear** | Records → discrepancy | Discrepancies surface but the method is not described |
| AS-07 | Warehouse personnel | Adjusts stock manually | Warehouse record | Count difference → changed balance | Approval and reason capture **unclear**; unexplained changes (source) |
| AS-08 | Warehouses | Inter-warehouse transfers | **Not documented** | n/a | The source describes transfers only in the future state |
| AS-09 | Warehouse / procurement | Notices low stock by observation | None | Observation → request | No alerts; stockouts (15% [Illustrative]) |
| AS-10 | Management / staff | Consolidates warehouse records into reports | Spreadsheets | Records → report | 2 to 3 days per month [Illustrative] |

```mermaid
flowchart TD
    A([Need identified]) --> B[AS-01 Email purchase request]
    B --> C[AS-02 Procurement review and approval]
    C --> D[AS-03 Manual PO creation]
    D --> E[AS-04 PO sent to supplier]
    E --> F[AS-05 Goods received, local stock record]
    F --> G[AS-06 Manual comparison with order]
    F --> H[AS-07 Manual stock adjustments]
    G --> I[AS-10 Manual report consolidation]
    H --> I
    I --> J([Management decisions, delayed])
```

### Pain points (from the source problem table)
Unstructured requests (AS-01), delayed approvals (AS-02), duplicate orders (AS-03), receipt not linked to PO (AS-05), unreliable discrepancy detection (AS-06), unexplained changes (AS-07), no alerts (AS-09), slow reporting (AS-10).

### Unclear or missing information
Approval chain and limits today; supplier selection and quotation handling; how POs reach suppliers; how transfers are done; how often counts happen; who owns each spreadsheet; how reorder levels are decided today.

### Potential inefficiencies (validate)
Re-keying between email, spreadsheet and warehouse records; waiting at approval; batching of reports; exceptions handled by email; no single owner of stock data.

### Questions to ask stakeholders
1. (Procurement Manager) Who approves requests today, and on what limits?
2. (Warehouse Officer) How is a delivery compared with the order today?
3. (Operations Manager) How are transfers requested and recorded?
4. (Finance) What do you need from procurement data, and when?
5. (All) What went wrong in the last stockout or duplicate order?

---

## Part B - TO-BE

### Step classification
| AS step | Classification | Reason |
|---|---|---|
| AS-01 Email request | **Redesign** | Replace with a structured requisition with mandatory fields |
| AS-02 Review and approval | **Automate and Simplify** | Route to the right approver; keep the approval as a control |
| AS-03 Manual PO | **Automate** | Generate from approved requisition; prevent duplicates |
| AS-04 Send PO | **Keep** | The supplier still needs the order; channel TBD |
| AS-05 Local receipt record | **Redesign** | Receive against the PO; one inventory record |
| AS-06 Manual comparison | **Automate** | System flags discrepancies |
| AS-07 Manual adjustments | **Redesign** | Keep as a control: reason, evidence, approval, audit |
| AS-08 Transfers | **Redesign (new)** | Make dispatch, transit and receipt explicit |
| AS-09 Observation | **Automate** | Alert at the reorder level |
| AS-10 Manual consolidation | **Remove** | Replaced by real-time reports from one data source |

### Improvements
| Current problem | Proposed improvement | Expected benefit (qualitative) | Risk or consideration |
|---|---|---|---|
| Unstructured requests | Mandatory fields, unique ID | Fewer follow-ups | Users may resist extra fields |
| Delayed approvals | Routing, notifications | Visible queue | Approver absence needs delegation (Proposed addition) |
| Duplicate orders | PO tied to approved requisition, duplicate check | Fewer errors | Rules for amendments needed |
| Receipt discrepancies | Receive against PO, separate accepted/damaged/rejected | Accurate stock | Over-receipt tolerance TBD |
| No stock visibility | Single inventory record per product and warehouse | One version of the truth | Opening stock load must be accurate |
| Unexplained adjustments | Reason, evidence, approval, audit trail | Traceability | Approval delays for urgent counts |
| No alerts | Reorder level alerts | Earlier replenishment | Alert noise if thresholds are poor |
| Manual reports | Dashboards and reports | Time saved | Report definitions must be agreed |

### TO-BE process (TB)
| TB step | Description | Replaces |
|---|---|---|
| TB-01 | Staff creates a purchase requisition in the system with mandatory fields | AS-01 |
| TB-02 | System assigns a unique ID, status Pending Approval, routes to the authorised approver | AS-02 |
| TB-03 | Department Manager approves, rejects or returns with comments; history recorded | AS-02 |
| TB-04 | Approved requisition moves to the procurement queue | AS-02, AS-03 |
| TB-05 | Procurement Officer selects the supplier and creates a PO from the approved requisition; duplicate check | AS-03 |
| TB-06 | Procurement Manager approves the PO where required (threshold TBD) | AS-03 |
| TB-07 | Approved PO issued to the supplier | AS-04 |
| TB-08 | Warehouse Officer opens the PO and records delivered, accepted, damaged and rejected quantities | AS-05 |
| TB-09 | System flags discrepancies, generates the GRN, adds accepted quantity to inventory, updates PO status | AS-05, AS-06 |
| TB-10 | Exceptions resolved with the supplier; receiving supervisor handles exceptions | AS-06 |
| TB-11 | Transfers: request, availability check, approval, dispatch (in transit), receipt, update | AS-08 |
| TB-12 | Stock adjustment: request with reason and evidence, approval, update, audit | AS-07 |
| TB-13 | System checks reorder levels, raises low-stock alerts, allows a requisition to be started | AS-09 |
| TB-14 | Reports and dashboards from one data source | AS-10 |

```mermaid
flowchart TD
    A([Identify stock requirement]) --> B[TB-01 Create purchase requisition]
    B --> C[TB-02 ID assigned, routed to approver]
    C --> D{TB-03 Department Manager decision}
    D -->|Reject or return| E[Reason recorded, requester notified]
    E --> B
    D -->|Approve| F[TB-04/05 Procurement creates PO, duplicate check]
    F --> G{TB-06 PO approval needed?}
    G -->|Yes| H[Procurement Manager approves]
    G -->|No| I
    H --> I[TB-07 PO issued to supplier]
    I --> J[TB-08 Supplier delivers, warehouse inspects]
    J --> K{Quantities match and accepted?}
    K -->|No| L[TB-10 Discrepancy recorded, resolve with supplier]
    L --> M
    K -->|Yes| M[TB-09 GRN, inventory updated with accepted quantity]
    M --> N[TB-13 Reorder check and alerts]
    N --> O[TB-14 Reports and dashboards]
    O --> P([Process complete])
```

### KPIs for AS-IS versus TO-BE
Requisition-to-approval time, stock discrepancy rate, stockout incidents, report preparation time, duplicate POs, receiving discrepancies. Formulas and baselines are in [12](12-kpis-and-measurement.md); baselines must be measured, not assumed.

### Risks and approvals
Controls to keep: requisition approval, PO approval, over-receipt authorisation, transfer and adjustment approval (these are controls, not waste). Removing AS-10 removes no control as long as dashboards read from the same audited data.

### Open questions
Who owns stock data after go-live? What is the PO approval threshold? How are damaged goods returned or credited by suppliers (not in the source)? How is outbound stock (customer issues) recorded when sales are out of scope? (see [05](05-requirements-review-and-change-log.md))
