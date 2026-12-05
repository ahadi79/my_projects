# 07 - Product Requirements Document (PRD): TaskFlow Seat Wall Upgrade Experience

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skill applied: prd (Full PRD, Detailed). Known facts, assumptions, proposed additions and information required are kept separate. Detailed rule behaviour is in [08](08-business-rules-and-requirements.md).

---

## 1. Header
| Field | Value |
|---|---|
| Product / feature | TaskFlow, Seat Wall upgrade experience for Free workspaces |
| Version / status | 1.0, draft for review |
| Source | Case brief, mock data pack (02), discovery (04), sizing (05), RICE (06) |
| Detail level | Detailed |
| Key assumptions | A-01 to A-12 (see 15). The 140-character note, email plus in-app banner, the pro-ration formula and the 5-Guest limit are **Constraints from the brief** |

## 2. Summary
Mid-market Free workspaces that reach the 10-seat cap mostly fail to upgrade: only 19.84% of 10,000 wall events in 90 days became Pro. Non-admin leads hit a dead end, admins are unsure of roles and of the pro-rated charge. This PRD defines the changes (Request-a-Seat, role and Guest clarity, a pro-rated price preview) intended to lift conversion toward 28.0% in three months while keeping accidental refunds under 1.5% of upgrades.

## 3. Problem, opportunity and why now
**Problem:** see [01](01-problem-statement-and-business-context.md) section 2.2.
**Opportunity (SZ-01):** +8.2 pp conversion = 820 extra upgrades per 90 days = 273 per month × $148.19 = about **$40.5k new MRR per month** [Derived; A-03]. Low/High: $19.8k / $59.3k per month. Most sensitive to the size of the lift.
**Why now:** estimated $42,000 per month of MRR not captured and 340+ billing tickets per month [Known]. Competitor/market triggers: **Information Required** (IR-09).

## 4. Target users and JTBD
| ID | User | Job (see 04) |
|---|---|---|
| PER-01 | Team Lead (non-admin) | JTBD-01: ask for a seat without leaving the task |
| PER-02 | Workspace Admin / billing buyer | JTBD-02: see the exact charge before committing |
| PER-03 | Support agent (internal) | Answer cost and billing questions faster |
| External collaborator | Free Guest (secondary) | JTBD-03: **Hypothesis** only |

## 5. Goals and non-goals
| ID | Goal | Metric |
|---|---|---|
| PG-01 | Raise Seat Wall to Pro conversion | KPI-01 (NSM-01) |
| PG-02 | Capture more expansion MRR | KPI-02 |
| PG-03 | Cut avoidable billing and seat tickets | KPI-03 |
| PG-04 | Keep accidental purchases flat | KPI-04 (guardrail) |

Non-goals **[Proposed]**: NG-01 no change to tiers or prices; NG-02 no seat reduction or refund policy redesign; NG-03 no automatic seat purchasing; NG-04 no sales-assisted enterprise contracts; NG-05 no new payment methods or tax engine.

## 6. Success metrics
| ID | Metric | Baseline | 3-month target |
|---|---|---|---|
| NSM-01 / KPI-01 | Self-serve upgrade conversion from Seat Wall | 19.8% [Known] | 28.0% [Known] |
| KPI-02 | Net new expansion MRR | $98,000 per month | $138,000 per month |
| KPI-03 | Billing and seat-related tickets | 340 per month | under 150 per month |
| KPI-04 | Involuntary refund requests (guardrail) | 1.2% of upgrades | under 1.5% |

Input metrics and definitions: [12](12-metrics-and-experiment-plan.md).

## 6a. Constraints from the brief [Known]
1. Non-admin at the 10-user cap can send a one-click seat request with a note of at most **140 characters**.
2. The request notifies the Workspace Admin by **email and an in-app banner**.
3. Mid-cycle seats are billed **daily pro-rated**: Remaining Days ÷ Total Days × Seat Price, **shown before Confirm**.
4. External collaborators with a **different email domain** can be **Free Guests**, up to **5 per workspace**, without using a paid seat.

