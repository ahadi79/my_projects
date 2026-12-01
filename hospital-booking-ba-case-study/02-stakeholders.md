# 02 - Stakeholder Identification

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

---

## 1. Stakeholder register
| ID | Stakeholder | Role in the process | Main interest / need | Influence | Interest |
|---|---|---|---|---|---|
| SH-01 | Patient / patient's guardian | Primary user | Easy booking, certainty of slot, fewer visits, secure payment | Medium | High |
| SH-02 | Doctor / consultant | Provides consultation | Accurate schedule, fewer no-shows, control over availability | High | High |
| SH-03 | Front-desk / reception staff | Handles walk-ins, check-in, phone bookings | Less manual work, a single reliable schedule | Medium | High |
| SH-04 | Cashier / accounts | Collects and reconciles fees | Digital payment records, fewer counter transactions | Medium | Medium |
| SH-05 | Hospital management / director | Sponsor and decision maker | Revenue, utilisation, reputation, reports | High | High |
| SH-06 | IT / HIS team | Owns the HIS and infrastructure | Safe integration, maintainable system | High | Medium |
| SH-07 | Compliance / legal | Data protection and regulation | Lawful handling of personal health data | High | Medium |
| SH-08 | Call-centre / hotline agents | Existing booking channel | Retain a working fallback channel | Low | High |
| SH-09 | Payment gateway / MFS provider | External service | Correct integration, settlement | Medium | Low |
| SH-10 | SMS / notification provider | External service | Message delivery | Low | Low |
| SH-11 | Business Analyst (author) | Elicits and documents requirements | Clear, testable, approved requirements | Medium | High |
| SH-12 | Development and QA team | Builds and tests | Unambiguous requirements | Medium | High |

## 2. Influence / interest grid
```mermaid
quadrantChart
    title Stakeholder Influence vs Interest
    x-axis Low Interest --> High Interest
    y-axis Low Influence --> High Influence
    quadrant-1 Manage closely
    quadrant-2 Keep satisfied
    quadrant-3 Monitor
    quadrant-4 Keep informed
    Management: [0.9, 0.9]
    Doctors: [0.85, 0.8]
    IT HIS team: [0.55, 0.8]
    Compliance: [0.5, 0.75]
    Patients: [0.9, 0.5]
    Front desk: [0.85, 0.5]
    Cashier: [0.5, 0.45]
    Hotline agents: [0.8, 0.2]
    Payment provider: [0.2, 0.5]
    SMS provider: [0.15, 0.2]
```

## 3. Engagement and communication plan
| Stakeholder | Method | Frequency | Purpose |
|---|---|---|---|
| Management | Steering update, dashboard | Fortnightly | Decisions, scope, budget |
| Doctors | Workshop, schedule walkthrough | Per milestone | Validate slot and availability rules |
| Front desk and hotline | Process walkthrough, UAT | Weekly during UAT | Validate flows, adoption, training |
| IT / HIS | Technical working session | Weekly | Integration design and risks |
| Compliance | Review meeting | Before design sign-off and go-live | Privacy and consent |
| Patients (sample) | Short interviews, prototype feedback | Once per release | Validate usability |

## 4. RACI (key deliverables)
R = Responsible, A = Accountable, C = Consulted, I = Informed

| Deliverable | BA | Management | Doctors | Front desk | IT/HIS | Compliance | QA/Dev |
|---|---|---|---|---|---|---|---|
| Problem statement and objectives | R | A | C | C | I | I | I |
| As-is / to-be process | R | I | C | C | C | I | I |
| BRD | R | A | C | C | C | C | I |
| FRD / NFR | R | I | C | C | A | C | C |
| User stories | R | I | C | C | I | I | A |
| UAT cases and execution | C | I | C | R | C | I | A |
| Go-live approval | C | A | C | C | R | C | C |

## 5. Elicitation techniques I would use
Stakeholder interviews (doctors, reception, cashier), observation of the live booking desk for one day, review of existing registers to estimate baselines, a short patient survey, and a prototype walkthrough.
