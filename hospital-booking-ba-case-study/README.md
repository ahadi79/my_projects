# Online Appointment Booking System for a Bangladeshi Hospital
## Business Requirements & Process Documentation Case Study

> **Author:** Mirza Anto Ahadi Nur  
> **Version:** 1.0 | **Date:** 1 December 2026  
> **Status:** Portfolio case study (illustrative scenario, fictional hospital)

---

## 1. Purpose of this case study
This case study documents how I would take a familiar, real-world process (booking a doctor's appointment at a private hospital in Bangladesh) from a business problem to testable requirements. It demonstrates the core responsibilities of an entry-level Software Business Analyst: eliciting and structuring requirements, mapping processes, writing user stories, and preparing UAT.

**Hospital:** "Shanti Care Hospital" is a **fictional** mid-sized private hospital in Dhaka, used only for illustration. No real organisation, statistics or interviews are represented.

## 2. How it connects to my analytics background
| Analytics skill | How it is applied here |
|---|---|
| Defining KPIs and reading reports | Business objectives carry measurable KPIs (BR-08, Section 4 of the Problem Statement) |
| Data cleaning and data quality | Duplicate-patient and phone-number validation rules (FR-03) |
| Dashboards and reporting | Appointment, no-show and utilisation reporting (FR-11) |
| Stakeholder reporting | Stakeholder map and communication plan (02) |
| Structured documentation | Fixed ID scheme with traceability from BR to UAT (09) |

## 3. Method and ID scheme
Documents follow a fixed traceability chain: **BR → UC → US → FR / NFR → TC**.

| Prefix | Meaning |
|---|---|
| BR | Business Requirement |
| UC | Use Case |
| EP / US | Epic / User Story |
| FR / NFR | Functional / Non-Functional Requirement |
| TC | UAT Test Case |

**Source rule:** the scenario is hypothetical. Anything that is a design choice and not a given fact is labelled **Assumption** or **TBD**. Numeric targets are *proposed* and must be validated against a real baseline before use.

## 4. Contents
| # | File | What it contains |
|---|---|---|
| 01 | [01-problem-statement-and-objectives.md](01-problem-statement-and-objectives.md) | Problem, objectives, KPIs, scope |
| 02 | [02-stakeholders.md](02-stakeholders.md) | Stakeholder register, influence/interest, RACI |
| 03 | [03-process-flows.md](03-process-flows.md) | As-is and to-be flows, gap analysis |
| 04 | [04-brd.md](04-brd.md) | Sample Business Requirements Document |
| 05 | [05-use-cases.md](05-use-cases.md) | Use cases |
| 06 | [06-functional-and-non-functional-requirements.md](06-functional-and-non-functional-requirements.md) | FRD with FR and NFR |
| 07 | [07-user-stories.md](07-user-stories.md) | Epics, user stories, acceptance criteria |
| 08 | [08-uat-test-cases.md](08-uat-test-cases.md) | UAT plan and test cases |
| 09 | [09-traceability-matrix.md](09-traceability-matrix.md) | End-to-end traceability and coverage check |

Diagrams use Mermaid syntax (renders in GitHub, GitLab, VS Code with a Mermaid extension, and Obsidian).

## 5. Key assumptions
1. The hospital runs a Hospital Information System (HIS) that holds patient records (MRN) and doctor rosters; integration is by API or file (**TBD**, to be confirmed with IT).
2. Patients primarily use mobile phones; Bangladeshi mobile numbers are the main identifier.
3. Mobile financial services (e.g. bKash, Nagad) and cards are expected payment options; the payment gateway is **TBD**.
4. SMS is the primary notification channel; email and app notification are secondary.
5. Applicable data protection and health-data rules must be confirmed by legal/compliance before build (**TBD**).
