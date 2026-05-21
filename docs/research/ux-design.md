# UX Design — Edge Collections Extension

**Author:** researcher (ux)
**Date:** 2026-05-21 (rev 3: decision lock 2026-05-21)
**Tracking:** BRO-6
**Product name:** Edge Collections (locked, Q6)

Cross-links:
- [`docs/investigation/investigation-claude.md`](../investigation/investigation-claude.md) — overall
  approach, MV3 + Native Messaging.
- [`docs/investigation/investigation-codex.md`](../investigation/investigation-codex.md) — Prism /
  Bing Saves surface.
- [`docs/investigation/investigation-copilot.md`](../investigation/investigation-copilot.md) —
  SQLite schema, locking, NM host architecture.

This document explores **look and feel** options for the extension. It surfaces choices and trade
offs; it does not lock visual design. The implementer picks the final direction.

---

## 1. Primary surface

### 1.1 Options

| Surface              | Pros                                                                                  | Cons                                                                                       | Fits Collections? |
|----------------------|---------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|-------------------|
| **Side panel** (`chrome.sidePanel`) | Persistent next to content; matches Edge's native Collections placement; users already trained | Side panel API is per-tab vs global; need to handle both modes      | Strong — mirrors muscle memory |
| Toolbar popup        | Universal, low-friction; great for "quick add"                                        | Closes on focus loss; too small for collection browsing; loses scroll position             | Secondary only    |
| New-tab override     | Big canvas for grid views                                                             | Hostile takeover — users have strong NTP preferences; Edge enterprises lock NTP            | No                |
| Dedicated tab / app page | Lots of room; supports drag-drop from other tabs via window-level events           | Loses adjacency to current page; another tab to manage                                     | Optional "expand" |
| Context menu (`contextMenus`) | Zero-UI capture for selection/image/link/page                                | Not a "surface" on its own; complements others                                             | Required adjunct  |
| Omnibox keyword      | Power-user search ("`col` <query>")                                                   | Discoverability is poor                                                                    | Nice-to-have      |

### 1.2 Recommendation

**Primary: side panel.** It is the closest analogue to native Edge Collections, supports a
persistent reading/organizing context next to the page, and the MV3 `sidePanel` API is now
first-class on Edge. Pair with:

- **Toolbar action** that toggles the panel and exposes a compact "Add current page" affordance
  (single click to capture, with a small dropdown to pick target collection).
- **Context menus** on page, selection, image, and link to add without opening the panel.
  **Permission note (Q4 locked, `activeTab` only):** every context-menu capture is a user
  gesture against the active tab, which is exactly what `activeTab` grants. The UI MUST NOT
  imply that "Add to collection" works on tabs the user has not clicked into; there is no
  background page enrichment. This shapes copy ("Save *this* page", not "Save any page") and
  rules out features like "save all open tabs in background" without an explicit per-tab
  user gesture.
- **"Pop out" button** in the side panel that opens a dedicated tab for grid browsing / bulk ops.
- **Omnibox keyword** (`col`) for power-user search/jump.

Avoid new-tab override entirely.

---

## 2. Parity matrix vs native Edge Collections

**Scope note (added round 2):** every row below describes the **mirror store** —
the read-only snapshot of the user's existing native Classic / Prism data. The
extension's **owned store** (new items captured through this extension) always
supports full CRUD in v1. See `requirements.md §4.0` for the dual-store model.

