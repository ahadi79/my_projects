# 06 - Functional and Non-Functional Requirements (FRD)

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

**Source:** BRD (04), Use Cases (05). Specifics not given by the source are marked **TBD** or **Proposed**.

---

## Part A - Functional Requirements

### FR-01 - Doctor Search
**Description:** Patients search for doctors by name, specialty or date.
**Related Business Requirement:** BR-01
**Related Use Case / User Story:** UC-01 / US-01
**Actor / User Role:** Patient, Staff
**Inputs:** Doctor name (partial), specialty, date.
**Processing / Business Rules:** Only active doctors with published schedules appear; results show next available date.
**Outputs:** List of doctors with specialty, fee, next available date.
**Preconditions:** Doctor master data loaded from HIS.
**Postconditions:** None.
**Alternative / Exception Handling:** No result: show message and suggest broader search.
**Priority:** High
**Acceptance / Verification Criteria:** Search returns correct matches; response time meets NFR-01.

### FR-02 - Slot Availability Display
**Description:** Show bookable slots per doctor and date.
**Related Business Requirement:** BR-03
**Related Use Case / User Story:** UC-01 / US-02
**Actor / User Role:** Patient, Staff
**Inputs:** Doctor, date range.
**Processing / Business Rules:** A slot is available only if not booked, not held, not on leave, and in the future. Booked and held slots are hidden or disabled.
**Outputs:** Slot list with time and status.
**Preconditions:** Doctor schedule exists.
**Postconditions:** None.
**Alternative / Exception Handling:** No slots: show next available date.
**Priority:** High
**Acceptance / Verification Criteria:** Displayed slots match the schedule and current bookings in 100% of test cases.

### FR-03 - Patient Registration and OTP Login
**Description:** Identify patients by verified mobile number.
**Related Business Requirement:** BR-02, BR-09
**Related Use Case / User Story:** UC-02 / US-03
**Actor / User Role:** Patient
**Inputs:** Mobile number, OTP, name, date of birth, gender (fields beyond mobile and name: TBD).
**Processing / Business Rules:** Mobile must be a valid Bangladeshi number format (rule detail TBD); OTP expires after a set time (**Proposed:** 5 minutes) and attempts are limited (**Proposed:** 5); existing patient matched by mobile and date of birth to avoid duplicate MRN; one account may hold family member profiles.
**Outputs:** Authenticated session; patient profile.
**Preconditions:** SMS service available.
**Postconditions:** Patient profile created or loaded.
**Alternative / Exception Handling:** Invalid or expired OTP shows error and resend option; lock after limit; possible duplicate flagged to staff.
**Priority:** High
**Acceptance / Verification Criteria:** Valid OTP logs in; invalid OTP never logs in; no duplicate MRN created for same mobile and date of birth.

### FR-04 - Book Appointment
**Description:** Create a confirmed appointment for a selected slot.
**Related Business Requirement:** BR-01, BR-03
**Related Use Case / User Story:** UC-03 / US-04
**Actor / User Role:** Patient, Staff
**Inputs:** Patient (self or family member), doctor, slot, reason for visit.
**Processing / Business Rules:** Slot held on selection (**Proposed:** 10 minutes); one slot can have only one confirmed booking; booking confirmed only after payment confirmation (or staff-recorded payment); unique booking ID generated.
**Outputs:** Booking record with ID and status "Confirmed".
**Preconditions:** Patient authenticated; slot free.
**Postconditions:** Slot marked booked; record saved to HIS.
**Alternative / Exception Handling:** Slot taken: show alternatives; hold expiry: release slot and notify.
**Priority:** High
**Acceptance / Verification Criteria:** Two simultaneous attempts on one slot produce exactly one confirmed booking.

### FR-05 - Online Payment and Refund
**Description:** Collect consultation fee online and handle failure and refund.
**Related Business Requirement:** BR-04
**Related Use Case / User Story:** UC-03, UC-04 / US-05
**Actor / User Role:** Patient, Cashier (reconciliation)
**Inputs:** Payment method, amount (from doctor fee master).
**Processing / Business Rules:** Fee is read from master data, not entered by patient; payment status confirmed by gateway callback; refund amount per cancellation policy (**TBD**); receipt generated.
**Outputs:** Payment record, receipt, refund record when applicable.
**Preconditions:** Slot held.
**Postconditions:** Payment linked to booking.
**Alternative / Exception Handling:** Failed payment: retry or release hold; payment success but booking failure: alert and automatic refund if unresolved within a defined window (**TBD**); duplicate callback ignored.
**Priority:** High
**Acceptance / Verification Criteria:** Every confirmed booking has exactly one successful payment record; reconciliation report shows zero unmatched payments in UAT.

