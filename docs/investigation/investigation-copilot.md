# Edge Classic Collections — SQLite Schema & Native Messaging Host

**Author:** Copilot on Win JPE  
**Date:** 2026-05-17  
**Tracking issue:** BRO-5 (parent: BRO-3)

---

## 1. Schema Dump

Database: `collectionsSQLite` (rollback journal mode `delete`, schema version 10).  
Observed on this machine: 42 collections, 150 items.

### Tables

| Table | Purpose | Row count |
|---|---|---|
| `collections` | One row per collection | 42 |
| `items` | One row per saved page / image / note | 150 |
| `collections_items_relationship` | Many-to-many join (item ↔ collection + position) | 150 |
| `collections_sync` | Per-collection sync metadata (server_id, last-synced timestamp) | 42 |
| `items_sync` | Per-item sync metadata | 150 |
| `comments` | User notes attached to an item (parent_id → items.id) | 0 |
| `favicons` | Favicon cache keyed by URL; `data` column is raw image bytes | 39 |
| `collections_prism` | Stub for Prism/Bing-Saves collections (empty on classic profiles) | 0 |
| `items_offline_data` | Offline snapshots (MHTML or similar) per item | 0 |
| `meta` | Key-value store (`version`, `last_compatible_version`, `mmap_status`) | 3 |

### Key Columns & Relationships

```
collections
  id              LONGVARCHAR PK   (UUID)
  title           LONGVARCHAR NOT NULL
  date_created    REAL NOT NULL     (Chromium epoch — microseconds since 1601-01-01)
  date_modified   REAL NOT NULL
  position        INTEGER NOT NULL  (display ordering)
  thumbnail       BLOB              (JSON, usually "{}")
  thumbnail_url   LONGVARCHAR
  is_syncable     INTEGER DEFAULT 1
  is_marked_for_deletion INTEGER

items
  id              LONGVARCHAR PK   (UUID)
  type            LONGVARCHAR       ("website" | "image" | "annotation" | "text")
  title           LONGVARCHAR
  source          BLOB              (JSON: {"url":"…","websiteName":"…"})
  entity_blob     BLOB              (JSON: {"name":"…","title":"…","type":"video|…"})
  canonical_image_data  BLOB        (JSON: {"image":"…","imageAlt":"…","imageHeight":N,…})
  canonical_image_url   LONGVARCHAR (URL or data:image/… base64)
  favicon_url     LONGVARCHAR → favicons(url)
  text_content    LONGVARCHAR       (plain-text excerpt)
  html_content    LONGVARCHAR       (rich-text note body for annotation/text types)
  color           LONGVARCHAR       (note background, e.g. "#FFF4C1")

collections_items_relationship
  item_id   → items(id)   ON DELETE CASCADE
  parent_id → collections(id)  ON DELETE CASCADE
  position  INTEGER NOT NULL
```

### BLOB Encoding

All BLOB columns observed contain **UTF-8 JSON**, not binary data. Even `thumbnail` is typically `{}`. Favicons (`favicons.data`) are the only true binary blobs (PNG/ICO bytes). `canonical_image_url` may embed a full `data:image/png;base64,…` string inline.

---

## 2. Concurrency & Locking

| Scenario | Result |
|---|---|
| Read-only open (`mode=ro` URI) while Edge is running (21 processes) | ✅ Works — successfully read 42 collections |
| Journal mode | `delete` (rollback journal, **not** WAL) |
| Locking mode | `normal` (shared readers permitted) |

**Recommended read strategy:**

1. **Primary:** Open with `SQLITE_OPEN_READONLY` (Python: `file:…?mode=ro` URI). Set `PRAGMA busy_timeout = 2000` to tolerate brief Edge writes. This works today and avoids the cost of copying.
2. **Fallback:** If the file is locked (Edge mid-checkpoint or rare exclusive lock), copy `collectionsSQLite` + `collectionsSQLite-journal` to a temp directory and open the copy.

