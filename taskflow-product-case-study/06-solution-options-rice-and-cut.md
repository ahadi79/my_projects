# 06 - Solution Options, RICE Scoring and the Cut

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skill applied: rice-prioritization. Reach is **workspaces per 90 days**. Effort is **person-months** and is an **Assumption to validate with engineering**, not an estimate. Scores support a decision; they do not make it.

---

## Hypotheses (HYP)
| HYP ID | Hypothesis |
|---|---|
| HYP-01 | We believe a one-click Request-a-Seat for non-admin team leads will convert some wall events that currently end in a dead end, measured by seat requests per non-admin wall event and requests that lead to an upgrade. We will know we are right if a meaningful share of requests are approved and become paid seats (threshold: Target to be agreed). |
| HYP-02 | We believe showing the exact pro-rated charge before Confirm will raise checkout completion above 64.0%, measured by checkout completion rate and cost-question tickets. We will know we are right if completion rises and THM-01 tickets fall. |
| HYP-03 | We believe showing the billing impact of each role on the Roles and Permissions screen, plus offering Free Guests for external collaborators, will raise screen completion above 50.0%, measured by Roles-screen completion. |
| HYP-04 | We believe a self-serve billing-ownership transfer will reduce billing-ownership tickets, measured by THM-02 ticket volume. |
| HYP-05 | We believe auto-adding seats on invite will remove friction for existing paying teams, measured by time to seat. |
| HYP-06 | We believe the three MVP changes together will lift Seat Wall to Pro conversion by at least 5 pp (program target +8.2 pp), measured by KPI-01, without breaching the refund guardrail. |

## RICE table
| SOL ID | Solution | Hypothesis | Reach (per 90 days) | Impact | Confidence | Effort (pm) | RICE | Rank | Decision |
|---|---|---|---|---|---|---|---|---|---|
| SOL-03 | Roles and Permissions clarity + Free Guest rule (BRL-03) | HYP-03 | 6,200 (Known: clickers) | 2 (high) | 50% | 1.5 | **4,133** | 1 | Build now |
| SOL-02 | Dynamic pro-rated price preview before Confirm (BRL-02) | HYP-02 | 3,100 (Known: reached checkout) | 1 (medium) | 80% | 1.0 | **2,480** | 2 | Build now |
| SOL-01 | Request-a-Seat for non-admins (BRL-01) | HYP-01 | 4,000 (Assumption: 40% of wall events started by non-admins) | 2 (high) | 50% | 2.0 | **2,000** | 3 | Build now |
| SOL-05 | Auto-add seats on invite (usage-based auto-scaling) | HYP-05 | 2,000 (Assumption) | 3 (massive) | 30% (moonshot) | 6.0 | **300** | 4 | **Cut** |
| SOL-04 | Self-serve billing-ownership transfer | HYP-04 | 500 (Assumption, Needs data) | 0.5 (low) | 50% | 2.0 | **62.5** | 5 | Build next |

**Arithmetic (Reach × Impact × Confidence ÷ Effort):**
- SOL-03: 6,200 × 2 × 0.5 ÷ 1.5 = 6,200 ÷ 1.5 = 4,133
- SOL-02: 3,100 × 1 × 0.8 ÷ 1.0 = 2,480
- SOL-01: 4,000 × 2 × 0.5 ÷ 2.0 = 2,000
- SOL-05: 2,000 × 3 × 0.3 ÷ 6.0 = 300
- SOL-04: 500 × 0.5 × 0.5 ÷ 2.0 = 62.5

Confidence evidence in one phrase: SOL-03 50% because the funnel shows where people leave but not why; SOL-02 80% because three independent sources agree; SOL-01 50% because it rests on one interview and the non-admin share is assumed; SOL-05 30% because there is no evidence and Free workspaces have no payment method on file at the wall.

![RICE ranking](assets/03-rice-ranking.png)

**Near ties:** SOL-02 (2,480) and SOL-01 (2,000) are within 20%; treat their order as a judgment call.

**Sensitivity:**
- If SOL-03 effort doubles to 3.0 pm, its score falls to 2,067, **below SOL-02**, so ranks 1 and 2 swap. The build-now set does not change.
- If non-admins start 60% of wall events (reach 6,000), SOL-01 rises to 3,000 and ranks 2nd. If only 20% (reach 2,000), it falls to 1,000 but stays above the cut and the next item.
- Ranking of the cut and "build next" holds under both changes. What would change the plan most is the role-level funnel (it sets SOL-01's reach).

## Cut - Auto-add seats on invite (SOL-05)
**Why it sounds good:** removes all friction; "zero-click expansion".
**Why we cut it:** (1) Free workspaces have **no payment method on file** at the wall, so it cannot work for the Seat Wall problem; (2) it would raise the risk of **accidental purchases**, directly threatening the guardrail KPI-04 (1.2% baseline, must stay under 1.5%); (3) assumed 6 person-months would delay the MVP; (4) it removes admin control over spend, which mid-market buyers may require [Assumption]. It did not lose on score alone: it scores above SOL-04, and the reasons above are strategic.
**What we protect:** MVP speed and the refund guardrail.
**Revisit when:** KPI-04 stays under 1.5% for two consecutive months after full launch **and** at least a majority of seat requests (threshold: Target to be agreed) are approved unchanged, which would show approval is a rubber stamp rather than control.

## MVP line
| Line | Items |
|---|---|
| **Build now** | SOL-03 (roles clarity and Guests), SOL-02 (pro-rated preview), SOL-01 (Request-a-Seat) |
| **Build next** | SOL-04 (billing-ownership transfer): supports the ticket target but is not conversion-critical |
| **Not now** | SOL-05 (auto-add seats) |

**End-to-end check:** the build-now set covers the whole journey: an admin chooses roles and sees guests are free, sees the exact price and pays; a non-admin asks an admin, who then follows the same path. Assumed combined effort is 4.5 person-months [Assumption].
**Validation path:** the MVP is tested first by EXP-01 (see 12).
