# Wanyumba — Regression Test Suite

This regression suite validates core Wanyumba functionality after each build or release. It is organized into a **Smoke** section (quick critical-path verification) and a **Full Regression** section (broader end-to-end coverage). Each row is a checklist item with a TC ID, the area covered, priority, the verification, expected result, and status.

## Smoke Tests (Critical Path)

Run before any deeper testing. If any smoke item fails, halt and report — the build is not stable.

| TC ID | Area | Priority | Verification | Expected Result | Status |
|-------|------|----------|--------------|-----------------|--------|
| WNY-SMK-001 | Application | High | App home page loads over HTTPS without errors. | Home page renders; no console/network errors. | Pass |
| WNY-SMK-002 | Login | High | Log in with valid credentials. | User authenticates and reaches the dashboard. | Pass |
| WNY-SMK-003 | Login | High | Log out from an active session. | Session ends; user returns to login. | Pass |
| WNY-SMK-004 | Property Search | High | Run a basic location search. | Relevant results are returned. | Pass |
| WNY-SMK-005 | Property Details | High | Open a listing from results. | Details page loads with core info and images. | Pass |
| WNY-SMK-006 | Contact Agent | High | Submit a valid agent inquiry. | Inquiry submits with confirmation. | Pass |
| WNY-SMK-007 | Favorites | High | Save and unsave a listing. | Favorite toggles and persists correctly. | Pass |
| WNY-SMK-008 | Profile | High | Open and edit the profile. | Profile loads and saves an update. | Pass |
| WNY-SMK-009 | Navigation | High | Navigate through the main menu/nav bar. | All primary links route to correct pages. | Pass |
| WNY-SMK-010 | Responsiveness | High | Load the app on a mobile viewport. | Layout adapts; key actions are usable. | Pass |

## Full Regression

Comprehensive coverage across all modules and integrations.

| TC ID | Area | Priority | Verification | Expected Result | Status |
|-------|------|----------|--------------|-----------------|--------|
| WNY-REG-001 | Login | High | Invalid credentials are rejected with a generic error. | Login fails safely; no account enumeration. | Pass |
| WNY-REG-002 | Login | Medium | Forgot-password flow sends a reset link. | Neutral confirmation shown; reset works. | Pass |
| WNY-REG-003 | Login | High | Account lockout/throttle after repeated failures. | Brute-force protection triggers as designed. | Pass |
| WNY-REG-004 | Property Search | High | Keyword and location search return correct results. | Matching listings displayed. | Pass |
| WNY-REG-005 | Property Search | High | Rent/Sale toggle filters results correctly. | Only the chosen listing type is shown. | Pass |
| WNY-REG-006 | Property Search | High | Price-range filter (incl. boundaries) works. | Listings within range only; BVA respected. | Pass |
| WNY-REG-007 | Property Search | Medium | Bedrooms and property-type filters work. | Results match selected criteria. | Pass |
| WNY-REG-008 | Property Search | Medium | Combined filters apply together. | Results satisfy all active filters. | Pass |
| WNY-REG-009 | Property Search | Medium | Sorting options reorder results correctly. | Order matches the selected sort. | Pass |
| WNY-REG-010 | Property Search | Medium | Pagination navigates without data loss. | Pages load correctly; no duplicates/gaps. | Pass |
| WNY-REG-011 | Property Search | Medium | No-results state is handled gracefully. | Friendly empty state with guidance. | Pass |
| WNY-REG-012 | Property Search | Medium | Map view renders pins in sync with the list. | Pins and list stay consistent. | Pass |
| WNY-REG-013 | Property Details | High | Full details render with all key fields. | All listing data is accurate. | Pass |
| WNY-REG-014 | Property Details | Medium | Image gallery and lightbox work. | Images cycle and enlarge correctly. | Pass |
| WNY-REG-015 | Property Details | Medium | Amenities and map section display. | Amenities and location shown accurately. | Pass |
| WNY-REG-016 | Contact Agent | High | Contact form validation and submission work. | Valid submits; invalid blocked with messages. | Pass |
| WNY-REG-017 | Property Details | Medium | Share link generates and resolves correctly. | Shared URL opens the same listing. | Pass |
| WNY-REG-018 | Property Details | Medium | Schedule-viewing flow blocks past dates. | Future booking works; past dates rejected. | Pass |
| WNY-REG-019 | Favorites | High | Add/remove favorites updates the list. | Favorites reflect the latest actions. | Pass |
| WNY-REG-020 | Favorites | High | Favorites persist after logout/login. | Saved items reappear for the account. | Pass |
| WNY-REG-021 | Favorites | Medium | Empty favorites state is correct. | Friendly empty state shown. | Pass |
| WNY-REG-022 | Profile | High | View and update profile details. | Changes save and persist. | Pass |
| WNY-REG-023 | Profile | High | Change-password flow enforces validation. | Valid change works; invalid blocked. | Pass |
| WNY-REG-024 | Profile | Medium | Avatar upload enforces type/size limits. | Valid uploads; invalid type/size rejected. | Pass |
| WNY-REG-025 | Security | High | Input fields sanitize script/SQL injection. | No XSS/SQLi; inputs safely handled. | Pass |
| WNY-REG-026 | Security | High | Protected pages require authentication. | Unauthenticated access is redirected. | Pass |
| WNY-REG-027 | Security | Medium | Users cannot access others' data (IDOR). | Authorization isolates user data. | Pass |
| WNY-REG-028 | Cross-Browser | Medium | Core flows work on Chrome, Firefox, Edge, Safari. | Consistent behavior across browsers. | Pass |
| WNY-REG-029 | Responsiveness | Medium | Layouts adapt on mobile/tablet/desktop. | UI remains usable at all breakpoints. | Pass |
| WNY-REG-030 | Performance | Medium | Search results and details pages load within acceptable time. | Pages load within performance budget. | Pass |
