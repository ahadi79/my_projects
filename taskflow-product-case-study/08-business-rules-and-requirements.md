# 08 - Business Rules and Functional Requirements (FRD)

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skills applied: frd, brd and use-case logic. Rules BRL-01 to BRL-03 come from the brief [Known]. BRL-04 and BRL-05 are **[Proposed]**. Anything the brief does not specify is marked TBD or Proposed.

---

## Part A - Business rules

### BRL-01 - Request-a-Seat trigger [Known rule, Proposed details]
**Trigger:** a user who is **not an admin** attempts an action that would exceed the Free tier's 10-member cap (for example, inviting an 11th member).
**Rule:** instead of a hard block, the user can submit a **one-click seat request** with a note of **at most 140 characters** (example: "Need Sarah for the Q3 launch"). The request notifies the Workspace Admin by **email and an in-app banner**.

| Actor | Seat available? | Result |
|---|---|---|
| Admin | Yes | Invite proceeds |
| Admin | No (at 10) | Seat Wall for admins: upgrade flow (roles, then checkout) |
| Non-admin with invite rights (A-10) | Yes | Invite proceeds |
| Non-admin with invite rights | No (at 10) | **Request-a-Seat** (SCR-01) |
| Non-admin without invite rights | Any | Out of scope; existing behaviour (TBD) |

**Note rules [Proposed]:** limit counted in characters (not bytes), after trimming; plain text only; shown to the admin as written. Whether the note is required or optional is **open (OQ-03)**; default Proposed: optional.
**Request record [Proposed]:** requester, workspace, note, invitee (name or email; **OQ-10**), created time, status.
**Notification [Proposed]:** all admins with billing authority (A-08) get the email and the banner; content: requester, note, a link to review.
**Edge cases:** no reachable admin (**OQ-09**); workspace upgraded before a request is handled (request closes automatically); requester removed from the workspace (request cancelled).

### BRL-02 - Pro-ration logic [Known formula, Proposed details]
**Formula:** `Charge per seat = (Remaining Days in Cycle ÷ Total Days in Cycle) × Seat Price`
**Total charge = Seats added × Charge per seat.** Billed **strictly on a daily basis**, and **displayed dynamically before the user clicks Confirm**.

| Term | Definition |
|---|---|
| Total Days in Cycle | Actual calendar days between cycle start and next renewal (30, 31, 28, 29, 365 or 366) |
| Remaining Days in Cycle | Days from the effective date to the end of the cycle. Whether the purchase day is counted is **open (OQ-06)**; **Proposed:** include the purchase day, exclude the renewal day |
| Seat Price | List price per seat **for the billing period**: $15 for a monthly cycle; $144 (12 × $12) for an annual cycle [A-12] |
| Rounding | **Proposed:** calculate unrounded, multiply by seats, round **once** to the cent (half up) on the line total |

**Worked examples (verified arithmetic):**
| # | Cycle | Total days | Remaining | Seats | Seat price | Charge now | Per seat shown | Added at next renewal |
|---|---|---|---|---|---|---|---|---|
| 1 | Monthly | 30 | 12 | 3 | $15 | 12 ÷ 30 × $15 × 3 = **$18.00** | $6.00 | 3 × $15 = $45.00 per month |
| 2 | Monthly | 31 | 10 | 1 | $15 | 10 ÷ 31 × $15 = $4.8387 → **$4.84** | $4.84 | $15.00 per month |
| 3 | Annual | 365 | 200 | 3 | $144 | 200 ÷ 365 × $144 × 3 = $236.7123 → **$236.71** | $78.90 | 3 × $144 = $432.00 per year |
| 4 | Monthly | 30 | 1 | 1 | $15 | 1 ÷ 30 × $15 = **$0.50** | $0.50 | $15.00 per month |
| 5 | Annual (leap year) | 366 | 100 | 2 | $144 | 100 ÷ 366 × $144 × 2 = $78.6885 → **$78.69** | $39.34 | $288.00 per year |

