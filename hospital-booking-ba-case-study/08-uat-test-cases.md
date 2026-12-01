# 08 - Basic UAT Plan and Test Cases

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

---

## 1. UAT plan
| Item | Detail |
|---|---|
| Objective | Confirm the system meets business requirements and is usable by real users before go-live |
| Participants | Front-desk staff, 2 doctors, cashier, 5 sample patients, management representative |
| Environment | UAT environment with test HIS data, gateway sandbox, test SMS numbers |
| Entry criteria | System testing complete; no open critical defects; test data loaded |
| Exit criteria | 100% of High-priority cases passed; no open Critical/High defects; sign-off by hospital representatives |
| Defect severity | Critical (blocks booking/payment or data loss), High (major function wrong), Medium (workaround exists), Low (cosmetic) |
| Sign-off | Hospital Director, Head of IT, Doctors' representative |

## 2. Test data (sample, fictional)
| Item | Value |
|---|---|
| Doctor A | Cardiology, Mon-Thu 4-8 pm, 15-min slots |
| Doctor B | Paediatrics, on leave on test date |
| Patient 1 | Returning patient with MRN |
| Patient 2 | New patient, no record |
| Patient 3 | Family member profile under Patient 1 |
| Payment | Gateway sandbox success, failure and timeout cases |

## 3. Test cases
Status: Not Run (template). Priority follows the linked requirement.

| TC | Title | Linked | Steps | Expected result | Priority |
|---|---|---|---|---|---|
| TC-01 | Search doctor by specialty | US-01, FR-01 | Open booking page, select Cardiology | Only cardiology doctors with next available date shown | High |
| TC-02 | Search with no match | US-01, FR-01 | Search a non-existing name | "No results" message with suggestions | Medium |
| TC-03 | View available slots | US-02, FR-02 | Open Doctor A, a valid date | Only free slots shown; booked or held slots not selectable | High |
| TC-04 | Doctor on leave | US-02, FR-02 | Open Doctor B on leave date | No slots; next available date suggested | Medium |
| TC-05 | OTP login success | US-03, FR-03 | Enter valid mobile, then correct OTP | Logged in; profile loaded or created | High |
| TC-06 | OTP wrong and expired | US-03, FR-03 | Enter wrong OTP; wait past expiry then enter correct OTP | Login denied; resend option shown | High |
| TC-07 | OTP attempt limit | US-03, FR-03 | Enter wrong OTP beyond limit | Temporary block message | Medium |
| TC-08 | No duplicate patient | US-03, FR-03 | Register Patient 1 mobile and DOB again | Existing MRN used; no new record | High |
| TC-09 | Book for self (happy path) | US-04, FR-04 | Select slot, confirm, pay successfully | Booking Confirmed; booking ID shown; slot unavailable to others | High |
| TC-10 | Book for family member | US-04, FR-04 | Choose Patient 3, book, pay | Booking linked to Patient 3 | Medium |
| TC-11 | Simultaneous booking of same slot | US-04, FR-04, NFR-07 | Two users select same slot and pay at once | Exactly one confirmed; other told slot unavailable | High |
| TC-12 | Hold expiry | US-04, FR-04 | Select slot, do not pay beyond hold time | Slot released; patient notified | High |
| TC-13 | Payment failure | US-05, FR-05 | Use sandbox failure card/number | No booking confirmed; retry offered | High |
| TC-14 | Payment OK, booking save fails | US-05, FR-05 | Simulate HIS save failure after payment | Alert raised; refund per policy; reconciliation shows record | High |
| TC-15 | Receipt issued | US-05, FR-05 | Complete successful payment | Receipt with correct amount and booking ID | Medium |
| TC-16 | Confirmation SMS and email | US-06, FR-06 | Complete booking | SMS and email with correct details received | High |
| TC-17 | Reminder sent | US-07, FR-07 | Booking at set reminder window | Reminder SMS at configured time | Medium |
| TC-18 | No reminder after cancel | US-07, FR-07 | Cancel booking before reminder time | No reminder sent | Medium |
| TC-19 | Cancel within window | US-08, FR-08 | Cancel eligible booking | Slot freed; refund per policy; notification sent | Medium |
| TC-20 | Cancel outside window | US-08, FR-08 | Cancel after cutoff | Blocked with staff contact message | Medium |
| TC-21 | Reschedule | US-08, FR-08 | Reschedule to new slot | Booking moved; old slot released only after new one confirmed | Medium |
| TC-22 | Create schedule | US-09, FR-09 | Create weekly session with 15-min slots | Correct slots generated and visible | High |
| TC-23 | Leave with existing bookings | US-09, FR-09 | Add leave on a booked date | Affected bookings listed; action required | High |
| TC-24 | Overlapping sessions | US-09, FR-09 | Create overlapping session | Rejected with error | Medium |
| TC-25 | Check-in | US-10, FR-10 | Search by booking ID and check in | Status Checked-in | High |
| TC-26 | Walk-in booking | US-10, FR-10 | Staff books free slot for walk-in | Booking in shared schedule, channel Staff | High |
| TC-27 | Unpaid or unknown booking at check-in | US-10, FR-10 | Search non-existing ID | Clear message and next step | Medium |
| TC-28 | Invalid status change | US-10, FR-10 | Try to mark Cancelled booking as Completed | Change blocked | Medium |
| TC-29 | Dashboard accuracy | US-11, FR-11 | Compare dashboard with raw bookings | Totals match | Medium |
| TC-30 | Export report | US-11, FR-11 | Export CSV | File totals equal on-screen totals | Medium |
| TC-31 | Role restriction | US-12, FR-12 | Patient tries admin screen URL | Access denied and logged | High |
| TC-32 | Audit trail | US-12, FR-12 | Change a booking, open audit log | Entry shows user, time, old and new value | High |
| TC-33 | Bangla interface and SMS | NFR-05, FR-06 | Switch to Bangla, book | UI and SMS correct in Bangla | Medium |
| TC-34 | Mobile usability | NFR-05 | Book on a phone browser with 5 test patients | Booked in 5 steps or fewer without help | Medium |
| TC-35 | Response time | NFR-01 | Measure search and slot list on mobile network | 95% of requests within 3 seconds | Medium |

## 4. Defect log template
| ID | TC | Description | Severity | Status | Owner | Date |
|---|---|---|---|---|---|---|
| D-001 | | | | | | |

## 5. UAT results summary template
| Metric | Value |
|---|---|
| Total cases | 35 |
| Passed | |
| Failed | |
| Blocked | |
| Open defects (Critical / High) | |
| Recommendation | Go / No-go |
