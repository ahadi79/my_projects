# 10 - User Stories and Acceptance Criteria

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 6 December 2026  
> **Status:** Portfolio case study (fictional product and mock data)

Skill applied: user-stories. Priority is **Proposed** (from the MVP line in 06). Stories trace to PR (product requirement), BRL (business rule), FR and SCR.

---

### EP-01 - Request a Seat (PR-01, PR-02, PR-03; BRL-01, BRL-04, BRL-05)
Remove the dead end for non-admins and give admins a clear way to act.

### US-01 - Submit a seat request
**User Story:** As a team lead without admin rights, I want to send a seat request with a short note when my workspace is full, so that my teammate can be added without me hunting for the right person.
**Acceptance Criteria:**
1. Given my workspace has 10 members and I am not an admin, when I try to invite another person, then I see the Request-a-Seat screen instead of a dead-end error.
2. Given I type a note of 140 characters, when I click Send request, then the request is saved with status Pending and I see a confirmation.
3. Given I type a note of 141 characters, when I try to send, then the request is not sent and I see the character limit message.
**Priority:** High (Proposed)
**Dependencies:** FR-01, FR-02
**Related Requirements:** PR-01 / BRL-01 / SCR-01
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-02 - Admin is notified of a request
**User Story:** As a workspace admin, I want to be told when someone asks for a seat, so that I can act before the project stalls.
**Acceptance Criteria:**
1. Given a request is submitted, when it is saved, then I receive an email and see an in-app banner with the number of pending requests.
2. Given there are several admins, when a request is submitted, then every admin with billing authority is notified.
3. Given an email cannot be delivered, when the system detects it, then the banner still shows and the failure is logged.
**Priority:** High (Proposed)
**Dependencies:** US-01, notification service
**Related Requirements:** PR-01 / BRL-01 / FR-03 / SCR-02
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-03 - Approve or decline a request
**User Story:** As a workspace admin, I want to approve or decline a request in a couple of clicks, so that I can add the right people without extra emails.
**Acceptance Criteria:**
1. Given a pending request, when I click Approve and continue, then I go to the roles and checkout steps with the invitee prefilled.
2. Given a pending request, when I click Decline, then the requester is notified and I am not charged.
3. Given another admin has already handled the request, when I open it, then I see its current status and cannot change it.
**Priority:** High (Proposed)
**Dependencies:** US-02
**Related Requirements:** PR-03 / BRL-04 / FR-04 / SCR-02
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-04 - See who can approve (Proposed Addition)
**User Story:** As a team lead, I want to see which admins will receive my request, so that I know who to follow up with.
**Acceptance Criteria:**
1. Given the request screen is open, when it loads, then I see the names of the admins who will be notified.
2. Given the workspace has no active admin, when the screen loads, then I see a message and a route to Support.
**Priority:** Medium (Proposed)
**Dependencies:** OQ-09
**Related Requirements:** PR-02 / BRL-05 / FR-11
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-02 - Roles and Guests (PR-04, PR-05; BRL-03)
Make role billing clear and keep outside collaborators free.

### US-05 - Invite an external collaborator as a Free Guest
**User Story:** As a workspace admin, I want to invite an outside collaborator as a Free Guest, so that I do not pay for a seat they only need briefly.
**Acceptance Criteria:**
1. Given I invite an email with a different domain and fewer than 5 Guests, when I choose Guest, then the person joins as a Guest and the paid seat count does not change.
2. Given my workspace already has 5 Guests, when I try to add a sixth, then I am blocked and offered to remove a Guest or invite as Member.
3. Given I invite an email with the same domain, when I pick a role, then no Guest option is offered.
**Priority:** High (Proposed)
**Dependencies:** OQ-04, OQ-08
**Related Requirements:** PR-05 / BRL-03 / FR-06
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-06 - Understand what each role costs
**User Story:** As a workspace admin, I want to see the billing effect of each role while I choose it, so that I can continue to payment with confidence.
**Acceptance Criteria:**
1. Given the Roles screen is open, when I look at a role option, then it states whether it uses a paid seat.
2. Given I change a role, when the selection updates, then the paid seat count updates immediately.
3. Given the Guest limit is reached, when I open the role list, then the Guest option is disabled with an explanation.
**Priority:** High (Proposed)
**Dependencies:** US-05
**Related Requirements:** PR-04 / BRL-03 / FR-05 / SCR-03
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-03 - Transparent pricing (PR-06; BRL-02)
Show the charge before the click and make it match the invoice.

