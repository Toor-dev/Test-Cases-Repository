# Africa Travel Hub — Package Search Module Test Cases

This document contains manual test cases for the **Travel Package Search & Filtering** module. Coverage includes search by destination, filters (price/duration/date), sorting, no-results handling, case sensitivity, clear filters, BVA, EP, validation, UI, and security checks.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| ATH-SEARCH-001 | Package Search | High | Packages exist for the destination | 1. Open the search page. 2. Enter a valid destination. 3. Click **Search**. | Destination: `Kenya` | Matching travel packages for Kenya are listed with name, price, and duration. | Pass |
| ATH-SEARCH-002 | Package Search | High | Search supports partial match | 1. Enter a partial destination keyword. 2. Search. | Destination: `Tan` | Results include destinations matching the partial term (e.g. Tanzania). | Pass |
| ATH-SEARCH-003 | Package Search | Medium | Search is case-insensitive | 1. Search with lowercase. 2. Repeat with uppercase. | `egypt` vs `EGYPT` | Both return the same set of matching packages. | Pass |
| ATH-SEARCH-004 | Package Search | Medium | Search has no matching data | 1. Enter a destination with no packages. 2. Search. | Destination: `Antarctica` | A clear "No packages found" message is shown; no errors. | Pass |
| ATH-SEARCH-005 | Package Search | Medium | Search field present | 1. Leave the search field empty. 2. Click **Search**. | Destination: `` (empty) | Either all packages are shown or a prompt "Please enter a destination" is displayed; no crash. | Pass |
| ATH-SEARCH-006 | Package Search | Low | Search trims whitespace | 1. Enter a destination with leading/trailing spaces. 2. Search. | Destination: `  Morocco  ` | Whitespace is trimmed; correct results for Morocco are returned. | Pass |
| ATH-SEARCH-007 | Package Search | Medium | Search accepts free text (security) | 1. Enter an XSS payload as the destination. 2. Search. | `<script>alert(1)</script>` | Input is sanitized; no script executes; safe "no results" or escaped echo. | Pass |
| ATH-SEARCH-008 | Package Search | Medium | Search accepts free text (security) | 1. Enter a SQL injection string. 2. Search. | `Kenya' OR '1'='1` | Query is safely parameterized; no DB error or data leak. | Pass |
| ATH-SEARCH-009 | Package Search | High | Price filter available; results present | 1. Search a destination. 2. Set a price range. 3. Apply filter. | Price: `$500 – $1500` | Only packages priced within the selected range are shown. | Pass |
| ATH-SEARCH-010 | Package Search | Medium | Price filter (BVA - lower boundary) | 1. Set min price equal to the lowest package price. 2. Apply. | Min price: `$500` (exact match) | Package priced exactly at the boundary is included. | Pass |
| ATH-SEARCH-011 | Package Search | Medium | Price filter (BVA - upper boundary) | 1. Set max price equal to the highest package price. 2. Apply. | Max price: `$1500` (exact match) | Package priced exactly at the boundary is included. | Pass |
| ATH-SEARCH-012 | Package Search | Medium | Price filter validation | 1. Set min price greater than max price. 2. Apply. | Min: `$2000` / Max: `$500` | Validation message "Min price cannot exceed max price"; no invalid result set. | Pass |
| ATH-SEARCH-013 | Package Search | High | Duration filter available | 1. Search. 2. Filter by trip duration. 3. Apply. | Duration: `7 days` | Only packages with the selected duration are listed. | Pass |
| ATH-SEARCH-014 | Package Search | Medium | Duration filter (BVA) | 1. Filter using the shortest available duration. 2. Apply. | Duration: `1 day` (minimum) | Boundary duration packages are returned correctly. | Pass |
| ATH-SEARCH-015 | Package Search | High | Date filter available; future dates valid | 1. Search. 2. Select a travel start date. 3. Apply. | Date: `2026-09-15` | Packages available on/after the selected date are shown. | Pass |
| ATH-SEARCH-016 | Package Search | Medium | Date filter validation | 1. Select a past travel date. 2. Apply. | Date: `2020-01-01` | Past dates are blocked or flagged with "Select a future date". | Pass |
| ATH-SEARCH-017 | Package Search | High | Sort option available; results present | 1. Search. 2. Sort by **Price: Low to High**. | Sort: `Price ascending` | Results are ordered by ascending price. | Pass |
| ATH-SEARCH-018 | Package Search | Medium | Sort option available | 1. Search. 2. Sort by **Price: High to Low**. | Sort: `Price descending` | Results are ordered by descending price. | Pass |
| ATH-SEARCH-019 | Package Search | Medium | Multiple filters applied | 1. Apply destination + price + duration filters together. 2. Observe results. | Kenya / `$500–$1500` / `7 days` | Result set respects all filters simultaneously (AND logic). | Pass |
| ATH-SEARCH-020 | Package Search | Medium | Filters applied with active results | 1. Apply several filters. 2. Click **Clear Filters**. | N/A | All filters reset to default; full unfiltered package list is restored. | Pass |