**Rounding lesson:** in example 3, rounding per seat first gives 3 × $78.90 = $236.70, one cent different from $236.71. In example 5, 2 × $39.34 = $78.68 versus $78.69. This is why the rule rounds **once on the line total** and why the displayed total must be the invoiced total (UAT-15).
**Display rules [Proposed]:** show (a) amount due today, (b) the formula inputs (days left, days in cycle, seat price), (c) the amount added at next renewal and its date. Recalculate when seat count or billing period changes. Show the total before the Confirm button is enabled.
**Open (OQ-01, critical):** a Free workspace has no billing cycle. **A-02:** the first Pro purchase starts a new cycle on the purchase date, so the first charge is a full cycle with no pro-ration, and pro-ration applies to seats added mid-cycle on Pro. The brief cites pro-rated charges at checkout, so this must be confirmed with Billing before building.
**Other open items:** tax (OQ-07), minimum charge, currency (USD assumed).

### BRL-03 - Guest versus Member [Known rule, Proposed details]
**Rule:** external collaborators with an email **domain different** from the workspace can be invited as **Free Guests**, up to **5 per workspace**, **without consuming a paid seat**.

| Invitee domain | Guest slots used | Inviter picks | Result |
|---|---|---|---|
| Same as workspace | n/a | Member | Member, uses a seat (Seat Wall if at cap) |
| Different | Fewer than 5 | Guest | Free Guest; no seat used |
| Different | Fewer than 5 | Member | Member, uses a seat |
| Different | 5 of 5 | Guest | Blocked; offer "remove a Guest" or "invite as Member" |
| Any | n/a | Guest → Member later | Uses a seat; may trigger Seat Wall |

**Assumptions:** Guests do not count toward the 10-member cap (A-06); "different domain" means different from the workspace's primary or verified domain(s), and public email providers count as different (A-07).
**Open:** Guest permissions (OQ-04; Proposed: access only to projects they are invited to, no workspace or billing settings); handling of public email domains (OQ-08), because employees using personal email could be invited as Guests to avoid paying (see risk R-02).

### BRL-04 - Seat request handling [Proposed]
- Admin can **Approve** or **Decline** (optional reason). Approve opens roles and checkout with the requester's invitee prefilled. Decline notifies the requester.
- Status lifecycle: Pending → Approved, Declined, Expired or Cancelled. Reminder and expiry timings **TBD** (Proposed: reminder after 24 hours, expiry after 7 days; **OQ-05**).
- One open request per requester per workspace; pending requests can be shown together so an admin can buy several seats in one purchase.

### BRL-05 - Approver visibility [Proposed]
The blocked user sees the name(s) of the admin(s) who will be notified, so they know who can approve (RC-03). Privacy of displaying admin names to workspace members: confirm with Legal (STK-09).

---

## Part B - Functional requirements (FR)

### FR-01 - Seat Wall detection and role-based routing
**Description:** Detect when an action would exceed the cap and route by role.
**Related Business Rule / User Story:** BRL-01, BRL-03 / US-01
**Actor:** Any workspace member
**Inputs:** Actor role, workspace seat count, invitee email and chosen role.
**Processing / Business Rules:** Classify the invitee (BRL-03) first, then check seat count; apply the BRL-01 decision table.
**Outputs:** Invite, Guest invite, admin upgrade flow or Request-a-Seat screen.
**Preconditions:** Workspace is on Free; actor is signed in.
**Postconditions:** Event `seat_wall_viewed` logged with role.
**Alternative / Exception Handling:** Role cannot be determined: treat as non-admin and offer the request path.
**Priority:** High (Proposed)
**Acceptance / Verification Criteria:** Each row of the decision table behaves as specified in UAT-01, UAT-07, UAT-08.

