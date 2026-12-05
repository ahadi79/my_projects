# 12 - Metrics, North Star and Experiment Plan

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skills applied: kpis, north-star-gtm (North Star part) and ab-test-plan. Baselines and targets for KPI-01 to KPI-04 are **given in the brief**. All others are marked **Baseline needed** or **Target to be agreed**.

---

## NSM-01 - Self-serve upgrade conversion from the Seat Wall
**Definition (given):** workspaces that complete a Pro upgrade ÷ Free workspaces that hit the 10-seat Seat Wall, in the same 90-day cohort. **Baseline 19.8%, 3-month target 28.0% (+8.2 pp).** Window for "upgraded" is not stated (**IR-10**); EXP-01 proposes 14 days.
**Why it reflects value:** a conversion means a team removed the blocker and got its teammate working.
**Leads revenue because:** each conversion adds about $148 of MRR (Derived).
**Honest limits:** a conversion rate can be gamed (fewer people counted at the wall) or inflated by accidental purchases. It is therefore always read with KPI-04.
**Proposed refinement (not agreed):** consider "wall workspaces whose invited teammate is **active within 7 days**" as a value-based North Star later (KPI-10).

## KPI table
| KPI ID | KPI name | Objective | Formula | Data needed | Baseline | Target | Frequency | Type |
|---|---|---|---|---|---|---|---|---|
| KPI-01 | Seat Wall upgrade conversion (NSM-01) | PG-01 | Upgraded ÷ wall workspaces | Billing and event data | 19.8% [Known] | 28.0% [Known] | Weekly | Lagging |
| KPI-02 | Net new expansion MRR | PG-02 | New MRR from upgrades per month | Billing | $98,000 per month [Known] | $138,000 per month [Known] | Monthly | Lagging |
| KPI-03 | Billing and seat-related tickets | PG-03 | Tickets tagged billing or seat per month | Support system | 340 per month [Known] | under 150 per month [Known] | Weekly | Lagging |
| KPI-04 | Involuntary refund requests (guardrail) | PG-04 | Refund requests for accidental purchases ÷ upgrades | Billing, Support | 1.2% [Known] | under 1.5% [Known] | Weekly | Lagging |
| KPI-05 | Upgrade click-through | PG-01 | Clicked upgrade ÷ wall events | Events | 62.0% [Derived] | Target to be agreed | Weekly | Leading |
| KPI-06 | Roles screen completion | PG-01 | Reached checkout ÷ clicked upgrade | Events | 50.0% [Derived] | Target to be agreed | Weekly | Leading |
| KPI-07 | Checkout completion | PG-01 | Paid ÷ reached checkout | Events | 64.0% [Derived] | Target to be agreed | Weekly | Leading |
| KPI-08 | Seat request rate | PG-01 | Requests ÷ non-admin wall events | Events | Baseline needed (new) | Target to be agreed | Weekly | Leading |
| KPI-09 | Request approval rate and median time to decision | PG-01 | Approved ÷ decided; median hours | Events | Baseline needed (new) | Target to be agreed | Weekly | Leading |
| KPI-10 | Seats active within 7 days of purchase | PG-01 | Active seats ÷ purchased seats at day 7 | Product usage | Baseline needed | Target to be agreed | Monthly | Lagging |
| KPI-11 | Guests per workspace and Guest-to-paid ratio (cannibalisation guardrail) | PG-02 | Guests ÷ paid seats | Workspace data | Baseline needed | Target to be agreed | Monthly | Leading |
| KPI-12 | Checkout error rate (guardrail) | PG-04 | Failed checkouts ÷ checkout attempts | Payments | Baseline needed | Target to be agreed | Daily | Leading |

**Target arithmetic:** 28.0% needs about 45.2% of the 6,200 clickers to pay (28 ÷ 62), against 32.0% today (1,984 ÷ 6,200). One illustrative route: Roles completion 50% to 65% and checkout completion 64% to 70% gives 62% × 65% × 70% = 28.2%. This is a route, not a forecast. Request-a-Seat would add to the first step.
**Ticket target:** 340 to under 150 is a drop of at least 190, which is 55.9%.
**Data gaps:** KPI-08 to KPI-12 do not exist today. The ticket split between cost questions and billing ownership transfer is needed to know whether SOL-04 is required for KPI-03.

---

