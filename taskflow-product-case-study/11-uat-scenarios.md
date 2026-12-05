# 11 - UAT Scenarios

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skill applied: uat. UAT checks **business acceptance before release**. Impact on real users after release is checked by the A/B test (12). Scenarios come from the user stories, business rules and worked examples. Where an expected result cannot be derived, it is marked **Needs Clarification**.

---

## Entry and exit criteria
**Entry:** build deployed to a test environment; payment sandbox available; test workspaces created (Free at 10 members, Pro monthly, Pro annual); notification test mailboxes ready; events visible in the test analytics view.
**Exit:** all Critical and High scenarios passed; no open Critical or High defects; Needs Clarification items resolved or accepted; sign-off below.
**Defect severity:** Critical = wrong money or blocked purchase; High = a business rule fails; Medium = workaround exists; Low = wording or layout.
**Roles:** testers and approvers **TBD**; suggested: Support, Product, Billing engineering, Finance reviewer.

## Scenarios
| UAT ID | Business Scenario | Preconditions | Test Steps | Test Data | Expected Business Result | Requirement Reference | Priority |
|---|---|---|---|---|---|---|---|
| UAT-01 | Non-admin asks for a seat | Free workspace with 10 members | As a non-admin, invite an 11th person; send a request with a note | Note of about 25 characters | Request saved as Pending; requester sees confirmation; admin gets email and banner | US-01 AC1-AC2, US-02 AC1, BRL-01 | Critical |
| UAT-02 | Note length limit | Same as UAT-01 | Send notes of 140 and 141 characters | Notes of exactly 140 and 141 characters | 140 accepted; 141 blocked with a limit message | US-01 AC3, BRL-01 | High |
| UAT-03 | Request with no note | Same as UAT-01 | Send a request with an empty note | Empty note | **Needs Clarification**: is the note required or optional (OQ-03)? | BRL-01 | Medium |
| UAT-04 | Duplicate request | A Pending request exists from the same requester | Submit a second request | Same requester | **Needs Clarification**: Proposed rule is one open request per requester (BRL-04) | BRL-04 | Medium |
| UAT-05 | Admin approves | A Pending request exists | Admin opens the banner, approves | Admin account | Admin continues to roles and checkout with invitee prefilled; request closes after payment | US-03 AC1, BRL-04 | Critical |
| UAT-06 | Admin declines | A Pending request exists | Admin declines with a reason | Admin account | Requester notified; no charge; request status Declined | US-03 AC2 | High |
| UAT-07 | Admin at cap goes straight to upgrade | Free workspace with 10 members | As an admin, invite an 11th same-domain person | Admin account | No request screen; upgrade flow starts | BRL-01 table | High |
| UAT-08 | Guest does not use a seat | Free workspace with fewer than 5 Guests | Invite a different-domain email as Guest | Email with a different domain | Guest added; paid seat count unchanged | US-05 AC1, BRL-03 | Critical |
| UAT-09 | Sixth Guest blocked | Workspace with 5 Guests | Try to invite a sixth Guest | Different-domain email | Blocked; options to remove a Guest or invite as Member | US-05 AC2, BRL-03 | High |
| UAT-10 | Same domain gets no Guest option | Any workspace | Invite a same-domain email | Same-domain email | Guest option not offered | US-05 AC3, BRL-03 | High |
| UAT-11 | Guest becomes Member | Workspace with a Guest, at 10 members | Change the Guest to Member | Existing Guest | Counts as a seat; Seat Wall behaviour applies | BRL-03 | High |
| UAT-12 | Pro-ration, monthly | Pro monthly workspace, 30-day cycle, 12 days left | Add 3 seats; view checkout | 3 seats at $15 | Due today **$18.00**; +$45.00 per month from renewal | US-07 AC1, BRL-02 ex. 1 | Critical |
| UAT-13 | Pro-ration, annual | Pro annual workspace, 365-day cycle, 200 days left | Add 3 seats; view checkout | 3 seats at $144 per year | Due today **$236.71**; +$432.00 per year from renewal | BRL-02 ex. 3 | Critical |
| UAT-14 | Price updates live | Checkout open | Change seats from 3 to 4; switch billing period | Pro monthly | Both amounts refresh before Confirm is enabled | US-07 AC2, FR-08 | High |
| UAT-15 | Charged equals shown | Checkout open, payment sandbox | Confirm a displayed total; compare with the invoice | Any seat count | Invoice total equals displayed total in every case tested | US-08 AC1, NFR-01 | Critical |
| UAT-16 | Pro-ration, leap year | Annual cycle of 366 days, 100 days left | Add 2 seats | 2 seats at $144 | Due today **$78.69** | BRL-02 ex. 5 | High |
| UAT-17 | Payment failure | Checkout open | Submit a failing payment | Sandbox failure | No seats activated; no charge; retry possible | US-08 AC2, FR-09 | Critical |
| UAT-18 | Funnel events fire | Test variant assigned | Walk through each step as admin and non-admin | Two test workspaces | Each event logged with workspace, role and variant | US-09 AC1-AC2, FR-10 | High |
| UAT-19 | Requester sees approvers | Workspace with two admins | Open the request screen as a non-admin | Two admin accounts | Both admin names shown | US-04 AC1, BRL-05 | Medium |
| UAT-20 | No accidental purchase | Checkout open | Try to complete without the explicit confirm step; double-click Confirm | Any | Purchase requires Confirm with total shown; one charge only | US-08 AC3, KPI-04 | Critical |
| UAT-21 | No reachable admin | Workspace whose only admin is deactivated | Non-admin opens the request screen | Deactivated admin | **Needs Clarification** (OQ-09): expected route (Support, other admin, billing owner) | BRL-01, US-04 AC2 | Medium |
| UAT-22 | Roles screen shows billing effect | Upgrade flow, roles screen | View Admin, Member and Guest options | One same-domain and one external invitee | Each role states paid seat or free; paid seat count updates | US-06 AC1-AC3, BRL-03 | High |
| UAT-23 | Support view | Workspace with a request and a quote | Open as an authorised and as an unauthorised agent | Two agent accounts | Authorised sees requests and quotes; unauthorised denied and logged | US-10, FR-12 | Medium |
| UAT-24 | First purchase from Free | Free workspace, first upgrade | Buy seats; view checkout | Free workspace | **Needs Clarification** (OQ-01): full first cycle or pro-rated? Display must match the billing model | BRL-02, A-02 | Critical |
| UAT-25 | Last day of cycle | Monthly cycle, 1 of 30 days left | Add 1 seat | 1 seat at $15 | Due today **$0.50**; minimum charge rule **Needs Clarification** | BRL-02 ex. 4 | Medium |

