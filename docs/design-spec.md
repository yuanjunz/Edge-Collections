# Edge-Collections — Browser Extension Design Spec

**Status:** Draft v0.1
**Owner:** TBD
**Last updated:** 2026-05-17

---

## 1. Summary

Edge-Collections is a cross-browser extension (Chromium-first, Firefox-compatible) that lets users **capture, organize, annotate, and export web content into named collections**. It is inspired by Microsoft Edge's built-in Collections feature but works in any Chromium browser, syncs through the user's chosen backend, and is extensible.

The product wedge: *bookmarks are a flat, lossy dump; tab groups are ephemeral; note apps are heavy. Collections sit in the middle — lightweight, visual, exportable.*

---

## 2. Goals & Non-Goals

### Goals
- One-click capture of a page, selection, or image into a named collection.
- Visual, card-based browsing of collected items with thumbnails and notes.
- Drag-to-reorder and drag-between-collections organization.
- Export to Markdown, HTML, Word, Excel, JSON, and Pinterest-style share.
- Sync via `browser.storage.sync` (default) with an optional self-hosted backend.

### Non-Goals (v1)
- Real-time multi-user collaboration (deferred to v2).
- Full-text search across attached PDFs.
- Mobile companion app.
- AI-generated summaries (tracked separately as a v1.5 add-on).

---

## 3. Target Users & Personas

| Persona | Need | Today's pain |
|---|---|---|
| **Researcher Riya** — grad student gathering sources | Group articles per topic, cite-ready export | Bookmarks lack structure; Zotero is heavy |
| **Shopper Sam** — planning a kitchen renovation | Visual board of product pages with prices/notes | Pinterest doesn't keep the source link reliably |
| **Planner Priya** — trip planning across 30 tabs | Save hotels/restaurants per day, share with partner | Tab groups vanish, sharing means copy-paste |
| **Dev Dan** — collecting API docs and snippets | Save code blocks with source URL | Notes apps strip context; bookmarks miss the snippet |

---

## 4. Feature Scenarios

Each scenario is the canonical happy path. Edge cases live in §8.

### S1 — Quick-save current page
1. Riya is reading an arXiv paper. She clicks the toolbar icon.
2. The popup shows recent collections; she clicks **"ML Survey"**.
3. A toast confirms "Saved to ML Survey" with an **Undo** button (5s).
4. The page (title, URL, favicon, OG image, captured-at) is now item #14 in that collection.

**Acceptance:** Save round-trip ≤ 300 ms on a 50-item collection. Undo restores prior state exactly.

### S2 — Save a selection or image
1. Sam highlights a paragraph describing a faucet's dimensions.
2. Right-click → **Edge-Collections → Save selection to → "Kitchen Reno"**.
3. The selection is stored with the source URL, surrounding heading, and a screenshot of the bounding rect (best-effort).
4. Same flow for images via right-click on `<img>`.

### S3 — Create + organize a collection
1. Priya opens the **side panel** (Chromium `sidePanel` API).
2. Clicks **+ New Collection**, names it "Tokyo — Day 2".
3. Drags 6 tabs from the open-tabs strip at the top into the collection.
4. Drags items to reorder; drags one item into "Tokyo — Day 3" instead.

### S4 — Annotate
1. Dan opens an item, adds a markdown note: ``Use `stream=True` for chunked``.
2. Adds a tag `#api-pattern`.
3. Note + tag are searchable from the side-panel search bar.

