# 03 - Funnel Analysis and Root Cause Analysis

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skills applied: wireframes-funnel (funnel mode) and root-cause-analysis.

---

## Part A - Funnel analysis

### FNL-01 - Seat Wall to Pro upgrade (last 90 days, mock data)
Assumption A-01: all 6,200 clickers land on the Role and Permissions screen, so the stages are sequential.

| Stage | Count | Step conv. | Cumulative conv. | Drop-off | Friction or intent? |
|---|---|---|---|---|---|
| 1. Hit Seat Wall | 10,000 | n/a | 100% | n/a | n/a |
| 2. Clicked "Upgrade to Add Seats" | 6,200 | 6,200 ÷ 10,000 = 62.0% | 62.0% | 3,800 (38.0%) | **Unknown**: dead-end error (friction) or no need (intent). [Needs data] |
| 3. Reached Payment Checkout (passed Role and Permissions) | 3,100 | 3,100 ÷ 6,200 = 50.0% | 31.0% | 3,100 (50.0%) | **Friction**: Admin vs Member vs Guest billing confusion (per brief) |
| 4. Completed payment | 1,984 | 1,984 ÷ 3,100 = 64.0% | 19.84% | 1,116 (36.0%) | **Friction**: unclear pro-rated charges (per brief and interview) |

```mermaid
flowchart LR
    A["Seat Wall<br/>10,000"] -->|62.0%| B["Clicked upgrade<br/>6,200"]
    A -.->|"38.0% leave<br/>3,800"| X1["Left"]
    B -->|50.0%| C["Reached checkout<br/>3,100"]
    B -.->|"50.0% leave<br/>3,100"| X2["Left"]
    C -->|64.0%| D["Upgraded<br/>1,984"]
    C -.->|"36.0% leave<br/>1,116"| X3["Left"]
```

### Biggest leaks
1. **By volume:** the 3,800 who never click (38.0% of all wall events). Cause is unknown, so this is the largest unexplained pool.
2. **By in-flow rate:** the Role and Permissions screen loses **50.0%** of clickers (3,100 workspaces). This is the biggest measured leak and a friction leak.
3. **Second in-flow leak:** checkout loses 36.0% of those who arrive (1,116), at the point of highest purchase intent.

### Funnel finding
Most of the loss is **friction, not unwillingness to pay**: people start the upgrade and then leave because they do not understand roles or cannot predict the charge. Supports the hypotheses in [06-solution-options-rice-and-cut.md](06-solution-options-rice-and-cut.md). The finding is strong for stages 3 and 4 and **weak for stage 2**, where no role split exists.

### Instrumentation needed (events missing from the data pack) [Proposed]
`seat_wall_viewed` (with user role, workspace plan, seat count), `upgrade_clicked`, `roles_screen_viewed`, `role_selected` (Admin/Member/Guest), `guest_invite_started`, `checkout_viewed`, `price_preview_shown` (with amount), `payment_submitted`, `payment_succeeded`, `payment_failed`, `seat_request_submitted`, `seat_request_decision`, plus workspace ID, user ID, timestamp and experiment variant on every event.

---

## Part B - Root cause analysis

### Problem statement (no cause or solution words)
In the last 90 days, 8,016 of 10,000 Free workspaces (80.16%) that reached the 10-seat limit did not upgrade to Pro. Among the 6,200 that started the upgrade flow, 4,216 (68.0%) left before paying. This is associated with 340+ billing and seat-related support tickets per month and an estimated $42,000 per month of new MRR not captured.

### Symptoms (what people see)
- Team leads see an error telling them to contact an admin.
- Admins leave checkout and email support to ask what they will be charged.
- 28% of Tier-1 tickets ask about cost or billing ownership.
- Teams wait to add people during an active sprint.

### 5 Whys (three branches; each "why" tagged)
**Branch A: non-admin team lead path**
1. Why can't the team lead add the person? They see a dead-end error and are told to contact the admin. *(Supported: Team Lead interview.)*
2. Why a dead end? Seat purchase authority sits only with admins and the product offers no way to ask for a seat. *(Plausible: consistent with the interview and the brief.)*
3. Why no way to ask? The flow appears to assume the admin is the only actor, and the billing admin's identity is not shown. *(Needs Validation: design and engineering history.)*

