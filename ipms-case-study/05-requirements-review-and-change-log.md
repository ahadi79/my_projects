# 05 - Requirements Review and Change Log

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skill applied: requirements-review (Quality mode). The supplied draft BRD v1.0 was reviewed against clarity, completeness, consistency, testability, ambiguity and vague wording. **The original business intent is not changed**; improvements add clarity, and where a value is needed the pack writes `[TBD - confirm with stakeholder]` rather than inventing one. Source IDs are kept.

---

## Findings (only items with issues)
| ID | Requirement or section | Issue found | Why it matters | Suggested improvement | Clarification needed | Handled in this pack |
|---|---|---|---|---|---|---|
| RR-01 | Source "BR-01 to BR-12" business rules | The prefix BR is also the standard prefix for Business Requirements | Traceability chain BR → UC → US → FR becomes ambiguous | Re-label rules BRL-xx and give a mapping | None | [04](04-business-rules-catalogue.md) |
| RR-02 | Stakeholders vs approval matrix | Matrix names Warehouse Manager and Receiving Supervisor; the stakeholder table does not. "Department Manager" approves requests raised by Warehouse Officers: which department? | Unclear approval authority blocks workflow design | Add roles or merge with existing ones | Are Warehouse Manager and Operations Manager the same role? | STK-10, STK-11 marked Needs Confirmation; OQ-07 |
| RR-03 | FR-09, section 3.5, US-05 | FR-09: "authorized users initiate"; section 3.5: the receiving warehouse submits; US-05: a Warehouse Officer "transfers stock" | Unclear who creates a transfer | State initiator and who dispatches | Source or destination initiates? | OQ-05; FR-09 written with both options flagged |
| RR-04 | FR-17 (Should) vs FR-13, US-02, US-07 | Notifications are "Should", but alerts (Must) and requester notifications in US-02 depend on them | Priorities contradict | Raise notification delivery needed by FR-13 and US-02 to Must; keep optional channels as Should | Which channels (in-app, email, SMS)? | FR-17 split in [07](07-frd-and-nfr.md) |
| RR-05 | FR-04, FR-05 vs section 3.3, section 5, US-03 | Section 3.3 and the matrix require PO approval, controlled amendment and duplicate detection; no FR covers them | Controls described but not required | Add FRs | PO approval threshold? | FR-18, FR-19 |
| RR-06 | Section 2.6 (available stock) | Reserved stock is defined but no requirement says what creates a reservation; customer orders are out of scope | Formula cannot be implemented or tested | Define the source of reservations | What is reserved today? | BRL-21 (Proposed), OQ-02, FR-24 |
| RR-07 | Scope, section 6.3 | Customer order and sales are out of scope, yet closing stock includes "Other Issues" and stockout KPIs need stock to fall when goods are sold | Stock balances would drift with no outbound process | Add goods issue or define a boundary with the sales process | How does stock reduce on a sale today? | PA-01 |
| RR-08 | Section 3.4, FR-07, BRL-07 | "Discrepancy", "rejected", "damaged" and "outstanding" are used without full definitions; PO closure and replacement of damaged units are undefined | Wrong PO status and stock | Define identities and closure rule | Are damaged units replaced or credited? | BRL-22, OQ-04, PA-03 |
| RR-09 | BRL-06 (BR-06) | "Flagged for authorization": by whom, and what tolerance? | Cannot be tested | Add tolerance and authoriser | Tolerance and role? | BRL-19, OQ-03 |
| RR-10 | NFR-02, 03, 06, 07, 08 | "Agreed normal load", "99.5% monthly availability" (hours not stated), "minimal training", "additional warehouses and SKUs" (no figures), backup "scheduled" (no frequency, RPO or RTO) | Vague terms cannot be verified | Use placeholders for numbers | Load, hours, growth, RPO and RTO? | [07](07-frd-and-nfr.md) NFR table with Needs Validation |
| RR-11 | FR-02, US-03, US-05 | "Authorized approvers", "designated approver", "required approval workflow" are undefined | Routing rules unknown | Reference the matrix and limits | Limits and delegates? | BRL-18, OQ-01, PA-02 |
| RR-12 | FR-13, US-07 | Alert uses available stock only and ignores quantity on open POs; "duplicate active alerts are controlled" and "designated users" are unclear | Repeat alerts and over-ordering | Define alert states and recipients | Who receives; when does an alert reset? | BRL-17, PA-05, OQ-06 |
| RR-13 | FR-14, FR-16, FR-17 | No user story covers stock availability view, audit trail view or notifications | Requirements with no story or test | Add stories | None | US-12, US-14, US-13 |
| RR-14 | US-05 | One story with 8 criteria covering request, approval, dispatch, transit and receipt | Too large to deliver and test in one sprint | Split | None | US-05 split into US-05 and US-15 |
| RR-15 | Section 1.3 baselines | Baseline figures have no definitions; no targets | KPIs cannot be measured or compared | Define each metric | Counting method, window, scope? | [12](12-kpis-and-measurement.md) |
| RR-16 | Section 7 data requirements | Missing entities: goods receipt lines, transfer lines, inventory transaction ledger, audit log, notification, role and permission, attachments | Cannot support traceability and reconciliation | Add entities | None | [08](08-data-requirements-and-erd.md) |
| RR-17 | Section 3.1 flow | No loop for rejected or returned requisitions, no PO approval step, no actors or swimlanes; the label "BPMN-style" overstates it | Incomplete process | Redraw with decisions and actors | None | [02](02-as-is-to-be-process-analysis.md) |
| RR-18 | Section 12 (Figma, MySQL, Power BI) | Technology choices appear as a stack | Solution prescribed before requirements and budget are agreed | Treat as Proposed options | Constraints? | README (optional extension) |
| RR-19 | UAT-06 title vs section 8.1 | The table says "Receive 90 accepted units against 100 ordered"; the detailed test delivers 95 and accepts 90 | Scenario description does not match its steps | Align description | None | UAT-06 and UAT-32 in [10](10-uat-test-cases.md) |
| RR-20 | US-01, FR-01, stakeholder table | Requester is "Requester / Department Staff", FR-01 says "Users", US-01 says Warehouse Officer | Unclear who can create requisitions | Name the roles that may create | Which roles? | FR-01 note; OQ list |

