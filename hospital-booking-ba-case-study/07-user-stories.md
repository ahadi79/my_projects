# 07 - User Stories and Acceptance Criteria

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

**Source:** BRD (04), Use Cases (05), FRD (06). Priorities are proposed.

---

### EP-01 - Find and Book an Appointment (BR-01, BR-02, BR-03)

### US-01 - Search for a Doctor
**User Story:** As a patient, I want to search doctors by name, specialty and date, so that I can find a suitable consultation without calling the hospital.
**Acceptance Criteria:**
1. Given I am on the booking page, when I select a specialty, then I see only doctors of that specialty with their next available date.
2. Given I type part of a doctor's name, when I search, then matching doctors are listed.
3. Given no doctor matches, when I search, then I see a "no results" message with suggestions.
**Priority:** High
**Dependencies:** Doctor data from HIS.
**Related Requirements:** BR-01 / UC-01 / FR-01
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-02 - View Available Slots
**User Story:** As a patient, I want to see real-time available slots, so that I do not travel or pay for an unavailable time.
**Acceptance Criteria:**
1. Given a doctor has a published schedule, when I open a date, then only available slots are selectable.
2. Given a slot is booked or held by someone else, when I view the list, then it is not selectable.
3. Given the doctor is on leave, when I open that date, then no slots are shown and the next available date is suggested.
**Priority:** High
**Dependencies:** US-09
**Related Requirements:** BR-03 / UC-01 / FR-02
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-03 - Register and Log in with OTP
**User Story:** As a patient, I want to log in with my mobile number and OTP, so that my bookings are linked to me without remembering a password.
**Acceptance Criteria:**
1. Given I enter a valid mobile number, when I request OTP, then I receive an OTP by SMS.
2. Given I enter the correct OTP, when I submit, then I am logged in and my profile is loaded or created.
3. Given I enter a wrong or expired OTP, when I submit, then I am not logged in and I can request a new OTP.
4. Given I exceed the allowed attempts, when I try again, then I am temporarily blocked.
**Priority:** High
**Dependencies:** SMS service.
**Related Requirements:** BR-02, BR-09 / UC-02 / FR-03
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-04 - Book an Appointment
**User Story:** As a patient, I want to book a slot for myself or a family member, so that I have a confirmed consultation.
**Acceptance Criteria:**
1. Given I am logged in and choose an available slot, when I confirm and payment succeeds, then I get a confirmed booking with a unique booking ID.
2. Given I choose to book for a family member, when I confirm, then the booking is linked to that person.
3. Given another patient books the same slot first, when I confirm, then I am told it is unavailable and offered alternatives.
**Priority:** High
**Dependencies:** US-02, US-03, US-05
**Related Requirements:** BR-01, BR-03 / UC-03 / FR-04
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-02 - Payment (BR-04)

### US-05 - Pay Consultation Fee Online
**User Story:** As a patient, I want to pay the fee online while booking, so that I avoid queues at the cashier.
**Acceptance Criteria:**
1. Given a held slot, when I pay with a supported method and it succeeds, then I receive a receipt and the booking is confirmed.
2. Given my payment fails, when the gateway returns failure, then no booking is confirmed and I can retry before the hold expires.
3. Given payment succeeded but booking could not be saved, when the system detects this, then an alert is raised and a refund is processed per policy.
**Priority:** High
**Dependencies:** Payment gateway (TBD).
**Related Requirements:** BR-04 / UC-03 / FR-05
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-03 - Notifications and Changes (BR-05, BR-06)

