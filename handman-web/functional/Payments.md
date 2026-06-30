# Payments Module — Test Cases

Module: Payments / Checkout
Application: Handman (Service Marketplace Web App)
Scope: Manual functional, validation, BVA/EP, and security test cases for card payments, refunds, and payment history. All card data is fictitious test data only.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| HM-PAY-001 | Payments | High | Booking ready for payment; valid test card | 1. Proceed to checkout. 2. Enter valid card number, expiry, CVV, name. 3. Pay. | Valid test card | Payment succeeds; booking confirmed; receipt/confirmation shown. | Pass |
| HM-PAY-002 | Payments | High | Checkout open | 1. Enter a card number that fails the Luhn check. 2. Submit. (EP — invalid number) | Card: 1234 5678 9012 3456 | Validation rejects the invalid card number; payment blocked. | Pass |
| HM-PAY-003 | Payments | High | Checkout open | 1. Enter a card number shorter than the minimum digits. (BVA — below lower) | Card: 4111 1111 111 (15 digits) | Validation error for incomplete card number. | Pass |
| HM-PAY-004 | Payments | Medium | Checkout open | 1. Enter a card number with the maximum valid digits. (BVA — upper boundary) | Card: 19-digit valid test card | Card accepted at upper length boundary. | Not Executed |
| HM-PAY-005 | Payments | High | Checkout open | 1. Enter a past expiry date. 2. Submit. (Negative/BVA) | Expiry: 01/20 | Expired-card validation error; payment blocked. | Pass |
| HM-PAY-006 | Payments | Medium | Checkout open | 1. Enter expiry = current month/year. (BVA — boundary) | Expiry: current MM/YY | Card accepted as valid (not yet expired). | Pass |
| HM-PAY-007 | Payments | High | Checkout open | 1. Enter a 2-digit CVV. 2. Submit. (BVA — below valid length) | CVV: 12 | Validation error for invalid CVV length. | Pass |
| HM-PAY-008 | Payments | Medium | Checkout open | 1. Enter a 3-digit CVV. (BVA — valid length) | CVV: 123 | CVV accepted for standard cards. | Pass |
| HM-PAY-009 | Payments | Medium | Checkout open | 1. Enter non-numeric CVV. (EP — invalid) | CVV: abc | Non-numeric input rejected/blocked. | Pass |
| HM-PAY-010 | Payments | High | Checkout open | 1. Leave card fields empty. 2. Submit. (Negative) | All empty | Required-field validation for each card field; payment blocked. | Pass |
| HM-PAY-011 | Payments | High | Gateway test card for decline | 1. Enter a test card that triggers a decline. 2. Pay. | Decline test card | Payment fails gracefully with a clear "declined" message; booking not confirmed. | Pass |
| HM-PAY-012 | Payments | High | Gateway test card for insufficient funds | 1. Enter the insufficient-funds test card. 2. Pay. | Insufficient-funds test card | Specific failure reason shown; user can retry with another method. | Pass |
| HM-PAY-013 | Payments | Medium | Network failure simulated | 1. Trigger a network drop mid-payment. 2. Observe. | N/A | No double charge; idempotent handling; clear retry/contact message. | Not Executed |
| HM-PAY-014 | Payments | High | A successful, eligible payment exists | 1. Cancel an eligible booking. 2. Trigger refund. 3. Observe status. | Eligible paid booking | Refund is initiated; refund status reflected; user notified. | Pass |
| HM-PAY-015 | Payments | Medium | Refund processed | 1. Open payment/refund history. 2. Verify the refund entry. | Refunded transaction | Refund appears in history with correct amount, date, and status. | Pass |
| HM-PAY-016 | Payments | High | User has past transactions | 1. Open "Payment History". 2. Review entries. | N/A | Transactions listed with amount, date, method, status, and reference. | Pass |
| HM-PAY-017 | Payments | Medium | User has no transactions | 1. Open "Payment History" with no records. | Empty account | Empty-state message displayed; no error. | Pass |
| HM-PAY-018 | Payments | Medium | Multi-currency supported | 1. Check the displayed currency at checkout and on the receipt. | Locale/currency setting | Amounts show the correct currency symbol/code consistently. | Pass |
| HM-PAY-019 | Payments | High | Checkout page over HTTPS | 1. Inspect the payment page. 2. Verify TLS and that PAN/CVV are not exposed/logged. (Security) | N/A | Page served over HTTPS; sensitive data masked and not stored in plain text/logs. | Pass |
| HM-PAY-020 | Payments | Medium | Checkout open | 1. Enter card fields with leading/trailing spaces and formatting. 2. Submit. | Card: "4111 1111 1111 1111 " | Input normalized/trimmed; valid card accepted without error. | Pass |
