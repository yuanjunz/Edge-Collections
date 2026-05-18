# Edge Collections — Replacement Browser Extension

**Author:** Claude on Win JPE
**Date:** 2026-05-17
**Status:** Independent investigation (draft 1)
**Tracking issue:** BRO-3

---

## 1. Problem statement

Microsoft Edge is deprecating the built-in **Collections** feature. As of the
current Edge release the UI is read-only, and Edge plans to remove the entry
points on all platforms. The Collections feature historically had two storage
back-ends:

| Variant | Trigger | Storage | Sync |
|---|---|---|---|
| **Classic Collections** | Not signed in, or signed in with AAD/work account | Local SQLite DB in the user profile | Microsoft Edge Sync (when enabled) |
| **Prism Collections** | Signed in with MSA | Bing Saves (`https://www.bing.com/saves`) rendered in an iframe inside the Collections pane | Server-side, account-bound |

Goal: ship a **browser extension** (Edge / Chromium MV3) that lets the user
keep using both kinds of collections after the native feature is gone — read,
create, edit, organise, and (where possible) sync.

## 2. What I verified locally

On this machine (`C:\Users\yuanjunzhu\AppData\Local\Microsoft\Edge\User Data\Default\Collections`):

```
collectionsSQLite          528 KB   (the database)
collectionsSQLite-journal  0   B    (rollback journal)
```

Findings:

- Classic collections are stored in **a single SQLite file**, not LevelDB and
  not a directory of JSON. This is materially easier for an extension to
  consume than e.g. the bookmarks JSON or the History LevelDB, *if* we have a
  way to reach the filesystem.
- The path is profile-scoped (`User Data\<Profile>\Collections\...`). Per-OS
  prefixes differ; the relative path inside the profile is constant.
- I could not dump the schema in this environment (no `sqlite3` on PATH). The
  schema dump is a **must-have** before design lock and is delegated below
  (Copilot's investigation slice).

## 3. Tech approaches considered

### 3.1 Pure WebExtension (MV3) — no native code

- **Classic:** *infeasible.* MV3 extensions cannot read arbitrary files from
  the user profile. There is no API to open `collectionsSQLite`.
- **Prism:** *partially feasible.* We can navigate to `bing.com/saves`, scrape
  the DOM, and inject UI. Brittle and breaks any time Bing redesigns.
- Verdict: insufficient on its own.

### 3.2 WebExtension + Native Messaging host

- **Classic:** *feasible.* Ship a small Win/macOS/Linux native binary
  registered as a Native Messaging host. The extension speaks JSON over stdio
  to the host; the host opens `collectionsSQLite` (read-only first, then
  read-write once we've validated) and returns rows.
- **Prism:** the host is not needed; we call public Bing Saves endpoints if
  any exist (Codex investigates), or fall back to a hosted iframe.
- Verdict: this is the leading candidate.

### 3.3 WebExtension + companion desktop app

Heavier than NM host (separate installer, separate update cadence), but lets
us reuse one binary across browsers and add a background sync daemon.
Possible v2, overkill for v1.

### 3.4 Web-only PWA (no extension)

Loses the "right-click → add to collection" entry point from any tab, which is
arguably the entire value prop. Rejected.

## 4. Feasibility risks (rank-ordered)

1. **Edge may lock or change `collectionsSQLite` while Edge is running.**
   SQLite supports shared read access via WAL, but the classic file uses a
   rollback journal (we observed `-journal`, not `-wal`). We may need to
   either (a) require Edge to be closed, (b) copy the file to a temp path
   before reading, or (c) ship a Native Messaging host that opens the DB with
   `SQLITE_OPEN_READONLY | SQLITE_OPEN_NOMUTEX` and tolerates `SQLITE_BUSY`.
2. **No documented Bing Saves API.** If Prism is iframe-only, our options for
   read/write are scraping, reverse-engineering the XHR calls the iframe
   makes, or hosting the same iframe in our extension's side panel. None are
   stable contracts.
3. **MSA auth inside an extension.** The extension cannot silently inherit the
   browser's signed-in MSA identity. We likely need an interactive OAuth (MSAL.js)
   flow against a registered AAD/MSA app — which requires owning an app
   registration and a redirect URI.
4. **Edge Sync coverage.** Even if we read/write the local SQLite correctly,
   Edge Sync may stop syncing the Collections table once the feature is fully
   removed. Worst case we own sync ourselves (out of scope for v1).
5. **Cross-platform native host.** Native Messaging host registration differs
   on Windows (registry), macOS (`~/Library/Application Support/...`), and
   Linux (`~/.config/...`). Manageable but tripled QA matrix.
6. **Policy.** `EdgeCollectionsEnabled` is a managed policy. If a tenant
   disables collections, the SQLite file may not exist or may be empty. Our
   extension must degrade gracefully.

## 5. Out of scope for v1 (proposed)

- Multi-device sync that we host ourselves.
- Sharing collections to other users.
- Importing from Pocket / OneNote / browser bookmarks.
- Mobile (Edge Android/iOS extensions are not a thing in the same form).

## 6. Open questions for the team

- **Q1 (Codex):** Is there a documented or reverse-engineerable Bing Saves
  API? If only an iframe, what is the smallest UX that still feels like
  Collections (side panel iframe? popout window?)
- **Q2 (Copilot):** What is the exact schema of `collectionsSQLite` (tables,
  columns, FKs)? Can we open it read-only while Edge is running, and what
  happens on write contention?
- **Q3 (all):** Do we target Edge only, or Edge + Chrome + Brave? MV3 says
  yes-with-caveats; native host registration multiplies the install story.
- **Q4 (all):** Distribution — Edge Add-ons store, sideload, or enterprise
  policy push? Affects signing and update mechanism for the native host.

## 7. Proposed next steps

1. Codex deep-dives Prism / Bing Saves (BRO-? sub-issue).
2. Copilot deep-dives the SQLite schema + Native Messaging host architecture
   (BRO-? sub-issue).
3. Three-way review on this issue's comment thread once both come back.
4. Claude consolidates into `design-spec.md` and `ux-spec.md` in this folder
   and posts the final call on BRO-3.
