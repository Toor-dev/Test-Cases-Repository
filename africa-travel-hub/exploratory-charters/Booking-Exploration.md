# Africa Travel Hub — Exploratory Testing Charter: Booking

A session-based test (SBT) charter for exploratory testing of the **Travel Package Booking** workflow on the Africa Travel Hub platform. The goal is to discover usability issues, edge cases, and data-integrity risks beyond scripted test cases.

---

## Objective

Explore the package booking flow — selecting a package, choosing travel dates and number of travelers, entering guest details, and confirming — to evaluate **correctness, validation, and usability** under varied and unexpected inputs.

## Time Box

**45 minutes** (single focused session). Extendable by one 30-minute session if high-risk findings surface.

## Environment / Setup

- Latest build on the QA/staging environment.
- Browsers: Chrome (primary), Firefox and one mobile viewport (secondary).
- A test account with prior bookings and a guest session.

## Focus Areas

1. **Travel dates** — past dates, return-before-departure, very long trips, date-range boundaries.
2. **Travelers** — zero travelers, maximum group size, boundary values (min/max), infants/children if supported.
3. **Guest details** — required fields, email/phone validation, special characters in names.
4. **Availability & pricing** — sold-out packages, price recalculation as travelers/dates change.
5. **Discounts** — coupon codes (valid, invalid, expired), price after discount.
6. **State & navigation** — refresh mid-booking, back/forward, abandoned booking, deep-link.
7. **Confirmation** — accuracy of itinerary summary, currency, and confirmation message.

## Risks

- Return date earlier than departure may be accepted.
- Traveler count boundaries (0 or above max) may not be validated.
- Price may not recalculate correctly when dates/travelers change.
- Expired or invalid coupons may still apply a discount.
- Refresh mid-flow may lose entered details or double-submit.
- Currency or totals in the confirmation may not match the selection.

## Test Ideas / Heuristics

- Set return date before departure; set identical dates.
- Enter 0 travelers, then max+1 travelers (BVA).
- Apply an expired coupon and a random invalid code.
- Change travelers/dates repeatedly and watch the total recalculate.
- Refresh and use back/forward at each booking step.

---

## Notes / Findings

> To be completed during the session. Capture observations, defects, questions, and follow-ups below.

| # | Observation / Finding | Severity | Repro Steps | Follow-up / Bug ID |
|---|------------------------|----------|-------------|--------------------|
| 1 | _e.g. Return date before departure is accepted without validation._ | TBD | TBD | TBD |
| 2 | | | | |
| 3 | | | | |

### Session Summary

- **Duration / actual time spent:** _TBD_
- **Areas covered vs. planned:** _TBD_
- **Bugs logged:** _TBD_
- **Coverage gaps / areas needing scripted cases:** _TBD_
- **Overall risk assessment:** _TBD_
