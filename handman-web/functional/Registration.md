# Registration Module — Test Cases

Module: Account Registration / Sign Up
Application: Handman (Service Marketplace Web App)
Scope: Manual functional, validation, BVA/EP, UI, and security test cases for new-account creation.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| HM-REG-001 | Registration | High | Email not already registered | 1. Open Sign Up page. 2. Fill name, email, phone, password, confirm password. 3. Accept Terms. 4. Submit. | Valid unique details | Account is created; verification/OTP flow is triggered; success message shown. | Pass |
| HM-REG-002 | Registration | High | None | 1. Open Sign Up. 2. Leave all required fields empty. 3. Submit. | All empty | Inline required-field errors shown for each mandatory field; no account created. | Pass |
| HM-REG-003 | Registration | High | None | 1. Fill all fields except full name. 2. Submit. | Name: (empty); others valid | Required-field error for name; submission blocked. | Pass |
| HM-REG-004 | Registration | High | None | 1. Enter a malformed email. 2. Fill other fields validly. 3. Submit. (EP — invalid email) | Email: userexample.com | Email format validation error displayed; submission blocked. | Pass |
| HM-REG-005 | Registration | Medium | None | 1. Enter a valid-format email. 2. Fill other fields. 3. Submit. (EP — valid email) | Email: newuser@example.com | Email accepted as valid format; flow proceeds. | Pass |
| HM-REG-006 | Registration | High | None | 1. Enter phone with non-numeric characters. 2. Fill other fields. 3. Submit. (EP — invalid phone) | Phone: 12ab34cd | Phone validation error; submission blocked. | Pass |
| HM-REG-007 | Registration | Medium | Phone length rule defined (e.g., 10–15 digits) | 1. Enter phone shorter than minimum length. 2. Submit. (BVA — below lower boundary) | Phone: 12345 | Validation error for invalid phone length. | Pass |
| HM-REG-008 | Registration | Medium | Phone length rule defined | 1. Enter phone at exact minimum length. 2. Submit. (BVA — lower boundary) | Phone: minimum-length valid number | Phone accepted. | Pass |
| HM-REG-009 | Registration | Medium | Phone length rule defined | 1. Enter phone exceeding maximum length. 2. Submit. (BVA — above upper boundary) | Phone: 16+ digits | Validation error or input blocked at max length. | Not Executed |
| HM-REG-010 | Registration | High | Password policy: min 8 chars, mixed | 1. Enter password of 7 characters. 2. Submit. (BVA — below min) | Password: Test@12 | Password-strength error; submission blocked. | Pass |
| HM-REG-011 | Registration | High | Password policy: min 8 chars | 1. Enter password of exactly 8 valid characters. 2. Submit. (BVA — min boundary) | Password: Test@123 | Password accepted as meeting minimum strength. | Pass |
| HM-REG-012 | Registration | Medium | Password policy defined | 1. Enter a weak password (e.g., all lowercase, no number). 2. Observe strength meter. | Password: password | Strength indicator shows "weak"; policy error if rules unmet. | Pass |
| HM-REG-013 | Registration | Medium | Password policy max-length defined | 1. Enter password at the maximum allowed length. 2. Submit. (BVA — upper boundary) | Password: max-length valid string | Password accepted without truncation. | Not Executed |
| HM-REG-014 | Registration | High | None | 1. Enter password and a different confirm-password value. 2. Submit. | Password: Test@123; Confirm: Test@124 | "Passwords do not match" error; submission blocked. | Pass |
| HM-REG-015 | Registration | High | None | 1. Enter matching password and confirm-password. 2. Submit. | Password: Test@123; Confirm: Test@123 | Confirm-password check passes; flow proceeds. | Pass |
| HM-REG-016 | Registration | High | An account with the target email already exists | 1. Enter an already-registered email. 2. Fill remaining valid fields. 3. Submit. | Email: existing@example.com | Duplicate-email error shown; no second account created. | Pass |
| HM-REG-017 | Registration | High | Terms checkbox present | 1. Fill all valid fields. 2. Leave Terms unchecked. 3. Submit. | Valid details; Terms unchecked | Submission blocked with message to accept Terms & Conditions. | Pass |
| HM-REG-018 | Registration | High | OTP/email verification enabled | 1. Complete sign up. 2. Retrieve OTP/verification link. 3. Enter correct OTP / open link. | OTP: correct code | Account is verified and activated; user can proceed to login. | Pass |
| HM-REG-019 | Registration | Medium | OTP verification enabled | 1. Complete sign up. 2. Enter an incorrect OTP. 3. Submit. | OTP: wrong code | Verification fails with clear error; resend option available; account stays unverified. | Pass |
| HM-REG-020 | Registration | Medium | None | 1. Enter script/SQL payload into the name field. 2. Fill other valid fields. 3. Submit. (Security) | Name: <script>alert(1)</script> | Input sanitized/escaped or rejected; no script execution or injection; safe handling. | Pass |
