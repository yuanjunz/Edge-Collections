% Edge Collections — Requirements

**Author:** researcher (requirements)
**Date:** 2026-05-21 (rev 3: decision lock 2026-05-21)
**Tracking:** BRO-6
**Product name:** Edge Collections (locked, Q6)

Cross-links:

- [../investigation/investigation-claude.md](../investigation/investigation-claude.md) — feasibility,
  storage variants, native messaging vs pure WebExtension.
- [../investigation/investigation-codex.md](../investigation/investigation-codex.md) — Prism / Bing
  Saves private RPC surface and auth model.
- [../investigation/investigation-copilot.md](../investigation/investigation-copilot.md) — Classic
  `collectionsSQLite` schema, concurrency, native messaging host design.

---

## 1. Background

Microsoft Edge is retiring the built-in **Collections** feature. Two distinct back-ends exist
today and both lose their UI:

- **Classic Collections** — local SQLite (`collectionsSQLite`) in the Edge profile, syncs via
  Edge Sync (work / AAD / no-account profiles).
- **Prism Collections** — server-side Bing Saves (`bing.com/saves`), shown via an iframe inside
  the Collections pane (MSA-signed-in profiles).

This document captures the user-visible and functional requirements for **Edge Collections**
(product name locked, Q6), a replacement Edge MV3 browser extension. Architecture and
tech-selection details live in the investigation docs above; this file is the "what", not the
"how".

**Locked scope decisions (2026-05-21, meta-lead):**

- **Q1 — Browser scope:** Edge only.
- **Q2 — NM host (Tier 1):** Accepted. The NM host MUST read Classic Collections SQLite from
  the local profile path.
- **Q3 — Prism:** P0. The extension MUST support both Prism AND Classic on day 1.
- **Q4 — Host permissions:** `activeTab` only. NO `<all_urls>`.
- **Q5 — Distribution:** Private native install package only for v1, sideloaded via Edge
  developer mode. NOT shipping to the Edge Add-ons store for this version.
- **Q6 — Product name:** "Edge Collections".
- **Q7 — Post-MS-shutdown upgrade story:** Manual one-time import wizard. User points the
  extension at `collectionsSQLite` once; we import. No sync.

---

## 2. Target users

| Segment | Description | Primary back-end | Priority |
|---|---|---|---|
| **U1 — Personal MSA user** | Signed into Edge with a Microsoft Account; collections live in Bing Saves. | Prism | P0 |
| **U2 — Personal no-account user** | Uses Edge without sign-in; collections are local-only. | Classic SQLite | P0 |
| **U3 — Enterprise / AAD user** | Signed in with a work account; classic SQLite + Edge Sync. | Classic SQLite | P0 |
| **U4 — Power organizer** | Heavy user (hundreds of items, many collections, tags, notes). | Either | P1 |
| **U5 — Migrator** | Wants to leave Edge Collections entirely (export to Notion / Raindrop / OneNote / bookmarks). | Either | P1 |
| **U6 — Multi-profile user** | Multiple Edge profiles on one machine. | Either | P1 |
| **U7 — Multi-device user** | Same identity across Win + macOS (+ Linux). | Either | P2 |

Out of audience: mobile Edge users (extensions unsupported); users on non-Edge browsers
(Chrome, Brave, Firefox, Safari) — **Edge only** per locked Q1.

---

## 3. User stories / jobs-to-be-done

### 3.1 Capture (save)

- **S1.** As any user, I right-click a page (or click the toolbar action) and save the page to
  an existing or new collection, optionally with a note.
- **S2.** As any user, I right-click an image on a page and save it as an image item.
- **S3.** As any user, I select text on a page and save it as a quoted snippet attached to a
  collection.
- **S4.** As any user, I add a free-form note (no URL) to a collection.

### 3.2 Organize

- **S5.** As an organizer, I create, rename, reorder, and delete collections.
- **S6.** As an organizer, I drag items between collections, reorder items within a collection,
  and remove items.
- **S7.** As a power organizer (P1), I attach freeform tags / labels to items and filter by tag.

### 3.3 Revisit

- **S8.** As any user, I open a collection from the extension popup or side panel and click an
  item to navigate to it.
- **S9.** As any user, I search across all collections by item title, URL, note text, and
  collection name.
- **S10.** As a returning user, my collections from the deprecated native UI are visible the
  first time I open the extension (no manual import step for the common case).

### 3.4 Import / export

- **S11.** As U2/U3, I import from my local `collectionsSQLite` automatically on first run; I
  can also point at a specific profile or a backup copy.
- **S12.** As U1, I import from Bing Saves once I authenticate (or via cookie-context fetch —
  see investigation-codex).
- **S13.** As any user, I export one or all collections to JSON, HTML, Markdown, or browser
  bookmarks (HTML bookmarks file).