| Capability                                | Native Edge Collections | v1 target (mirror) | v2 target (mirror) | Notes |
|-------------------------------------------|-------------------------|--------------------|--------------------|-------|
| List collections                          | yes                     | yes       | yes       | Read SQLite via NM host (Copilot §2) or File System Access fallback (`tech-challenges.md §3.1`) |
| Open collection detail                    | yes                     | yes       | yes       |       |
| Add current page                          | yes                     | yes (owned) | yes     | Toolbar + context menu + side panel; lands in **owned** store      |
| Add image (right-click)                   | yes                     | yes (owned) | yes     | `contextMenus` type `image`            |
| Add selection as note                     | yes                     | yes (owned) | yes     | `items.type = annotation`, plain-text first; rich-text v2; quoted-snippet view shows source URL inline (see §7.2 wireframe)         |
| Add free-form note                        | yes                     | yes (owned) | yes     | `items.type = note`                    |
| Drag to reorder items                     | yes                     | partial   | yes       | v1 read-only ordering; v2 needs writes |
| Drag to reorder collections               | yes                     | partial   | yes       | Same gating                            |
| Rename / delete collection                | yes                     | no (RO)   | yes       | Writes risk per Copilot §2             |
| Move/copy item across collections         | yes                     | no        | yes       |                                        |
| Per-item color / highlight                | yes                     | display only | yes    | `items.color`                          |
| Thumbnails / favicons                     | yes                     | yes       | yes       | `favicons` table + `canonical_image_url` |
| Export to Word / Excel / Pinterest        | yes                     | no        | maybe     | Export to Markdown/HTML/JSON instead   |
| Share collection                          | limited                 | no        | maybe     | Out of scope for v1 (Claude §5)        |
| Sync (Edge / MSA)                         | yes                     | best-effort while Edge Sync still ships Collections | yes | Mirror only. `tech-challenges.md §4` warns the Collections sync data type may be deprecated; degrade silently if writes stop |
| Prism (Bing Saves) read                   | yes                     | maybe     | yes       | Codex: cookie-context fetch; risky     |
| Prism write                               | yes                     | no        | feature-flag | Payload drift risk (Codex)         |

---

## 3. Improvements beyond native

Areas where the native UI was weak; opportunities for our extension to differentiate.

- **Cross-collection search.** Single search box in the side panel header, fuzzy-matches title,
  URL, note text, and tags. Native Collections has only intra-collection filter. Backed by an
  in-memory index built once per panel open (SQLite is small per Copilot — 42 collections / 150
  items on the reference profile).
- **Tags.** First-class user tags stored in extension storage (`chrome.storage.local`) keyed by
  item UUID. Independent of the SQLite schema so we do not need to mutate Edge's DB.
- **Multi-select + bulk ops.** Shift/Ctrl-click to select; bulk move, bulk delete, bulk export,
  bulk tag. v1 supports bulk *export*; mutations gated on v2.
- **Dark mode.** Auto-follow `prefers-color-scheme`; manual override in settings.
- **Keyboard shortcuts.** See §8.
- **Offline reading.** v2: when adding a page, optionally snapshot to MHTML via NM host and
  store at `items_offline_data` parity location (or our own cache). Mirrors `items_offline_data`
  table (currently empty per Copilot).
- **Open all in tab group.** "Open collection in new window/tab group" — Edge supports tab groups
  via `chrome.tabGroups`.
- **Smart suggestions.** "You have 5 tabs open from this collection — keep adding?" Soft nudge,
  dismissible, off by default.
- **Local-only mode.** Toggle to disable any network fetch (no favicon backfill, no Prism). For
  privacy-conscious / enterprise users.

---

## 4. Onboarding & migration

### 4.1 First run

Trigger when extension is installed and side panel opened the first time, or when toolbar action
clicked for the first time. Three-step wizard:

```
 +-----------------------------------------------------------+
 |  Welcome to Edge Collections                              |
 |                                                           |
 |  We will keep your Edge Collections working after the     |
 |  built-in feature retires.                                |
 |                                                           |
 |  [ Continue ]                                  [ Skip ]   |
 +-----------------------------------------------------------+
```

**Step 1 — Detect.** Probe NM host. Show:

- "Found 42 classic collections on this profile" (success), or
- "Native helper not installed — [Install helper]" (degraded), or
- "Signed in with a personal Microsoft account — your collections live in Bing Saves.
  [Connect Bing Saves]" (Prism path).

Both can be true (some users have both classic + Prism). Show both rows.

**Step 2 — Import / mirror choice.**

- *Read-only mirror* (recommended, default): the extension reads from the live SQLite and
  reflects changes. No data copy.
- *Snapshot import*: copy current state into extension storage. Useful if Edge is uninstalled
  later; warn that future Edge edits will not appear.

**Step 3 — Permissions confirmation.** Plain-English list. Base manifest is `activeTab` only
(Q4); the only optional permission requested at this step is `https://*.bing.com/*`, and only
if the user opted into the Prism path in Step 1. Single "Got it" button.

