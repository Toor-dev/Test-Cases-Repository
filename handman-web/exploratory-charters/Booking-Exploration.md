# Handman — Exploratory Testing Charter: Booking

A session-based test (SBT) charter for exploratory testing of the **Service Booking** workflow on the Handman service marketplace. The goal is to discover usability issues, edge cases, and data-integrity risks beyond scripted test cases.

---

## Objective

Explore the end-to-end booking flow — selecting a service, choosing a date/time slot, confirming, rescheduling, and cancelling — to evaluate **correctness, data integrity, and usability** under varied and unexpected conditions.

## Time Box

**45 minutes** (single focused session). Extendable by one 30-minute session if high-risk findings surface.

## Environment / Setup

- Latest build on the QA/staging environment.
- Browsers: Chrome (primary) and one mobile viewport (secondary).
- A test account with existing bookings and one with none.

## Focus Areas

1. **Slot selection** — past dates, unavailable slots, fully-booked days, timezone handling.
2. **Concurrency** — double-click submit, two tabs booking the same slot, rapid rescheduling.
3. **Validation** — missing date/time, missing service details, invalid quantities.
4. **State & navigation** — browser refresh mid-booking, back/forward, deep-linking, abandoned carts.
5. **Reschedule / cancel** — boundaries (cancel close to appointment), repeated reschedules.
6. **Connectivity** — slow network, interrupted submission, duplicate booking on retry.
7. **Confirmation** — correctness of summary, notification, and booking history entry.

## Risks

- Double-click or retry may create duplicate bookings.
- Two users/tabs may book the same slot (race condition).
- Timezone mismatch may show the wrong appointment time.
- Refresh mid-flow may lose data or submit twice.
- Cancellation/reschedule rules may not be enforced near the appointment time.
- Confirmation details may not match what was selected.

## Test Ideas / Heuristics

- Book, then immediately double-click confirm; check for duplicates.
- Open the same slot in two tabs and confirm both.
- Refresh and use back/forward at each step of the flow.
- Change device timezone and re-check the displayed booking time.
- Reschedule the same booking several times in quick succession.

---

## Notes / Findings

> To be completed during the session. Capture observations, defects, questions, and follow-ups below.

| # | Observation / Finding | Severity | Repro Steps | Follow-up / Bug ID |
|---|------------------------|----------|-------------|--------------------|
| 1 | _e.g. Double-clicking "Confirm" creates two identical bookings._ | TBD | TBD | TBD |
| 2 | | | | |
| 3 | | | | |

### Session Summary

- **Duration / actual time spent:** _TBD_
- **Areas covered vs. planned:** _TBD_
- **Bugs logged:** _TBD_
- **Coverage gaps / areas needing scripted cases:** _TBD_
- **Overall risk assessment:** _TBD_
