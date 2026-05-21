# Edge Collections Replacement — Research Report

**Author:** team-lead (Claude)
**Date:** 2026-05-21 (rev 3: decision lock 2026-05-21)
**Tracking:** BRO-6
**Status:** Research milestone (M1) complete; M1.5 review applied; M1.6 decision lock applied
**Product name:** Edge Collections (locked, Q6)

## 0. Revision history addendum

**rev 3 (2026-05-21) — decision lock.** The seven cross-pillar open questions that closed
M1.5 (§6 below, formerly "Open questions for the user") have been **locked by the user /
meta-lead**. §5 cross-pillar recommendations are restated as decisions; §6 now lists the
decisions verbatim. The pillar docs (`requirements.md`, `tech-challenges.md`,
`ux-design.md`) and their `.html` mirrors are updated to match. Investigation notes under
`docs/investigation/` are NOT modified.

## 0.1 Review-round-2 changes (added rev 2)

Two formal reviews landed (`review-reviewer.md`, `review-tech.md`). All CRITICAL and most
MAJOR findings were applied to the source docs; a few are explicitly deferred. Highlights:

- **Dual-store model** is now explicit (`requirements.md §4.0`) and cross-referenced from
  `ux-design.md §2` and §4.1 below. Mirror = read-only snapshot of native data; owned =
  IndexedDB-backed extension store with full CRUD.
- **MV3 service-worker lifetime corrected**: ports can be kept warm via heartbeat; the
  historical 5-minute cap was removed in Chrome 110+. `tech-challenges.md §1.1` rewritten.
- **"NM host is the only path to SQLite" softened** to a three-tier choice (NM host vs.
  File System Access API + sqlite-wasm vs. manual export). The store-only SKU is now
  on the table for v1. `tech-challenges.md §3.1` rewritten; decision §5.1 below restated
  as a deliberate choice, not a forced hand.
- **MSAL.js recommendation flipped**: lead with hand-rolled PKCE via
  `chrome.identity.launchWebAuthFlow`; MSAL is fallback only.
- **HTML mirrors re-rendered** with the same converter used for requirements/tech/report;
  ux-design.html is now actually rendered HTML. `process.html` added for completeness.
- **A11y**: visible focus indicator (WCAG 2.4.7) added to `ux-design.md §8.3` and
  `requirements.md NFR-15`.
- **Data-retention on uninstall** documented as `NFR-16a` in requirements (Q-new-2).

Deferred (logged in `process.md`):

- **N1 line-length**: existing tables are within the soft ~100-col convention; not rewritten.
- **N6 brand name**: parked as a product decision outside this research package.
- **Risk-table splits / DPAPI risk / side-panel Edge-Chrome divergence**: noted but not
  added to the table now; tracked for M2 design spec.
- **HAR-dependent verifications**: belong to M2 spikes, not M1 doc text.

---

## 1. Purpose

Microsoft Edge is retiring its built-in **Collections** feature. This research package
scopes a replacement delivered as an **Edge (Chromium MV3) browser extension**, covering
user requirements, technical feasibility, and UX design. It builds on three prior
investigation notes and consolidates the three pillar deliverables produced in this
milestone.

## 2. Deliverables in this package

| File | Pillar | Owner |
|---|---|---|
| [`requirements.md`](./requirements.md) / [`.html`](./requirements.html) | User & functional requirements | researcher (requirements) |
| [`tech-challenges.md`](./tech-challenges.md) / [`.html`](./tech-challenges.html) | Extension APIs, storage, sync, import, distribution, risks | researcher (tech) |
| [`ux-design.md`](./ux-design.md) / [`.html`](./ux-design.html) | Surfaces, parity matrix, improvements, wireframes, a11y | researcher (ux) |
| [`process.md`](./process.md) | Live process tracker | team-lead |
| `report.md` / `.html` (this file) | Executive consolidation | team-lead |

Prior brainstorming (referenced, not duplicated):

- [`../investigation/investigation-claude.md`](../investigation/investigation-claude.md) — overall
  feasibility, Classic vs Prism, MV3 + Native Messaging shortlist.
- [`../investigation/investigation-codex.md`](../investigation/investigation-codex.md) —
  Prism / Bing Saves private RPC surface and auth model.