### FR-06 - Confirmation Notification
**Description:** Notify patient of confirmed booking.
**Related Business Requirement:** BR-05
**Related Use Case / User Story:** UC-03 / US-06
**Actor / User Role:** System
**Inputs:** Booking record.
**Processing / Business Rules:** SMS and email contain booking ID, doctor, date, time, hospital location; language per patient preference (Bangla/English).
**Outputs:** SMS, email.
**Preconditions:** Booking confirmed.
**Postconditions:** Notification log stored.
**Alternative / Exception Handling:** Delivery failure: retry and log; booking remains valid.
**Priority:** High
**Acceptance / Verification Criteria:** Confirmation sent within the NFR-01 target after booking; content matches booking.

### FR-07 - Appointment Reminders
**Description:** Send reminders before appointments.
**Related Business Requirement:** BR-05
**Related Use Case / User Story:** UC-03 / US-07
**Actor / User Role:** System
**Inputs:** Confirmed bookings, reminder schedule.
**Processing / Business Rules:** Reminder timing (**Proposed:** 24 hours and 2 hours before); no reminder for cancelled bookings.
**Outputs:** SMS reminder.
**Preconditions:** Booking confirmed, in future.
**Postconditions:** Reminder log.
**Alternative / Exception Handling:** Failure: retry once and log.
**Priority:** Medium
**Acceptance / Verification Criteria:** Reminders sent at configured times; none sent for cancelled bookings.

### FR-08 - Cancel and Reschedule
**Description:** Patients or staff change or cancel bookings.
**Related Business Requirement:** BR-06
**Related Use Case / User Story:** UC-04 / US-08
**Actor / User Role:** Patient, Staff
**Inputs:** Booking ID, new slot (for reschedule).
**Processing / Business Rules:** Allowed only before cutoff (**TBD**); refund per policy (**TBD**); original slot released only after new slot is confirmed for reschedule; maximum reschedules per booking (**TBD**).
**Outputs:** Updated booking, notification, refund record if applicable.
**Preconditions:** Booking status Confirmed.
**Postconditions:** Slot availability updated.
**Alternative / Exception Handling:** Outside window: block and show staff contact.
**Priority:** Medium
**Acceptance / Verification Criteria:** Released slots become bookable immediately; refund amount matches policy table.

### FR-09 - Doctor Schedule Management
**Description:** Maintain schedule, slot length, capacity and leave.
**Related Business Requirement:** BR-03
**Related Use Case / User Story:** UC-05 / US-09
**Actor / User Role:** Doctor, Administrator
**Inputs:** Days, hours, slot length, capacity, leave dates.
**Processing / Business Rules:** No overlapping sessions; changes affecting existing bookings must list those bookings and require action.
**Outputs:** Published schedule.
**Preconditions:** Authorised user.
**Postconditions:** Slots generated or removed.
**Alternative / Exception Handling:** Conflicts shown before save.
**Priority:** High
**Acceptance / Verification Criteria:** Slots match configured rules; affected bookings are listed on conflicting changes.

### FR-10 - Check-in, Walk-in and Staff Booking
**Description:** Staff verify arrival, update status, and book for phone/walk-in patients.
**Related Business Requirement:** BR-07, BR-02
**Related Use Case / User Story:** UC-06, UC-07 / US-10
**Actor / User Role:** Front-desk Staff
**Inputs:** Booking ID or mobile; status.
**Processing / Business Rules:** Statuses: Confirmed, Checked-in, Completed, No-show, Cancelled; no-show cutoff **TBD**; channel recorded (Online, Staff).
**Outputs:** Updated status; receipt for counter payments.
**Preconditions:** Staff authenticated.
**Postconditions:** Status stored for reporting.
**Alternative / Exception Handling:** Booking not found or unpaid: guide to resolution.
**Priority:** High
**Acceptance / Verification Criteria:** Status transitions follow the allowed order only; staff bookings appear in the same schedule.

### FR-11 - Dashboard and Reports
**Description:** Provide management reporting.
**Related Business Requirement:** BR-08
**Related Use Case / User Story:** UC-08 / US-11
**Actor / User Role:** Management, Administrator
**Inputs:** Date range, doctor, specialty, channel.
**Processing / Business Rules:** KPIs: bookings by channel, utilisation (booked vs available slots), no-show rate, cancellation rate, online revenue, peak hours. Metric definitions documented in the data dictionary below.
**Outputs:** Dashboard and CSV export.
**Preconditions:** Booking data present.
**Postconditions:** None.
**Alternative / Exception Handling:** Empty period: empty-state message.
**Priority:** Medium
**Acceptance / Verification Criteria:** Report totals equal the raw booking records for the same filters.

