# 09 - User Flows and Low-Fidelity Wireframes

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skill applied: wireframes-funnel (Flow + Wireframes). Wireframes show layout, content and states only. All names, emails and dates are **illustrative placeholders**; prices ($15 monthly, $144 annual per seat) come from the brief. Existing TaskFlow UI is not described as fact.

---

## FLW-01 - Admin upgrade path
1. Admin invites a person and hits the 10-member limit. 
2. If the invitee has a different domain, the admin may choose Free Guest (BRL-03) and the flow ends with no purchase.
3. Otherwise the admin sees the Seat Wall and clicks "Upgrade to Add Seats".
4. **SCR-03** Roles and Permissions: choose roles; paid seat count updates.
5. **SCR-04** Checkout: sees the amount due today and at renewal; clicks Confirm.
6. Payment succeeds; seats activate; confirmation shown.
**Branches:** payment fails (retry, no seats, no charge); admin leaves (abandon event logged); open request exists (approve path, FLW-02 step 6).

## FLW-02 - Non-admin request path
1. Team lead invites a person and hits the limit.
2. **SCR-01** Request-a-Seat: sees who can approve, types an optional note (140 maximum), clicks Send request.
3. System stores the request and notifies the admin(s) by email and in-app banner.
4. **SCR-02** Admin sees the banner, opens the request, and chooses Approve or Decline.
5. Decline: requester is notified; nothing is charged. 
6. Approve: admin continues to SCR-03 and SCR-04 with the invitee prefilled.
7. After payment, the requester is notified that the seat is ready.
**Branches:** request expires (Proposed timing), no reachable admin (OQ-09), requester cancels.

```mermaid
flowchart TD
    A([Invite hits 10-member cap]) --> B{Who is acting?}
    B -->|Admin| C[Seat Wall: Upgrade to Add Seats]
    B -->|Non-admin| D["SCR-01 Request-a-Seat<br/>(note up to 140 chars)"]
    D --> E[Email + in-app banner to admin]
    E --> F{"SCR-02 Admin decision"}
    F -->|Decline| G[Requester notified, no charge]
    F -->|Approve| C
    C --> H["SCR-03 Roles and Permissions<br/>(Guest free, Member paid)"]
    H --> I["SCR-04 Checkout<br/>(pro-rated price shown)"]
    I --> J{Payment OK?}
    J -->|No| I
    J -->|Yes| K([Seats active, requester notified])
```

---

## SCR-01 - Request a Seat (non-admin) [PR-01, PR-02, FR-02, FR-11]
**Purpose:** turn the dead end into a request the right person can act on.
```
+----------------------------------------------------+
| Add a teammate                                  [x] |
|                                                    |
| (1) Your workspace is at its 10-member limit.      |
|     Only an admin can add more seats.              |
|                                                    |
| (2) Will be asked: Nadia K., Omar R. (admins)      |
|                                                    |
| (3) Who do you want to add?                        |
|     [ new.dev@acme-corp.com                    ]   |
| (4) Note (optional)                                |
|     [ Need Sarah for the Q3 launch             ]   |
|                                         22 / 140   |
|                                                    |
| (5) External collaborator?                         |
|     Invite as a Free Guest instead                 |
|                                                    |
| (6) [ Send request ]            ( Cancel )         |
+----------------------------------------------------+
```
**Callouts:** (1) explains the limit and why they cannot proceed alone. (2) names approvers (BRL-05, Proposed). (3) invitee captured so the admin can approve in one step (OQ-10, Proposed). (4) note with live counter, hard stop at 140. (5) Guest route shown only if the domain is different (BRL-03). (6) primary action named by outcome.
**States:** default; note over 140 (counter turns to an error, button disabled); sending (spinner); success ("Request sent to Nadia K. and Omar R."); error (request not saved, retry); duplicate (shows the existing pending request); no admin found (message and Support link).
**Trade-off:** one-click request inside the flow (chosen, per brief) versus "copy a message to send to your admin" (simpler to build but untracked and unmeasurable).
**Accessibility:** counter announced to screen readers; error text beside the field, not colour alone; focus returns to the trigger on close.
**Open questions:** note required or optional (OQ-03); invitee field needed (OQ-10).

## SCR-02 - Admin reviews requests [PR-03, FR-03, FR-04]
**Purpose:** let the admin act in one or two clicks.
```
+----------------------------------------------------------+
| (1) ! 2 seat requests need your review      [ Review ]   |
+----------------------------------------------------------+
| Seat requests                                       [x]  |
|                                                          |
| (2) Priya S. -> new.dev@acme-corp.com                    |
|     "Need Sarah for the Q3 launch"                       |
|     requested 2 hours ago                                |
|                                                          |
| (3) Tom L. -> ravi@partner.io                            |
|     "Contractor for audit" . Tip: external email,        |
|     can join as a free Guest                             |
|                                                          |
| (4) [ Approve and continue ]   ( Decline )               |
+----------------------------------------------------------+
```
**Callouts:** (1) in-app banner (brief). (2) requester, invitee, note and age. (3) hint when the Guest route avoids a seat. (4) Approve goes to SCR-03 and SCR-04, Decline asks for an optional reason.
**States:** no pending requests (banner hidden); one or several (list); already handled by another admin (shows the current status); expired.
**Trade-off:** list that allows approving several seats in one purchase (chosen, Proposed, matches "add 3 people") versus one request at a time (simpler, more clicks).
**Accessibility:** banner reachable by keyboard; status not shown by colour alone.