**Branch B: Role and Permissions screen**
1. Why do 50% of clickers leave there? They are confused about Admin vs Member vs Guest billing. *(Plausible: stated in the funnel note; no interview covers this screen directly.)*
2. Why confused? The screen likely asks for role choices without showing the billing effect of each. *(Needs Validation: screen review, session replays.)*
3. Why no billing effect shown? A free-guest option is not part of the current rules. *(Needs Validation: current guest handling is not described in the brief.)*

**Branch C: checkout**
1. Why do 36% leave at checkout? The charge is unclear, so admins leave to ask support. *(Supported: Admin interview, ticket theme, drop-off count.)*
2. Why unclear? The screen does not show the pro-rated math before Confirm. *(Supported: brief and interview.)*
3. Why not shown? Pre-confirm calculation may not exist in checkout. *(Needs Validation: engineering.)*

**Reverse test:** if non-admins could ask, roles showed billing impact and checkout showed the exact charge, the three stated symptoms would plausibly stop. The 38% who never click would remain unexplained.

### Causes by category
| ID | Category | Possible cause | Status |
|---|---|---|---|
| RC-01 | Process | No hand-off path from a team lead to the billing decision-maker | **Supported** (one interview) |
| RC-02 | Policy / business rule | Purchase authority tied to admins only; Guest vs Member billing not clear | **Plausible** |
| RC-03 | Data / information | Billing admin identity is not visible to members | **Supported** (one interview quote) |
| RC-04 | Technology / UI | Checkout does not show the pro-rated charge before Confirm | **Supported** (3 sources) |
| RC-05 | Technology / UI | Role and Permissions screen mixes permissions and billing consequences | **Plausible** |
| RC-06 | People (system view) | The person who feels the need (team lead) is not the person who pays (admin), and the need is urgent mid-sprint | **Plausible** |
| RC-07 | External / intent | Some workspaces do not need more seats or lack budget approval | **Unsupported** (no data) |
| RC-08 | Data (measurement) | No role-level funnel, so cause of the 38% non-clickers cannot be seen | **Supported** (data gap is a fact) |
| Technology (other) | n/a | No plausible cause identified from the data pack (for example outages or defects) | not assessed |

### Evidence table
| Possible cause | Evidence supporting it | Evidence missing | How to validate |
|---|---|---|---|
| RC-01 | Team Lead interview quote | Share of wall events started by non-admins | Event log: role of user at Seat Wall |
| RC-02 | Funnel annotation on the Roles screen | Whether admins leave because of Guest/Member pricing | Session replays, 5 to 8 targeted interviews |
| RC-03 | Same quote ("don't know who the billing admin is") | How many workspaces have more than one admin | Workspace admin data pull |
| RC-04 | Admin quote, 1,116 drop-offs, 28% ticket theme | Charge shown today, support reply content | Screen audit, ticket sample |
| RC-05 | 3,100 drop-offs at the screen | Where on the screen people stop | Click and scroll data, replays |
| RC-06 | Interview language ("contact my Workspace Admin") | Time from request to approval today | Support and email sampling |
| RC-07 | None | Reason non-clickers left | Exit survey, segment by workspace size |
| RC-08 | Data pack has no role split | n/a | Instrumentation (see Part A) |

### Check of the proposed solution
The brief's three rules (Request-a-Seat, pro-ration display, Guest rule) address **RC-01, RC-03 (partly), RC-04 and RC-05/RC-02**. They do **not** address RC-07 (no-need or budget intent), the **billing-ownership transfer** ticket theme, or RC-08 (measurement gap). Treat the rules as a hypothesis, not a proven fix.

### Next discovery activities (fastest and most valuable first) [Proposed]
1. Pull the role-level funnel from existing logs (Data; fastest, closes the largest gap).
2. Tag a sample of Tier-1 tickets by theme: cost question, billing ownership transfer, other (Support).
3. Review session replays of the Roles and Permissions screen (Design/Research).
4. Run 5 to 8 more interviews focused on the Roles screen and finding the billing owner (Research).
5. Add an exit prompt or analyse non-clickers by workspace size to separate intent from friction.

### Open questions
- What exactly does the 10-seat error message say today, and does it name the admin? 
- Do Free workspaces have an existing billing cycle? (see OQ-01 in 15)