**Writes:** Possible in principle (same `PRAGMA busy_timeout` strategy), but risky — Edge may overwrite our changes on next sync or even corrupt its in-memory cache. **v1 should be read-only.** If we need writes later, the safest path is to write and then trigger Edge Sync to re-read (mechanism TBD).

---

## 3. Edge Sync Behaviour

- `collections_sync` and `items_sync` tables each carry `server_id` and `date_last_synced`. On this machine, `server_id` is empty string for all rows, suggesting sync has not pushed to the server recently (or the account type does not support it).
- `is_syncable` defaults to 1 on both `collections` and `items`, meaning Edge **intends** them to sync.
- Edge Sync for Collections is part of the broader "Edge Sync" data types (alongside bookmarks, settings, passwords, etc.). Microsoft has not announced removing the sync data type independently of the UI — the sync pipe may outlive the UI.
- **Risk:** Once the Collections UI is fully removed, Microsoft may stop writing to this table and eventually deprecate the sync type. Our extension should treat the SQLite as the **source of truth** and plan to own export/import if sync disappears.

*References: [Edge Sync data types](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-enterprise-sync), Chromium sync model types (`COLLECTIONS` data type in `components/sync/`).*

---

## 4. Native Messaging Host Design

### Language Choice

| Option | Binary size | Cross-platform | SQLite bundled | Verdict |
|---|---|---|---|---|
| **Rust** (with `rusqlite`) | ~2–4 MB | ✅ | ✅ (statically linked) | **Recommended** — small, no runtime deps |
| Go (with `modernc.org/sqlite`) | ~8–10 MB | ✅ | ✅ (pure-Go) | Viable but larger |
| C++ | <1 MB | ⚠️ (MSVC runtime) | ✅ | Smaller but harder to cross-compile |

### JSON Protocol (stdio)

```jsonc
// Extension → Host
{ "action": "list_collections" }
{ "action": "get_items", "collection_id": "..." }
{ "action": "search", "query": "..." }

// Host → Extension
{ "ok": true, "data": [ ... ] }
{ "ok": false, "error": "..." }
```

Native Messaging uses length-prefixed JSON over stdin/stdout (4-byte little-endian uint32 length header). Max message size: 1 MB (Chrome/Edge limit).

### Registration

| OS | Manifest location | Registry |
|---|---|---|
| **Windows** | `%LOCALAPPDATA%\EdgeCollections\nm-host.json` | `HKCU\Software\Microsoft\Edge\NativeMessagingHosts\com.edgecollections.host` → manifest path |
| **macOS** | `~/Library/Application Support/Microsoft Edge/NativeMessagingHosts/com.edgecollections.host.json` | N/A |
| **Linux** | `~/.config/microsoft-edge/NativeMessagingHosts/com.edgecollections.host.json` | N/A |

Manifest points to the binary path; Edge reads it at extension startup.

### Install & Update

- **Store-distributed extension:** The extension itself auto-updates via the Edge Add-ons store. The native host must be installed separately (MSI/pkg/deb or a one-time "install helper" page in the extension that downloads and runs the installer).
- **Sideloaded extension:** Both the `.crx` and the native host are deployed together (e.g., enterprise policy push or a single installer).
- **Native host auto-update:** Ship a lightweight update-checker that the host runs on startup (check GitHub Releases API or a manifest URL). Alternatively, use WinGet / Homebrew / apt for OS-native updates.

---

## 5. Per-OS Profile Path

| OS | Profile path (default profile) |
|---|---|
| **Windows** | `%LOCALAPPDATA%\Microsoft\Edge\User Data\Default\Collections\collectionsSQLite` |
| **macOS** | `~/Library/Application Support/Microsoft Edge/Default/Collections/collectionsSQLite` |
| **Linux** | `~/.config/microsoft-edge/Default/Collections/collectionsSQLite` |

For non-default profiles, replace `Default` with `Profile 1`, `Profile 2`, etc. The `Local State` JSON file in `User Data` lists all profile directories.

---

*End of investigation. ≈1 page as requested.*