## 7. User journeys and wireframes
Funnel finding: friction at the Roles screen (50.0% loss) and checkout (36.0% loss) ([03](03-funnel-and-root-cause-analysis.md)). Flows FLW-01 (admin) and FLW-02 (non-admin) and screens SCR-01 to SCR-04 are in [09](09-flows-and-wireframes.md).

## 8. Product requirements
Priority is **Proposed** (from the RICE and MVP line in 06).

### PR-01 - Ask for a seat when blocked
**Requirement:** A non-admin who hits the 10-user cap can send a seat request to the Workspace Admin from the point where they are blocked, with a short note.
**Rationale:** Removes the dead end for PER-01 (JTBD-01, RC-01); serves PG-01.
**Users:** PER-01
**Priority:** Must (Proposed)
**Hypothesis:** HYP-01
**Acceptance signals:** Blocked non-admin sees a request option instead of a dead-end error; a request with a 140-character note is accepted and one with 141 is not; the admin receives an email and an in-app banner.
**Related:** BRL-01, FR-01 to FR-03, SCR-01, US-01, US-02, KPI-01

### PR-02 - Show who can approve
**Requirement:** A blocked non-admin can see which people in the workspace can approve seats.
**Rationale:** Interview: "I don't even know who the billing admin is" (RC-03, INS-01).
**Users:** PER-01
**Priority:** Should (Proposed Addition)
**Hypothesis:** HYP-01
**Acceptance signals:** The request screen names the approver(s); a workspace with several admins shows all who will be notified.
**Related:** BRL-05, FR-11, US-04

### PR-03 - Admin decides on seat requests
**Requirement:** A Workspace Admin can review pending seat requests and approve or decline them, and approval leads directly into the upgrade and checkout steps.
**Rationale:** Without it a request is a dead letter (JTBD-02).
**Users:** PER-02
**Priority:** Must (Proposed)
**Hypothesis:** HYP-01
**Acceptance signals:** Pending requests appear in the banner and a list; approve opens roles and checkout prefilled; decline notifies the requester and nothing is charged.
**Related:** BRL-04, FR-04, SCR-02, US-03

### PR-04 - Understand roles and their cost
**Requirement:** When choosing roles, the user sees what each role (Admin, Member, Guest) means for billing before continuing.
**Rationale:** 3,100 of 6,200 clickers (50.0%) leave at this screen (INS-03, RC-05).
**Users:** PER-02
**Priority:** Must (Proposed)
**Hypothesis:** HYP-03
**Acceptance signals:** Each role option shows whether it uses a paid seat; Roles-screen completion rises above 50.0% in the experiment.
**Related:** BRL-03, FR-05, SCR-03, US-06, KPI-06

### PR-05 - Invite external collaborators as Free Guests
**Requirement:** A workspace can invite up to 5 external collaborators, identified by a different email domain, as Free Guests that do not use a paid seat.
**Rationale:** Avoids charging for short-term collaborators (JTBD-03, Hypothesis).
**Users:** PER-01, PER-02
**Priority:** Must (Proposed)
**Hypothesis:** HYP-03
**Acceptance signals:** A different-domain invite offers a Guest option; a sixth Guest is blocked with a clear message; a Guest does not change the paid seat count.
**Related:** BRL-03, FR-06, US-05, KPI-11

### PR-06 - Know the exact charge before confirming
**Requirement:** Before the user confirms, the checkout shows the amount to be charged now, calculated by the daily pro-rated rule, and what it will be at the next renewal, updating as seats or period change.
**Rationale:** Checkout loses 36.0% of arrivals; 28% of tickets are about cost (INS-02, RC-04).
**Users:** PER-02
**Priority:** Must (Proposed)
**Hypothesis:** HYP-02
**Acceptance signals:** Displayed amount equals the invoiced amount in 100% of test cases; checkout completion rises above 64.0%; cost-question tickets fall.
**Related:** BRL-02, FR-07 to FR-09, SCR-04, US-07, US-08, KPI-07

