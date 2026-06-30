# Profile Module — Test Cases

Module: User Profile / Account Settings
Application: Handman (Service Marketplace Web App)
Scope: Manual functional, validation, UI, and security test cases for viewing and managing the user profile, avatar, contact details, and password.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| HM-PROF-001 | Profile | High | User is logged in | 1. Open the Profile page. 2. Review displayed details. | Logged-in account | Profile shows correct name, email, phone, and avatar matching the account. | Pass |
| HM-PROF-002 | Profile | High | On Profile page in edit mode | 1. Click "Edit Profile". 2. Update the full name. 3. Save. | Name: "John A. Smith" | Name is updated and persisted; success message shown. | Pass |
| HM-PROF-003 | Profile | Medium | Edit mode | 1. Clear the name field. 2. Save. | Name: (empty) | Required-field validation shown; change not saved. | Pass |
| HM-PROF-004 | Profile | Medium | Edit mode; name max length defined | 1. Enter name at maximum allowed length. 2. Save. (BVA — upper boundary) | Name: 50 chars | Input accepted without truncation error. | Pass |
| HM-PROF-005 | Profile | Low | Edit mode; name max length defined | 1. Enter name exceeding max length by one. 2. Save. (BVA — above boundary) | Name: 51 chars | Excess blocked or clear validation error shown. | Not Executed |
| HM-PROF-006 | Profile | High | Edit mode | 1. Update phone number with valid value. 2. Save. | Phone: +1 555 0100 200 | Phone updated and persisted; success message shown. | Pass |
| HM-PROF-007 | Profile | Medium | Edit mode | 1. Enter letters in phone field. 2. Save. (Negative / EP — invalid partition) | Phone: "abcd123" | Validation rejects non-numeric phone; change blocked. | Pass |
| HM-PROF-008 | Profile | Medium | Edit mode; phone length rule | 1. Enter phone shorter than minimum digits. 2. Save. (BVA — lower boundary) | Phone: "123" | Validation error for minimum length shown. | Pass |
| HM-PROF-009 | Profile | High | Edit mode | 1. Update email to a new valid address. 2. Save. | Email: john.new@example.com | Email change accepted; re-verification triggered per design. | Pass |
| HM-PROF-010 | Profile | High | Edit mode | 1. Enter malformed email. 2. Save. (EP — invalid partition) | Email: "john@" | Email format validation error shown; not saved. | Pass |
| HM-PROF-011 | Profile | Medium | Edit mode; another account exists | 1. Change email to one already registered. 2. Save. | Email: existing@example.com | Duplicate-email error shown; change rejected. | Pass |
| HM-PROF-012 | Profile | High | On Profile page | 1. Click "Upload Photo". 2. Select a valid JPG/PNG within size limit. 3. Confirm. | File: avatar.png (500 KB) | Avatar uploads, preview updates, and image persists after reload. | Pass |
| HM-PROF-013 | Profile | Medium | Avatar upload available | 1. Attempt to upload an unsupported file type. (Negative — file type) | File: resume.pdf | Upload rejected with "Unsupported file format" message. | Pass |
| HM-PROF-014 | Profile | Medium | Avatar upload; size limit defined | 1. Upload an image just over the max size. (BVA — above boundary) | File: photo.jpg (e.g. 5.1 MB > 5 MB) | Upload rejected with clear max-size message. | Pass |
| HM-PROF-015 | Profile | Low | Avatar upload; size limit defined | 1. Upload an image at exactly the max allowed size. (BVA — boundary) | File: photo.jpg (5 MB) | Upload succeeds at the boundary. | Not Executed |
| HM-PROF-016 | Profile | High | Logged in; on Change Password | 1. Enter correct current password. 2. Enter valid new password. 3. Confirm new password. 4. Save. | Old: correct; New: NewPass@123 | Password changed; confirmation shown; user can log in with new password. | Pass |
| HM-PROF-017 | Profile | High | Change Password screen | 1. Enter incorrect current password. 2. Enter valid new password. 3. Save. (Negative) | Old: wrong; New: NewPass@123 | Error "Current password is incorrect"; password not changed. | Pass |
| HM-PROF-018 | Profile | Medium | Change Password screen | 1. Enter new password and a non-matching confirmation. 2. Save. (Negative) | New: NewPass@123; Confirm: NewPass@124 | "Passwords do not match" validation shown; not saved. | Pass |
| HM-PROF-019 | Profile | Medium | Change Password; strength policy | 1. Enter a weak new password below policy. 2. Save. (BVA — strength) | New: "123" | Password-strength validation error shown; not saved. | Pass |
| HM-PROF-020 | Profile | Medium | Profile updated in one session | 1. Update profile and save. 2. Log out and log back in. 3. Reopen Profile. | Valid updates | All saved changes persist across sessions. | Pass |
