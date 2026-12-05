# TaskFlow Seat Wall Upgrade: Product Case Study

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)
## Problem Statement, Mock Data Pack and Solution Design for a Fictional B2B SaaS

---

## 1. One-page summary
**Product:** TaskFlow, a fictional B2B SaaS project management tool on a freemium PLG model (Free up to 10 members; Pro $12 per user per month billed annually or $15 monthly; 45,000 workspaces: 40,000 Free, 5,000 Pro).
**Problem:** of **10,000** Free workspaces that hit the 10-seat "Seat Wall" in 90 days, only **1,984 (19.84%)** upgraded. 68.0% of those who started the upgrade flow left before paying. Non-admin team leads reach a dead end, admins cannot read the roles screen or predict the pro-rated charge. Estimated cost: **$42,000 of new MRR per month** and **340+ billing tickets per month**.
**Finding:** most of the loss is friction, not unwillingness to pay. The Roles and Permissions screen loses **50.0%** of clickers (3,100) and checkout loses **36.0%** of arrivals (1,116).
**Proposed solution (MVP):** Request-a-Seat for non-admins (140-character note, email and in-app banner), role clarity with Free Guests (up to 5, no paid seat), and a dynamic daily pro-rated price shown before Confirm.
**Cut:** auto-adding seats on invite (no payment method at the wall, accidental-purchase risk, effort).
**Target:** conversion 19.8% to 28.0% in 3 months (+8.2 pp, about +$40.5k MRR per month), tickets 340 to under 150, refunds kept under 1.5%.
**Validation:** EXP-01, a 50/50 test by workspace: 1,017 workspaces per arm to detect +5 pp, 3 weeks of enrolment plus a 14-day outcome window.

## 2. Findings from checking the supplied data
1. The funnel reconciles: 3,800 + 3,100 + 1,116 + 1,984 = 10,000.
2. The "68%" is a share of the 6,200 clickers, not of all 10,000. Overall, 80.2% did not upgrade.
3. 1,116 ÷ 10,000 is 11.16% (rounds to 11.2%, the pack says 11.1%).
4. +8.2 pp is +41% relative, about +820 upgrades per 90 days. At the implied $148.19 per upgrade ($98,000 ÷ 661 upgrades per month) that is about $40.5k per month, consistent with the +$40k target and the $42k loss estimate.
5. A Free workspace has no billing cycle, yet pro-ration appears at checkout. This is the most important open question (OQ-01).
6. The 28% ticket share and the 340 tickets per month have different denominators; the interviews are not split by role.

## 3. Contents
| # | File | BA plugin skills used |
|---|---|---|
| 01 | [Problem statement and business context](01-problem-statement-and-business-context.md) | stakeholders, brd |
| 02 | [Mock data pack, derived figures, integrity check](02-mock-data-pack.md) | kpis |
| 03 | [Funnel and root cause analysis](03-funnel-and-root-cause-analysis.md) | wireframes-funnel, root-cause-analysis |
| 04 | [User discovery and JTBD](04-user-discovery-and-jtbd.md) | user-discovery-jtbd |
| 05 | [Opportunity sizing](05-opportunity-sizing.md) | opportunity-sizing |
| 06 | [Solution options, RICE and the cut](06-solution-options-rice-and-cut.md) | rice-prioritization |
| 07 | [Product Requirements Document](07-prd.md) | prd |
| 08 | [Business rules, FRD and NFR](08-business-rules-and-requirements.md) | frd, use-case |
| 09 | [Flows and wireframes](09-flows-and-wireframes.md) | wireframes-funnel |
| 10 | [User stories](10-user-stories.md) | user-stories |
| 11 | [UAT scenarios](11-uat-scenarios.md) | uat |
| 12 | [Metrics, North Star, experiment plan](12-metrics-and-experiment-plan.md) | kpis, north-star-gtm, ab-test-plan |
| 13 | [GTM rollout and enablement](13-gtm-rollout-and-enablement.md) | north-star-gtm |
| 14 | [RAID log and post-launch plan](14-raid-log-and-post-launch-plan.md) | raid-log, post-launch-iteration |
| 15 | [Traceability, assumptions, open questions](15-traceability-and-open-questions.md) | requirements-review logic |
| assets | [Funnel](assets/01-funnel.png), [Where the 10,000 went](assets/02-where-10000-went.png), [RICE ranking](assets/03-rice-ranking.png) | n/a |

Diagrams use Mermaid (renders on GitHub, GitLab, Obsidian, VS Code with an extension).

## 4. How to read the tags
**[Known]** from the brief · **[Derived]** calculated, arithmetic shown · **[Assumption]** believed until confirmed · **[Proposed]** my suggestion, not agreed · **[Needs data]** missing fact. IDs are fixed and traceable: PG goals, PER personas, JTBD, INS insights, THM ticket themes, RC root causes, SZ sizing, SOL options, HYP hypotheses, PR product requirements, BRL business rules, FR/NFR requirements, US/EP stories, UAT scenarios, KPI/NSM metrics, EXP experiments, GTM phases, ENB enablement, R/A/I/D RAID items, OQ open questions, IR information required.

## 5. What is not included
- **Competitor teardown:** no competitors were named and facts would need sourcing. It can be added with verified, cited sources.
- **Real data:** everything is mock. Effort estimates, non-admin share, ticket split and guest rules are assumptions marked as such.

## 6. Skills this case study demonstrates
Problem framing and data reconciliation, funnel and root cause analysis, user research synthesis, opportunity sizing with units, RICE with an explicit cut, PRD writing, business rule specification with worked examples, FRD and NFR, user stories and UAT, North Star and guardrail metrics, A/B test design with sample size, rollout and enablement, RAID and contingency planning, and traceability.
