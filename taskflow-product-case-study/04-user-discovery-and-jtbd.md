# 04 - User Discovery and Jobs To Be Done

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skill applied: user-discovery-jtbd (Synthesize mode). Quotes are only those supplied in the data pack.

---

## Evidence base
| Source | Detail | Known bias or limit |
|---|---|---|
| User interviews | n = 12 [Known] | Role split (Team Leads vs Admins) not given; selection method unknown |
| Excerpt 1 | Team Lead (end user) | One voice |
| Excerpt 2 | Workspace Admin (buyer) | One voice |
| Support logs | 28% of all Tier-1 tickets are cost questions or billing-ownership transfers | Split between the two themes not given; Tier-1 total not given |
| Funnel analytics | 90-day Seat Wall funnel | Behaviour only; no "why"; no role split |

## Support-ticket themes
| THM ID | Theme | Evidence | User impact | Notes |
|---|---|---|---|---|
| THM-01 | "How much will adding X users cost right now?" | Part of the 28% of Tier-1 tickets | Admin cannot decide; leaves cart to ask | Directly linked to missing pro-rated preview |
| THM-02 | "How do I transfer billing ownership?" | Part of the 28% of Tier-1 tickets | Nobody in the team can act on seats; links to "I don't know who the billing admin is" | Not addressed by the three brief rules |

## Insights
| INS ID | Insight | Evidence | Confidence | Implication for product |
|---|---|---|---|---|
| INS-01 | Team leads are blocked by **not knowing who can say yes**, not by price. | Team Lead excerpt (1 source) | **Low** (single source, no role split) | Test a request path that names the billing admin; get the role-level funnel |
| INS-02 | Admins do not abandon because the price is too high; they abandon because **they cannot predict the charge**, and they route to support. | Admin excerpt + 1,116 checkout drop-offs + THM-01 | **High** (3 independent sources) | Show the exact pro-rated charge before Confirm; expect tickets to fall |
| INS-03 | The Roles and Permissions screen is the biggest measured leak (3,100 of 6,200 clickers, 50.0%) and is linked to Admin/Member/Guest billing confusion. | Funnel data + annotation | **Low** (cause not independently validated) | Validate with replays and interviews before finalising the design |
| INS-04 | Two of the support themes are **information gaps the product could answer itself**. | THM-01, THM-02, both interview excerpts | **Medium** (support logs plus interviews) | Treat tickets as a design input; billing ownership may need its own fix |

## Jobs To Be Done
### JTBD-01 - Team Lead: get a teammate in without stalling the sprint
**Statement:** When I am onboarding a new developer mid-sprint and my workspace is at its 10-seat limit, I want to ask the right person for a seat without leaving my task, so I can add them before the project slows down.
**Current workaround:** Find out who the admin is (often unknown) and message them outside the product.
**Pains:** Dead-end error; unknown billing admin; waiting.
**Success looks like:** The request reaches the right admin, the lead knows it was sent, and the person is added quickly.
**Forces:** *Push:* active sprint deadline. *Pull:* a one-click request. *Anxiety:* does the admin even see it? *Habit:* messaging the admin directly.
**Segment:** PER-01 · **Evidence:** INS-01

### JTBD-02 - Workspace Admin: approve seats with a known price
**Statement:** When teammates ask to add people mid-month, I want to see exactly what I will be charged before I commit, so I can approve the spend without emailing support.
**Current workaround:** Abandon the cart and email support.
**Pains:** Cannot tell if it is a full month or the remaining days; delay.
**Success looks like:** A single number shown before Confirm that matches the invoice.
**Forces:** *Push:* teammates waiting. *Pull:* a clear price. *Anxiety:* paying for a full month by mistake. *Habit:* asking support.
**Segment:** PER-02 · **Evidence:** INS-02, THM-01

### JTBD-03 - Admin or Team Lead: bring in outsiders without paying for a seat (Hypothesis)
**Statement:** When I need an external contractor or client to join a project, I want to invite them without using a paid seat, so I am not blocked or overcharged for a short-term collaborator.
**Evidence:** None from the interviews. It follows from the Guest rule in the brief. Label: **Hypothesis**. Validate in the next interview round.

## Personas (as far as the evidence goes)
| ID | Persona | What the evidence says |
|---|---|---|
| PER-01 | Team Lead (non-admin) | Initiates the need; hits a dead end; often does not know the billing admin |
| PER-02 | Workspace Admin / billing buyer | Approves and pays; needs price clarity and role clarity |
| PER-03 | Support agent (internal) | Handles cost and billing ownership questions |

## Gaps and next research
- How many of the 12 interviews were Team Leads vs Admins?
- Does anyone mention the Roles and Permissions screen unprompted?
- How often do Free workspaces have more than one admin?
- What do external collaborators currently do (consume a seat, share a login, or get left out)?

## Decision this informs
Which of the three brief rules to build first and how to word the Roles and Permissions screen (see 06 and 09).