### US-07 - See the pro-rated charge before confirming
**User Story:** As a workspace admin, I want to see exactly what I will be charged today and at renewal, so that I can confirm without emailing support.
**Acceptance Criteria:**
1. Given a monthly Pro workspace with 12 of 30 days left, when I add 3 seats at $15, then checkout shows $18.00 due today and +$45.00 per month from renewal.
2. Given I change the seat count or billing period, when the change is made, then both amounts update before I can confirm.
3. Given the cycle data is unavailable, when checkout loads, then the Confirm button stays disabled and an error is shown.
**Priority:** High (Proposed)
**Dependencies:** FR-07, OQ-01, OQ-06
**Related Requirements:** PR-06 / BRL-02 / FR-07, FR-08 / SCR-04
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-08 - Be charged exactly what was shown
**User Story:** As a workspace admin, I want the amount charged to equal the amount shown, so that I can trust the checkout.
**Acceptance Criteria:**
1. Given I confirm a displayed total, when payment succeeds, then the invoice total equals the displayed total.
2. Given payment fails, when the failure is returned, then no seats are activated and no charge is made.
3. Given I double-click Confirm, when both clicks are submitted, then I am charged only once.
**Priority:** High (Proposed)
**Dependencies:** US-07, payment provider
**Related Requirements:** PR-06 / BRL-02 / FR-09
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-04 - Measurement and support (PR-07)
Make the funnel measurable and the tickets answerable.

### US-09 - Measure the funnel by role and variant
**User Story:** As a product manager, I want funnel events by role and experiment variant, so that I can see where each group leaves and judge the experiment.
**Acceptance Criteria:**
1. Given a user moves through the flow, when each step happens, then the event is logged with workspace ID, role and variant.
2. Given the experiment is live, when a workspace is assigned, then it keeps the same variant for the whole test.
3. Given an event fails to send, when the user continues, then the purchase flow is not blocked.
**Priority:** High (Proposed)
**Dependencies:** Analytics pipeline
**Related Requirements:** PR-07 / FR-10
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-10 - Support can see a workspace's requests and quotes (Proposed Addition)
**User Story:** As a support agent, I want to see a workspace's seat requests and the price quoted, so that I can answer billing questions quickly.
**Acceptance Criteria:**
1. Given I am an authorised agent, when I open a workspace, then I see its requests, decisions and quoted amounts.
2. Given I am not authorised, when I try to open the view, then access is denied and logged.
**Priority:** Medium (Proposed)
**Dependencies:** FR-12
**Related Requirements:** PR-07 / FR-12
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

---

## Coverage
| Story | PR | BRL | FR | SCR |
|---|---|---|---|---|
| US-01 | PR-01 | BRL-01 | FR-01, FR-02 | SCR-01 |
| US-02 | PR-01 | BRL-01 | FR-03 | SCR-02 |
| US-03 | PR-03 | BRL-04 | FR-04 | SCR-02 |
| US-04 | PR-02 | BRL-05 | FR-11 | SCR-01 |
| US-05 | PR-05 | BRL-03 | FR-06 | SCR-03 |
| US-06 | PR-04 | BRL-03 | FR-05 | SCR-03 |
| US-07 | PR-06 | BRL-02 | FR-07, FR-08 | SCR-04 |
| US-08 | PR-06 | BRL-02 | FR-09 | SCR-04 |
| US-09 | PR-07 | n/a | FR-10 | n/a |
| US-10 | PR-07 | BRL-01 to 04 | FR-12 | n/a |
Every PR has at least one story. Every business rule from the brief (BRL-01, BRL-02, BRL-03) has stories. Gap: no story yet for the Admin Seat Wall variant, which reuses SCR-03 and SCR-04.