### FR-02 - Submit seat request
**Description:** A non-admin submits a seat request with a note.
**Related:** BRL-01 / US-01
**Actor:** Non-admin member
**Inputs:** Note (0 to 140 characters), invitee (OQ-10).
**Processing / Business Rules:** Reject notes over 140 characters; trim; plain text; one open request per requester (Proposed).
**Outputs:** Request in status Pending; confirmation to requester naming the approver(s).
**Preconditions:** Workspace at cap; requester is a non-admin.
**Postconditions:** Request stored; notification triggered.
**Alternative / Exception Handling:** Over-limit note shows a counter and blocks submit; duplicate shows the existing request; save failure shows an error and no request is created.
**Priority:** High
**Acceptance / Verification Criteria:** 140 characters accepted, 141 rejected; request appears for the admin within the delivery target (NFR-04).

### FR-03 - Notify admin of a request
**Description:** Email and in-app banner to the admin(s).
**Related:** BRL-01 / US-02
**Actor:** System
**Inputs:** Request record, admin list.
**Processing / Business Rules:** Notify all admins with billing authority (A-08); banner shows pending count; email includes requester, note and a review link.
**Outputs:** Email, banner, notification log.
**Preconditions:** Request Pending.
**Postconditions:** Delivery status recorded.
**Alternative / Exception Handling:** Email bounce: log and keep banner; no admin found: flag to Support (OQ-09).
**Priority:** High
**Acceptance / Verification Criteria:** Both notifications present for a test request; banner clears when handled.

### FR-04 - Admin approves or declines
**Description:** Admin reviews pending requests.
**Related:** BRL-04 / US-03
**Actor:** Workspace Admin
**Inputs:** Decision, optional reason.
**Processing / Business Rules:** Approve opens roles and checkout prefilled; decline notifies the requester; expired requests cannot be approved without re-submission (Proposed).
**Outputs:** Updated status; notification to requester.
**Preconditions:** Request Pending.
**Postconditions:** Status Approved, Declined or Expired.
**Alternative / Exception Handling:** Two admins act at once: first decision wins, second sees the current status.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-05, UAT-06.

### FR-05 - Roles and Permissions screen with billing impact
**Description:** Show the billing effect of Admin, Member and Guest while roles are chosen.
**Related:** BRL-03 / US-06
**Actor:** Admin
**Inputs:** Selected role per invitee.
**Processing / Business Rules:** Each role shows "uses a paid seat" or "free"; Guest option shows only when BRL-03 applies; running total of paid seats shown.
**Outputs:** Role selection and paid seat count passed to checkout.
**Preconditions:** Upgrade flow started.
**Postconditions:** `role_selected` events logged.
**Alternative / Exception Handling:** Guest limit reached shows the BRL-03 message.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-22; Roles-screen completion measured in EXP-01.

### FR-06 - Invite and manage Free Guests
**Description:** Invite, count and remove Guests.
**Related:** BRL-03 / US-05
**Actor:** Admin, non-admin with invite rights
**Inputs:** Invitee email, role Guest.
**Processing / Business Rules:** Domain comparison; maximum 5; Guest excluded from paid seat count (A-06); Guest to Member conversion consumes a seat.
**Outputs:** Guest invited; Guest count updated.
**Preconditions:** Invitee domain differs from workspace.
**Postconditions:** Seat count unchanged.
**Alternative / Exception Handling:** Sixth Guest blocked with options; same-domain invite offers no Guest option.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-08 to UAT-11.

### FR-07 - Pro-ration calculation
**Description:** Compute the charge per BRL-02.
**Related:** BRL-02 / US-07
**Actor:** System
**Inputs:** Billing period, cycle start and end, effective date, seats, seat price.
**Processing / Business Rules:** Formula and rounding in BRL-02; a single calculation service is used for both preview and invoice (NFR-01).
**Outputs:** Amount now, amount at renewal.
**Preconditions:** Active billing cycle (see OQ-01 for first purchase).
**Postconditions:** None.
**Alternative / Exception Handling:** Missing cycle data: show an error and do not allow Confirm.
**Priority:** High
**Acceptance / Verification Criteria:** Worked examples 1 to 5 reproduce exactly (UAT-12, 13, 16).