### PR-07 - Measure the funnel by role
**Requirement:** The Seat Wall funnel can be measured end to end by user role, with experiment variant recorded.
**Rationale:** Role split is the biggest evidence gap (RC-08).
**Users:** Product, Data
**Priority:** Must (Proposed)
**Hypothesis:** None
**Acceptance signals:** Every stage in 03's event list fires with workspace ID, role and variant; funnel counts reconcile to billing records.
**Related:** FR-10, US-09

## 9. Non-functional requirements [Proposed]
Accuracy of the price preview against the invoice, response time of the preview, accessibility, notification delivery, privacy of request notes, auditability. Full list: NFR-01 to NFR-08 in [08](08-business-rules-and-requirements.md).

## 10. Options considered and cut; scope and release plan
Ranked options and the cut are in [06](06-solution-options-rice-and-cut.md). **Cut:** SOL-05 auto-add seats (reason: no payment method at the wall, accidental-purchase risk, effort; revisit trigger in 06).

| Release | Scope |
|---|---|
| MVP | PR-01 to PR-07 (journey is end to end for both admin and non-admin) |
| Next | SOL-04 billing-ownership transfer |
| Later / not now | SOL-05 auto-add seats |

## 11. Experiment and rollout plan
EXP-01: 50/50 test by workspace on Seat Wall conversion. Rollout GTM-01 to GTM-03 and enablement ENB-01 to ENB-03 in [13](13-gtm-rollout-and-enablement.md). Details in [12](12-metrics-and-experiment-plan.md).

## 12. Dependencies and constraints
Billing/checkout engineering (pro-ration), notification service (email, banner), identity and domain data (Guest rule), analytics pipeline, Support enablement, Finance/Legal for rounding, tax and terms. Owners **TBD**. Constraints: section 6a.

## 13. Risks and contingencies
See the RAID log and Plan B in [14](14-raid-log-and-post-launch-plan.md). Top concerns: pro-ration preview not matching the invoice, accidental purchases breaching the 1.5% guardrail, Guest rule cannibalising paid seats, requests stalling with admins.

## 14. Assumptions
A-01 to A-12 (listed in 15). Most important: A-02 (Free to Pro starts a new billing cycle), A-03 (average MRR per upgrade is about $148.19), A-06 (Guests do not count toward the 10 cap).

## 15. Open questions
OQ-01 to OQ-12 with owner **TBD** (listed in 15). Most urgent: OQ-01 (does pro-ration apply at the Free to Pro purchase?) and OQ-02 (which seats are billed at upgrade).

## 16. Proposed additions (not agreed)
PR-02 (show approvers), BRL-04 (request lifecycle and reminders), BRL-05 (approver visibility), aggregated pending requests so an admin can buy several seats at once, and an audit trail (FR-12).

## 17. Information Required
| # | Missing fact | Blocks |
|---|---|---|
| IR-01 | Role-level funnel (admin vs non-admin) | 03, 06 (SOL-01 reach), 12 |
| IR-02 | Billing model for a Free to Pro purchase (new cycle or pro-rated?) | PR-06, BRL-02 |
| IR-03 | Which seats are billed at upgrade (all members or only seats above 10) | 05, PR-06 |
| IR-04 | Definition of Net New Expansion MRR | 05, KPI-02 |
| IR-05 | Ticket volume by theme (cost vs ownership transfer) | KPI-03 |
| IR-06 | Rounding, tax and currency rules | BRL-02 |
| IR-07 | Guest permissions and how the workspace domain is determined | BRL-03 |
| IR-08 | Engineering effort estimates | 06 |
| IR-09 | Competitor seat-limit handling (verified) | 03 / 05 |
| IR-10 | Time window used for "upgraded" in the baseline | KPI-01, EXP-01 |