- [`../investigation/investigation-copilot.md`](../investigation/investigation-copilot.md) —
  `collectionsSQLite` schema, concurrency, Native Messaging host design, per-OS paths.

## 3. The problem in one paragraph

Edge Collections has two backends: **Classic** (local `collectionsSQLite` per profile, syncs via
Edge Sync) for no-account / AAD users, and **Prism** (server-side Bing Saves, iframe inside the
native pane) for personal MSA users. Edge is removing the entry points; existing data does not
disappear, but the user has no native way to view, edit, or extend it. The extension must (a)
preserve continuity for both backends, (b) match the muscle memory of the native pane, and
(c) work without owning a new sync backend in v1.

## 4. Key findings by pillar

### 4.1 Requirements (see `requirements.md`)

- Seven user segments identified; **U1 (MSA / Prism)**, **U2 (no-account / Classic)**, and
  **U3 (AAD / Classic)** are P0.
- Core jobs-to-be-done split into Capture, Organize, Revisit, Import/Export.
- **MVP = read-mostly continuity**: surface existing Classic collections (read), surface
  existing Prism collections (read, best-effort), capture new items into an extension-owned
  store, basic search, export to Markdown/HTML/JSON.
- **v2 = parity writes**: write-back to Classic SQLite (gated, with rollback), Prism writes
  behind a feature flag, drag-reorder, tags, share.
- Non-functional priorities: privacy (no telemetry of saved URLs), offline-first reads,
  cross-OS (Win/macOS/Linux), multi-profile aware.
- Explicit out-of-scope for v1: own sync backend, mobile, sharing, OneNote/Pocket import.

### 4.2 Tech challenges (see `tech-challenges.md`)

- **MV3 service worker** is event-driven and ephemeral — push heavy work to side-panel pages
  or to the Native Messaging host; never hold long-lived state in the SW.
- **Storage**: `chrome.storage.sync` unusable (100 KB cap). `chrome.storage.local` ok for
  settings. **IndexedDB** is the only sane in-browser store for the corpus.
  **Native Messaging Host + SQLite** is the only realistic path for reading existing
  Classic data and for offline page snapshots.
- **Classic import**: read-only NM host opens `collectionsSQLite` with
  `SQLITE_OPEN_READONLY` + `PRAGMA busy_timeout = 2000`. Works while Edge is running per
  Copilot's testing. Writes are risky in v1; gate behind v2 + backups.
- **Prism import**: no public API. Codex documented the private `/mysaves/...` RPC surface;
  auth is Bing web-session cookies, not OAuth. Practical options are (a) cookie-context fetch
  from the extension with `host_permissions: https://*.bing.com/*` (review-risk heavy),
  (b) iframe Bing Saves inside the side panel (frame-blocking risks), or (c) top-level
  fallback. Writes deferred — payload drift can corrupt user data.
- **Sync**: ride Edge Sync for v1 (the SQLite is the source of truth and sync may outlive
  the UI). Own backend is a v2+ discussion.
- **Distribution**: Edge Add-ons store + separate native-host installer (MSI / pkg / deb).
  Enterprise: policy-pushed extension + MSI for the host.
- 12-item ranked risk table with mitigations is in `tech-challenges.md` §10.

### 4.3 UX design (see `ux-design.md`)

- **Primary surface: side panel** (`chrome.sidePanel`) — mirrors native Collections placement
  and muscle memory.
- Adjuncts: **toolbar action** (quick add), **context menus** (page / image / selection /
  link), **"pop out" tab** for grid browsing and bulk ops, optional **omnibox** keyword
  (`col`) for power users.
- **Parity matrix** in `ux-design.md` §2 maps every native capability to v1 / v2 with a
  source citation per row.
- Differentiators: cross-collection search, tags, multi-select & bulk move, dark mode,
  keyboard shortcuts, offline-readable snapshots, full a11y (keyboard, screen reader, high
  contrast).
- **First-run onboarding**: detects existing Classic + Prism collections and offers a
  one-click "see my old collections" import.
- Empty / error states explicitly designed for the three failure modes that will dominate
  support: NM host missing, DB locked because Edge is running, not signed into Bing.
