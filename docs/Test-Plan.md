# Test Plan

## 1. Introduction

This test plan describes the manual testing strategy, scope, and approach for the three
applications covered in this repository: **Handman** (service marketplace), **Africa Travel
Hub** (travel booking), and **Wanyumba** (property/real estate). It defines what will be
tested, how testing will be conducted, the environments used, and the criteria for starting
and completing testing activities.

## 2. Scope

### In Scope

- Functional testing of core user-facing features (authentication, search, booking/listing,
  payments, profile management, notifications).
- Regression testing of existing features after new builds or fixes.
- Exploratory testing via session-based charters.
- API validation using Postman for key back-end endpoints.
- UI and responsiveness checks across supported browsers and devices.
- Negative, boundary, and security-focused validation of inputs and access control.

### Out of Scope

- Performance, load, and stress testing.
- Automated test scripting and CI integration.
- Penetration testing and full security audits.
- Localization and accessibility compliance audits.
- Infrastructure, network, and deployment testing.

## 3. Test Objectives

- Verify that all features meet the documented requirements.
- Confirm new changes do not break existing functionality (regression).
- Validate data integrity across UI, API, and database layers.
- Identify, document, and track defects to resolution.
- Ensure consistent behavior across supported browsers and devices.

## 4. Test Approach

Testing is performed **manually** using the following techniques:

- **Functional Testing** — Requirement-based verification of features.
- **Regression Testing** — Re-execution of impacted test cases after changes.
- **Exploratory Testing** — Charter-driven, time-boxed investigative sessions.
- **API Testing** — Manual request/response validation in Postman.
- **Test Design Techniques** — Equivalence Partitioning, Boundary Value Analysis, and
  Negative testing to maximize coverage with efficient test sets.
- **Database Verification** — SQL queries to confirm back-end data correctness.

## 5. Environments

| Type | Details |
|------|---------|
| **Browsers** | Chrome, Firefox, Edge, Safari (latest stable versions) |
| **Mobile** | Android (Chrome), iOS (Safari); responsive and native app views |
| **Operating Systems** | Windows 11, macOS, Android, iOS |
| **API** | Postman against Staging/QA endpoints |
| **Database** | SQL-based back end (read-only verification access) |
| **Builds** | QA / Staging environment builds |

## 6. Entry & Exit Criteria

### Entry Criteria

- Requirements and acceptance criteria are available and reviewed.
- A stable test build is deployed to the QA/Staging environment.
- Test data and access credentials are provisioned.
- Test cases are written and reviewed.

### Exit Criteria

- All planned test cases are executed.
- No open Critical or High-severity defects remain.
- All deliverables are produced and reviewed.
- Test summary report is completed and signed off.

## 7. Roles & Responsibilities

| Role | Responsibility |
|------|----------------|
| **SQA Engineer** | Test design, execution, defect reporting, and reporting. |
| **QA Lead** | Test plan approval, prioritization, and sign-off. |
| **Developer** | Defect triage and resolution. |
| **Product Owner** | Requirement clarification and acceptance. |

## 8. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Unstable test builds | Blocked execution | Smoke test before full execution; gate on entry criteria. |
| Incomplete requirements | Coverage gaps | Clarify with Product Owner; document assumptions. |
| Limited test data | Reduced coverage | Prepare reusable test data sets in advance. |
| Tight timelines | Skipped tests | Risk-based prioritization of High-priority cases first. |
| Environment downtime | Delays | Maintain backup environment and schedule testing windows. |

## 9. Deliverables

- Test cases (functional, regression, exploratory charters).
- Bug reports.
- Requirements Traceability Matrix.
- Test Summary Report.
- Test execution metrics and defect logs.
