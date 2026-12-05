# 02 - Mock Data Pack

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

This file holds the supplied mock data exactly as given, followed by derived figures and a data-integrity check. All data is fictional.

---

## A. Upgrade funnel, last 90 days [Known]
| Stage | Count | Share of 10,000 |
|---|---|---|
| Free workspaces that hit the 10-seat limit ("Seat Wall") | 10,000 | 100% |
| Clicked "Upgrade to Add Seats" | 6,200 | 62% |
| Abandoned on the Role and Permissions screen (confused about Admin vs Member vs Guest billing) | 3,100 | 31% |
| Reached Payment Checkout but dropped off (unclear pro-rated charges) | 1,116 | 11.1% as supplied |
| Successfully upgraded to Pro | 1,984 | 19.8% |

![Funnel](assets/01-funnel.png)
![Where the 10,000 went](assets/02-where-10000-went.png)

## B. Qualitative research (n = 12 interviews) [Known]
- **Team Lead (end user):** "When I try to invite a new developer, I just get a dead-end error message telling me to contact my Workspace Admin. Half the time, I don't even know who the billing admin is."
- **Workspace Admin (buyer):** "If I add 3 people mid-month, I can't tell if I'm being charged for the full month or just the remaining days. I abandon the cart to email support first."
- **Support logs:** 28% of all Tier-1 support tickets are "How much will adding X users cost right now?" or "How do I transfer billing ownership?"

## C. Target success metrics [Known]
| Category | Metric | Baseline | 3-month target |
|---|---|---|---|
| North Star | Self-serve upgrade conversion (from Seat Wall) | 19.8% | 28.0% (+8.2 pp) |
| Revenue impact | Net new expansion MRR | $98,000 per month | $138,000 per month (+$40k) |
| Operational efficiency | Billing and seat-related support tickets | 340 per month | under 150 per month (-55%) |
| Guardrail | Involuntary refund requests (accidental purchases) | 1.2% of upgrades | under 1.5% (keep flat) |

## D. Key business rules [Known]
1. **Request-a-Seat trigger:** a non-admin who hits the 10-user cap can submit a one-click seat request with a 140-character note (example: "Need Sarah for the Q3 launch"). It notifies the Workspace Admin by email and an in-app banner.
2. **Pro-ration logic:** seats added mid-cycle are billed on a daily pro-rated basis: Remaining Days in Cycle ÷ Total Days in Cycle × Seat Price, displayed dynamically before the user clicks Confirm.
3. **Guest vs Member rule:** external collaborators with a different email domain can be invited as Free Guests (up to 5 per workspace) without consuming a paid seat.

Specifications for these rules are in [08-business-rules-and-requirements.md](08-business-rules-and-requirements.md).

---

## E. Derived figures (arithmetic shown)
| # | Figure | Calculation | Result |
|---|---|---|---|
| D1 | Step conversion: wall to click | 6,200 ÷ 10,000 | 62.0% |
| D2 | Step conversion: click to checkout | 3,100 ÷ 6,200 | 50.0% (so 3,100 left at Roles and Permissions) |
| D3 | Step conversion: checkout to paid | 1,984 ÷ 3,100 | 64.0% (so 1,116 left at checkout, 36.0% of those reaching it) |
| D4 | Overall conversion | 1,984 ÷ 10,000 | 19.84% |
| D5 | Never clicked | 10,000 - 6,200 | 3,800 (38.0%) |
| D6 | In-flow abandoners | 3,100 + 1,116 | 4,216, which is 68.0% of 6,200 clickers |
| D7 | Wall events per month | 10,000 ÷ 3 | about 3,333 per month, about 111 per day |
| D8 | Upgrades per month | 1,984 ÷ 3 | about 661 per month |
| D9 | Implied average expansion MRR per upgrade | $98,000 ÷ 661.3 | **about $148.19** per month |
| D10 | Implied seats per upgrade | $148.19 ÷ $15 and ÷ $12 | about 9.9 to 12.3 paid seats |
| D11 | Target upgrades in 90 days | 28.0% × 10,000 | 2,800, which is +816 versus 1,984 |
| D12 | Relative lift in the target | 8.2 ÷ 19.8 | +41% relative (+8.2 pp absolute) |
| D13 | Ticket reduction | (340 - 150) ÷ 340 | 55.9%, so "under 150" means at least -56% |
| D14 | Wall events as share of Free base | 10,000 ÷ 40,000 | 25% of Free workspaces in 90 days |
| D15 | Tickets per 100 wall workspaces (approximate) | 340 ÷ 3,333 × 100 | about 10.2 (assumes all 340 relate to this flow) |

**One feasible route to 28.0% (illustrative, not a forecast):** keep click-through at 62%, lift Roles and Permissions completion from 50% to 65% and checkout completion from 64% to 70%. Then 62% × 65% × 70% = 28.2%, or 2,821 upgrades from 10,000.

## F. Data-integrity check
| # | Finding | Action |
|---|---|---|
| 1 | Funnel stages sum to 10,000: 3,800 + 3,100 + 1,116 + 1,984 = 10,000 | None, reconciles |
| 2 | 1,116 ÷ 10,000 = 11.16%, which rounds to 11.2%, not 11.1% | Use 11.16% in this case study |
| 3 | The "68%" is a share of clickers (6,200), not of all wall events | Always state the base |
| 4 | +8.2 pp equals about +816 to +820 upgrades per 90 days. At about $148 each that is about $40k per month, matching the +$40k MRR target and the $42k loss estimate | Consistent; relies on assumptions A-03 and A-04 |
| 5 | "28% of Tier-1 tickets" and "340 tickets per month" have different denominators. Total Tier-1 volume is not given | [Needs data] ticket split by theme |
| 6 | 12 interviews are not split by role | [Needs data] count of Team Leads vs Admins |
| 7 | Free workspaces have no existing billing cycle, yet pro-ration is cited at checkout | See open question OQ-01 in 15 |

## G. Data still needed before real build decisions
1. Funnel split by **user role at the Seat Wall** (admin vs non-admin).
2. Whether the 3,800 non-clickers saw a dead-end error (friction) or simply had no need (intent).
3. Definition of "Net New Expansion MRR" (does it include Pro seat additions?).
4. Ticket volume by theme: cost questions vs billing ownership transfer vs other.
5. Time window used for "upgraded" (same day, 7 days, 30 days).
