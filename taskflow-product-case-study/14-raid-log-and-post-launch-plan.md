# 14 - RAID Log and Post-Launch Plan ("What If It Fails?")

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skills applied: raid-log and post-launch-iteration (Plan mode). Likelihood, severity, owners and dates are **TBD** unless the brief supports a rating. Mitigations are **Proposed** (Avoid, Reduce, Transfer or Accept), not agreed.

---

## Part A - RAID log
| ID | Type | Description | Business Impact | Likelihood | Severity | Owner | Mitigation or Action (Proposed) | Target Date | Status |
|---|---|---|---|---|---|---|---|---|---|
| R-01 | Risk | Requests wait with inattentive admins, so the non-admin path stalls | Lower conversion on the Request-a-Seat path | TBD | TBD | TBD | Reduce: reminders, aggregated pending list, notify all admins, show approvers | TBD | Open |
| R-02 | Risk | Teams use Guests for people who should be paid Members | Lost seat revenue | TBD | TBD | TBD | Reduce: 5-Guest limit, limited Guest permissions, monitor KPI-11 | TBD | Open |
| R-03 | Risk | Price preview differs from the invoice | Money and trust damage, refunds, tickets | TBD | High (proposed: money is involved) | TBD | Avoid: one calculation service; UAT-15; daily reconciliation | TBD | Open |
| R-04 | Risk | Showing the price earlier reveals price shock and lowers conversion | Plan B needed if price is the real barrier | TBD | TBD | TBD | Accept and test: Plan B NXT-01 | TBD | Open |
| R-05 | Risk | Easier purchase raises accidental purchases above the 1.5% guardrail | Refund cost and trust | TBD | High (proposed: named guardrail in the brief) | TBD | Reduce: explicit Confirm with total; clear copy; stop level agreed beforehand | TBD | Open |
| R-06 | Risk | EXP-01 cannot verify the refund guardrail (about 3 refunds per arm) | A harmful change may not be detected in time | TBD | TBD | TBD | Reduce: watch raw counts, stop level, confirm at GTM-02/03 | TBD | Open |
| R-07 | Risk | Admin notification emails land in spam or are missed | Requests unseen | TBD | TBD | TBD | Reduce: in-app banner (already in rule), delivery monitoring | TBD | Open |
| R-08 | Risk | Tax and currency handling are not defined at checkout | Wrong totals in some regions | TBD | TBD | TBD | Reduce: confirm scope with Finance before build | TBD | Open |
| A-01 | Assumption | All 6,200 clickers reach the Roles screen | Funnel reading | n/a | n/a | TBD (Data) | Validate with event data | TBD | Open |
| A-02 | Assumption | First Free to Pro purchase starts a new cycle (no pro-ration); pro-ration applies to Pro seat additions | Checkout design | n/a | n/a | TBD (Billing) | Confirm (OQ-01); cross-ref R-03 | TBD | Open |
| A-03 | Assumption | All $98,000 expansion MRR comes from Seat Wall upgrades at the same average ($148.19) | Sizing | n/a | n/a | TBD (Finance) | Confirm MRR definition | TBD | Open |
| A-04 | Assumption | 10,000 wall events per 90 days is steady (about 111 per day) | Test duration | n/a | n/a | TBD (Data) | Check weekly counts | TBD | Open |
| A-05 | Assumption | Upgrading bills all members per user (about 10 to 12 paid seats) | Sizing | n/a | n/a | TBD (Billing) | Confirm (OQ-02) | TBD | Open |
| A-06 | Assumption | Guests do not count toward the 10-member cap | BRL-03 | n/a | n/a | TBD (Product) | Confirm | TBD | Open |
| A-07 | Assumption | "Different domain" = not the workspace's primary or verified domain; public email providers count as different | BRL-03 | n/a | n/a | TBD (Product) | Confirm (OQ-08); cross-ref R-02 | TBD | Open |
| A-08 | Assumption | Request notifications go to all admins with billing authority | BRL-01 | n/a | n/a | TBD (Product) | Confirm (OQ-09) | TBD | Open |
| A-09 | Assumption | The 340 tickets per month relate to billing and seat flows | KPI-03 | n/a | n/a | TBD (Support) | Tag a sample | TBD | Open |
| A-10 | Assumption | Team leads have invite rights | BRL-01 | n/a | n/a | TBD (Product) | Confirm | TBD | Open |
| A-11 | Assumption | 12 interviews broadly represent the segment | Discovery | n/a | n/a | TBD (Research) | Add interviews | TBD | Open |
| A-12 | Assumption | Seat price for the formula is the list price per billing period ($15 monthly, $144 annual) | BRL-02 | n/a | n/a | TBD (Finance) | Confirm | TBD | Open |
| I-01 | Issue | Non-admin team leads hit a dead-end error today | Lost and delayed upgrades | n/a | n/a | TBD | Addressed by PR-01 | TBD | Open |
| I-02 | Issue | 340+ billing tickets per month today | Support load | n/a | n/a | TBD | Addressed by PR-06 (partly) | TBD | Open |
| I-03 | Issue | No role-level funnel data exists | Decisions rest on assumptions | n/a | n/a | TBD (Data) | PR-07; pull from existing logs first | TBD | Open |
| D-01 | Dependency | Billing and checkout engineering for the calculation service and payment flow | Core of the MVP | n/a | n/a | TBD | Engage first (STK-05) | TBD | Open |
| D-02 | Dependency | Notification service (email, in-app banner) | Request path | n/a | n/a | TBD | Confirm capacity | TBD | Open |
| D-03 | Dependency | Identity and domain data | Guest rule | n/a | n/a | TBD | Confirm availability | TBD | Open |
| D-04 | Dependency | Analytics and experiment tooling | EXP-01 | n/a | n/a | TBD (Data) | Confirm assignment and events | TBD | Open |
| D-05 | Dependency | Finance and Legal decisions on rounding, tax, refund policy and terms | BRL-02, NFR-06 | n/a | n/a | TBD | Schedule review | TBD | Open |
| D-06 | Dependency | Support enablement (macros, help article) | Launch | n/a | n/a | TBD (Support) | ENB-01 | TBD | Open |