**Step 4 (conditional) — One-time import wizard (Q7).** Shown only when the live Classic
SQLite is missing/empty (the post-MS-shutdown case) OR when the user invokes Settings →
"Import from an old `collectionsSQLite` file". See §7.5 for the wireframe. Plain-English copy:
"Microsoft is no longer writing to the Collections database on this profile. You can import
a copy of an old `collectionsSQLite` file once. This is a one-time import — we will not keep
it in sync." Single file-picker step, then a preview-and-confirm screen, then import.

### 4.2 Migration UX details

- **Progress indicator** during initial scan (per-collection progress bar). For 150 items this is
  sub-second; for power users with 10k items it matters.
- **Conflict handling** (Prism + Classic both present): show side-by-side count, ask user which
  is canonical, or let them coexist under two top-level sections ("On this device" / "In Bing
  Saves").
- **Re-run anytime** from Settings → "Re-detect Collections".

---

## 5. Empty and error states

### 5.1 Empty states

| State                                  | Copy and CTA                                                                 |
|----------------------------------------|------------------------------------------------------------------------------|
| No collections yet                     | Friendly illustration. "Create your first collection" primary button. Tip: "or right-click any page and choose 'Add to collection'." |
| Collection is empty                    | "Nothing here yet. Add the current page, drag a tab in, or paste a link."   |
| Search returns nothing                 | "No matches for '<query>'. Try a tag like `#unread` or clear filters."      |
| Offline & local-only mode              | "Favicons unavailable — offline mode is on."                                |

### 5.2 Error states (each gets a banner inside the side panel, not a modal)

| Condition                                       | Surface                                                                            | Recovery                                                                              |
|-------------------------------------------------|------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| **NM host not installed / not reachable**       | Yellow banner: "Native helper missing. Classic collections unavailable."           | "Install helper" → links to install page; "Use Bing Saves only" → switches mode       |
| **NM host version mismatch**                    | Yellow banner: "Update the native helper to continue."                             | "Update now" (downloads installer)                                                    |
| **SQLite locked / `SQLITE_BUSY`**               | Subtle inline spinner with text "Edge is writing — retrying…"                      | Auto-retry per Copilot §2; after 5s offer "Use last snapshot" button                  |
| **SQLite file missing (policy disabled)**       | Empty state with "Collections are disabled by your organization"                   | Link to docs; offer Prism path if MSA                                                 |
| **Not signed into Bing (Prism)**                | Inline card: "Sign in to Bing to load your saved collections"                      | "Sign in" → opens `bing.com` sign-in in new tab; panel auto-refreshes on return       |
| **Prism cookies blocked (third-party)**         | Banner explaining cookie partitioning; link to allow `bing.com` cookies            | One-click "Open Bing Saves in a tab" fallback (per Codex recommendation)              |
| **NM host crashed mid-operation**               | Toast: "Helper restarted." Retry the op transparently.                             | Background restart; surface a "View log" link in settings                             |
| **Write failed (v2 only)**                      | Inline error on the row that failed, with retry button                             | Do not lose user input; keep the edit in a pending queue                              |

Banners are dismissible per session and persist a "fix it" link in a small status pill in the
header so the user can come back.

---

## 6. Visual language

Goal: feel native in Edge without copying Microsoft trademarks, Fluent assets, or icons we have
no license to ship.

- **Type:** system stack — `"Segoe UI Variable", "Segoe UI", system-ui, -apple-system, sans-serif`.
  Matches Edge on Windows; falls back gracefully on macOS/Linux.
- **Density:** Fluent-ish 4 px grid. Default density "Comfortable" (56 px row), with a "Compact"
  toggle (40 px row).
- **Color tokens:** define our own semantic tokens — `--ec-bg`, `--ec-bg-elevated`,
  `--ec-fg`, `--ec-accent`, `--ec-border`, `--ec-danger`. Light + dark + high-contrast variants.
  **Do not** reuse Edge brand blue verbatim; pick an accent that visually rhymes but is distinct
  (e.g. teal-leaning blue) to avoid implying Microsoft endorsement.
- **Corner radius:** 6 px for cards, 4 px for inputs. Slightly softer than Edge's 8 px shell so we
  do not get mistaken for native chrome.
- **Iconography:** use a permissively licensed set (Lucide, Phosphor, or Tabler). Avoid Fluent UI
  icon font; we do not ship the Fluent System Icons trademark.
- **Motion:** 120–180 ms easings for panel transitions; respect `prefers-reduced-motion`.
- **Brand mark:** product name is **"Edge Collections"** (Q6 locked). Logomark is a distinct
  shape that does not reuse the Microsoft Edge swirl or any Fluent trademark; the wordmark
  uses our own typography. Microsoft trademark usage in descriptions ("for Microsoft Edge")
  is permitted under MS brand guidelines; trademark / brand-guidelines review still required
  before public release (a no-op for v1 since v1 is a private sideload, Q5).

---

## 7. ASCII wireframes

### 7.1 Side panel — collection list

```
 +-------------------------------------------+
 |  [logo] Collections        [+]  [...]     |  <- header: new, menu
 |  [ search collections & items  q ]        |
 |-------------------------------------------|
 |  PINNED                                   |
 |  *  Trip to Japan          12  >          |
 |  *  Recipes                34  >          |
 |                                           |
 |  ALL                                      |
 |  o  Reading list           58  >          |
 |  o  Work / Q2 planning      8  >          |
 |  o  Gift ideas              5  >          |
 |  o  Bing Saves (Prism)     12  >          |
 |                                           |
 |  ...                                      |
 |-------------------------------------------|
 |  [+ Add current page] [pop out]  [gear]   |
 +-------------------------------------------+
```

### 7.2 Side panel — collection detail

```
 +-------------------------------------------+
 |  <  Trip to Japan          [edit] [...]   |
 |  12 items - updated 2h ago                |
 |  [ filter items ... ]   [grid|list] [v]   |
 |-------------------------------------------|
 |  [img] Kyoto temple guide                 |
 |        nytimes.com - tag: #must-see       |
 |        "open early to avoid crowds"       |
 |  ----------------------------------------  |
 |  [img] Best ramen in Osaka                |
 |        eater.com                          |
 |  ----------------------------------------  |
 |  [Note - yellow]                          |
 |        Reminder: book JR pass 1 wk before |
 |  ----------------------------------------  |
 |  [img] Shinkansen seat map                |
 |        japan-guide.com                    |
 |-------------------------------------------|
 |  [+ Add current page]   [+ Note]          |
 +-------------------------------------------+
```

### 7.3 Toolbar popup — quick add

```
 +-----------------------------------+
 |  Add this page to...              |
 |  [ Trip to Japan        v ]       |  <- combobox, recents on top
 |                                   |
 |  Title: NYT - Kyoto temple guide  |
 |  [ note (optional)             ]  |
 |                                   |
 |  [ ] Also add as image            |
 |                                   |
 |  [ Add ]   [ Open panel ]         |
 +-----------------------------------+
```

### 7.4 Context menu (page right-click)

```
 ...
 Add to collection           >  Trip to Japan
                                Recipes
                                Reading list
                                ----
                                New collection...
 Add image to collection     >  (same submenu)
 Add selection as note       >  (same submenu)
 ...
```

### 7.5 One-time import wizard (Q7 — post-MS-shutdown manual import)

Triggered from first-run Step 4 (when live SQLite is empty/missing) or from Settings →
"Import from an old `collectionsSQLite` file". No sync after import.

```
 +-----------------------------------------------------------+
 |  Import an old Collections database                       |
 |                                                           |
 |  Microsoft is no longer updating Edge Collections on      |
 |  this profile. You can import a copy of an old            |
 |  collectionsSQLite file ONE time. After import, your      |
 |  items live in Edge Collections; the source file is not   |
 |  read again.                                              |
 |                                                           |
 |  Where is the file?                                       |
 |  [ Choose file...                  ] collectionsSQLite    |
 |                                                           |
 |  Tip: a copy lives in your old Edge profile under         |
 |    Collections/collectionsSQLite                          |
 |                                                           |
 |  [ Back ]                                  [ Next > ]     |
 +-----------------------------------------------------------+

   v   (after file selected and parsed)

 +-----------------------------------------------------------+
 |  Preview import                                           |
 |                                                           |
 |  Found 42 collections, 318 items.                         |
 |                                                           |
 |  [x] Trip to Japan                 12 items               |
 |  [x] Recipes                       34 items               |
 |  [x] Reading list                  58 items               |
 |  [x] ... (39 more)                                        |
 |                                                           |
 |  On conflict with existing collections:                   |
 |  ( ) Merge       (o) Keep both       ( ) Replace          |
 |                                                           |
 |  [!] This is a one-time import. No sync.                  |
 |                                                           |
 |  [ Back ]                              [ Import now ]     |
 +-----------------------------------------------------------+
```

Post-import: success toast "Imported 318 items into 42 collections." A row appears in
Settings → "Imports" with the source path, timestamp, and counts, so the user can confirm
the import happened and is not re-runnable for the same file without explicit "Re-import"
confirmation.

---

## 8. Accessibility

### 8.1 Keyboard

| Key                       | Action                                             |
|---------------------------|----------------------------------------------------|
| `Alt+Shift+C`             | Toggle side panel (extension command)              |
| `Alt+Shift+A`             | Quick-add current page (opens popup)               |
| `Ctrl/Cmd+F` (in panel)   | Focus search box                                   |
| `Arrow up/down`           | Move focus through items                           |
| `Enter`                   | Open item / collection                             |
| `Space`                   | Toggle selection (multi-select mode)               |
| `Shift+Arrow`             | Extend selection                                   |
| `Cmd/Ctrl+A`              | Select all in current view                         |
| `Delete`                  | Delete selected (v2; v1 disabled with tooltip)     |
| `?`                       | Open keyboard shortcut help overlay                |
| `Esc`                     | Clear selection / close overlays                   |

All commands are user-rebindable via `edge://extensions/shortcuts`.

### 8.2 Screen reader

- Semantic HTML: `<nav>`, `<main>`, `<ul role="list">`, `<button>` (not `<div onclick>`).
- Each item exposes `aria-label` combining title + source + note presence ("Kyoto temple guide,
  from nytimes.com, has a note").
- Live region (`aria-live="polite"`) for status changes ("3 items added", "Retrying…").
- Modal dialogs use `role="dialog"` with focus trap and restoration.

### 8.3 Visual accessibility

- Minimum text contrast 4.5:1 (WCAG AA); large text 3:1.
- **Visible focus indicator on every interactive element (WCAG 2.4.7).** Use `:focus-visible`
  with a high-contrast outline that survives every theme (light, dark, forced-colors). Never
  set `outline: none` without a replacement; never suppress focus rings on buttons/links.
- High-contrast mode follows `forced-colors: active` and uses `CanvasText`, `Canvas`, `Highlight`
  system colors. No hard-coded color in HC mode.
- Hit targets ≥ 24×24 CSS px (WCAG 2.2 AA target size minimum).
- Never rely on color alone — pinned uses both color and a star glyph; selection uses both
  background and a check.
- Honor `prefers-reduced-motion: reduce` (no slide-in panels; fade only).

### 8.4 Internationalization

- `_locales/` MV3 i18n. Right-to-left support (`dir="auto"` on user-content fields, mirrored
  layout for RTL locales).
- Date/number formatting via `Intl.*`. Avoid baked-in en-US strings.

---

## 9. Open UX questions for the team

Q-UX-3 (brand name) and Q-UX-2 (Prism vs Classic separation, implied by Q3 P0 = both shown
on day 1; we list them inline with a section header per `4.2 Migration UX`) are resolved by
the 2026-05-21 decision lock (Q6, Q3). Remaining UX-level questions:

- **Q-UX-1:** How aggressively should v1 surface "this is read-only" on mirror-store rows? A
  locked-padlock badge per row is honest but noisy; a single header banner is friendlier but
  easier to miss.
- **Q-UX-4:** Do we ship a dedicated "expanded" tab view in v1, or defer to v2? Side panel
  alone is sufficient for ≤200 items; bulk ops want more room.

---

*End of UX design notes. ~1.5 pages of substantive content; the rest is wireframes and tables.*
