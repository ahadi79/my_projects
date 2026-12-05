# 01 - Problem Statement and Business Context

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

**Tag legend used in every file:** **[Known]** = given in the case brief · **[Derived]** = calculated from Known figures (arithmetic shown) · **[Assumption]** = treated as true until confirmed · **[Proposed]** = my suggestion, not agreed · **[Needs data]** = missing fact and where to get it.

---

## 1. Company and product context [Known]
| Item | Detail |
|---|---|
| Product | TaskFlow, a fictional B2B SaaS project management and team collaboration platform |
| Model | Freemium, Product-Led Growth (PLG) |
| Free tier | Up to 10 team members |
| Pro tier | $12 per user per month billed annually, or $15 per user per month billed monthly |
| Scale | 45,000 active workspaces: 40,000 Free and 5,000 Pro |
| Target segment | Mid-market teams |

**Derived:** 40,000 + 5,000 = 45,000 workspaces (check passes). Pro is 11.1% of workspaces (5,000 ÷ 45,000).

## 2. Problem statement (as supplied)
> "Mid-market teams on TaskFlow's Free tier frequently hit their 10-seat cap during active project sprints, yet 68% abandon the upgrade flow before completing payment. Because non-admin team leads cannot initiate seat requests and the checkout screen lacks transparent pro-rated billing math, teams experience onboarding delays, costing TaskFlow an estimated $42,000 in lost monthly recurring revenue (MRR) and generating 340+ avoidable billing support tickets every month."

### 2.1 What the statement claims and how the data supports it
| Claim in the statement | Check against the data pack | Result |
|---|---|---|
| "68% abandon the upgrade flow before completing payment" | (3,100 + 1,116) ÷ 6,200 clickers = 4,216 ÷ 6,200 = **68.0%** [Derived] | Reconciles. It is 68% of workspaces that **clicked upgrade**, not of all 10,000. Of all 10,000 that hit the wall, 8,016 (**80.2%**) did not upgrade. |
| "Non-admin team leads cannot initiate seat requests" | Interview excerpt from a Team Lead (see 04) | Supported qualitatively by one source. No funnel split by role exists yet [Needs data]. |
| "Checkout lacks transparent pro-rated billing math" | Interview excerpt from an Admin; 1,116 checkout drop-offs; 28% of Tier-1 tickets are cost questions | Supported by three independent sources. |
| "$42,000 lost MRR per month" | Recovering about 20% of in-flow abandoners at about $148 each is roughly $42k per month (see 05) | Internally consistent with the +$40k MRR target. Source of the $42k estimate is not given [Needs data]. |
| "340+ avoidable billing tickets per month" | Baseline in the KPI table | Taken as Known. "Avoidable" share is not defined [Needs data]. |

### 2.2 Problem statement, restated for the case study (solution-free)
Of **10,000** Free workspaces that hit the 10-seat limit in the last 90 days, **1,984 (19.84%)** upgraded to Pro and **8,016 (80.16%)** did not. Within the upgrade flow, half of the people who start it leave on the Role and Permissions screen and another 36% of those who reach checkout leave before paying. Team leads who are not admins reach a dead end, and admins cannot predict what they will be charged. The business effect is an estimated $42,000 of new MRR not captured each month and 340+ billing support tickets each month.

## 3. Business objectives
| ID | Objective | Linked KPI | Source |
|---|---|---|---|
| PG-01 | Raise self-serve upgrade conversion from the Seat Wall | KPI-01 (North Star, NSM-01) | [Known] baseline and target from brief |
| PG-02 | Capture more expansion revenue | KPI-02 | [Known] |
| PG-03 | Reduce avoidable billing and seat support load | KPI-03 | [Known] |
| PG-04 | Do this without increasing accidental purchases | KPI-04 (guardrail) | [Known] |

KPI definitions and targets are in [12-metrics-and-experiment-plan.md](12-metrics-and-experiment-plan.md).

## 4. Scope
**In scope (this case study):** the Seat Wall experience for Free workspaces: how a team lead or admin discovers the limit, requests or buys seats, picks roles, sees the price and pays.

**Non-goals [Proposed]** (the brief states none; boundaries added to prevent scope creep):
- NG-01 No change to tier definitions or list prices ($12/$15 per user per month, 10-member Free cap).
- NG-02 No seat reduction, downgrade or refund policy redesign.
- NG-03 No automatic seat purchasing (see the cut in 06).
- NG-04 No sales-assisted or custom enterprise contracts.
- NG-05 No new payment methods or tax engine.

## 5. Stakeholders (STK register)
"Confirmed" means named in the brief. "Needs Confirmation" means inferred from the product context.

| ID | Stakeholder | Why important | Info needed from them | Decisions / approvals | Influence | Engagement approach | Status |
|---|---|---|---|---|---|---|---|
| STK-01 | Team Lead (non-admin end user) | Feels the dead end first | How they invite people, who they ask | Validates request flow | Medium | Interviews, prototype tests | Confirmed |
| STK-02 | Workspace Admin / billing buyer | Pays and approves | How they judge a charge, how they find the billing owner | Approves seat requests and spend | High | Interviews, prototype tests | Confirmed |
| STK-03 | Customer Support (Tier-1) | Absorbs 340+ tickets a month | Ticket split by theme, macros | Signs off enablement | Medium | Ticket tagging, enablement briefing | Confirmed |
| STK-04 | Product / Growth owner | Owns the funnel and metrics | Priorities, appetite for experiment | Scope, MVP line, ship decision | High | Working sessions | Needs Confirmation |
| STK-05 | Billing and Checkout engineering | Owns pro-ration math and payments | Current billing model, effort | Technical feasibility, estimates | High | Weekly technical session | Needs Confirmation |
| STK-06 | Finance / RevOps | Owns MRR definition and refunds | MRR definition, refund policy, tax | Rounding, tax, refund rules | High | Review before design freeze | Needs Confirmation |
| STK-07 | Design / UX research | Owns flows and usability | Existing components | Screen sign-off | Medium | Design reviews | Needs Confirmation |
| STK-08 | Data / Analytics | Owns events and experiment readout | Role-level funnel, event schema | Metric definitions | Medium | Instrumentation review | Needs Confirmation |
| STK-09 | Legal / Compliance | Billing terms and privacy | Terms on proration, data in request notes | Copy and terms approval | Medium | Review before launch | Needs Confirmation |
| STK-10 | External collaborators (Guests) | Affected by the Guest rule | Typical collaboration patterns | None | Low | Research sample | Needs Confirmation |

**Top 5 to engage first:** (1) STK-05 Billing engineering, because pro-ration and checkout are the highest-confidence fix and the riskiest to build; (2) STK-06 Finance/RevOps, because rounding, tax and the MRR definition affect every number; (3) STK-03 Support, because they hold the ticket evidence; (4) STK-02 Workspace Admins, because they approve spend and are the buyer; (5) STK-08 Data, because the role-level funnel is the biggest evidence gap.

**Unknowns to confirm:** who owns the funnel metric, who can approve billing copy, and whether a Sales or Customer Success team exists for Free-to-Pro accounts.