### S5 — Export & share
1. Riya right-clicks a collection → **Export → Markdown**.
2. A `.md` file is downloaded with `## Title`, source link, captured date, and notes per item.
3. Other formats: HTML (preserves images), Word (`.docx` via [docx](https://www.npmjs.com/package/docx) lib), Excel (URL/title/note columns), JSON (full fidelity, re-importable).
4. **Share link** (if backend enabled): generates a read-only web view URL.

### S6 — Sync across devices
1. Sam saves on laptop. Within ~10s the item appears on his desktop Edge.
2. Conflict policy: last-write-wins per item; collection-level renames merge by id.

### S7 — Import from native Edge Collections
1. On first launch, a banner offers **"Import from Edge"**.
2. User exports from Edge (Word/Excel), drops the file into the import dialog.
3. Items are parsed and placed into a new collection named after the file.

### S8 — Re-open a collection as tabs
1. Priya right-clicks "Tokyo — Day 2" → **Open all in new window**.
2. All items open in a new window; option to open as a tab group (Chromium only).

---

## 5. Information Architecture

```
Extension
├── Toolbar popup (compact: recent 5 collections, quick-save)
├── Side panel (primary UI: tree + cards)
│   ├── Search / filter bar
│   ├── Open tabs strip (drag source)
│   ├── Collection tree (drag target)
│   └── Item card grid (drag reorder)
├── Options page (sync backend, shortcuts, theme)
├── Context menus (page, selection, image, link)
└── Item detail modal (note editor, tags, metadata)
```

---

## 6. UX Principles

1. **One-handed quick capture** — primary action is always one click or one keystroke (`Alt+Shift+S`).
2. **Visual first, list second** — cards with thumbnails are default; list view is opt-in.
3. **Never block on network** — save is local-first, sync is background.
4. **Reversible everything** — every destructive action has a 5s undo toast; deletes go to Trash for 30 days.
5. **Keyboard parity** — every mouse action has a shortcut (arrow nav, `Enter` open, `Del` trash, `/` focus search).

### Visual language
- Light/dark, follows `prefers-color-scheme`.
- Card aspect 16:10, hero image top, title + source domain + note preview below.
- Accent color per collection (user picks; default rotates).

---

## 7. Data Model

```ts
type Collection = {
  id: string;            // uuid v4
  name: string;
  color: string;         // hex
  icon?: string;         // emoji or built-in name
  createdAt: number;     // epoch ms
  updatedAt: number;
  itemIds: string[];     // ordered
};

type Item = {
  id: string;
  collectionId: string;
  kind: 'page' | 'selection' | 'image' | 'note';
  title: string;
  url?: string;
  faviconUrl?: string;
  thumbnailUrl?: string; // OG:image or screenshot blob ref
  excerpt?: string;      // selection text
  note?: string;         // markdown
  tags: string[];
  capturedAt: number;
  updatedAt: number;
};
```

Storage: `browser.storage.local` for blobs (thumbnails), `browser.storage.sync` for the metadata index. Falls back to IndexedDB if sync quota exceeded.

---

## 8. Edge Cases & Error States

| Case | Behavior |
|---|---|
| Page in incognito | Capture allowed only if "Allow in InPrivate" is on in `chrome://extensions` |
| Page behind auth wall (e.g. Gmail) | Save title + URL only; skip screenshot; mark `requires-auth` |
| Offline | Queue in IndexedDB; flush on `online` event |
| Sync quota (100 KB/item, 8 MB total) | Auto-evict large thumbnails to local-only; warn user at 80% |
| Duplicate save | Detect by URL within collection; offer "Move" or "Save anyway" |
| Site blocks `<iframe>` preview | Fall back to text-only card |
| User deletes collection with items | Soft-delete to Trash; items recoverable for 30 days |

---

## 9. Technical Architecture

- **Manifest V3** (Chromium), Manifest V2-compatible build for Firefox via `webextension-polyfill`.
- **Background service worker** — owns capture, dedup, sync queue.
- **Side panel + popup** — React + Vite, shared component library, Tailwind.
- **Content script** — injected on-demand for selection capture and DOM scraping (Readability.js for excerpts).
- **Storage layer** — abstracted; default impl is `browser.storage`, optional adapter for a self-hosted REST backend (out of scope for v1 binary, but interface is defined).
- **Bundle budget:** popup < 80 KB gzipped, side panel < 200 KB gzipped.

### Permissions requested
- `storage`, `tabs`, `activeTab`, `contextMenus`, `scripting`, `sidePanel`, `downloads`, `<all_urls>` (host permission only granted at capture time).

---

## 10. Privacy & Security

- No telemetry by default. Optional anonymous usage ping behind an opt-in toggle.
- Captured content never leaves the user's browser unless they enable backend sync.
- Content script runs in an isolated world; never reads form values or password fields.
- All exports are user-initiated; no auto-upload.

---

## 11. Success Metrics (post-launch)

| Metric | Target (90 days) |
|---|---|
| D7 retention | ≥ 35% |
| Items saved / WAU | ≥ 8 |
| Collections / user (median) | ≥ 3 |
| Export action / WAU | ≥ 0.5 (proves the "lossless out" promise) |
| Sync error rate | < 0.5% of save attempts |

---

## 12. Milestones

| Milestone | Scope | Exit criteria |
|---|---|---|
| **M0 — Skeleton** | MV3 scaffold, popup, side panel shell, storage layer | Empty extension loads in Edge/Chrome/Brave |
| **M1 — Capture** | S1, S2, S3 | Save page/selection/image; create + reorder collections |
| **M2 — Annotate & search** | S4 | Notes, tags, search bar |
| **M3 — Export** | S5 | Markdown + JSON export; Word/Excel/HTML stretch |
| **M4 — Sync** | S6, S7 | `storage.sync` works across two profiles; Edge import |
| **M5 — Polish & beta** | A11y audit, i18n (en+zh), keyboard parity | Internal dogfood NPS ≥ 30 |
| **GA** | Store listings (Edge Add-ons, Chrome Web Store, Firefox AMO) | Approved on all 3 stores |

---

## 13. Open Questions

1. Do we ship a self-hosted backend in v1, or only the local-sync path?
2. Markdown note editor: in-house lightweight, or pull in TipTap / Lexical?
3. Should "Open all in new window" preserve tab order on restore across browsers without tab groups (Firefox)?
4. Naming — keep "Edge-Collections" or rename to avoid Microsoft trademark friction on the Chrome store?
