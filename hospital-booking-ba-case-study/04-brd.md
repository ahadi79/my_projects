# 04 - Business Requirements Document (BRD)
## Online Appointment Booking System, Shanti Care Hospital (fictional)

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

**Source used:** the problem statement and stakeholder analysis in files 01-03.
**Detail level:** Detailed.
**Assumption:** priorities are proposed by the author and need stakeholder confirmation.

---

## Business objectives
See OBJ-1 to OBJ-7 in [01-problem-statement-and-objectives.md](01-problem-statement-and-objectives.md). Targets are proposed; baselines are TBD.

---

### BR-01 - Online Appointment Booking
**Details:** Patients need to book an outpatient consultation at any time without calling or visiting the hospital.
**Functional Requirements:** Search doctors by name, specialty and date; select an available slot; confirm booking; receive a unique booking ID.
**Stakeholders:** Patients, front desk, hospital management.
**Priority:** High

### BR-02 - Patient Identity and Registration
**Details:** The hospital needs to identify each patient reliably and avoid duplicate records.
**Functional Requirements:** Register and log in using a mobile number verified by OTP; link or create a patient record (MRN) in the HIS; support booking for a family member.
**Stakeholders:** Patients, front desk, IT/HIS, compliance.
**Priority:** High

### BR-03 - Doctor Schedule and Slot Availability
**Details:** Booking must reflect each doctor's real availability, preventing double booking.
**Functional Requirements:** Doctors or staff define weekly schedule, slot length, leave and capacity; slots update in real time; temporary slot hold during booking.
**Stakeholders:** Doctors, front desk, IT/HIS.
**Priority:** High

### BR-04 - Online Payment of Consultation Fee
**Details:** Patients should be able to pay the consultation fee at booking to reduce counter queues and no-shows.
**Functional Requirements:** Pay through approved online methods (mobile financial service, card; gateway TBD); record payment against booking; issue receipt; handle failed payments and refunds per policy.
**Stakeholders:** Patients, cashier/accounts, payment provider, management.
**Priority:** High

### BR-05 - Confirmation and Reminders
**Details:** Patients need proof of booking and a reminder to reduce no-shows.
**Functional Requirements:** Send confirmation by SMS and email with booking ID, doctor, time, location; send reminder before the appointment (timing TBD).
**Stakeholders:** Patients, SMS provider, doctors.
**Priority:** High

### BR-06 - Cancellation and Rescheduling
**Details:** Patients need to change plans without calling, and the hospital needs freed slots to be reused.
**Functional Requirements:** Cancel or reschedule from the booking; apply cancellation and refund policy (rules TBD); release slot; notify patient.
**Stakeholders:** Patients, front desk, cashier, doctors.
**Priority:** Medium

### BR-07 - Staff Booking, Check-in and Walk-in Support
**Details:** Hotline and walk-in patients must still be served from the same schedule, and arrival must be verified quickly.
**Functional Requirements:** Staff can book, modify and cancel on behalf of a patient; check-in using booking ID or mobile; mark attended, no-show, completed; handle walk-ins when slots are free.
**Stakeholders:** Front desk, hotline agents, patients, doctors.
**Priority:** High

### BR-08 - Reporting and Analytics
**Details:** Management needs reliable data to track objectives and improve scheduling.
**Functional Requirements:** Dashboard and exportable reports for bookings by channel, doctor utilisation, no-show and cancellation rate, revenue from online payments, peak times.
**Stakeholders:** Management, doctors, finance.
**Priority:** Medium

### BR-09 - Data Privacy, Security and Audit
**Details:** Personal and health-related data must be protected and access traceable.
**Functional Requirements:** Role-based access; encrypted transmission; audit log of key actions; patient consent for data use; compliance with applicable rules (TBD legal review).
**Stakeholders:** Patients, compliance, IT/HIS, management.
**Priority:** High

---

## Assumptions, Open Questions and Proposed Additions
| # | Item | Type |
|---|---|---|
| A1 | HIS exposes an API or data exchange for patients, doctors and slots | Assumption |
| A2 | Cancellation window and refund percentage | TBD (management and finance) |
| A3 | Reminder timing (e.g. 24 hours and 2 hours before) | Proposed |
| A4 | Slot hold duration during payment (e.g. 10 minutes) | Proposed |
| A5 | Payment gateway and supported methods | TBD |
| A6 | Applicable data protection and health-data requirements | TBD (compliance) |
| A7 | Whether one patient can hold multiple bookings in the same time window | TBD |
| A8 | Bangla language support for SMS content | Proposed |
| A9 | Waitlist for fully booked doctors | Proposed addition (not in Release 1) |

## Stakeholders (summary)
See [02-stakeholders.md](02-stakeholders.md).

## BR priority summary
| BR | Title | Priority |
|---|---|---|
| BR-01 | Online Appointment Booking | High |
| BR-02 | Patient Identity and Registration | High |
| BR-03 | Doctor Schedule and Slot Availability | High |
| BR-04 | Online Payment | High |
| BR-05 | Confirmation and Reminders | High |
| BR-06 | Cancellation and Rescheduling | Medium |
| BR-07 | Staff Booking, Check-in, Walk-in | High |
| BR-08 | Reporting and Analytics | Medium |
| BR-09 | Privacy, Security, Audit | High |

## Sign-off (template)
| Name | Role | Decision | Date |
|---|---|---|---|
| TBD | Hospital Director | | |
| TBD | Head of IT | | |
| TBD | Chief Medical / Doctors' representative | | |
| Mirza Anto Ahadi Nur | Business Analyst (author) | Submitted | 1 Dec 2026 |
