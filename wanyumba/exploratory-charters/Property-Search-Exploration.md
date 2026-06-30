# Wanyumba — Exploratory Testing Charter: Property Search

A session-based test (SBT) charter for exploratory testing of the **Property Search** experience on the Wanyumba property platform. The goal is to discover usability issues, edge cases, and risks beyond scripted test cases.

---

## Objective

Explore the property search experience — including search input, filtering, sorting, map view, pagination, and result rendering — to evaluate **accuracy, consistency, performance, and resilience** under varied and unexpected inputs. Identify defects, usability friction, and edge cases not covered by scripted test cases.

## Time Box

**60 minutes** (single focused session). Extendable by one additional 30-minute session if high-risk areas surface.

## Environment / Setup

- Latest build on the QA/staging environment.
- Browsers: Chrome (primary), Firefox and one mobile viewport (secondary).
- Test account with and without saved data; also a guest (logged-out) session.

## Focus Areas

1. **Search input** — partial terms, misspellings, very long strings, special characters, emojis, leading/trailing spaces, case sensitivity.
2. **Filters** — price-range boundaries and inversions, bedrooms, property type, rent/sale toggle, and multiple filters combined; reset/clear behavior.
3. **Sorting** — price asc/desc, newest; verify stability and correctness when combined with filters.
4. **Map view** — pin-to-list synchronization, pan/zoom behavior, clustering, clicking pins, switching between list and map.
5. **Pagination / infinite scroll** — boundaries (first/last page), data integrity across pages, behavior with filters applied.
6. **No-results & empty states** — clarity of messaging and recovery guidance.
7. **State persistence** — back/forward navigation, refresh, deep-linking a filtered URL, returning from a listing.
8. **Performance** — responsiveness of result rendering and filter application on large result sets.

## Risks

- Filters may not combine correctly (AND vs OR logic), returning misleading results.
- Price-range boundary handling (inclusive/exclusive) may be inconsistent.
- Map pins and list results may drift out of sync.
- Pagination may duplicate or drop listings when filters change.
- Special/long/malicious input could break search or expose XSS.
- Applied filters may be lost on back navigation or refresh, hurting usability.
- Stale or cached results may display after listings change.
- Performance degradation on broad searches with many results.

## Test Ideas / Heuristics

- Apply CRUD/Goldilocks heuristics: too small, too big, just right (price, bedrooms, query length).
- Try zero-results and all-results extremes.
- Toggle rent/sale repeatedly and confirm result sets and prices update.
- Deep-link a fully filtered URL into a fresh session and verify it reconstructs state.
- Interrupt actions (rapid filter changes, fast pagination clicks) to probe race conditions.

---

## Notes / Findings

> To be completed during the session. Capture observations, defects, questions, and follow-ups below.

| # | Observation / Finding | Severity | Repro Steps | Follow-up / Bug ID |
|---|------------------------|----------|-------------|--------------------|
| 1 | _e.g. Inverted price range shows unfiltered results instead of a validation message._ | TBD | TBD | TBD |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |

### Session Summary

- **Duration / actual time spent:** _TBD_
- **Areas covered vs. planned:** _TBD_
- **Bugs logged:** _TBD_
- **Coverage gaps / areas needing scripted cases:** _TBD_
- **Overall risk assessment:** _TBD_