### US-06 - Receive Booking Confirmation
**User Story:** As a patient, I want an SMS and email confirmation, so that I have proof and details of my appointment.
**Acceptance Criteria:**
1. Given my booking is confirmed, when the system completes it, then I receive SMS and email with booking ID, doctor, date, time and location.
2. Given SMS delivery fails, when the system detects it, then it retries and the booking remains valid.
**Priority:** High
**Dependencies:** SMS/email service.
**Related Requirements:** BR-05 / UC-03 / FR-06
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-07 - Receive Reminders
**User Story:** As a patient, I want reminders before my appointment, so that I do not forget it.
**Acceptance Criteria:**
1. Given a confirmed future booking, when the reminder time is reached, then I receive an SMS reminder.
2. Given I cancelled the booking, when the reminder time is reached, then no reminder is sent.
**Priority:** Medium
**Dependencies:** US-06
**Related Requirements:** BR-05 / FR-07
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-08 - Cancel or Reschedule
**User Story:** As a patient, I want to cancel or reschedule online, so that I can change plans without calling.
**Acceptance Criteria:**
1. Given a confirmed booking within the allowed window, when I cancel, then the slot is released, I am notified, and any refund follows the policy.
2. Given I reschedule to a new available slot, when I confirm, then my booking moves and the old slot is released.
3. Given the booking is outside the allowed window, when I try to cancel, then I am blocked and shown how to contact staff.
**Priority:** Medium
**Dependencies:** US-05; policy rules TBD.
**Related Requirements:** BR-06 / UC-04 / FR-08
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-04 - Hospital Operations (BR-03, BR-07)

### US-09 - Manage Doctor Schedule
**User Story:** As a doctor or administrator, I want to set my sessions, slot length and leave, so that patients only see real availability.
**Acceptance Criteria:**
1. Given I define a weekly session, when I save, then slots are generated at the chosen length.
2. Given I add leave on a date with existing bookings, when I save, then the system lists affected bookings and requires action.
3. Given I create overlapping sessions, when I save, then the system rejects it with an error.
**Priority:** High
**Dependencies:** HIS roster.
**Related Requirements:** BR-03 / UC-05 / FR-09
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-10 - Check-in and Staff Booking
**User Story:** As front-desk staff, I want to check patients in and book for callers and walk-ins in the same system, so that there is one reliable schedule.
**Acceptance Criteria:**
1. Given a patient arrives with a booking ID, when I search it, then I see booking and payment status and can mark checked-in.
2. Given a walk-in patient and a free slot, when I book, then the booking appears in the shared schedule with channel "Staff".
3. Given a booking is unpaid or not found, when I search, then I am shown the reason and the next step.
**Priority:** High
**Dependencies:** US-04
**Related Requirements:** BR-07 / UC-06, UC-07 / FR-10
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### EP-05 - Insight and Control (BR-08, BR-09)

### US-11 - View Dashboard and Reports
**User Story:** As hospital management, I want a dashboard of bookings, no-shows and utilisation, so that I can track objectives and improve scheduling.
**Acceptance Criteria:**
1. Given data exists, when I select a date range, then I see bookings by channel, utilisation, no-show and cancellation rate.
2. Given I export a report, when I download CSV, then totals match the screen.
3. Given no data for the range, when I view it, then an empty-state message appears.
**Priority:** Medium
**Dependencies:** US-04, US-10
**Related Requirements:** BR-08 / UC-08 / FR-11
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

### US-12 - Role-Based Access and Audit Trail
**User Story:** As an administrator, I want role-based access and an audit log, so that patient data is protected and actions are traceable.
**Acceptance Criteria:**
1. Given a user role, when the user tries an action outside the permission matrix, then it is denied and logged.
2. Given a booking is changed, when I open the audit log, then I see who changed what and when.
3. Given a log entry exists, when anyone tries to edit it, then the system prevents it.
**Priority:** High
**Dependencies:** None.
**Related Requirements:** BR-09 / FR-12 / NFR-02, NFR-03, NFR-10
**Definition of Done:** Functionality implemented, tested, acceptance criteria satisfied, and reviewed according to the team's agreed standards.

---

## Story-to-requirement coverage
| Story | BR | UC | FR |
|---|---|---|---|
| US-01 | BR-01 | UC-01 | FR-01 |
| US-02 | BR-03 | UC-01 | FR-02 |
| US-03 | BR-02, BR-09 | UC-02 | FR-03 |
| US-04 | BR-01, BR-03 | UC-03 | FR-04 |
| US-05 | BR-04 | UC-03 | FR-05 |
| US-06 | BR-05 | UC-03 | FR-06 |
| US-07 | BR-05 | UC-03 | FR-07 |
| US-08 | BR-06 | UC-04 | FR-08 |
| US-09 | BR-03 | UC-05 | FR-09 |
| US-10 | BR-07, BR-02 | UC-06, UC-07 | FR-10 |
| US-11 | BR-08 | UC-08 | FR-11 |
| US-12 | BR-09 | UC-02 | FR-12 |

All BRs are covered by at least one story.