- **S14.** As a migrator, the export is round-trip importable into the same extension on
  another machine.

### 3.5 Share (P2)

- **S15.** As a user, I can export a single collection as a shareable HTML / link bundle.
  (Server-hosted sharing is out of scope for v1.)

---

## 4. Functional requirements

IDs prefixed `FR-`. MVP unless tagged `[v2]`.

### 4.0 Data model — the **dual-store** convention (resolves review C2)

The extension operates against **two logically distinct stores**:

- **Mirror store (read-mostly):** snapshots of the user's existing native Collections data —
  Classic from `collectionsSQLite`, Prism from Bing Saves. In v1 this store is **read-only**
  from the extension's UI; writes back into the native sources are deferred to v2.
- **Owned store (full CRUD):** the extension's own IndexedDB-backed store, holding every item
  the user captures *through the extension* plus any user edits applied as overlays on top of
  the mirror.

Every FR in §4 acts on one (or both) stores; rows are tagged `(mirror)`, `(owned)`, or
`(both)`. Anywhere the UX parity matrix (`ux-design.md §2`) shows "v1 = no (RO)" or
"passthrough", that refers to the **mirror** only — the owned store always supports CRUD.

### 4.1 Item & collection model

- **FR-1.** Support item types: `website`, `image`, `annotation` (selected-text quote), `note`
  (free text). Mirrors classic schema (investigation-copilot §1).
- **FR-2.** Each collection has: id, title, position, created/modified timestamps, optional
  thumbnail URL.
- **FR-3.** Each item has: id, type, title, source URL, favicon, optional image data, optional
  rich-text/HTML note body, color (for notes), position within collection, created/modified.
