# Africa Travel Hub — Booking Module Test Cases

This document contains manual test cases for the **Trip Booking** module. Coverage includes package selection, travel-date BVA, number-of-travelers BVA, guest details validation, availability checks, cancel/modify flows, EP, UI, and security checks.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| ATH-BOOK-001 | Booking | High | User logged in; a package is available | 1. Open a package detail page. 2. Click **Book Now**. | Package: `Kenya Safari 7D` | Booking form opens pre-populated with the selected package details. | Pass |
| ATH-BOOK-002 | Booking | High | Booking form open | 1. Select valid travel dates. 2. Set 2 travelers. 3. Fill guest details. 4. Click **Confirm Booking**. | Dates: `2026-09-10 to 2026-09-17`, Travelers: `2` | Booking is created; a confirmation/reference number is displayed. | Pass |
| ATH-BOOK-003 | Booking | High | Booking requires authentication | 1. As a guest (not logged in), attempt to book a package. | N/A | User is prompted to log in/register before proceeding. | Pass |
| ATH-BOOK-004 | Booking | High | Package has limited availability | 1. Select a package/date with no remaining slots. 2. Attempt to book. | Sold-out date | Booking is blocked with "No availability for selected dates". | Pass |
| ATH-BOOK-005 | Booking | Medium | Date picker present | 1. Select a departure date in the past. | Date: `2020-05-01` | Past dates are disabled or rejected with a validation message. | Pass |
| ATH-BOOK-006 | Booking | High | Date range required | 1. Select a return date earlier than departure date. | Depart: `2026-09-17`, Return: `2026-09-10` | Validation error "Return date must be after departure date". | Pass |
| ATH-BOOK-007 | Booking | Medium | Date BVA - same day | 1. Set departure and return on the same date. | `2026-09-10` to `2026-09-10` | Handled per policy (allowed for day-trips, or min-duration message). | Pass |
| ATH-BOOK-008 | Booking | Medium | Booking window BVA - earliest allowed | 1. Select the earliest bookable date (e.g. tomorrow). | Date: `2026-06-30` | Boundary date is accepted. | Pass |
| ATH-BOOK-009 | Booking | Medium | Booking window BVA - latest allowed | 1. Select the furthest future date allowed. | Date: `2027-06-29` | Boundary date is accepted; dates beyond are blocked. | Pass |
| ATH-BOOK-010 | Booking | High | Travelers field present (BVA - min valid) | 1. Set number of travelers to the minimum. | Travelers: `1` | Minimum value is accepted. | Pass |
| ATH-BOOK-011 | Booking | High | Travelers field present (BVA - below min) | 1. Set number of travelers to 0. | Travelers: `0` | Rejected with "At least 1 traveler required". | Pass |
| ATH-BOOK-012 | Booking | Medium | Travelers field present (BVA - max valid) | 1. Set travelers to the maximum allowed. | Travelers: `10` (max) | Maximum value is accepted. | Pass |
| ATH-BOOK-013 | Booking | Medium | Travelers field present (BVA - above max) | 1. Set travelers above the maximum. | Travelers: `11` | Rejected with "Maximum 10 travelers per booking". | Pass |
| ATH-BOOK-014 | Booking | Medium | Travelers field present (negative/invalid) | 1. Enter a negative or non-numeric value. | Travelers: `-2` / `abc` | Input is rejected/validated; no negative count accepted. | Pass |
| ATH-BOOK-015 | Booking | High | Guest details form present | 1. Submit booking with the full name field empty. | Name: `` | Validation error "Full name is required". | Pass |
| ATH-BOOK-016 | Booking | High | Guest details form present | 1. Enter an invalid email in guest details. 2. Submit. | Email: `guest@@x` | Validation error "Enter a valid email". | Pass |
| ATH-BOOK-017 | Booking | Medium | Guest details form present | 1. Enter an invalid phone number. 2. Submit. | Phone: `12ab!` | Validation error for invalid phone format. | Pass |
| ATH-BOOK-018 | Booking | Medium | Guest name field (EP - invalid chars) | 1. Enter numbers/symbols only in the name field. | Name: `12345` | Name validation rejects or flags invalid input per policy. | Pass |
| ATH-BOOK-019 | Booking | Medium | Guest name field (BVA - length) | 1. Enter a very long name exceeding the max length. | Name: 256+ chars | Input is truncated or rejected with a max-length message. | Pass |
| ATH-BOOK-020 | Booking | Medium | Multiple travelers booking | 1. Set travelers to 3. 2. Verify guest detail fields scale accordingly. | Travelers: `3` | Required guest fields appear/validate for each traveler as designed. | Pass |
| ATH-BOOK-021 | Booking | High | A confirmed booking exists | 1. Open **My Bookings**. 2. Select a booking. 3. Click **Modify**. 4. Change dates. 5. Save. | New dates valid | Booking is updated; new dates reflected; confirmation shown. | Pass |
| ATH-BOOK-022 | Booking | High | A confirmed booking exists | 1. Open a booking. 2. Click **Cancel**. 3. Confirm cancellation. | N/A | Booking status changes to **Cancelled**; refund/policy message shown per terms. | Pass |
| ATH-BOOK-023 | Booking | Medium | Cancellation policy enforced | 1. Attempt to cancel within a non-refundable window. | Within 24h of travel | Cancellation handled per policy (no refund / fee notice displayed). | Pass |
| ATH-BOOK-024 | Booking | Medium | Booking summary present | 1. Proceed to the review/summary step. 2. Verify package, dates, travelers, and total price. | N/A | Summary accurately reflects all selections before payment. | Pass |
| ATH-BOOK-025 | Booking | Medium | Booking form accepts free text (security) | 1. Enter an XSS payload in the guest name field. 2. Submit. | `<script>alert(1)</script>` | Input is sanitized/encoded; no script executes. | Pass |