**Hidden assumptions:** A-02, A-03, A-05, A-07 (the plan silently depends on these).
**Unowned decisions:** billing model for the first purchase; rounding and tax; whether a note is required; Guest permissions; who owns the funnel metric.
**External dependencies:** payment provider, email delivery, Finance and Legal.
**High-priority risks (proposed):** R-03 and R-05, because both involve money and one is a named guardrail.
**Issues needing escalation:** I-03 (no role-level data) blocks the key sizing input for SOL-01.
**Items needing immediate validation:** OQ-01 (Free to Pro billing model) and OQ-02 (which seats are billed at upgrade); both change the checkout design and the sizing.

---

## Part B - Risks and Next Steps (if it fails)

### Outcome scenarios (thresholds from EXP-01 in 12)
| Outcome | Signal (metric, threshold, window) | Interpretation | Next step |
|---|---|---|---|
| Win | KPI-01 up by at least 5 pp at day 14, guardrails safe | The friction hypothesis holds | Ship; GTM-03; update RICE confidence |
| Flat (powered) | KPI-01 change within 5 pp | The three changes are not the main barrier, or the hypothesis is wrong, not just the design | Read step metrics (KPI-05 to KPI-09); choose NXT-01 to NXT-03 |
| Loss | KPI-01 down | Something made the flow worse | Kill; retro; check SRM, instrumentation and the approval delay |
| Guardrail breach | KPI-04 above the agreed stop level or any preview/invoice mismatch | Safety problem | Stop; roll back; diagnose |

### Contingency experiments (each changes one variable and tests a different reason)
**NXT-01 - Price anxiety.** *Trigger:* KPI-06 improves but KPI-07 (checkout completion) improves by less than the agreed minimum (Target to be agreed) within the test window. *Plan B:* offer a **7-day free trial of extra seats** instead of immediate pro-rated billing. *Hypothesis:* upfront cost, not clarity, is the barrier. *Metric:* checkout completion and trial-to-paid conversion. *Guardrails:* KPI-04, revenue per upgrade. *We learn:* whether clarity or cost is the real blocker.
**NXT-02 - Approval friction.** *Trigger:* KPI-09 shows a low approval rate or a long median time to decision (thresholds to be agreed). *Plan B:* admin reminders, or auto-approve requests up to a set number of seats. *Hypothesis:* waiting on the admin, not the request itself, is the barrier. *Metric:* time from request to paid seat.
**NXT-03 - Discoverability.** *Trigger:* KPI-05 (click-through) stays near 62.0%. *Plan B:* show the option earlier, in the invite flow before the wall. *Hypothesis:* users do not see the path in time.
**NXT-04 - Guest abuse.** *Trigger:* KPI-11 rises sharply. *Plan B:* tighten Guest permissions or the limit. *Hypothesis:* Guests are replacing paid Members.

### Diagnosis checklist for a flat or negative result
Exposure and instrumentation correct? SRM clean? Segment differences (admin vs non-admin, workspace size)? Which funnel step moved (KPI-05 to KPI-07)? Support tickets and session replays? Was the MDE of 5 pp realistic, and was the test powered?

### Review cadence [Proposed; owners TBD]
D+1 health check, D+7 early read, D+14 primary decision (EXP-01 plan), D+30 impact review including KPI-02 and KPI-03.

### Retrospective template (to fill after results; nothing is pre-filled)
| RET ID | Expected | Happened | Why (evidence vs guess) | Decision | Change to product or process | Owner and date |
|---|---|---|---|---|---|---|
| RET-01 | Conversion up at least 5 pp | | | | | |
| RET-02 | Cost tickets fall | | | | | |
| RET-03 | Refunds under 1.5% | | | | | |
Learning-log line: decision, evidence, date.

**Re-prioritise:** after results, update confidence and reach in 06 and decide whether SOL-04 moves up or SOL-05's revisit trigger is met.
