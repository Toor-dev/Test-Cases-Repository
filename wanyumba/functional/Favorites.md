# Wanyumba — Favorites Test Cases

This document contains manual test cases for the **Favorites / Saved Properties** module of the Wanyumba property platform. Coverage includes adding and removing favorites, viewing the saved list, persistence after login, and the empty state — with positive, negative, persistence, UI, and security checks.

| TC ID | Module | Priority | Preconditions | Test Steps | Test Data | Expected Result | Status |
|-------|--------|----------|---------------|------------|-----------|-----------------|--------|
| WNY-FAV-001 | Favorites | High | User is logged in; listings exist | 1. On a result card, click the **Heart / Save** icon. | Any listing | The listing is added to favorites; the icon switches to the active/saved state. | Pass |
| WNY-FAV-002 | Favorites | High | A listing is already favorited | 1. Click the active **Heart** icon to unsave. | Saved listing | The listing is removed from favorites; the icon reverts to the default state. | Pass |
| WNY-FAV-003 | Favorites | High | User has saved listings | 1. Open the **Favorites / Saved** page. | N/A | All saved listings are listed with correct details and thumbnails. | Pass |
| WNY-FAV-004 | Favorites | Medium | User has saved listings | 1. From the Favorites page, remove a listing via its **Remove** control. | Saved listing | The listing disappears from the list immediately; count updates. | Pass |
| WNY-FAV-005 | Favorites | Medium | User has no saved listings | 1. Open the Favorites page with nothing saved. | N/A | A friendly empty state ("No saved properties yet") with a CTA to browse listings is shown. | Pass |
| WNY-FAV-006 | Favorites | High | User saved listings while logged in | 1. Save listings. 2. Log out. 3. Log back in. 4. Open Favorites. | Same account | Saved listings persist across the session and reappear after re-login. | Pass |
| WNY-FAV-007 | Favorites | Medium | User saved listings | 1. Save a listing on desktop. 2. Log in on another device/browser. 3. Open Favorites. | Same account | Favorites sync across devices for the same account. | Pass |
| WNY-FAV-008 | Favorites | Medium | User is NOT logged in | 1. As a guest, click **Save** on a listing. | Guest session | User is prompted to log in / sign up, or favorite is stored locally and merged after login. | Pass |
| WNY-FAV-009 | Favorites | Medium | Same listing context | 1. Save a listing from the details page. 2. Return to search results. | N/A | The saved state is reflected consistently on the result card and details page. | Pass |
| WNY-FAV-010 | Favorites | Medium | Listing favorited then delisted | 1. Favorite a listing. 2. The listing becomes unavailable/removed. 3. Open Favorites. | Removed listing | The favorites page handles the unavailable listing gracefully (marked unavailable or removed; no crash). | Pass |
| WNY-FAV-011 | Favorites | Low | User has several favorites | 1. Click a favorited listing from the Favorites page. | N/A | The correct property details page opens. | Pass |
| WNY-FAV-012 | Favorites | Low | Favorites toggle (idempotency) | 1. Rapidly toggle save/unsave multiple times on one listing. | N/A | Final state is consistent with the last action; no duplicate entries are created. | Pass |
| WNY-FAV-013 | Favorites | Medium | User has many saved listings | 1. Save enough listings to exceed one page. 2. Open Favorites. | 20+ saved | Favorites paginate/scroll correctly with no missing items. | Pass |
| WNY-FAV-014 | Favorites | Low | Security — ownership isolation | 1. Log in as User A with favorites. 2. Log in as User B. 3. Open Favorites. | Two accounts | User B sees only their own favorites; User A's saved items are not exposed. | Pass |
| WNY-FAV-015 | Favorites | Low | UI feedback | 1. Add a favorite and observe feedback. | N/A | A toast/visual confirmation ("Added to favorites") is shown and the global favorites counter updates. | Pass |
