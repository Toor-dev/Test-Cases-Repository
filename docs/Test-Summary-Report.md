# Test Summary Report

**Report Date:** 2026-06-29
**Prepared By:** SQA Engineer
**Test Cycle:** Cycle 4 — QA / Staging

## 1. Summary

This report summarizes the results of the manual testing cycle executed across the three
projects: **Handman**, **Africa Travel Hub**, and **Wanyumba**. Testing covered functional,
regression, and exploratory activities, along with API validation. The majority of core
features performed as expected; a small number of defects were identified, primarily in
booking, checkout, and payment flows.

## 2. Scope

- Functional and regression testing of core user journeys.
- Exploratory charter-based sessions.
- API validation of key endpoints via Postman.
- Cross-browser and responsive UI verification.

**Out of scope:** performance testing, automation, and security audits.

## 3. Test Execution Metrics

| Module | Total | Passed | Failed | Blocked |
|--------|-------|--------|--------|---------|
| Handman — Authentication | 18 | 17 | 1 | 0 |
| Handman — Booking & Payments | 24 | 19 | 3 | 2 |
| Africa Travel Hub — Search | 20 | 19 | 1 | 0 |
| Africa Travel Hub — Checkout | 16 | 12 | 3 | 1 |
| Wanyumba — Listings | 22 | 21 | 1 | 0 |
| Wanyumba — Search & Inquiry | 19 | 18 | 0 | 1 |
| **Total** | **119** | **106** | **9** | **4** |

**Pass Rate:** 89.1% (106 / 119)

## 4. Defect Summary by Severity

| Severity | Count | Open | Closed |
|----------|-------|------|--------|
| Critical | 1 | 0 | 1 |
| Major | 5 | 3 | 2 |
| Minor | 7 | 4 | 3 |
| Trivial | 4 | 1 | 3 |
| **Total** | **17** | **8** | **9** |

## 5. Observations

- Authentication and search flows are stable across all three projects.
- Booking and checkout flows account for the majority of Major defects, mainly around
  payment confirmation and validation handling.
- Two blocked test cases were due to unavailable third-party payment sandbox access.
- Minor UI inconsistencies were observed on mobile (responsive) views.
- API responses were generally consistent with the documented contract; one endpoint
  returned an incorrect HTTP status code for invalid input.

## 6. Conclusion & Sign-off

The build is **conditionally acceptable** for release pending resolution of the open Major
defects in the booking and checkout modules. No open Critical defects remain. Blocked test
cases should be re-executed once payment sandbox access is restored.

| Role | Name | Sign-off |
|------|------|----------|
| SQA Engineer | Sohaib Ahmad Khan Toor | Approved |
| QA Lead | — | Pending |
| Product Owner | — | Pending |
