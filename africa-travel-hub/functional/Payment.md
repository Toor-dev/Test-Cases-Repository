# Africa Travel Hub — Payment Module Test Cases

This document contains manual test cases for the **Payment & Checkout** module. Coverage includes card field validation, successful payment, declines, refunds, coupon/discount codes, currency handling, BVA, EP, UI, and security checks.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| ATH-PAY-001 | Payment | High | A booking is ready for payment | 1. Proceed to payment. 2. Enter valid card details. 3. Click **Pay Now**. | Card: `4111 1111 1111 1111`, Exp: `12/29`, CVV: `123` | Payment succeeds; booking confirmed; receipt/confirmation displayed. | Pass |
| ATH-PAY-002 | Payment | High | Payment page loaded | 1. Enter a card number with invalid length. 2. Submit. | Card: `4111 1111` | Validation error "Enter a valid card number". | Pass |
| ATH-PAY-003 | Payment | High | Payment page loaded | 1. Enter a card number failing the Luhn check. 2. Submit. | Card: `1234 5678 9012 3456` | Card is rejected as invalid before processing. | Pass |
| ATH-PAY-004 | Payment | Medium | Payment page loaded | 1. Leave the card number field empty. 2. Submit. | Card: `` | Validation error "Card number is required". | Pass |
| ATH-PAY-005 | Payment | High | Payment page loaded | 1. Enter an expired card date. 2. Submit. | Exp: `01/20` | Validation error "Card has expired". | Pass |
| ATH-PAY-006 | Payment | Medium | Expiry field (BVA - current month) | 1. Enter the current month/year as expiry. | Exp: `06/26` | Boundary expiry is accepted (valid through end of month). | Pass |
| ATH-PAY-007 | Payment | Medium | CVV field (EP - valid) | 1. Enter a valid 3-digit CVV. 2. Submit valid card. | CVV: `123` | CVV accepted for a standard card. | Pass |
| ATH-PAY-008 | Payment | Medium | CVV field (BVA - too short) | 1. Enter a 2-digit CVV. 2. Submit. | CVV: `12` | Validation error "Enter a valid CVV". | Pass |
| ATH-PAY-009 | Payment | Medium | CVV field (BVA - too long) | 1. Enter a 5-digit CVV. 2. Submit. | CVV: `12345` | CVV rejected as invalid length. | Pass |
| ATH-PAY-010 | Payment | Medium | CVV field (EP - non-numeric) | 1. Enter letters in the CVV field. | CVV: `abc` | Non-numeric input is blocked/rejected. | Pass |
| ATH-PAY-011 | Payment | High | Gateway test card for decline | 1. Enter a card that triggers a decline. 2. Pay. | Decline test card | Payment fails gracefully with "Payment declined"; booking not confirmed; no double charge. | Pass |
| ATH-PAY-012 | Payment | Medium | Gateway test card for insufficient funds | 1. Enter an insufficient-funds test card. 2. Pay. | Insufficient-funds card | Clear failure message; user can retry with another method. | Pass |
| ATH-PAY-013 | Payment | High | Valid coupon code exists | 1. Enter a valid discount code. 2. Apply. | Coupon: `SAVE10` | Discount is applied; order total recalculated correctly. | Pass |
| ATH-PAY-014 | Payment | Medium | Coupon field present | 1. Enter an invalid/expired coupon code. 2. Apply. | Coupon: `EXPIRED99` | Error "Invalid or expired coupon"; total unchanged. | Pass |
| ATH-PAY-015 | Payment | Medium | Coupon applied | 1. Apply a valid coupon. 2. Remove it. | Coupon: `SAVE10` | Discount is removed; total reverts to original amount. | Pass |
| ATH-PAY-016 | Payment | Medium | Currency selector available | 1. Change the display currency. 2. Verify totals. | Currency: `USD → EUR` | Prices/totals convert and display in the selected currency consistently. | Pass |
| ATH-PAY-017 | Payment | High | A completed paid booking exists | 1. Cancel an eligible booking. 2. Trigger refund. | Refundable booking | Refund is initiated per policy; status shows **Refund pending/processed**. | Pass |
| ATH-PAY-018 | Payment | High | Payment page over HTTPS | 1. Inspect connection and payment submission. | N/A | Payment page is HTTPS; card data submitted securely; no card number stored in plain text/URL. | Pass |
| ATH-PAY-019 | Payment | Medium | Double-submit scenario | 1. Click **Pay Now** twice rapidly. | Valid card | Only one charge is processed; duplicate submission is prevented (idempotency). | Pass |
| ATH-PAY-020 | Payment | Medium | Card fields accept input (security) | 1. Enter an XSS/SQL payload in the cardholder name field. 2. Submit. | `<script>alert(1)</script>` | Input is sanitized; no script runs; no gateway error from injection. | Pass |
