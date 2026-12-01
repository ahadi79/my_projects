# 01 - Problem Statement and Business Objectives

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

---

## 1. Background
Shanti Care Hospital (fictional) offers outpatient consultations across 12 specialties. Appointments are currently arranged mainly by phone calls to a hotline and by patients visiting the reception counter. *(Assumption: typical for mid-sized hospitals; to be validated through stakeholder interviews.)*

## 2. Problem statement
Patients who want a consultation must call during office hours or travel to the hospital to book, often with no certainty about doctor availability. Front-desk staff handle bookings in a paper register or spreadsheet, which causes missed calls, double bookings, long queues, and no reliable data on demand or no-shows. Doctors' time is lost to no-shows and uneven scheduling, and management cannot measure performance.

**In one sentence:** the hospital lacks a convenient, accurate, and measurable way for patients to find a doctor, book a slot, pay, and be reminded, which leads to patient dissatisfaction, wasted doctor capacity, and staff overload.

## 3. Assumed pain points (to validate)
| # | Pain point | Who feels it |
|---|---|---|
| P1 | Booking is possible only during hotline hours; calls go unanswered at peak times | Patient |
| P2 | Patient cannot see doctor availability before travelling | Patient |
| P3 | Manual registers lead to double booking and transcription errors | Front desk, Doctor |
| P4 | No reminders, so no-shows leave empty slots | Doctor, Management |
| P5 | Fee payment only at the counter, creating queues | Patient, Cashier |
| P6 | Rescheduling or cancelling requires another call or visit | Patient |
| P7 | No data on demand, wait times, or no-show rate | Management |

## 4. Business objectives and KPIs
Targets below are **proposed** and illustrative. Each needs a measured baseline (TBD) before approval.

| ID | Objective | KPI | Baseline | Proposed target |
|---|---|---|---|---|
| OBJ-1 | Make booking available 24/7 | % of appointments booked online | TBD | 40% within 6 months of go-live |
| OBJ-2 | Reduce front-desk booking workload | Avg. phone/counter booking time and call volume | TBD | 30% reduction in booking calls |
| OBJ-3 | Cut empty slots from no-shows | No-show rate | TBD | 25% relative reduction |
| OBJ-4 | Reduce counter queues for payment | % consultation fees paid online | TBD | 50% of online bookings prepaid |
| OBJ-5 | Eliminate double booking | Double-booking incidents per month | TBD | Zero |
| OBJ-6 | Give management usable data | Reports available without manual compilation | None | Daily dashboard live at go-live |
| OBJ-7 | Improve patient experience | Booking satisfaction score (post-visit survey) | TBD | 4.2 / 5 |

## 5. Scope
**In scope (Release 1):** doctor and slot search, patient registration/login by mobile OTP, booking, online payment, confirmation and reminders, cancellation and rescheduling, doctor schedule management, front-desk check-in and walk-in handling, basic reports, audit log.

**Out of scope (Release 1):** telemedicine/video consultation, e-prescription, diagnostic test booking, insurance claims, multi-branch roster optimisation, mobile native app (web responsive only), AI triage.

## 6. Constraints
- Must work on low-bandwidth mobile connections (**TBD** exact threshold).
- Bangla and English interface.
- Must integrate with the existing HIS (**TBD**).
- Budget and timeline: **TBD**.

## 7. Success criteria
The project is successful when OBJ-1 to OBJ-7 targets are met at 6 months after go-live and UAT exit criteria (see 08) are satisfied at launch.
