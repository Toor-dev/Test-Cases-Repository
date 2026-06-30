# Test Case Template

A reusable template for documenting manual test cases. Copy this structure for each test case.

## Fields

| Field | Description |
|-------|-------------|
| **Test Case ID** | Unique identifier (e.g., HM-FUNC-001) |
| **Module** | Feature or component under test |
| **Title** | Concise description of the test scenario |
| **Priority** | High / Medium / Low |
| **Preconditions** | State or setup required before execution |
| **Test Data** | Input data used during the test |
| **Test Steps** | Ordered steps to execute |
| **Expected Result** | The correct, anticipated outcome |
| **Actual Result** | Observed outcome during execution |
| **Status** | Pass / Fail / Blocked / Not Run |
| **Remarks** | Notes, defect references, or observations |

---

## Test Case

| Field | Value |
|-------|-------|
| **Test Case ID** | HM-FUNC-001 |
| **Module** | User Authentication |
| **Title** | Verify successful login with valid credentials |
| **Priority** | High |
| **Preconditions** | A registered, active user account exists |
| **Test Data** | Email: `user@example.com`, Password: `Valid@123` |
| **Test Steps** | 1. Navigate to the login page.<br>2. Enter a valid email.<br>3. Enter the correct password.<br>4. Click the **Login** button. |
| **Expected Result** | User is authenticated and redirected to the dashboard; a session is created. |
| **Actual Result** | User logged in and redirected to the dashboard successfully. |
| **Status** | Pass |
| **Remarks** | Verified across Chrome and Firefox. |

---

### Filled Example (Compact Row Format)

| TC ID | Module | Title | Priority | Status |
|-------|--------|-------|----------|--------|
| HM-FUNC-001 | User Authentication | Verify successful login with valid credentials | High | Pass |
