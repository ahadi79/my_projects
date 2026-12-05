# 05 - Opportunity Sizing

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skill applied: opportunity-sizing. Every input is tagged and every figure states its unit and time basis. A competitor teardown is **not included**: no competitors were named and competitor facts would need verification (see the offer at the end).

---

### SZ-01 - Recover Seat Wall upgrades lost to friction
**Opportunity:** Free workspaces that hit the 10-seat limit leave the upgrade flow because of role confusion, price opacity and a dead end for non-admins. Evidence: the 90-day funnel (02), two interview excerpts and a support-ticket theme.
**Model:** Seat Wall events × lift in conversion × average new MRR per upgrade × periods.

| Input | Value | Unit / time basis | Basis | Source or rationale |
|---|---|---|---|---|
| Seat Wall events | 10,000 | workspaces per 90 days (about 3,333 per month) | Known | Funnel data |
| Baseline conversion | 19.84% (stated as 19.8%) | share of wall events, within an unstated window | Known | Funnel data |
| Target lift | +8.2 percentage points | absolute, within 3 months | Known | KPI target 28.0% |
| Average new MRR per upgrade | $148.19 | per upgrade, recurring monthly | Derived (assumption A-03) | $98,000 ÷ (1,984 ÷ 3) |
| Event rate stays steady | about 111 per day | per day | Assumption A-04 | No seasonality given |
| Monthly churn of new MRR | not available | per month | Needs data | Finance / billing data |
| Build cost | not available | one-time | Needs data | Engineering (see 06 for assumed effort) |

**Calculation (base case):**
1. 10,000 × 8.2 pp = **820 extra upgrades per 90 days**, which is 820 ÷ 3 = **273.3 per month**.
2. 273.3 × $148.19 = **$40,504 of new MRR per month** (about $40.5k). This matches the $40k MRR target and the $42k loss estimate.
3. Each month's extra cohort is worth $40,504 × 12 = **$486,048 per year** of recurring revenue (before churn).
4. If the lift holds, new MRR **adds up each month**: after 12 months of cohorts, about 12 × $40,504 = **$486,048 of added MRR**, an ARR run-rate of about **$5.83M** (before churn, upper bound).

Check of the stated loss: recovering the whole in-flow abandoner pool would be 4,216 ÷ 3 = 1,405 workspaces per month × $148.19 = about $208,250 per month. The stated $42,000 is **about 20%** of that, so the case assumes roughly one in five abandoners is recoverable.

| Scenario | What changes | New MRR per month | Annualised value of one month's cohort |
|---|---|---|---|
| Low | +4.0 pp lift (400 upgrades per 90 days) | $19,758 | $237,097 |
| Base | +8.2 pp (target) | $40,504 | $486,048 |
| High | +12.0 pp (1,200 upgrades per 90 days) | $59,274 | $711,290 |

**Average MRR sensitivity (base lift):** at $120 per upgrade (10 seats × $12) the base case is $32.8k per month; at $165 (11 seats × $15) it is $45.1k per month.
**Sensitivity:** the result moves most with the **lift in conversion**. The A/B test (EXP-01) narrows it. Second is the **average MRR per upgrade**, which depends on how many seats are billed at upgrade (open question OQ-02).
**Why now:** evidence from the brief only: an estimated $42,000 per month is being lost, 340+ avoidable tickets per month, and 25% of Free workspaces hit the wall in 90 days. Competitor or market triggers: **Needs data**.
**Payback:** **Needs data** (no build cost supplied). Do not use the effort figures in 06 as a cost.

### Cost side: support tickets
340 tickets per month → under 150 is **at least 190 fewer tickets per month**. Value per ticket: **Needs data** (Support cost per contact). No $ figure is claimed.

### Unit and basis checks (done)
- Monthly vs annual: figures above are labelled; $98k and $138k are **per month**.
- Lift is **absolute** (+8.2 pp), equal to +41% relative (8.2 ÷ 19.8).
- Recurring, **incremental** (extra over baseline). No overlap with other opportunities in this pack.

**Decision line:** the opportunity is large enough to proceed to prioritisation and an experiment. The answer would change if the role-level funnel shows most of the loss is intent (RC-07), if average MRR per upgrade is far from $148, or if new MRR churns quickly.

**Offer:** a verified 3-competitor teardown (for example Asana, Trello, ClickUp seat handling) can be added if you want it; each claim would be sourced.
