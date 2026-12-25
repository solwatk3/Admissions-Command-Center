# ACC Session Handoff
**Date:** 2026-12-24
**Status:** Mac shortcuts, Delete button fix, and counselor search added and tested with made-up data. Goes live after Sol pushes.

---

## Latest Session (2026-12-24)

- Search opens with Cmd+K on a Mac or Ctrl+K on Windows (`js/app.js`, hover text in `index.html`)
- Pop-ups save with Cmd+Enter on a Mac or Ctrl+Enter on Windows (`openModal` in `js/directory.js`)
- The save shortcut never presses a red or hidden button. This also stops it from restarting Triage partway through.
- Archive Season still accepts the save shortcut, because its button is purple. Sol left this as is.
- Delete button in the colleague and county hover pop-ups fixed (`css/rolodex.css`, `css/directory.css`)
- Search now finds counselors by school name, mixed words, and any email (`runGlobalSearch` in `js/app.js`). The School Directory page's own search box still finds only counties and schools.

---

## Earlier Session (2026-08-22)

### 1. End-to-End Testing (Aug 12 features)
Ran automated browser tests on all four Aug 12 features:
- Tentative toggle - PASS
- Edit modal pre-filled - PASS
- Quick confirm - PASS
- Refresh persistence - PASS
- Boss Report (all presets, real data, no console errors) - PASS

### 2. Contacts Display on School Detail Page
Replaced the old "show all contacts" and the later "collapsible toggle" approach with the final design:

**Behavior:**
- First 2 contacts always visible - no click needed
- If a school has more than 2 contacts, a plain "+ N more contacts" text link appears below
- Clicking the link reveals the remaining contacts (reuses existing `toggleExtraContacts` function)
- Schools with 1 or 2 contacts show them directly with no button at all

**Map panel fix:**
- Map panel no longer stretches vertically when the school info card grows
- Fixed by adding `display: flex; align-items: flex-start` to `.school-detail-outer` and `align-self: flex-start` to `.school-detail-map-wrap` in `directory.css`

**Files changed:**
| File | What changed |
|---|---|
| `js/directory.js` | Removed outer collapsible toggle. Renders first 2 contacts directly, overflow contacts hidden behind a plain text-link button. |
| `css/directory.css` | Added `.school-detail-outer` and `.school-detail-map-wrap` CSS so the two columns are independent and the map does not stretch. |

---

## Known Issues / Watch Points

- Map print resizes container to 900x300 temporarily - if user scrolls during capture it may look odd
- html2canvas loaded from Cloudflare CDN - silent fail if offline
- Planned visits are NOT cleared by season archive (only `acc_visits` and `acc_routes` are cleared) - intentional for now
- `initDirectory()` must exist in `directory.js` - called by `app.js` on every directory tab open

---

## Still Needs Manual Testing

- Map print - all 7 options with real data, tight TN crop, no controls visible (print dialog blocks automation)
- Tap-to-restore on Device B

---

## Start Here Next Session

Pick up any item from the Up Next queue in `progress.md`, or Sol may have new feature requests.
