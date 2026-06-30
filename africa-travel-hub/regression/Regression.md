# Africa Travel Hub — Regression Test Suite

This document defines the **regression test suite** for Africa Travel Hub, covering core flows across all modules. It is split into a **Smoke** section (critical-path, run on every build) and a **Full Regression** section (broad coverage, run before releases).

---

## 1. Smoke Test Suite (Critical Path)

Run on every deployment/build to confirm core functionality is intact.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| ATH-SMOKE-001 | Auth | High | Valid account exists | Log in with valid credentials. | `traveler@example.com / Valid@123` | Login succeeds; dashboard loads. | Pass |
| ATH-SMOKE-002 | Search | High | App is up | Search a known destination. | `Kenya` | Matching packages are returned. | Pass |
| ATH-SMOKE-003 | Package | High | Packages exist | Open a package detail page. | Any package | Details render with price, duration, and Book button. | Pass |
| ATH-SMOKE-004 | Booking | High | Logged in | Create a booking with valid dates/travelers. | Valid inputs | Booking confirmation number is generated. | Pass |
| ATH-SMOKE-005 | Payment | High | Booking ready | Pay with a valid test card. | Valid test card | Payment succeeds; receipt shown. | Pass |
| ATH-SMOKE-006 | Contact | Medium | App is up | Submit the contact form with valid data. | Valid inputs | Submission acknowledged. | Pass |
| ATH-SMOKE-007 | Auth | High | Logged in | Log out. | N/A | Session ends; redirected to login/home. | Pass |
| ATH-SMOKE-008 | Navigation | Medium | App is up | Load home, navbar, and footer links. | N/A | Key pages/links load without errors. | Pass |

---

## 2. Full Regression Suite

Run before each release to validate end-to-end behavior and previously fixed defects.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| ATH-REG-001 | Login | High | Account exists | Verify valid login and invalid login both behave correctly. | Valid + invalid creds | Valid logs in; invalid is rejected with generic error. | Pass |
| ATH-REG-002 | Login | High | Lockout enabled | Trigger repeated failed logins. | 5x wrong password | Lockout/throttle/CAPTCHA enforced. | Pass |
| ATH-REG-003 | Login | Medium | Logged in | Verify logout invalidates the session. | N/A | Protected pages inaccessible after logout. | Pass |
| ATH-REG-004 | Search | High | Packages exist | Search by destination (full and partial). | `Tanzania` / `Tan` | Correct matches returned in both cases. | Pass |
| ATH-REG-005 | Search | Medium | Filters available | Apply price, duration, and date filters together. | Combined filters | Result set respects all filters. | Pass |
| ATH-REG-006 | Search | Medium | Results present | Sort results ascending and descending by price. | Sort options | Ordering is correct in both directions. | Pass |
| ATH-REG-007 | Search | Medium | No data scenario | Search a destination with no packages. | `Antarctica` | "No packages found" shown. | Pass |
| ATH-REG-008 | Search | Low | Filters applied | Clear all filters. | N/A | Full list restored; filters reset. | Pass |
| ATH-REG-009 | Booking | High | Logged in | Complete a full booking happy path. | Valid inputs | Booking confirmed end-to-end. | Pass |
| ATH-REG-010 | Booking | High | Date validation | Verify departure/return date rules. | Return before depart | Validation blocks invalid range. | Pass |
| ATH-REG-011 | Booking | High | Travelers BVA | Test min, max, and out-of-range traveler counts. | `0 / 1 / 10 / 11` | Boundaries enforced correctly. | Pass |
| ATH-REG-012 | Booking | Medium | Availability | Attempt to book a sold-out date. | Sold-out date | Booking blocked with availability message. | Pass |
| ATH-REG-013 | Booking | High | Booking exists | Modify an existing booking. | New valid dates | Booking updated successfully. | Pass |
| ATH-REG-014 | Booking | High | Booking exists | Cancel a booking. | Refundable booking | Status changes to Cancelled; policy applied. | Pass |
| ATH-REG-015 | Booking | Medium | Guest details | Validate required guest fields and formats. | Empty/invalid fields | Appropriate validation errors. | Pass |
| ATH-REG-016 | Payment | High | Booking ready | Pay with valid card (success path). | Valid card | Payment succeeds; booking confirmed. | Pass |
| ATH-REG-017 | Payment | High | Payment page | Validate card number, expiry, and CVV. | Invalid card data | All field validations trigger correctly. | Pass |
| ATH-REG-018 | Payment | High | Decline scenario | Pay with a decline test card. | Decline card | Graceful failure; no booking; no double charge. | Pass |
| ATH-REG-019 | Payment | Medium | Coupon available | Apply and remove a valid coupon. | `SAVE10` | Totals recalculate correctly both ways. | Pass |
| ATH-REG-020 | Payment | Medium | Currency selector | Switch display currency. | `USD → EUR` | Totals convert consistently. | Pass |
| ATH-REG-021 | Payment | High | Paid booking | Process a refund on cancellation. | Refundable booking | Refund initiated per policy. | Pass |
| ATH-REG-022 | Payment | Medium | Double submit | Click Pay twice rapidly. | Valid card | Only one charge processed. | Pass |
| ATH-REG-023 | Contact | Medium | App is up | Submit contact form with valid and invalid data. | Valid + invalid | Success on valid; validation on invalid. | Pass |
| ATH-REG-024 | Contact | Low | Message field | Test message length boundaries. | Min/max chars | Boundaries enforced. | Pass |
| ATH-REG-025 | Security | High | Forms accept text | Inject XSS/SQL payloads across login, search, booking, contact. | Injection strings | Inputs sanitized; no execution/leak. | Pass |
| ATH-REG-026 | Security | High | App over HTTPS | Verify HTTPS on login, booking, and payment. | N/A | Secure connection enforced throughout. | Pass |
| ATH-REG-027 | UI/UX | Medium | App is up | Verify responsive layout on desktop, tablet, mobile. | Multiple viewports | Layout adapts without breakage. | Pass |
| ATH-REG-028 | UI/UX | Low | App is up | Verify navbar, footer, and broken-link check. | N/A | No broken links; navigation consistent. | Pass |
| ATH-REG-029 | Compatibility | Medium | Major browsers | Run core flows on Chrome, Firefox, Edge. | N/A | Consistent behavior across browsers. | Pass |
| ATH-REG-030 | Performance | Medium | App is up | Measure search and package-list load times. | Standard load | Pages load within acceptable thresholds. | Pass |
