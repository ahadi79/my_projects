# 03 - As-Is and To-Be Process Flows

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

---

## 1. As-is process (phone / counter booking)
*(Assumed from typical practice; to be validated by observation.)*

```mermaid
flowchart TD
    A([Patient needs a consultation]) --> B{Channel}
    B -->|Phone| C[Call hotline during office hours]
    B -->|Walk-in| D[Travel to hospital reception]
    C --> E{Call answered?}
    E -->|No| C
    E -->|Yes| F[Agent asks doctor, date, patient details]
    D --> G[Wait in queue at reception]
    G --> F
    F --> H[Agent checks paper register / spreadsheet]
    H --> I{Slot free?}
    I -->|No| J[Suggest another time or doctor]
    J --> F
    I -->|Yes| K[Write booking in register]
    K --> L[Patient told verbal time / token]
    L --> M[Patient arrives on the day]
    M --> N[Pay fee at cashier counter]
    N --> O[Reception verifies register and issues serial]
    O --> P([Consultation])
```

### As-is swimlane summary
| Step | Patient | Front desk / hotline | Cashier | Doctor |
|---|---|---|---|---|
| 1 | Calls or visits | Answers, collects details | - | - |
| 2 | Waits | Checks register manually | - | - |
| 3 | Accepts slot | Writes booking | - | - |
| 4 | Arrives, queues | Verifies booking | Collects fee | - |
| 5 | Consultation | Issues serial | - | Sees patient |

## 2. To-be process (online booking with fallback channel)

```mermaid
flowchart TD
    A([Patient opens hospital website]) --> B[Search by doctor / specialty / date]
    B --> C[View available slots]
    C --> D[Select slot]
    D --> E{Logged in?}
    E -->|No| F[Login or register with mobile OTP]
    F --> G
    E -->|Yes| G[Confirm patient and reason for visit]
    G --> H[Slot temporarily held]
    H --> I[Pay consultation fee online]
    I --> J{Payment successful?}
    J -->|No| K[Release hold after timeout / retry]
    K --> C
    J -->|Yes| L[Booking confirmed, saved to HIS]
    L --> M[SMS and email confirmation with booking ID]
    M --> N[Reminder sent before appointment]
    N --> O{Patient action}
    O -->|Cancel / reschedule| P[Apply policy, free slot, notify]
    O -->|Attend| Q[Check in at reception with booking ID]
    Q --> R[Doctor consultation]
    R --> S[Appointment marked completed]
    P --> C
    S --> T([Data feeds dashboard and reports])
```

### To-be fallback: hotline and walk-in
Front-desk staff use the **same system** (staff booking screen) so that one schedule is the single source of truth. Paper registers are retired.

## 3. Gap analysis (as-is vs to-be)
| Area | As-is | To-be | Related BR |
|---|---|---|---|
| Availability | Phone/counter hours only | 24/7 online | BR-01 |
| Slot visibility | Unknown before contact | Real-time slots | BR-03 |
| Identity | Name and phone in register | Verified mobile, linked to MRN | BR-02 |
| Payment | At counter on the day | Online at booking | BR-04 |
| Confirmation | Verbal | SMS/email with booking ID | BR-05 |
| Change of plan | Call or visit | Self-service cancel/reschedule | BR-06 |
| Check-in | Manual register check | Booking ID / OTP verification | BR-07 |
| Data | None | Dashboard and reports | BR-08 |
| Privacy | Paper exposure | Role-based access and audit | BR-09 |

## 4. Process improvement opportunities
1. Remove the double handling of the register at check-in.
2. Move payment forward to cut counter queues.
3. Use reminders to reduce no-shows.
4. Use the data to review slot length and doctor load.

## 5. Process risks
| Risk | Impact | Mitigation |
|---|---|---|
| Older patients unable to use the web | Exclusion | Keep hotline and staff-assisted booking |
| Payment succeeds but booking fails | Money without slot | Reconciliation and automatic refund (FR-05) |
| HIS integration delay | Late launch | Phase integration; manual sync fallback (TBD) |
| Staff resistance | Low adoption | Training, involve front desk in UAT |
