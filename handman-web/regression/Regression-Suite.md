# Handman — Regression Suite

Application: Handman (Service Marketplace Web & Mobile)
Purpose: A reusable regression checklist run after bug fixes, new features, or releases to confirm that existing core functionality still works as expected. Includes a quick **Smoke** subset and a **Full Regression** set organized by module.

> How to use: Execute the Smoke suite first on every build. If it passes, proceed to the relevant Full Regression sections impacted by the change. Mark each item Pass / Fail / Blocked and log defects for any failures.

---

## 1. Smoke Suite (Build Acceptance)

Run on every new build before deeper testing. If any item fails, reject the build.

| # | Check | Expected Result | Status |
|---|-------|-----------------|--------|
| S-01 | Application loads | Home page loads without errors | Pass |
| S-02 | User can log in | Valid credentials authenticate successfully | Pass |
| S-03 | User can log out | Session ends and redirects to login | Pass |
| S-04 | User can register | New account is created successfully | Pass |
| S-05 | Service listing loads | Services display with images and prices | Pass |
| S-06 | Service search works | Relevant results returned | Pass |
| S-07 | Create a booking | Booking is created and confirmed | Pass |
| S-08 | Make a payment | Payment completes on a valid card | Pass |
| S-09 | Profile loads | User details display correctly | Pass |
| S-10 | Notifications load | Notification panel opens without error | Pass |

---

## 2. Full Regression by Module

### 2.1 Authentication
| # | Check | Status |
|---|-------|--------|
| R-AUTH-01 | Login with valid credentials | Pass |
| R-AUTH-02 | Login rejects invalid credentials | Pass |
| R-AUTH-03 | Required-field validation on login | Pass |
| R-AUTH-04 | Account lockout after repeated failures | Pass |
| R-AUTH-05 | Logout terminates the session | Pass |
| R-AUTH-06 | Password reset / forgot-password flow | Pass |

### 2.2 Registration
| # | Check | Status |
|---|-------|--------|
| R-REG-01 | Register with valid data | Pass |
| R-REG-02 | Duplicate email rejected | Pass |
| R-REG-03 | Password strength enforced | Pass |
| R-REG-04 | Confirm-password mismatch handled | Pass |
| R-REG-05 | Terms & conditions acceptance required | Pass |
| R-REG-06 | Account verification / OTP works | Pass |

### 2.3 Services
| # | Check | Status |
|---|-------|--------|
| R-SVC-01 | Browse service categories | Pass |
| R-SVC-02 | Search returns relevant services | Pass |
| R-SVC-03 | Filter by category / price / rating | Pass |
| R-SVC-04 | Sort results | Pass |
| R-SVC-05 | Pagination works | Pass |
| R-SVC-06 | Service detail page loads | Pass |
| R-SVC-07 | Empty-results state shown correctly | Pass |

### 2.4 Booking
| # | Check | Status |
|---|-------|--------|
| R-BOOK-01 | Create a booking with valid slot | Pass |
| R-BOOK-02 | Validation when date/time missing | Pass |
| R-BOOK-03 | Unavailable slot blocked | Pass |
| R-BOOK-04 | Reschedule a booking | Pass |
| R-BOOK-05 | Cancel a booking | Pass |
| R-BOOK-06 | Booking history displays correctly | Pass |
| R-BOOK-07 | Duplicate/double-booking prevented | Pass |

### 2.5 Payments
| # | Check | Status |
|---|-------|--------|
| R-PAY-01 | Successful payment with valid card | Pass |
| R-PAY-02 | Declined/failed payment handled | Pass |
| R-PAY-03 | Card number validation (BVA) | Pass |
| R-PAY-04 | Refund processed correctly | Pass |
| R-PAY-05 | Payment history accurate | Pass |

### 2.6 Profile
| # | Check | Status |
|---|-------|--------|
| R-PROF-01 | View profile details | Pass |
| R-PROF-02 | Update profile and persist | Pass |
| R-PROF-03 | Avatar upload (type/size validation) | Pass |
| R-PROF-04 | Change password | Pass |
| R-PROF-05 | Field validation on profile edits | Pass |

### 2.7 Notifications
| # | Check | Status |
|---|-------|--------|
| R-NOTIF-01 | Booking confirmation notification | Pass |
| R-NOTIF-02 | Reminder notification | Pass |
| R-NOTIF-03 | Mark as read / mark all read | Pass |
| R-NOTIF-04 | Empty state displays correctly | Pass |

### 2.8 Cross-Cutting (UI / Compatibility)
| # | Check | Status |
|---|-------|--------|
| R-UI-01 | Responsive layout on mobile viewport | Pass |
| R-UI-02 | Works on Chrome, Firefox, Edge | Pass |
| R-UI-03 | No broken links or images | Pass |
| R-UI-04 | Navigation menu works on all pages | Pass |
| R-UI-05 | Session persists across navigation | Pass |
