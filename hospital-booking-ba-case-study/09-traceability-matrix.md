# 09 - Traceability Matrix and Coverage Check

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

---

## 1. End-to-end traceability (BR → UC → US → FR → TC)
| BR | Use Case | User Story | FR / NFR | Test Cases |
|---|---|---|---|---|
| BR-01 | UC-01, UC-03 | US-01, US-04 | FR-01, FR-04 | TC-01, TC-02, TC-09, TC-10, TC-11 |
| BR-02 | UC-02, UC-07 | US-03, US-10 | FR-03, FR-10 | TC-05 to TC-08, TC-26 |
| BR-03 | UC-01, UC-05 | US-02, US-09 | FR-02, FR-09 | TC-03, TC-04, TC-12, TC-22 to TC-24 |
| BR-04 | UC-03, UC-04 | US-05 | FR-05 | TC-13 to TC-15 |
| BR-05 | UC-03 | US-06, US-07 | FR-06, FR-07 | TC-16 to TC-18, TC-33 |
| BR-06 | UC-04 | US-08 | FR-08 | TC-19 to TC-21 |
| BR-07 | UC-06, UC-07 | US-10 | FR-10 | TC-25 to TC-28 |
| BR-08 | UC-08 | US-11 | FR-11 | TC-29, TC-30 |
| BR-09 | UC-02 | US-12, US-03 | FR-12, NFR-02, NFR-03, NFR-10 | TC-31, TC-32 |

## 2. NFR coverage
| NFR | Verified by |
|---|---|
| NFR-01 Performance | TC-35 |
| NFR-05 Usability | TC-33, TC-34 |
| NFR-07 Data integrity | TC-11, TC-14 |
| NFR-02, 03, 10 Security, privacy, audit | TC-31, TC-32 |
| NFR-04, 06, 08, 09 | Not covered by UAT; assigned to system, load, DR and cross-browser testing (outside this case study) |

## 3. Coverage check
- Every BR has at least one UC, US, FR and TC.
- Every High-priority FR has at least one High-priority TC.
- **Gaps and open items:** cancellation/refund policy values, reminder timings, hold duration, OTP limits, payment provider and HIS integration method are TBD and must be confirmed before test data and expected results are finalised.

## 4. Lessons and next steps
1. Validate all assumptions through stakeholder interviews and one day of desk observation.
2. Capture baselines for each KPI before setting final targets.
3. Prototype the booking flow (wireframes) and test with sample patients.
4. Plan Release 2: waitlist, telemedicine, mobile app, multi-branch.

## 5. Skills demonstrated
Requirements elicitation planning, stakeholder analysis, as-is/to-be process modelling, gap analysis, BRD/FRD writing, use cases, user stories with Given/When/Then criteria, UAT design, traceability, and KPI-driven thinking drawn from analytics experience.
