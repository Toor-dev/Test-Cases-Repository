# Wanyumba — Profile Test Cases

This document contains manual test cases for the **User Profile** module of the Wanyumba property platform. Coverage includes viewing and updating profile information, changing the password, field validation, and avatar upload (file type/size BVA) — with positive, negative, BVA, EP, UI, and security checks.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| WNY-PROF-001 | Profile | High | User is logged in | 1. Open the **Profile** page. | N/A | Profile loads showing current name, email, phone, and avatar. | Pass |
| WNY-PROF-002 | Profile | High | User is on the Profile page | 1. Edit the display name. 2. Click **Save**. | Name: `Jane Doe` | Name updates successfully; a success confirmation is shown and persists after refresh. | Pass |
| WNY-PROF-003 | Profile | High | User is on the Profile page | 1. Update the phone number with a valid value. 2. Save. | Phone: `0712345678` | Phone is updated and saved successfully. | Pass |
| WNY-PROF-004 | Profile | Medium | User is on the Profile page (validation) | 1. Clear the name field. 2. Save. | Name: (empty) | "Name is required" validation is shown; changes are not saved. | Pass |
| WNY-PROF-005 | Profile | Medium | User is on the Profile page (negative) | 1. Enter letters/symbols in the phone field. 2. Save. | Phone: `12ab!!` | Phone validation rejects the invalid input. | Pass |
| WNY-PROF-006 | Profile | Medium | User is on the Profile page (validation) | 1. Change email to an invalid format. 2. Save. | Email: `jane@@doe` | "Enter a valid email" validation is shown; not saved. | Pass |
| WNY-PROF-007 | Profile | Medium | Email change requires verification | 1. Change email to a new valid address. 2. Save. | Email: `new.email@example.com` | A verification email is sent; the change applies only after verification (per design). | Pass |
| WNY-PROF-008 | Profile | High | User on Change Password screen | 1. Enter correct current password. 2. Enter a valid new password and confirm. 3. Save. | Current: `Correct@123` / New: `NewPass@456` | Password is changed; success message shown; user can log in with the new password. | Pass |
| WNY-PROF-009 | Profile | High | Change Password (negative) | 1. Enter an incorrect current password. 2. Enter a new password. 3. Save. | Current: `WrongPass` / New: `NewPass@456` | Error "Current password is incorrect"; password is not changed. | Pass |
| WNY-PROF-010 | Profile | Medium | Change Password (validation) | 1. Enter mismatched new password and confirmation. 2. Save. | New: `NewPass@456` / Confirm: `NewPass@999` | "Passwords do not match" validation is shown; not saved. | Pass |
| WNY-PROF-011 | Profile | Medium | Change Password (BVA — policy) | 1. Enter a new password below the minimum length. 2. Save. | New: `Ab1!` (4 chars) | Password-strength/length validation is shown; weak password rejected. | Pass |
| WNY-PROF-012 | Profile | Medium | Avatar upload available (positive) | 1. Upload a valid image within the size limit. 2. Save. | File: `avatar.jpg` (~500 KB) | Avatar uploads, preview updates, and the new image persists. | Pass |
| WNY-PROF-013 | Profile | Medium | Avatar upload (EP — file type) | 1. Attempt to upload a non-image file. | File: `document.pdf` | Upload is rejected with "Only image files (JPG/PNG) are allowed". | Pass |
| WNY-PROF-014 | Profile | Medium | Avatar upload (BVA — file size) | 1. Upload an image exactly at the max size limit, then one just above it. | At limit (e.g. 5 MB) / Above (5 MB + 1 KB) | File at the limit is accepted; file above the limit is rejected with a clear size error. | Pass |
| WNY-PROF-015 | Profile | Low | Security — session/authorization | 1. While logged in as User A, attempt to load another user's profile-edit endpoint/URL. | Other user ID | Access is denied/redirected; a user cannot view or edit another user's profile. | Pass |