## Coverage summary
- Stories: US-01 to US-10 each have at least one scenario. US-09 (UAT-18) and US-10 (UAT-23) are covered.
- Business rules: BRL-01 (UAT-01 to 07, 21), BRL-02 (UAT-12 to 17, 24, 25), BRL-03 (UAT-08 to 11, 22), BRL-04 (UAT-04 to 06), BRL-05 (UAT-19).
- Guardrail KPI-04: UAT-15, 17 and 20 check the accidental-purchase risk.
- Not covered in UAT: performance, accessibility and notification timing (NFR-02, 04, 05) belong to technical testing; tax (OQ-07).

## Needs Clarification list
| Item | Question | Owner |
|---|---|---|
| UAT-03 | Is the note required? | TBD (Product) |
| UAT-04 | Is more than one open request per requester allowed? | TBD (Product) |
| UAT-21 | What happens if no admin is reachable? | TBD (Product, Support) |
| UAT-24 | Does the first Free to Pro purchase pro-rate? | TBD (Billing, Finance) |
| UAT-25 | Is there a minimum charge? | TBD (Finance) |

## Sign-off
| Name | Role | Decision | Date |
|---|---|---|---|
| TBD | Product owner | | |
| TBD | Billing engineering | | |
| TBD | Finance / RevOps | | |
| TBD | Support lead | | |
| Mirza Anto Ahadi Nur | Business analyst (author) | Scenarios submitted | 6 Dec 2026 |