- **FR-4.** Many-to-many between items and collections is **not required** for MVP (mirror
  Classic's de facto 1:N behaviour); architecturally do not preclude it. `[v2]` true M:N.

### 4.2 CRUD

- **FR-5.** (owned) Create / read / update / delete (CRUD) collections and items in the
  extension's owned store from the UI. (mirror) read-only in v1; native-DB writes are `[v2]`.
- **FR-6.** (owned) Reorder collections and items (drag & drop, or move-up/down accessible
  affordance). (mirror) display order preserved from the source; no reorder writes in v1.
- **FR-7.** (owned) Bulk select + delete / move items.

### 4.3 Capture entry points

Permissions posture: **`activeTab` only** (locked Q4). No `<all_urls>` host permission. All
capture flows are user-gesture-initiated (toolbar click, context menu, keyboard command), which
is what `activeTab` grants. Background enrichment of arbitrary pages is **not** in scope.

- **FR-8.** Browser action (toolbar popup) with "Save current page" affordance.
- **FR-9.** Context menu entries: "Save page to collection…", "Save image to collection…",
  "Save selection to collection…". Each entry fires only on user click on the active tab
  (activeTab gesture); no background page scanning.
- **FR-10.** Keyboard shortcut to save current tab (user-configurable via `chrome.commands`).
- **FR-11.** Side panel view listing collections and the current page's save state.

### 4.4 Import from Classic (`collectionsSQLite`)

Per locked **Q2**, the Native Messaging host is the chosen path (Tier 1). The NM host MUST
read Classic Collections SQLite directly from the local profile path; no file-picker fallback
in v1.

- **FR-12.** On first run, detect Edge profile(s) on this OS and surface a one-click import
  from the local `collectionsSQLite` via the NM host. Profile path resolution per OS per
  investigation-copilot §5.
- **FR-13.** Read SQLite in read-only mode with busy-timeout fallback to copy-and-read
  (investigation-copilot §2).
- **FR-14.** Import preserves: collection titles, positions, item types, titles, URLs,
  favicons, note bodies, colors, timestamps, and the canonical image where present.
- **FR-15.** Import is idempotent and re-runnable (`re-sync`); user can choose
  *merge* vs *replace* on subsequent runs.
- **FR-16.** Multi-profile picker if more than one profile is detected.
- **FR-16a.** (Q7) Post-MS-shutdown manual one-time import wizard: when the live SQLite path
  is empty, missing, or the user opts in from Settings, present a wizard that lets the user
  point the extension at a `collectionsSQLite` file (own backup, copied from another machine,
  or the now-frozen profile path). The wizard performs a one-shot import into the owned
  store. There is **no sync** after this import. See `ux-design.md §7.5` for the wireframe.

### 4.5 Import from Prism (Bing Saves)

Per locked **Q3**, Prism is **P0**. The extension MUST support Prism import on day 1
alongside Classic.

- **FR-17.** Provide a Bing-Saves import path. Two acceptable mechanisms; final choice is a
  design decision (see investigation-codex §"Auth from an MV3 extension"):
  - cookie-context fetch via a narrowly-scoped permission on `https://*.bing.com/*`,
    requested as an **optional** permission at first Prism use (not in the base manifest, to
    keep the install posture aligned with the activeTab-only baseline from Q4), plus the
    documented private `/mysaves/collections/get` endpoint; OR
  - user-initiated HAR / JSON paste fallback if cookie context is unavailable.
- **FR-18.** Map Bing item schema → internal model (title, URL, note, image, collection, order).
  Lossy fields must be logged for the user.
- **FR-19.** Read-only first. Write-back into Bing Saves is `[v2]` and gated by a feature flag.

### 4.6 Search

- **FR-20.** Full-text search across collection titles, item titles, URLs, and note bodies.
  Case-insensitive, substring; ranked by recency then title match.
- **FR-21.** Search latency: < 200 ms p95 for libraries up to 5 000 items (see §5).
- **FR-22.** Search scoped to "all" or to one collection.

### 4.7 Tagging `[partial v2]`

- **FR-23.** MVP: collection name is the only organizational axis.
- **FR-24.** `[v2]` Freeform tags on items; filter and search by tag.

### 4.8 Export

- **FR-25.** Export one or all collections to: **JSON** (round-trippable; v1), **HTML**
  bookmarks file (browser-import compatible; v1), **Markdown** (`[v2]`).
- **FR-26.** Import the extension's own JSON export (round trip).

### 4.9 Storage

- **FR-27.** Primary storage is local to the extension. Candidates: IndexedDB (browser-managed,
  durable) or `chrome.storage.local` (smaller quota). Choice deferred to design; requirement is
  durability across browser updates and profile lifetimes.
- **FR-28.** Storage holds full item metadata, note bodies, and inlined favicons. Item count
  ceiling for v1: at least 10 000 items / 500 collections without UI degradation (§5).
- **FR-29.** A user-visible "Where is my data?" panel explains storage location and offers
  export.

### 4.10 Sync `[v2]`

- **FR-30.** v1 is single-device for the **owned store**. The **mirror store** continues to
  reflect whatever Edge Sync still ships for Classic Collections — "best-effort passthrough"
  while that pipeline survives. (See `tech-challenges.md` §4 / `ux-design.md` §2 parity row.)
- **FR-31.** `[v2]` Optional first-party sync for the owned store via user-chosen back-end
  (OneDrive file, GitHub gist, user-hosted endpoint). Specifics deferred.

### 4.11 Settings

- **FR-32.** Toggle context menu entries on/off.
- **FR-33.** Choose default collection for quick-save.
- **FR-34.** Re-run import; pick alternative Edge profile.
- **FR-35.** Export / clear all data.

---

## 5. Non-functional requirements

### 5.1 Privacy

- **NFR-1.** No telemetry by default. Any opt-in telemetry must be coarse, anonymous, and
  documented.
- **NFR-2.** No remote logging of URLs, page content, or note bodies.
- **NFR-3.** Bing cookies (if used for Prism import) must never be copied into extension
  storage. Requests run in-context only (investigation-codex §"Auth").
- **NFR-4.** Extension permissions follow the principle of least privilege. Base manifest
  uses **`activeTab` only** for page interaction (locked Q4) — no `<all_urls>`. The
  `*.bing.com` host permission required for Prism import is requested as an **optional
  permission** at first Prism use (FR-17), not in the base install.

### 5.2 Offline

- **NFR-5.** Browsing, searching, and editing local collections must function fully offline.
- **NFR-6.** Bing Saves features degrade gracefully when offline (clear UI message; no data
  loss).

### 5.3 Performance

| Operation | Target (p95) | Library size |
|---|---|---|
| Popup open → list visible | < 150 ms | 5 000 items |
| Save current tab → confirmation | < 250 ms | any |
| Search keystroke → results | < 200 ms | 5 000 items |
| Import from SQLite (cold, 1k items) | < 5 s | 1 000 items |
| Import from SQLite (cold, 10k items) | < 30 s | 10 000 items |

### 5.4 Reliability

- **NFR-7.** No data loss across browser restart, extension update, or import re-run.
- **NFR-8.** Imports are atomic — partial failures roll back, not partially apply.
- **NFR-9.** All destructive UI actions (delete collection, replace-on-import) require
  confirmation and offer undo for at least 10 s.

### 5.5 Cross-profile / cross-OS

- **NFR-10.** Extension installs and runs on Edge Stable on Windows 10/11, macOS 12+, and
  current Ubuntu / Fedora. **Edge only** per locked Q1; Chrome / Brave / other Chromium
  variants are explicitly out of scope for v1.
- **NFR-11.** *(removed in rev 3 — Edge-only locked per Q1.)*
- **NFR-12.** Multi-profile aware: user can pick which Edge profile to import from.
- **NFR-13.** Per-OS native-host registration follows investigation-copilot §4.

### 5.6 Accessibility

- **NFR-14.** Keyboard-navigable. All actions reachable without mouse; logical focus order
  matches visual order (no reverse tab traps).
- **NFR-15.** WCAG 2.1 AA color contrast in default theme. Respect `prefers-color-scheme`.
  Visible focus ring on every interactive element (WCAG 2.4.7); use `:focus-visible` so it is
  not removed under any theme.
- **NFR-16.** Screen-reader labels on all interactive elements.
- **NFR-16a.** Data-retention promise on uninstall: the extension's owned-store data is **not**
  silently removed when the extension is uninstalled by the user (Chromium clears extension
  IndexedDB on uninstall — the extension MUST surface an "Export before uninstall" affordance
  in Settings and a periodic prompt for libraries > 100 items). Documented in user-facing
  privacy notice. (Resolves open question Q-new-2 from reviewer.)

### 5.7 Localization

- **NFR-17.** MVP: English only. Strings externalized via `_locales/` to enable future
  translation.

### 5.8 Compatibility

- **NFR-18.** Manifest V3. No remote code execution. Distributed as a **private native
  install package, sideloaded via Edge developer mode** (locked Q5) — v1 is NOT shipped to
  the Edge Add-ons store. Store-submission policy compliance (CSP, manifest validation) is
  still followed so a future v2 store submission requires no rework.

---

## 6. MVP vs v2

### 6.1 MVP (v1)

- Item CRUD, collection CRUD, reorder, search.
- Capture from toolbar, context menu, keyboard (under `activeTab` only).
- **Classic import** from local `collectionsSQLite` via NM host (Tier 1, Q2).
- **Prism import** from Bing Saves (P0 per Q3; read-only).
- **One-time-import wizard** (Q7) for post-MS-shutdown `collectionsSQLite` files the user
  points at manually.
- Export to JSON + HTML bookmarks.
- Single device, offline-first, local storage.
- Edge on Windows + macOS + Linux (Edge-only per Q1).
- **Distribution:** private native install package, sideloaded via Edge developer mode (Q5).

### 6.2 v2 (post-MVP)

- Tags and tag-filtered search.
- Write-back to Bing Saves.
- Markdown export.
- Optional user-controlled cross-device sync (OneDrive / Gist / custom).
- True M:N item ↔ collection.
- Shareable HTML bundles for individual collections.
- **Edge Add-ons store submission** (deferred from v1 per Q5).

### 6.3 Explicitly out of scope

- Hosted sync service operated by us.
- Multi-user / team sharing with permissions.
- Mobile (Edge Android/iOS — extensions not supported).
- Chrome / Brave / Firefox / Safari ports (Q1: Edge only).
- Pocket / OneNote / Raindrop / browser-bookmarks import (export to bookmarks is in scope).
- Writing back into Edge's `collectionsSQLite` (read-only per investigation-copilot §2).
- Owning Bing Saves authentication tokens.
- Any form of automatic sync between machines after the post-shutdown manual import (Q7:
  manual one-time only).

---

## 7. Success criteria

### 7.1 Functional acceptance

- **A1.** A Classic-Collections user with up to 1 000 items completes import in one click and
  sees all collections + items intact (titles, URLs, notes, ordering).
- **A2.** A Prism (MSA) user can list and read every Bing Saves collection they have, with
  correct titles and item URLs.
- **A3.** Save-to-collection works from toolbar, context menu, and keyboard shortcut on all
  three OSes.
- **A4.** Export → re-import round trip preserves 100 % of fields enumerated in FR-3.
- **A5.** No data loss across 30 consecutive browser restarts and 5 consecutive extension
  updates in a controlled test.

### 7.2 Performance acceptance

- Meets all p95 targets in §5.3 on a baseline test machine (8 GB RAM, mid-range CPU).

### 7.3 Adoption (informational, post-launch)

- Time-to-first-save for a new user < 60 s.
- Day-7 retention of users who completed import > 50 %.
- Crash-free sessions > 99.5 %.

---

## 8. Open questions feeding design

The seven cross-pillar scope questions (Q1–Q7) are **locked** as of 2026-05-21 — see the
header of this document and `report.md §6`. The questions remaining for the design phase are
narrower and technical:

- Storage engine choice (IndexedDB vs `chrome.storage.local` vs SQLite-WASM) — see
  investigation-copilot for SQLite considerations.
- Prism import auth model: cookie-context fetch vs OAuth vs manual paste
  (investigation-codex §"Auth from an MV3 extension"). Q3 locks the *scope* (P0); the
  mechanism is still a design call.
- NM host packaging within the private install package (single MSIX/pkg/deb vs separate
  artifacts).
