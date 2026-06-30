# Services Module — Test Cases

Module: Service Catalog / Browse & Search
Application: Handman (Service Marketplace Web App)
Scope: Manual functional, validation, UI, and EP/BVA test cases for browsing, searching, filtering, sorting, and viewing services.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| HM-SVC-001 | Services | High | Catalog has published services | 1. Navigate to the Services/Browse page. 2. Observe the listing. | N/A | Services are displayed in a grid/list with name, category, price, and rating. | Pass |
| HM-SVC-002 | Services | High | Catalog has services | 1. Open Services page. 2. Type a known service keyword in search. 3. Submit. | Keyword: "plumbing" | Results matching the keyword are displayed; non-matching items excluded. | Pass |
| HM-SVC-003 | Services | Medium | Catalog has services | 1. Enter a partial keyword. 2. Submit. | Keyword: "plumb" | Partial-match results are returned (substring/fuzzy as designed). | Pass |
| HM-SVC-004 | Services | Medium | Catalog has services | 1. Search using mixed case. 2. Submit. | Keyword: "ClEaNiNg" | Search is case-insensitive; relevant results returned. | Pass |
| HM-SVC-005 | Services | Medium | Catalog has services | 1. Search a term with no matches. 2. Submit. | Keyword: "zzxqnomatch" | Empty-results state shown with a friendly "No services found" message. | Pass |
| HM-SVC-006 | Services | Low | Catalog has services | 1. Submit an empty search. | Keyword: (empty) | Full catalog is shown or a prompt to enter a term; no error/crash. | Pass |
| HM-SVC-007 | Services | Medium | Search input present | 1. Enter leading/trailing spaces around a keyword. 2. Submit. | Keyword: "  cleaning  " | Input trimmed; correct results returned. | Pass |
| HM-SVC-008 | Services | Medium | Search input present | 1. Enter special characters/script in search. 2. Submit. (Security) | Keyword: <script>alert(1)</script> | Input sanitized; no script execution; safe empty/filtered result. | Pass |
| HM-SVC-009 | Services | High | Category filter available | 1. Open category filter. 2. Select a category. 3. Apply. | Category: "Cleaning" | Only services in the selected category are listed. | Pass |
| HM-SVC-010 | Services | Medium | Multiple categories supported | 1. Select two or more categories. 2. Apply. | Categories: Cleaning + Plumbing | Results include services from all selected categories per filter logic. | Pass |
| HM-SVC-011 | Services | High | Price filter available | 1. Set a price range slider/inputs. 2. Apply. | Price: 20–100 | Only services within the price range are displayed. | Pass |
| HM-SVC-012 | Services | Medium | Price filter available | 1. Set min equal to max. 2. Apply. (BVA — equal boundary) | Price: 50–50 | Services priced exactly at the boundary value are returned. | Pass |
| HM-SVC-013 | Services | Medium | Price filter available | 1. Set min greater than max. 2. Apply. (Negative/BVA) | Price: 100–20 | Validation prevents invalid range or auto-corrects; clear feedback shown. | Not Executed |
| HM-SVC-014 | Services | Medium | Price filter available | 1. Set price range to 0. 2. Apply. (BVA — lower boundary) | Price: 0–0 | Free/lowest-priced services or empty state handled gracefully. | Pass |
| HM-SVC-015 | Services | High | Rating filter available | 1. Apply a minimum-rating filter. 2. Observe results. | Rating: 4 stars & up | Only services meeting/exceeding the rating threshold are listed. | Pass |
| HM-SVC-016 | Services | Medium | Rating filter available | 1. Apply a 5-star filter. 2. Observe. (BVA — upper boundary) | Rating: 5 stars | Only top-rated services shown; empty state if none. | Pass |
| HM-SVC-017 | Services | High | Sort control available | 1. Sort by price ascending. 2. Observe order. | Sort: Price low→high | Services ordered by ascending price. | Pass |
| HM-SVC-018 | Services | Medium | Sort control available | 1. Sort by price descending. 2. Observe order. | Sort: Price high→low | Services ordered by descending price. | Pass |
| HM-SVC-019 | Services | Medium | Sort control available | 1. Sort by rating. 2. Observe order. | Sort: Rating | Services ordered by rating as expected. | Pass |
| HM-SVC-020 | Services | Medium | Filters + sort combined | 1. Apply a category filter and a sort together. 2. Observe. | Category: Cleaning; Sort: Price asc | Filter and sort apply together correctly. | Pass |
| HM-SVC-021 | Services | High | Catalog exceeds one page | 1. Scroll to pagination. 2. Navigate to page 2. | N/A | Next page of results loads; no duplicates from page 1. | Pass |
| HM-SVC-022 | Services | Medium | Pagination present | 1. Navigate to the last page. 2. Attempt to go beyond. (BVA) | N/A | "Next" is disabled on last page; no empty/error page. | Pass |
| HM-SVC-023 | Services | Medium | Filters applied | 1. Apply filters. 2. Click "Clear/Reset filters". | N/A | All filters reset; full catalog restored. | Pass |
| HM-SVC-024 | Services | High | A service exists | 1. Click a service card. 2. Observe the detail page. | Any service | Detail view shows description, price, provider, ratings/reviews, and a Book action. | Pass |
| HM-SVC-025 | Services | Low | Service detail page open | 1. Open a service. 2. Use Back. 3. Re-check the list state. | Any service | Returns to listing with previously applied filters/scroll state preserved. | Not Executed |