### FR-08 - Dynamic price display before Confirm
**Description:** Show and refresh the price before purchase.
**Related:** BRL-02 / US-07
**Actor:** Admin
**Inputs:** Seat count, billing period.
**Processing / Business Rules:** Recalculate on any change; Confirm shows the final total.
**Outputs:** Price panel on checkout.
**Preconditions:** Checkout open.
**Postconditions:** `price_preview_shown` logged with amount.
**Alternative / Exception Handling:** Calculation delay shows a loading state and keeps Confirm disabled.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-14.

### FR-09 - Payment confirmation and seat activation
**Description:** Take payment and activate seats.
**Related:** BRL-02 / US-08
**Actor:** Admin, System
**Inputs:** Payment details, confirmed total.
**Processing / Business Rules:** Charged amount must equal displayed amount; seats activate only after payment success; explicit Confirm with total shown (guardrail KPI-04).
**Outputs:** Receipt, active seats, confirmation message.
**Preconditions:** Total displayed and confirmed.
**Postconditions:** Seat count updated; related request closed.
**Alternative / Exception Handling:** Payment failure: no seats, no charge, retry allowed; duplicate submit does not double charge.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-15, UAT-17, UAT-20.

### FR-10 - Instrumentation and experiment assignment
**Description:** Log funnel events and assign variants.
**Related:** PR-07 / US-09
**Actor:** System
**Inputs:** User actions.
**Processing / Business Rules:** Events listed in 03; assignment at workspace level, persistent; internal accounts excluded.
**Outputs:** Event stream; variant field on every event.
**Preconditions:** Event schema agreed.
**Postconditions:** Funnel reproducible by role.
**Alternative / Exception Handling:** Event failure is logged and does not block the user.
**Priority:** High
**Acceptance / Verification Criteria:** UAT-18; event counts reconcile to billing records.

### FR-11 - Show approvers to a blocked user [Proposed]
**Description:** Display the admin name(s) on the request screen.
**Related:** BRL-05 / US-04
**Actor:** Non-admin
**Inputs:** Admin list.
**Processing / Business Rules:** Show names of all admins who will be notified.
**Outputs:** Names on SCR-01.
**Preconditions:** Request screen open.
**Postconditions:** None.
**Alternative / Exception Handling:** No admin: show a message and route to Support (OQ-09).
**Priority:** Medium
**Acceptance / Verification Criteria:** UAT-19.

### FR-12 - Audit trail and support view [Proposed]
**Description:** Record requests, decisions, role choices and price quotes; let Support see them.
**Related:** BRL-01 to BRL-04 / US-10
**Actor:** Support agent, System
**Inputs:** Workspace ID.
**Processing / Business Rules:** Log who, what, when, quoted amount; read-only support view.
**Outputs:** History per workspace.
**Preconditions:** Agent authorised.
**Postconditions:** None.
**Alternative / Exception Handling:** Unauthorised access denied and logged.
**Priority:** Medium
**Acceptance / Verification Criteria:** UAT-23.

## Part C - Non-functional requirements [all Proposed; none stated in the brief]
| ID | Category | Requirement | Verification |
|---|---|---|---|
| NFR-01 | Accuracy | One calculation service for preview and invoice; preview equals invoice in 100% of tests | UAT-15 |
| NFR-02 | Performance | Price preview refresh response time target: TBD (Engineering) | Load test |
| NFR-03 | Security | Card data handled only by the payment provider; role checks on every request action | Security review |
| NFR-04 | Notifications | Request email and banner delivered within a target time: TBD | Delivery test |
| NFR-05 | Accessibility | New screens meet an agreed standard (suggest WCAG 2.1 AA) | Accessibility check |
| NFR-06 | Privacy | Request notes may contain personal data; collect and retain only what is needed; retention TBD | Privacy review |
| NFR-07 | Auditability | Seat requests, decisions and quotes retained; period TBD | Audit test |
| NFR-08 | Reliability | Failure of notification or analytics never blocks purchase | Fault test |

For a deeper data and integration specification, the technical-requirements skill can be applied next.
