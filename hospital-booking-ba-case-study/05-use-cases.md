# 05 - Use Cases

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

**Source:** BRD (04). Actors: Patient, Front-desk Staff, Doctor, Administrator; supporting systems: HIS, Payment Gateway, SMS/Email Service.

---

### UC-01 - Search Doctor and View Slots
**Primary Actor:** Patient
**Supporting Actors:** HIS
**Objective:** Find a suitable doctor and see available slots.
**Preconditions:** Doctor schedules published.
**Trigger:** Patient opens the booking page.
**Main Flow:**
1. Patient enters doctor name, specialty or date.
2. System lists matching doctors with next available date.
3. Patient selects a doctor.
4. System shows available slots for the chosen dates.
**Alternative Flows:** 2a. Patient filters by date or fee (proposed).
**Exception Flows:** 2b. No match: system shows "no doctor found" and suggests other dates or specialties.
**Postconditions:** Patient can select a slot.
**Related Requirements:** BR-01, BR-03 / FR-01, FR-02

### UC-02 - Register / Log in
**Primary Actor:** Patient
**Supporting Actors:** SMS Service, HIS
**Objective:** Be identified and linked to a patient record.
**Preconditions:** Patient has a mobile number.
**Trigger:** Patient chooses a slot while not logged in.
**Main Flow:**
1. Patient enters mobile number.
2. System sends OTP.
3. Patient enters OTP.
4. System verifies OTP and finds or creates the patient profile (linking MRN if existing).
**Alternative Flows:** 4a. Returning patient: system loads the profile and family members.
**Exception Flows:** 3a. Wrong or expired OTP: error and resend option. 3b. Too many attempts: temporary lock (limit TBD).
**Postconditions:** Patient session is active.
**Related Requirements:** BR-02, BR-09 / FR-03, FR-12

### UC-03 - Book and Pay for an Appointment
**Primary Actor:** Patient
**Supporting Actors:** Payment Gateway, HIS, SMS/Email Service
**Objective:** Secure a confirmed appointment.
**Preconditions:** Patient logged in; slot available.
**Trigger:** Patient confirms the selected slot.
**Main Flow:**
1. Patient selects who the visit is for and the reason.
2. System holds the slot.
3. System shows fee and payment options.
4. Patient pays.
5. Gateway confirms payment.
6. System confirms booking, generates booking ID, saves to HIS.
7. System sends SMS/email confirmation.
**Alternative Flows:** 3a. Patient books for a family member.
**Exception Flows:** 4a. Payment fails: hold released after timeout; patient may retry. 6a. Payment confirmed but save fails: system raises a reconciliation alert and auto-refunds if unresolved (window TBD). 2a. Slot just taken: system shows nearest alternatives.
**Postconditions:** Booking confirmed; slot unavailable to others.
**Related Requirements:** BR-01, BR-04, BR-05 / FR-04, FR-05, FR-06

### UC-04 - Cancel or Reschedule
**Primary Actor:** Patient
**Supporting Actors:** Payment Gateway, SMS/Email Service
**Objective:** Change or cancel a booking.
**Preconditions:** Booking exists and is not yet attended.
**Trigger:** Patient opens "My Appointments".
**Main Flow:**
1. Patient selects a booking and chooses cancel or reschedule.
2. System shows the applicable policy and refund result.
3. Patient confirms.
4. System updates the booking, frees or moves the slot, processes refund if applicable.
5. System notifies the patient.
**Alternative Flows:** 1a. Reschedule: patient picks a new slot (UC-01 flow), original slot freed after new one confirmed.
**Exception Flows:** 2a. Outside allowed window: system blocks change and advises contacting staff.
**Postconditions:** Booking updated; slot availability updated.
**Related Requirements:** BR-06 / FR-08

### UC-05 - Manage Doctor Schedule
**Primary Actor:** Doctor / Administrator
**Supporting Actors:** HIS
**Objective:** Keep slot availability accurate.
**Preconditions:** User authorised.
**Trigger:** Schedule change or leave.
**Main Flow:**
1. User opens doctor schedule.
2. User sets days, hours, slot length, capacity or leave.
3. System validates and publishes.
**Exception Flows:** 3a. Change affects existing bookings: system lists them and requires staff to reschedule or notify patients.
**Postconditions:** New availability visible.
**Related Requirements:** BR-03 / FR-09

### UC-06 - Check-in and Update Visit Status
**Primary Actor:** Front-desk Staff
**Supporting Actors:** Doctor, HIS
**Objective:** Verify arrival and track attendance.
**Preconditions:** Booking is confirmed for today.
**Trigger:** Patient arrives.
**Main Flow:**
1. Staff searches by booking ID or mobile.
2. System shows booking and payment status.
3. Staff marks patient checked in.
4. Doctor/system marks consultation completed.
**Alternative Flows:** Walk-in: staff books a free slot (UC-07 below).
**Exception Flows:** 2a. Unpaid or not found: staff directed to resolve at counter. 4a. Patient does not arrive: marked no-show after cutoff (TBD).
**Postconditions:** Status recorded for reporting.
**Related Requirements:** BR-07, BR-08 / FR-10

### UC-07 - Staff-Assisted Booking
**Primary Actor:** Front-desk / Hotline Staff
**Objective:** Book for patients who call or walk in.
**Trigger:** Patient calls or arrives.
**Main Flow:** Staff searches patient by mobile, selects doctor and slot, books, takes payment (online link or counter), system confirms.
**Exception Flows:** Slot full: offer alternatives. New patient: staff registers with mobile verification.
**Postconditions:** Booking recorded under channel "Staff".
**Related Requirements:** BR-07, BR-02 / FR-10

### UC-08 - View Reports
**Primary Actor:** Management
**Objective:** Monitor KPIs.
**Main Flow:** Manager opens dashboard, selects date range and filters, views and exports reports.
**Exception Flows:** No data: system shows empty-state message.
**Related Requirements:** BR-08 / FR-11

## UC-to-BR coverage
| BR | Covered by |
|---|---|
| BR-01 | UC-01, UC-03 |
| BR-02 | UC-02, UC-07 |
| BR-03 | UC-01, UC-05 |
| BR-04 | UC-03, UC-04 |
| BR-05 | UC-03 |
| BR-06 | UC-04 |
| BR-07 | UC-06, UC-07 |
| BR-08 | UC-08 |
| BR-09 | UC-02 (and NFR-02, NFR-03 for system-wide controls) |