## SCR-03 - Roles and Permissions with billing impact [PR-04, PR-05, FR-05, FR-06]
**Purpose:** remove the Admin vs Member vs Guest billing confusion at the biggest leak (50.0% loss).
```
+----------------------------------------------------------+
| Choose roles                                             |
|                                                          |
| (1) Invitee               Role                           |
|  new.dev@acme-corp.com    [ Member       v ]  (2)        |
|                           Uses 1 paid seat               |
|  ravi@partner.io          [ Guest        v ]  (2)        |
|                           Free. No paid seat.            |
|                                                          |
| (3) Roles explained                                      |
|   Admin  - manages workspace and billing .  paid seat    |
|   Member - works on projects .              paid seat    |
|   Guest  - external, invited projects only . FREE        |
|           (1 of 5 Guests used)                           |
|                                                          |
| (4) Paid seats being added: 1                            |
| (5) [ Continue to payment ]             ( Back )         |
+----------------------------------------------------------+
```
**Callouts:** (1) one row per invitee. (2) billing effect shown next to the role, in the control itself. (3) one-line definitions, with Guest usage count. (4) running count of paid seats carried to checkout. (5) primary action.
**States:** default; Guest limit reached (Guest option disabled with the BRL-03 message); same-domain invitee (no Guest option); error (role missing).
**Trade-off:** billing impact shown inline (chosen) versus a link to a pricing explainer (less clutter, but sends users away from the task, which is where they already leak).
**Accessibility:** dropdown labelled with the billing text; do not rely on colour for FREE vs paid.
**Open questions:** Guest permissions (OQ-04), domain rule for public email providers (OQ-08).

## SCR-04 - Checkout with pro-rated price [PR-06, FR-07 to FR-09]
**Purpose:** make the charge predictable before Confirm.
```
+----------------------------------------------------------+
| Review and pay                                           |
|                                                          |
| (1) 3 seats added . Pro . billed monthly . $15 / seat    |
|                                                          |
| (2) Due today                                    $18.00  |
|     12 of 30 days left in this cycle                     |
|     12 / 30 x $15 = $6.00 per seat x 3 seats             |
|                                                          |
| (3) From next renewal [date]          +$45.00 / month    |
|                                                          |
| (4) Seats  [ - ] 3 [ + ]     Billing  (o) Monthly        |
|                                           ( ) Annual    |
|                                                          |
| (5) [ Confirm and pay $18.00 ]          ( Back )         |
+----------------------------------------------------------+
```
**Callouts:** (1) what is being bought. (2) amount due today with the formula inputs in plain words (BRL-02). (3) what changes at renewal, so there is no surprise next month. (4) seat count and billing period update the amounts live. (5) button text carries the exact total.
**States:** loading (amounts show a skeleton, Confirm disabled); updated (amounts refresh within the same screen); payment failed (message, nothing charged); success (receipt, seats active); first Pro purchase from Free (shows "Full first cycle, starts today" instead of the pro-rated lines, per A-02, **pending OQ-01**).
**Trade-off:** formula visible by default (chosen: price opacity is the stated problem) versus collapsed under "How is this calculated?" (cleaner, but risks repeating the confusion). The collapsed variant is a candidate follow-up test.
**Accessibility:** amounts are real text; changes announced when seat count changes; Confirm label includes the total.
**Open questions:** tax display (OQ-07), rounding display (OQ-06), minimum charge on the last day.

---

## Cross-screen notes
- **Consistency:** same words for "paid seat", "Guest" and "Member" on all four screens.
- **Not in this version (the cut):** automatic seat purchasing (SOL-05) and billing-ownership transfer (SOL-04, build next).
- **Admin Seat Wall variant:** admins see "Upgrade to Add Seats" rather than the request screen (BRL-01 table). Not wireframed separately.

## Measurement hooks
| Screen | Events |
|---|---|
| SCR-01 | `seat_wall_viewed` (role), `seat_request_started`, `seat_request_submitted` (note length), `guest_route_clicked` |
| SCR-02 | `request_banner_viewed`, `seat_request_decision` (approve, decline), time to decision |
| SCR-03 | `roles_screen_viewed`, `role_selected`, `guest_limit_hit` |
| SCR-04 | `checkout_viewed`, `price_preview_shown` (amount), `seat_count_changed`, `payment_submitted`, `payment_succeeded` or `payment_failed` |
All events carry workspace ID, user ID, role and experiment variant.
