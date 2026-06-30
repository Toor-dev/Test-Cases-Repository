# Africa Travel Hub — Contact / Support Module Test Cases

This document contains manual test cases for the **Contact Support** module. Coverage includes required-field validation, email validation, message-length BVA, successful submission, EP, UI, and security checks.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| ATH-CONTACT-001 | Contact | High | Contact form is loaded | 1. Fill name, email, and a valid message. 2. Click **Send**. | Name: `John D`, Email: `john@example.com`, Message: `Need help with my booking.` | Form submits successfully; success/acknowledgement message is shown. | Pass |
| ATH-CONTACT-002 | Contact | High | Contact form is loaded | 1. Leave the name field empty. 2. Fill the rest. 3. Submit. | Name: `` | Validation error "Name is required"; form not submitted. | Pass |
| ATH-CONTACT-003 | Contact | High | Contact form is loaded | 1. Leave the email field empty. 2. Submit. | Email: `` | Validation error "Email is required". | Pass |
| ATH-CONTACT-004 | Contact | High | Contact form is loaded | 1. Leave the message field empty. 2. Submit. | Message: `` | Validation error "Message is required". | Pass |
| ATH-CONTACT-005 | Contact | Medium | Email validation present (EP - invalid) | 1. Enter an invalid email format. 2. Submit. | Email: `john@@x` | Validation error "Enter a valid email address". | Pass |
| ATH-CONTACT-006 | Contact | Medium | Message field (BVA - below min) | 1. Enter a message shorter than the minimum length. 2. Submit. | Message: `Hi` (e.g. < 10 chars) | Rejected with a minimum-length validation message. | Pass |
| ATH-CONTACT-007 | Contact | Medium | Message field (BVA - max length) | 1. Enter a message at the maximum allowed length. 2. Submit. | Message: exactly max chars | Accepted at the boundary. | Pass |
| ATH-CONTACT-008 | Contact | Medium | Message field (BVA - above max) | 1. Enter a message exceeding the max length. 2. Submit. | Message: max + 1 chars | Input is truncated or rejected with a max-length message. | Pass |
| ATH-CONTACT-009 | Contact | Low | Contact form loaded | 1. Enter valid data with leading/trailing spaces in name. 2. Submit. | Name: `  John  ` | Whitespace trimmed; submission accepted. | Pass |
| ATH-CONTACT-010 | Contact | Medium | Contact form accepts free text (security) | 1. Enter an XSS payload in the message field. 2. Submit. | `<script>alert(1)</script>` | Input is sanitized/encoded; no script executes on submission or in admin view. | Pass |
