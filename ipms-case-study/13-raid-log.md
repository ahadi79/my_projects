# 13 - RAID Log (Risks, Assumptions, Issues, Dependencies)

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 9 December 2026  
> **Status:** Portfolio case study (fictional company and illustrative data)

Skill applied: raid-log. Classification: Issue = has happened; Risk = might happen; Assumption = counted on but unconfirmed; Dependency = needs someone or something else. **Owners, dates, likelihood and severity are TBD** unless the source supports a rating. Mitigations are **Proposed** (Avoid, Reduce, Transfer or Accept), not agreed.

---

| ID | Type | Description | Business impact | Likelihood | Severity | Owner | Mitigation or action (Proposed) | Target date | Status |
|---|---|---|---|---|---|---|---|---|---|
| I-01 | Issue | Procurement, receiving and inventory are not integrated; stock records are separate per warehouse | Inaccurate availability; 12% discrepancy [Illustrative] | n/a | n/a | TBD | Addressed by BR-01 to BR-07 | TBD | Open |
| I-02 | Issue | Stock adjustments are manual and unexplained | Unauthorized changes | n/a | n/a | TBD | BR-06, BR-10 | TBD | Open |
| I-03 | Issue | The draft has no process for outbound stock (sales out of scope) and no definition of reserved stock | Stock balances drift; reserved formula untestable | n/a | n/a | TBD (Operations) | PA-01, OQ-02; decide before design freeze | TBD | Open |
| I-04 | Issue | Roles in the approval matrix are missing from the stakeholder list | Approval design blocked | n/a | n/a | TBD | Confirm roles (STK-10, STK-11) | TBD | Open |
| R-01 | Risk | Opening stock is loaded from inaccurate spreadsheets, so the new system starts with wrong balances | Loss of trust at go-live | TBD | High (proposed: the whole case rests on stock accuracy) | TBD | Reduce: cleanse data, physical count (PA-04), reconcile | TBD | Open |
| R-02 | Risk | Warehouse staff keep using spreadsheets and email (low adoption) | Two sources of truth persist | TBD | TBD | TBD | Reduce: involve officers in design and UAT, training, retire old files | TBD | Open |
| R-03 | Risk | Approvers are absent, so approvals take as long as today | BO-02 not met | TBD | TBD | TBD | Reduce: delegation and escalation (PA-02), notifications | TBD | Open |
| R-04 | Risk | Approval limits are never defined, so the matrix cannot be configured | Controls weak or workflow blocked | TBD | TBD | TBD | Avoid: Finance and Operations workshop before design | TBD | Open |
| R-05 | Risk | No accounting integration (out of scope) leads to double entry or mismatches with Finance | Rework; reconciliation effort | TBD | TBD | TBD | Reduce: define export and reconciliation; revisit scope later | TBD | Open |
| R-06 | Risk | Scope grows (forecasting, sales, payments) | Delay of MVP | TBD | TBD | TBD | Avoid: keep the out-of-scope list; change requests | TBD | Open |
| R-07 | Risk | Warehouse connectivity or devices are inadequate for real-time entry | Delayed postings, workarounds | TBD | TBD | TBD | Reduce: assess sites; offline plan if needed | TBD | Open |
| R-08 | Risk | Alert settings are poor (too many or too few alerts) | Alert fatigue or stockouts | TBD | TBD | TBD | Reduce: set reorder levels with Procurement; review monthly | TBD | Open |
| R-09 | Risk | Stock in transit is lost or never confirmed as received | Phantom stock | TBD | TBD | TBD | Reduce: age limit and escalation for open transfers | TBD | Open |
| A-01 | Assumption | The four baseline figures are indicative | KPIs | n/a | n/a | TBD | Measure before go-live (12) | TBD | Open |
| A-02 | Assumption | Every warehouse has users and devices at the point of work | Usability | n/a | n/a | TBD | Confirm site survey (R-07) | TBD | Open |
| A-03 | Assumption | Warehouse Manager and Receiving Supervisor roles exist | Approval design | n/a | n/a | TBD | Confirm (I-04) | TBD | Open |
| A-04 | Assumption | Reservations come from approved transfers only | Available stock formula | n/a | n/a | TBD | Confirm (OQ-02, BRL-21); cross-ref I-03 | TBD | Open |
| A-05 | Assumption | A damaged unit is not replaced inside the same PO | PO closure | n/a | n/a | TBD | Confirm (OQ-04) | TBD | Open |
| D-01 | Dependency | Master data (500 SKUs, suppliers, warehouses) cleansed and owned | All transactions | n/a | n/a | TBD | Name owners; cleansing task before UAT | TBD | Open |
| D-02 | Dependency | Approval limits and delegates from Finance and Operations | BR-02, BR-03, BR-06 | n/a | n/a | TBD | Workshop | TBD | Open |
| D-03 | Dependency | Hosting, backup and support decision from IT | NFR-03, NFR-08 | n/a | n/a | TBD | Technical session | TBD | Open |
| D-04 | Dependency | Suppliers' delivery documents and practice for damaged goods | BR-04 | n/a | n/a | TBD | Procurement to agree practice | TBD | Open |
| D-05 | Dependency | Business UAT testers available | Go-live | n/a | n/a | TBD | Schedule early | TBD | Open |

**Hidden assumptions:** A-04 (reservations), A-05 (damaged units), A-02 (connectivity).
**Unowned decisions:** approval limits; over-receipt tolerance; who owns master data; who is alert recipient; outbound stock process.
**External dependencies:** suppliers (D-04), hosting vendor if any (D-03), Finance for limits (D-02).
**High-priority risks (proposed):** R-01 (opening stock accuracy underpins every goal).
**Issues requiring escalation:** I-03 (no outbound or reservation definition) and I-04 (roles) block design; both need the Operations Manager and Senior Management.
**Items needing immediate validation:** OQ-02 (reserved stock), OQ-01 (approval limits), PA-01 (outbound).
