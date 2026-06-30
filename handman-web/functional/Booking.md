# Booking Module — Test Cases

Module: Service Booking / Scheduling
Application: Handman (Service Marketplace Web App)
Scope: Manual functional, validation, BVA, UI, and negative test cases for creating, managing, rescheduling, and cancelling bookings.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| HM-BOOK-001 | Booking | High | Logged-in customer; service available | 1. Open a service detail page. 2. Click "Book Now". 3. Select date, time slot, address. 4. Confirm. | Valid date/time/address | Booking is created; confirmation screen and reference ID shown. | Pass |
| HM-BOOK-002 | Booking | High | Booking flow started | 1. Begin booking. 2. Open the date picker. 3. Select an available future date. | Date: future date | Selected date is accepted and reflected in the summary. | Pass |
| HM-BOOK-003 | Booking | High | Date selected | 1. After choosing a date, open the time-slot selector. 2. Pick an available slot. | Slot: available | Slot is selected and shown in the booking summary. | Pass |
| HM-BOOK-004 | Booking | High | Some slots are unavailable | 1. Open slot selector. 2. Attempt to select a greyed-out/unavailable slot. | Slot: unavailable | Unavailable slot cannot be selected; clear visual indication. | Pass |
| HM-BOOK-005 | Booking | High | A slot is already booked by the user/provider | 1. Book a slot. 2. Attempt to book the same provider/slot again. | Same slot | Double-booking is prevented with a clear conflict message. | Pass |
| HM-BOOK-006 | Booking | High | Booking flow started | 1. Leave the date unselected. 2. Attempt to confirm. (Negative/validation) | Date: (none) | Validation error "Please select a date"; submission blocked. | Pass |
| HM-BOOK-007 | Booking | High | Booking flow started | 1. Select a date but no time slot. 2. Attempt to confirm. (Negative/validation) | Slot: (none) | Validation error for missing time slot; submission blocked. | Pass |
| HM-BOOK-008 | Booking | Medium | Booking requires service address | 1. Leave the address empty. 2. Attempt to confirm. | Address: (empty) | Required-field validation for address; submission blocked. | Pass |
| HM-BOOK-009 | Booking | High | Date picker present | 1. Attempt to select a past date. (Negative/BVA) | Date: yesterday | Past dates are disabled/rejected; cannot proceed. | Pass |
| HM-BOOK-010 | Booking | Medium | Date picker present | 1. Select today's date. 2. Choose a valid later slot. (BVA — lower boundary) | Date: today | Today is selectable; only future slots for today are bookable. | Pass |
| HM-BOOK-011 | Booking | Medium | Booking horizon limit defined | 1. Select the maximum allowed future date. (BVA — upper boundary) | Date: max horizon | Date at the upper limit is accepted. | Not Executed |
| HM-BOOK-012 | Booking | Medium | Booking horizon limit defined | 1. Attempt to select a date beyond the booking horizon. (BVA — above upper) | Date: horizon + 1 | Date is disabled/rejected with appropriate feedback. | Not Executed |
| HM-BOOK-013 | Booking | High | Booking flow with pricing | 1. Reach the review/summary step. 2. Verify service, date, slot, address, price. | Valid booking | Summary accurately reflects all selected details and total cost. | Pass |
| HM-BOOK-014 | Booking | Medium | Optional notes field present | 1. Add special instructions in notes. 2. Confirm booking. | Notes: "Gate code 1234" | Notes are saved and visible in booking details. | Pass |
| HM-BOOK-015 | Booking | Medium | Notes field has max length | 1. Enter notes exceeding the max length. (BVA) | Notes: 1000+ chars | Input limited to max length or validation error shown. | Not Executed |
| HM-BOOK-016 | Booking | High | A confirmed booking exists | 1. Go to "My Bookings". 2. Open the booking. 3. Click "Reschedule". 4. Pick a new valid slot. 5. Confirm. | New valid slot | Booking is rescheduled; updated date/time reflected; confirmation shown. | Pass |
| HM-BOOK-017 | Booking | High | A confirmed booking exists | 1. Open booking. 2. Reschedule to an unavailable slot. (Negative) | Slot: unavailable | Reschedule blocked with conflict/availability error. | Pass |
| HM-BOOK-018 | Booking | Medium | Reschedule cutoff policy defined | 1. Attempt to reschedule within the no-change cutoff window. (Negative/BVA) | Booking near start time | Reschedule is blocked per policy with a clear message. | Not Executed |
| HM-BOOK-019 | Booking | High | A confirmed booking exists | 1. Open booking. 2. Click "Cancel". 3. Confirm cancellation. | Confirmed booking | Booking status changes to "Cancelled"; slot is released. | Pass |
| HM-BOOK-020 | Booking | Medium | Cancel flow present | 1. Click "Cancel". 2. Dismiss the confirmation dialog. | N/A | Cancellation is aborted; booking remains active. | Pass |
| HM-BOOK-021 | Booking | Medium | Cancellation policy/refund defined | 1. Cancel within free-cancellation window. 2. Observe outcome. | Within free window | No/partial charge per policy; refund initiated as applicable. | Pass |
| HM-BOOK-022 | Booking | Medium | Cancellation policy defined | 1. Cancel after the free-cancellation cutoff. (BVA) | After cutoff | Cancellation fee applied per policy; clear messaging. | Not Executed |
| HM-BOOK-023 | Booking | High | User has past and upcoming bookings | 1. Open "My Bookings". 2. View upcoming and history tabs. | N/A | Bookings listed under correct tabs with status, date, and provider. | Pass |
| HM-BOOK-024 | Booking | Medium | User has no bookings | 1. Open "My Bookings" with no records. | Empty account | Empty-state message with a CTA to browse services. | Pass |
| HM-BOOK-025 | Booking | Medium | Booking history present | 1. Filter bookings by status. 2. Observe. | Filter: Completed | Only bookings matching the selected status are shown. | Pass |
| HM-BOOK-026 | Booking | High | Guest/unauthenticated user | 1. Attempt to book without logging in. (Security/flow) | Not logged in | User is prompted to log in/register before completing booking. | Pass |
| HM-BOOK-027 | Booking | Medium | Booking confirmed | 1. Complete a booking. 2. Check confirmation channel (in-app/email). | Valid booking | Confirmation notification with booking details is generated. | Pass |
| HM-BOOK-028 | Booking | Medium | Provider availability changes | 1. Hold a slot in the cart/flow. 2. Slot becomes unavailable before confirm. 3. Confirm. | Race condition | System detects the conflict and prompts the user to choose another slot. | Not Executed |
| HM-BOOK-029 | Booking | Low | Booking detail page | 1. Open a confirmed booking. 2. View provider contact/details. | Confirmed booking | Provider info and booking reference are displayed correctly. | Pass |
| HM-BOOK-030 | Booking | Medium | Quantity/duration selectable | 1. Select an invalid quantity/duration (e.g., 0). 2. Attempt to proceed. (BVA/Negative) | Quantity: 0 | Validation prevents zero/negative quantity; minimum enforced. | Pass |
