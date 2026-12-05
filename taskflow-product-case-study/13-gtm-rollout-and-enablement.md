# 13 - Go-to-Market Rollout and Internal Enablement

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skill applied: north-star-gtm (GTM part). Phase percentages follow the common 10% to 50% to 100% shape and are **Proposed**. Durations, thresholds and owners are **TBD** unless stated.

---

## Rollout phases
| GTM ID | Phase | Audience | Entry criteria | Watch | Exit criteria | Rollback trigger |
|---|---|---|---|---|---|---|
| GTM-01 | Beta (safety check) | 10% of eligible Free workspaces, treatment only | UAT exit met (11); instrumentation live (FR-10); support macros ready; Finance sign-off on rounding and tax (OQ-06, OQ-07) | Preview vs invoice match, KPI-12, request delivery, qualitative feedback, first refund counts | No Critical or High defects; preview equals invoice in all sampled purchases; guardrails stable for the agreed period | Any preview and invoice mismatch; KPI-12 above the agreed level; KPI-04 spike above the agreed stop level |
| GTM-02 | Experiment (EXP-01) | 50% treatment versus 50% control | GTM-01 exit met | KPI-01 to KPI-09, guardrails, support volume | EXP-01 decision rule = Ship | Guardrail breach per the decision table |
| GTM-03 | Launch | 100% of Free workspaces | GTM-02 exit met | KPI-01 to KPI-04 against targets, KPI-10, KPI-11 | Metrics stable for the agreed period | Guardrail breach: return to the prior phase |

Sequence note: the 10% beta checks that the system works safely; the 50% phase is the measured test. Refund counts are small, so guardrail confidence builds across GTM-02 and GTM-03 (see 12).

## Positioning and messaging basics
- **For:** team leads and workspace admins on the Free tier who need to add people mid-project.
- **Job (JTBD-01, JTBD-02):** add a teammate without waiting, and know the price before paying.
- **One-sentence value [Proposed]:** "Add teammates when you need them: ask your admin in one click, and see exactly what you will pay before you confirm."
- **Proof points:** none yet. Claims about faster onboarding or fewer billing questions are used only **after** EXP-01 results.
- **Channels (options):** in-app prompts at the wall, email to admins, changelog, help-center article on pro-ration and Guests.

## Internal enablement
### ENB-01 - Customer Support update
- **What changed and why:** non-admins can now ask admins for a seat, roles show their billing effect, and checkout shows the exact pro-rated charge. Cost questions and "who is my admin" tickets should fall.
- **How to explain it:** the charge is (days left ÷ days in cycle) × seat price per seat; the "Due today" line is the amount charged. External collaborators can join as Free Guests (up to 5). Use the new macros and help article.
- **What to watch and where to escalate:** any case where the amount charged differs from the amount shown (escalate to Billing at once); requests stuck pending; billing-ownership transfer questions (not covered yet, SOL-04).

### ENB-02 - Sales and Customer Success update (audience **Needs Confirmation**: the brief describes a PLG model with no named sales team)
- **What changed and why:** small seat upgrades become self-serve and no longer need a conversation.
- **What to say:** adding people is faster and the price is shown upfront; larger or custom needs still come to us.
- **What to watch:** workspaces with many pending requests or many Guests may signal expansion interest or seat avoidance (KPI-11).

### ENB-03 - Finance / RevOps update
- **What changed and why:** the pro-rated preview now has to match invoices exactly; Guests add no revenue.
- **How it works:** one calculation service, round once on the line total (BRL-02, to be confirmed).
- **What to watch:** daily reconciliation of previews to invoices, refund requests (KPI-04), MRR per upgrade versus the $148 baseline.

## Launch-readiness checklist
- [ ] Open questions OQ-01 (billing model), OQ-02, OQ-06, OQ-07 answered and reflected in BRL-02
- [ ] UAT exit criteria met; Needs Clarification items closed
- [ ] FR-10 events live and audited; role-level dashboard ready
- [ ] EXP-01 plan, thresholds and stop levels approved before launch
- [ ] Support macros and help article ready; ENB-01 to ENB-03 delivered
- [ ] Billing, privacy and terms review done (STK-06, STK-09)
- [ ] Rollback tested (switch back to the control flow without losing pending requests)
- [ ] Owners and dates named for each phase (TBD today)
- [ ] Comms scheduled (in-app, email, changelog)

**Rollout risks:** see 14. If a phase fails its exit criteria, follow the Plan B in 14.