### FR-12 - Role-Based Access and Audit Log
**Description:** Restrict access and record key actions.
**Related Business Requirement:** BR-09
**Related Use Case / User Story:** UC-02 / US-12
**Actor / User Role:** Administrator, all users
**Inputs:** User role, action.
**Processing / Business Rules:** Permissions per matrix below; log booking create/change/cancel, payment, login, schedule change, data export, with user, time and old/new value.
**Outputs:** Access decision; audit entries.
**Preconditions:** Roles configured.
**Postconditions:** Immutable log.
**Alternative / Exception Handling:** Unauthorised action denied and logged.
**Priority:** High
**Acceptance / Verification Criteria:** Users cannot perform actions outside their role; every listed action produces a log entry.

---

## Permission matrix
| Capability | Patient | Front desk | Doctor | Cashier | Admin | Management |
|---|---|---|---|---|---|---|
| Search and book (self) | Yes | Yes (for patient) | No | No | Yes | No |
| View own bookings | Yes | All | Own patients | No | All | Aggregate |
| Cancel/reschedule | Own | Any | No | No | Any | No |
| Manage schedule | No | No | Own | No | All | No |
| Check-in and status | No | Yes | Complete only | No | Yes | No |
| View payments | Own | No | No | Yes | Yes | Aggregate |
| Reports | No | No | Own summary | Payment report | Yes | Yes |
| Audit log | No | No | No | No | Yes | Read |

## Data dictionary (core fields)
| Entity | Field | Type | Notes |
|---|---|---|---|
| Patient | patient_id, MRN, name, mobile, DOB, gender | text/date | MRN from HIS |
| Doctor | doctor_id, name, specialty, fee | text/number | Fee from master data |
| Schedule | schedule_id, doctor_id, day, start, end, slot_minutes, capacity | mixed | |
| Slot | slot_id, schedule_id, datetime, status (Available/Held/Booked/Blocked) | mixed | |
| Booking | booking_id, patient_id, slot_id, status, channel, reason, created_at | mixed | |
| Payment | payment_id, booking_id, method, amount, status, gateway_ref | mixed | |
| Notification | notif_id, booking_id, type, channel, status, sent_at | mixed | |
| Audit | audit_id, user, action, entity, old, new, timestamp | mixed | |

## Integrations
| System | Purpose | Status |
|---|---|---|
| HIS | Patient, doctor, schedule, booking sync | Method TBD |
| Payment gateway | Payment and refund | Provider TBD |
| SMS/email service | Notifications and OTP | Provider TBD |

---

## Part B - Non-Functional Requirements (all Proposed unless the hospital states otherwise)

| ID | Category | Requirement | Verification |
|---|---|---|---|
| NFR-01 | Performance | Search and slot list load within 3 seconds for 95% of requests on a typical mobile connection; confirmation SMS sent within 1 minute of booking (targets proposed) | Load and timing test |
| NFR-02 | Security | HTTPS for all traffic; OTP and session expiry; role-based access; no card data stored by the hospital system (handled by gateway) | Security review |
| NFR-03 | Privacy | Collect only needed personal data; consent captured; access to health-related data limited and logged; legal review TBD | Compliance sign-off |
| NFR-04 | Availability | 99.5% monthly availability for booking (proposed); planned maintenance outside peak hours | Monitoring report |
| NFR-05 | Usability | Mobile-first, Bangla and English, bookable in 5 steps or fewer, accessible font sizes | Usability test |
| NFR-06 | Scalability | Support peak concurrent users (number TBD) without double booking | Load test |
| NFR-07 | Data integrity | No double booking; payment and booking records reconcile daily | Reconciliation test |
| NFR-08 | Backup and recovery | Daily backup; recovery time and point objectives TBD | DR test |
| NFR-09 | Compatibility | Latest two versions of Chrome, Edge, Safari, Firefox; Android and iOS browsers | Cross-browser test |
| NFR-10 | Auditability | Audit logs retained for a period TBD and not editable | Audit test |

## Coverage check
All BR-01 to BR-09 map to at least one FR. BR-09 is also covered by NFR-02, NFR-03, NFR-10. Gaps: waitlist (Proposed Addition A9) is intentionally excluded from Release 1.