**Counts by type:** Consistency 5 (RR-01, 02, 03, 04, 20); Completeness 6 (RR-05, 06, 07, 13, 16, 17); Ambiguity 4 (RR-08, 09, 12, 15); Vague terms 2 (RR-10, 11); Story size 1 (RR-14); Solution-prescribing 1 (RR-18); Testability 1 (RR-19).
**Fix first:** RR-07 (no outbound stock process), RR-06 (reserved stock undefined), RR-02 (approval roles). These can be resolved by the Operations Manager and Senior Management.
**No material issue found:** source FR-01, FR-04, FR-05, FR-08, FR-10, FR-11, FR-15; rules BR-01, BR-03, BR-04, BR-07, BR-09, BR-11, BR-12.

## Change log: source draft v1.0 to this pack
| Change | Detail |
|---|---|
| Re-labelled business rules | Source BR-01..12 → BRL-01..12 (same text) |
| Added business requirements | BR-01..BR-10 group the 17 source FRs under business needs |
| Added FRs | FR-18 to FR-24 for controls the source describes but did not number |
| Added stories | US-09 to US-15 |
| Added rules | BRL-13 to BRL-18 (stated elsewhere in the source) and BRL-19 to BRL-22 (Proposed) |
| Added data entities | Section 7 of [08](08-data-requirements-and-erd.md) |
| Added UAT | UAT-13 to UAT-32; UAT-01..12 preserved |
| Proposed additions | PA-01 to PA-05; none treated as agreed |
| Not changed | Business objectives BO-01..06, scope lists, stakeholders STK-01..09, approval matrix, source worked numbers |