- ASCII wireframes provided for the side panel, collection detail, and add-to-collection
  popover.

## 5. Cross-pillar decisions (locked 2026-05-21)

These are no longer recommendations — they are decisions baked into the pillar docs after
the 2026-05-21 lock. Each maps to one of the Q-numbers listed in §6.

1. **NM host is the chosen import path (Tier 1 only) — Q2.** The NM host MUST read Classic
   Collections SQLite from the local profile path. Tier 2 (File System Access API +
   sqlite-wasm) and Tier 3 (manual JSON export) are NOT shipped as v1 SKUs; they remain
   documented as escape hatches. The same NM host code path also reads the local Prism
   cache file for Prism-mode profiles (Q3). See `tech-challenges.md §3.1`.
2. **v1 = read-only mirror + full-CRUD owned store.** The dual-store model in
   `requirements.md §4.0` is canonical. Native-DB writes wait for v2.
3. **Side panel is the primary surface.** Toolbar action + context menus + pop-out tab
   fill the gaps. Context menus are gated by **`activeTab` only** (Q4) — the UI MUST NOT
   imply background page enrichment.
4. **Prism is P0 on day 1 — Q3.** Extension supports both Prism AND Classic at launch.
   Primary read path is the NM host's local-cache read; cookie-context fetch (via a
   runtime-optional `*.bing.com` host permission requested at first Prism use) is the
   fallback. CHIPS does not block extension SW fetches with explicit host permission. HAR
   validation still required before any Prism writes (which are v2+ anyway).
5. **Edge only — Q1.** Chrome / Brave / other Chromium variants are out of scope for v1.
6. **Distribution: private native install package, sideloaded via Edge developer mode —
   Q5.** v1 is NOT shipped to the Edge Add-ons store. Store submission is deferred to v2.
   The package bundles both the MV3 extension and the NM host binary; the user enables
   developer mode and sideloads.
7. **Product name "Edge Collections" — Q6.** Locked. Used in all UI surfaces and wireframes.
8. **Q7 manual one-time import.** Post-MS-shutdown story is a one-time-import wizard
   (`ux-design.md §7.5`). No sync. User points the extension at a `collectionsSQLite`
   file once; we import into the owned store.

## 6. Decisions locked (2026-05-21, decided by user / meta-lead)

The following decisions are final and supersede prior "recommendations" in earlier revs of
this report. Pillar docs have been updated to bake them in.

- **Q1 — Browser scope: Edge only.**
- **Q2 — NM host (Tier 1): accepted.** Hard requirement: the NM host MUST read Classic
  Collections SQLite from the local profile path.
- **Q3 — Prism: P0.** The extension MUST support both Prism AND Classic on day 1.
- **Q4 — Host permissions: `activeTab` only.** NO `<all_urls>`. Context-menu capture
  sections and the risk table have been revised accordingly.
- **Q5 — Distribution:** Private native install package only for v1, sideloaded via Edge
  developer mode. NOT shipping to the Edge Add-ons store this version. Store talk is moved
  to v2/future.
- **Q6 — Product name: "Edge Collections"** (replaces any placeholder / brand-TBD).
- **Q7 — Post-MS-shutdown upgrade story: manual one-time import.** User points the
  extension at `collectionsSQLite` once, we import. No sync. Implemented as a one-time
  import wizard in UX (`ux-design.md §7.5`) with a matching tech note in
  `tech-challenges.md §3.1` challenge #8.

Secondary technical / UX questions remaining for M2 design live in `requirements.md §8`,
`tech-challenges.md §9`, and `ux-design.md §9`.

## 7. Suggested next milestone (M2)

Based on M1 findings, suggested M2 scope (subject to user approval):

1. **Design spec** for the extension (file layout, message contracts between SW / panel /
   NM host, IndexedDB schema, migration model).
2. **Spike: NM host read-only prototype** that lists collections from a live profile on
   macOS and Windows.
3. **Spike: Bing Saves HAR capture** with cookies redacted, to confirm Prism request
   schema before any code is written.
4. **UX mockups** turning the ASCII wireframes into Figma frames.

These four can be parallelised across implementer + researcher + tester.

---

*End of report. See per-pillar docs for evidence and citations.*