## EXP-01 - MVP Seat Wall experience versus today's flow
| Field | Plan |
|---|---|
| Hypothesis (HYP-06) | If we ship the MVP (roles and Guest clarity, pro-rated price preview, Request-a-Seat) to Free workspaces that hit the Seat Wall, then conversion will rise by at least 5 pp from 19.8%, because it removes role confusion, price opacity and the non-admin dead end |
| Control / Treatment | Control: current flow. Treatment: SCR-01 to SCR-04 with BRL-01 to BRL-05 |
| Unit, eligibility, split | **Workspace** (teammates share one experience). Eligible: Free workspaces on their **first** Seat Wall hit during the test. Excluded: internal and test accounts, workspaces already in a sales conversation (if any, TBD). Split 50/50, assignment persists |
| Primary metric (baseline, MDE) | Upgrade within **14 days** of first Seat Wall hit (Proposed window). Baseline 19.8%. **MDE 5 pp absolute** (Proposed; program target is 8.2 pp) |
| Secondary metrics | KPI-05, KPI-06, KPI-07, KPI-08, KPI-09, tickets per 100 wall workspaces (baseline about 10.2, approximate), results also read at 7 and 30 days |
| Guardrails | KPI-04 under 1.5%; KPI-12; billing tickets; KPI-11 |
| Sample size and duration | See below |
| Instrumentation and checks | FR-10 events live and audited before launch; A/A or event audit; SRM check; novelty check |

**Why one bundled test:** the three changes sit in one journey and only about 111 workspaces reach the wall per day, so testing each alone would take many weeks. **Trade-off:** the test shows the combined effect. The secondary step metrics (KPI-06 for roles, KPI-07 for checkout, KPI-08 and KPI-09 for requests) show which part is working. Isolated follow-up tests are possible later.

### Sample size and duration (defaults: alpha 0.05 two-sided, power 80%; fixed horizon)
Formula: n per arm ≈ 16 × p × (1 - p) ÷ δ², with p = 0.198, so 16 × 0.198 × 0.802 = 2.5407.
| MDE (absolute) | n per arm | Total | Days at about 111 per day | Full weeks (minimum 14 days) |
|---|---|---|---|---|
| 8.2 pp (program target) | 2.5407 ÷ 0.006724 = 378 | 756 | 6.8 | 2 weeks |
| **5 pp (chosen)** | 2.5407 ÷ 0.0025 = **1,017** | 2,034 | 18.3 | **3 weeks (21 days)** |
| 4 pp | 2.5407 ÷ 0.0016 = 1,588 | 3,176 | 28.6 | 5 weeks |
| 3 pp | 2.5407 ÷ 0.0009 = 2,824 | 5,648 | 50.8 | 8 weeks |
**Plan:** enrol for **3 weeks** (about 2,333 workspaces, about 1,167 per arm), then wait **14 more days** for the last cohort's outcome window. The final read is about **5 weeks** after launch. Eligible volume assumes the steady rate in A-04; recheck with live counts.
**Guardrail power warning:** at about 231 upgrades in control and about 289 in treatment, refunds at 1.2% are only about 3 per arm. EXP-01 **cannot statistically verify** KPI-04. The guardrail is watched as raw counts with a pre-agreed stop level (Target to be agreed) and confirmed at larger volume in GTM-02 and GTM-03.

### Quality checks
- **SRM:** chi-square test of the observed split against 50/50 (stop and investigate if clearly off).
- **Novelty and primacy:** compare week 1 against week 3.
- **Interference:** randomising by workspace avoids teammates seeing different flows.
- **Delay effect:** Request-a-Seat adds an approval step, so the 14-day window matters; also read 7 and 30 days.
- **Multiple comparisons:** one primary metric; secondary metrics labelled exploratory; segments (admin vs non-admin, workspace size) declared in advance.
- **No peeking:** decision at the planned end only.

### Decision rules (written before launch)
| Result | Decision | Next step |
|---|---|---|
| Primary up by at least 5 pp, guardrails safe | **Ship** | Phased rollout (13) |
| Primary up, a guardrail degraded | **Iterate** | Find the trade-off (for example confirm-step copy) before rollout |
| Flat within MDE, adequately powered | **Kill or iterate** | Review step metrics; run Plan B (14) |
| Flat, underpowered | **Inconclusive** | Extend or rerun with a larger effect or a bigger bet |
| Primary down | **Kill** | Retro; revisit hypotheses |
| Guardrail breach (stop level agreed beforehand) | **Stop early** | Roll back and diagnose |

**Risks to validity:** wrong baseline window; seasonality; one-off sprints or campaigns; non-admin share unknown; billing model unresolved (OQ-01); instrumentation gaps.
