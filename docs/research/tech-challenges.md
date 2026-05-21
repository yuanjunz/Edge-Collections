# Edge Collections Replacement — Technical Challenges

**Author:** researcher (tech)
**Date:** 2026-05-21 (rev 3: decision lock 2026-05-21)
**Tracking:** BRO-6
**Product name:** Edge Collections (locked, Q6)

Cross-links:

- [`docs/investigation/investigation-claude.md`](../investigation/investigation-claude.md)
  — overall feasibility framing, the two Collections variants (Classic SQLite vs
  Prism/Bing Saves), and the MV3 + Native Messaging Host shortlist.
- [`docs/investigation/investigation-codex.md`](../investigation/investigation-codex.md)
  — Prism / Bing Saves private RPC surface (`/mysaves/...`) and the auth model.
- [`docs/investigation/investigation-copilot.md`](../investigation/investigation-copilot.md)
  — Classic `collectionsSQLite` schema, locking behavior, NM host design,
  per-OS profile paths.

This doc enumerates the **technical challenges** of building the replacement as
an Edge (Chromium MV3) extension. It surfaces options and tradeoffs; the
implementer makes the call.

---

## 1. Manifest V3 platform: capabilities and limits

### 1.1 Service worker lifetime

MV3 replaces the persistent background page with an event-driven **service
worker**. The per-event idle timer is ~30 s, but it is **reset by activity** on
any active port or message channel. The historical 5-minute hard activation cap
was **removed in Chrome 110+** (May 2023); current guidance is "alive as long as
events flow." Implications:

- An NM port (`chrome.runtime.connectNative`) **may stay open across SW idle
  ticks** as long as traffic flows on it (heartbeat ping pattern, as used by
  1Password / KeePassXC / Dashlane NM hosts). Idle ports get torn down; design
  for cold-reconnect on demand. *(Corrected in review round 2 — earlier draft
  asserted no port could be held open.)*
- No in-memory cache survives full suspension; use `chrome.storage.session` (MV3
  in-memory, ephemeral) or rehydrate from `chrome.storage.local` / IndexedDB.
- Periodic work (e.g. sync poll) must use `chrome.alarms`. **Minimum period is
  30 s** as of Chrome 120 (Dec 2023); production code should still round up to
  60 s out of battery-life politeness. `setInterval` is not viable.
- Long-running operations (large import, full DB scan, MHTML capture) still
  benefit from running inside an extension page (popup, side panel, options)
  which has a normal document lifetime.

**Mitigation:** treat the SW as a thin router for most flows; hold NM ports
open with explicit heartbeats only when low-latency back-and-forth is needed.

### 1.2 Host permissions and `<all_urls>`

**Decision (locked Q4, 2026-05-21): `activeTab` only.** The base manifest does NOT request
`<all_urls>`. Context-menu / toolbar / keyboard-shortcut capture all fire on a user gesture
against the active tab, which is exactly what `activeTab` grants. Consequences:

- No background enrichment of pages the user has not gestured against (e.g. we cannot
  silently fetch OG tags for an arbitrary URL the user has not visited). The save flow runs
  exclusively in response to a user gesture; any metadata enrichment uses the page contents
  available at gesture time.
- The historical option of declaring `<all_urls>` to avoid the user-gesture requirement is
  off the table. The Edge Add-ons "can read and change data on all websites" warning is
  avoided by construction.
- The `https://*.bing.com/*` host permission required for Prism import (codex doc) is
  requested as an **optional permission** at first Prism use, not in the base manifest.
  `chrome.permissions.request({ origins: ['https://*.bing.com/*'] })` from a user gesture.
- `cookies` permission: not requested. The cookie-context Prism fetch relies on the
  extension origin's optional host permission, not a `cookies` declaration.

### 1.3 Storage quotas

| Surface | Default quota | Notes |
|---|---|---|
| `chrome.storage.local` | ~10 MB default (raised from 5 MB in Chrome 114, May 2023) | `unlimitedStorage` permission lifts the per-extension cap; underlying LevelDB is still subject to Quota Manager eviction unless `navigator.storage.persist()` is requested |
| `chrome.storage.sync` | ~100 KB total, 8 KB/item, 512 items | Far too small for a collections corpus |
| `chrome.storage.session` | ~10 MB | In-memory, cleared on browser restart |
| IndexedDB | Quota Manager (pooled, percentage of disk) | Effectively the only sane large-data store inside the extension sandbox |
| Native host (SQLite file) | Disk-bound | No browser quota; the only realistic store for offline page snapshots |

Practical takeaway: `chrome.storage.sync` is unusable as a primary store and
only marginal even for settings if we include collection IDs.

### 1.4 Side Panel API

Edge supports the Chromium `chrome.sidePanel` API. This is the obvious home
for the Collections UI (mirrors today's native pane). Constraints:

- Side panel content is an extension page (extension origin); embedding remote
  content (e.g. `bing.com/saves` iframe) is allowed but subject to the remote
  site's `X-Frame-Options` / CSP `frame-ancestors`. Codex doc notes that
  unauthenticated Bing pages currently do not block framing, but signed-in
  responses can differ.
- Side panel cannot be opened from **non-gesture** events (alarms, web-request
  callbacks, NM messages). Context-menu clicks and `action.onClicked` **do**
  count as user gestures, so the practical "right-click → Save → panel opens
  to confirm" flow works end-to-end. Only background-discovery auto-open is
  blocked (and that is not a UX we want).
- Per-tab vs global panel state has to be managed explicitly via
  `sidePanel.setOptions({ tabId, ... })`. Default is global; per-tab is used
  only when the panel content depends on the active page.

### 1.5 Context menus

`chrome.contextMenus` is the right primitive for "Save link / image / page /
selection to collection ▸ <list>". Limits:

- Submenu depth and item count are not hard-capped but degrade UX past ~10
  top-level entries; collection list should be flattened or paginated.
- Updating the menu (e.g. when a new collection is created) requires
  re-registering items; do it from the SW on `storage.onChanged`.
- The `selection` / `image` / `link` / `page` contexts cover the parity
  surface today's Collections offers from the right-click menu.

### 1.6 Identity API

`chrome.identity.launchWebAuthFlow` plus `chrome.identity.getRedirectURL()`
supports OAuth auth-code + PKCE against Microsoft identity platform. Limits
relevant to this project (see §5 for the full auth discussion):

- Cannot silently inherit the browser's MSA session. The user re-consents
  inside the extension.
- `chrome.identity.getAuthToken` is Google-only; not usable for MSA/AAD.
- Redirect URI is `https://<extension-id>.chromiumapp.org/` — must be
  registered in the Entra app registration we own.

---

## 2. Storage options for the extension's own data

Independent of *importing* from native Collections (§3), the extension needs a
local store for its own collection model, user notes, ordering, etc.

| Option | Pros | Cons | Recommended use |
|---|---|---|---|
| `chrome.storage.local` | Trivial API; survives restart; promise-based; works in SW | 10 MB cap without `unlimitedStorage`; no indexes, no queries; whole-value reads; underlying LevelDB is subject to Quota Manager eviction unless `navigator.storage.persist()` is granted | Settings, small indices, last-opened collection ID |
| `chrome.storage.sync` | Free cross-device sync via Edge Sync | 100 KB total cap; rate-limited (~120 writes/min, 1800/hr); item size 8 KB | **Not viable** as primary store. Acceptable for tiny user prefs |
| `chrome.storage.session` | Fast, in-memory | Cleared on restart, ~10 MB | SW request coalescing, transient state |
| IndexedDB (Dexie/idb wrapper) | Large quota; secondary indexes; structured cloning | Async, more code; quota eviction under storage pressure unless `navigator.storage.persist()` | **Primary store** for the extension's own collections/items |
| OPFS (Origin Private File System) | Synchronous file access in workers; good fit for SQLite-wasm | Newer API; opaque to user; per-origin | Plausible host for `sqlite-wasm` if we want SQL inside the extension |
| Native host SQLite file | Real SQL, full-text search via FTS5, no browser quota, survives extension reinstall | Requires NM host install (per copilot doc); cross-OS install matrix; harder for store distribution | Authoritative store *only* if we already ship the NM host for import/write |

**Architectural inflection point:** if the extension ships a Native Messaging
host anyway (for Classic import / write-back), we can promote that host's
SQLite to the canonical store and treat IndexedDB as a cache. If we
*don't* ship an NM host (Prism-only build, or store-distributed with no
companion installer), IndexedDB is the only realistic primary store.

The implementer should pick one; do not split writes across both.

---

## 3. Importing from native Collections

Two variants, two import paths. See investigation docs for raw evidence.

### 3.1 Classic Collections (SQLite via Native Messaging host)

Covered in detail by copilot's doc. **Decision (locked Q2, 2026-05-21): Tier 1 — the NM host
is the chosen path, and the NM host MUST read Classic Collections SQLite directly from the
local profile path.** Tier 2 / Tier 3 are no longer alternative SKUs for v1; they remain
documented below as historical context only.

Key challenges:

1. **File access — Tier 1 (locked).** The NM host (Rust + `rusqlite`) opens
   `collectionsSQLite` in `SQLITE_OPEN_READONLY` mode from the resolved local profile path.
   Zero-click after install, live read on every session. The other two tiers (File System
   Access API + sqlite-wasm; manual JSON/DB export) are NOT shipped in v1. They remain
   architecturally referenceable as escape hatches if the NM host path is unavailable on a
   given OS, but the v1 install package always provides Tier 1.

   **Prism (Bing Saves) local-cache read.** Prism is P0 per Q3. Investigation indicates that
   Prism-mode profiles also surface a local `collectionsSQLite`-shaped cache (with the
   Bing-Saves rows mirrored locally) in the profile's `Collections/` directory. The NM host
   MUST handle BOTH cases from the same code path:
   - Classic-only profiles: read `collectionsSQLite` directly.
   - Prism-mode profiles: read the local Prism cache file (same SQLite open call, same
     read-only opts, schema-tolerant parser per challenge #3 below). Where the local cache
     is empty or stale, fall through to the network-based Prism import (codex §"Auth").

   In both cases the host returns the same internal row shape to the extension; the
   extension does not branch on Classic-vs-Prism at the wire level.
2. **Locking.** Copilot verified read-only open works while Edge is running
   (rollback-journal mode, shared readers permitted). Add `PRAGMA
   busy_timeout=2000`; fall back to copy-and-open on lock contention.
3. **Schema drift.** `meta.version` is 10 today. Microsoft can bump it. The
   import layer must reject unknown versions and fail safe rather than
   misinterpret rows. This applies equally to the Prism local-cache file.
4. **BLOB-as-JSON.** Most BLOBs are UTF-8 JSON (per copilot). Parser must
   tolerate `{}`, missing fields, and embedded `data:` URIs in
   `canonical_image_url`.
5. **Profile discovery.** `User Data/Local State` JSON enumerates profiles.
   The host must enumerate and let the user pick (or import all).
6. **Cross-OS paths.** Copilot has the table; we just need cross-OS code in
   the host. Rust + `dirs` crate handles all three.
7. **Write-back is dangerous.** Edge may overwrite or refuse to re-read
   changes. v1 must be **read/import only**. Writes are a v2 question and
   require either Edge to be closed or a documented sync hook (none exists).
8. **Q7 manual one-time import.** When Microsoft eventually stops writing the
   live SQLite, the same NM host (or an in-extension `sqlite-wasm` reader,
   reused from the Tier-2 reference code) reads a user-pointed
   `collectionsSQLite` file once and imports into the owned IndexedDB store.
   This is a **manual, one-shot, no-sync** flow — see `ux-design.md §7.5` for
   the wizard. After import, the owned store is authoritative; the source
   file is not re-read.

### 3.2 Prism / Bing Saves (private RPC)

Covered by codex's doc. Key challenges:

1. **No documented API.** All endpoints under `/mysaves/...` are private and
   can change without notice. Any product commitment here is a treadmill.
2. **Auth model is web-session cookies + page state (`IG`, `SID`, `CID`),
   not a bearer token.** OAuth via `launchWebAuthFlow` cannot acquire a
   scope that authorizes `/mysaves/...`. The only working paths are:
   - Inject a content script into `bing.com/saves` and call `fetch` in page
     context (cleanest; bound to the user's existing Bing session).
   - Use `host_permissions: https://*.bing.com/*` + `credentials: "include"`
     from the extension origin. Extension-fetch follows the bing.com cookie
     jar once host permission is granted — CHIPS (third-party-cookie
     partitioning) does **not** apply to extension SW fetches with explicit
     host permission. (Corrected round 2; earlier draft cited CHIPS.) The
     real risks are (a) Bing's anti-bot / token-binding requiring
     page-derived headers (`IG`, `SID`, `CID` per codex), and (b) `SameSite`
     edge cases on individual cookies — both pending HAR verification.
   - Embed the Bing Saves page in an iframe in the side panel and proxy via
     `postMessage` — fragile, depends on frame-ancestors headers.
3. **Anti-CSRF headers.** Codex observed a `SID` header read from `_G.SID` or
   the `_SS` cookie, plus optional flighted headers. Reproducing these from
   the extension origin is brittle; page-context injection is safer.
4. **Schema mapping.** Prism item shape (note/title/order/tags) does not
   trivially align with the Classic SQLite schema. A shared internal model
   is required if both backends feed the same UI.
5. **Store-review risk.** Broad `*.bing.com` cookie access plus private RPC
   use is the kind of thing an Add-ons reviewer flags.

**v1 scope (locked decisions, 2026-05-21):**

- Classic: read-only import via the NM host (Tier 1, Q2). Live UI in the extension.
- Prism: **P0 on day 1** (Q3). NM host reads the local Prism cache file first; falls through
  to cookie-context fetch (via *optional* `*.bing.com` host permission requested at first
  Prism use — Q4 keeps the base manifest at `activeTab` only) when the cache is empty/stale.
  All Prism writes deferred behind a HAR-verified v2 feature flag.

---

## 4. Sync strategy

Three options. All have non-trivial implications.

### 4.1 Ride Edge Sync (no-op)

- **How:** do nothing; the underlying `collectionsSQLite` continues to be
  synced by Edge for as long as Microsoft keeps the sync data type alive.
- **Pros:** zero ops; user keeps the device parity they have today.
- **Cons:** Copilot's investigation flags that Microsoft may stop writing
  to and eventually deprecate the Collections sync data type once the UI is
  gone. We have no control over this timeline. Also: only works if our
  extension reads from the live SQLite (not if we fork the data into our own
  store).

### 4.2 No sync (local-only)

- **How:** extension stores in IndexedDB or NM-host SQLite, single-device.
- **Pros:** zero privacy footprint, zero backend, fastest to ship.
- **Cons:** explicit regression vs today's Collections; user must export/import
  manually across machines.

### 4.3 Own backend

- **How:** a hosted service (Azure/AWS/Cloudflare) with per-user auth via
  Entra (MSA/AAD) and a sync protocol (CRDT, or revision-vector + LWW).
- **Pros:** durable, controllable, supports sharing in the future.
- **Cons:** real operational cost; privacy and compliance burden (PII,
  GDPR); auth and account model required; not feasible without a team
  commitment to operate it. **Out of scope for v1** per investigation-claude.

### 4.4 `chrome.storage.sync` piggyback

Tempting but the 100 KB / 8 KB-per-item / 512-items caps make it useful only
for sync-of-pointers (e.g. an index of collection IDs whose blobs live
elsewhere) — and "elsewhere" is then unsynced. Not recommended.

**Privacy implications across options:**

- Edge Sync: data lives in Microsoft's existing pipeline; same trust boundary
  the user already accepted.
- Own backend: we become a data controller; need a privacy policy, deletion
  endpoints, and breach disclosure plan.
- Local-only: best privacy posture; worst UX.

---

## 5. Auth (MSA / AAD) if we pursue Prism

If we ever do more than read-only Prism, we need the user signed into our own
Entra app. The flow:

1. Register an app in Entra (multitenant + personal MSA).
2. Use `chrome.identity.launchWebAuthFlow` with the auth-code + PKCE flow
   against `https://login.microsoftonline.com/.../oauth2/v2.0/authorize` and
   the extension's `chromiumapp.org` redirect URI.
3. Store refresh tokens in `chrome.storage.local` (encrypted at rest by the
   OS user account boundary; no extra encryption layer exists in MV3).

Limits and risks:

- **No Bing Saves scope is documented.** A valid MSA token does not buy access
  to `/mysaves/...`. Codex's finding stands: auth via Entra unlocks *our*
  backend, not Prism.
- **Recommendation: hand-rolled PKCE, not MSAL.** (Corrected round 2.)
  `@azure/msal-browser` explicitly does not support service-worker contexts;
  offscreen-document workarounds force cross-document `sendMessage` round
  trips for every token cache read. A ≤200 LOC PKCE client using
  `chrome.identity.launchWebAuthFlow` is the pattern most MV3 extensions
  follow. Reserve MSAL-in-offscreen-document as a fallback only if we need
  MSA-broker / Conditional Access edge cases.
- **Token revocation & multi-account.** Edge users frequently have multiple
  MSA/AAD accounts active; the extension's signed-in identity may diverge
  from the browser's, which is confusing.
- **Redirect URI gotcha.** `chrome.identity.getRedirectURL()` returns
  `https://<extension-id>.chromiumapp.org/` — intercepted by the browser, not
  DNS-resolvable. Some Entra app-registration UIs try to validate the reply
  URL by resolving it; register the literal string and ignore the warning.

---

## 6. Cross-OS / cross-profile path handling

Profile paths (copilot doc, §5):

- Windows: `%LOCALAPPDATA%\Microsoft\Edge\User Data\<Profile>\Collections\`
- macOS: `~/Library/Application Support/Microsoft Edge/<Profile>/Collections/`
- Linux: `~/.config/microsoft-edge/<Profile>/Collections/`

Challenges:

- **Profile enumeration.** `User Data\Local State` JSON has the canonical
  list; the NM host should parse it rather than glob for `Profile *`.
- **Channel matters.** Edge Beta/Dev/Canary use different roots
  (`Microsoft Edge Beta`, `... Dev`, `... Canary`). NM host must accept a
  channel parameter.
- **Enterprise redirected folders.** Some orgs redirect `%LOCALAPPDATA%` via
  group policy or use roaming profiles; path resolution must use the API
  (`SHGetKnownFolderPath` on Windows) not env-var concatenation.
- **NM host manifest path** differs per OS (copilot §4 table). Edge-only per locked Q1, so we
  register only the Edge NativeMessagingHosts location; the historical Chrome-fallback note
  (Edge falls back to Chrome's registry key if no Edge-specific entry exists) is no longer
  load-bearing for v1, but is retained as a robustness backstop. Single `allowed_origins`
  entry = the v1 extension ID.
- **Unicode profile names** exist (`Default` vs `配置文件 1`). Handle UTF-8
  throughout; do not assume ASCII directory names.

---

## 7. Distribution

**Decision (locked Q5, 2026-05-21): private native install package, sideloaded via Edge
developer mode.** v1 is NOT submitted to the Edge Add-ons store. Store submission and
auto-update are deferred to v2. The table below is retained for v2 reference; only the
"Bundled MSIX / installer (sideload-equivalent)" row applies to v1.

| Channel | Pros | Cons | v1? |
|---|---|---|---|
| **Edge Add-ons store (CRX only)** | Auto-update, code-signed by Microsoft, discoverable, no install warning | NM host installer is a separate artifact users must run (store cannot ship binaries) | **v2 only** (deferred per Q5) |
| **Bundled MSIX / installer (sideload-equivalent)** | One artifact installs extension + NM host together — MS-blessed model (1) per [Edge native-messaging docs](https://learn.microsoft.com/microsoft-edge/extensions/developer-guide/native-messaging) | Outside the store; updates are owned by us; SmartScreen rep on unsigned/low-rep installers | **v1 — chosen** |
| **Sideload (unpacked / CRX)** | No review; fast iteration; full control | Edge Stable disables sideloaded extensions by default unless `ExtensionInstallSources` policy or developer mode | Dev/internal only |
| **Enterprise policy push** | Silent install for managed tenants via `ExtensionInstallForcelist`; can pair with MSI for the NM host | Only reaches managed devices; needs IT relationship | **v2 option** |

### 7.1 Native host install and update (v1)

The v1 install is a **single private native package** containing both the MV3 extension and
the NM host binary. The user enables Edge developer mode (`edge://extensions` → Developer
mode toggle) and sideloads the package. Specifics:

- Windows: MSIX containing the unpacked extension + host `.exe`, with the host registered in
  the per-user NM host registry key during install.
- macOS: signed `.pkg` that installs the host to `~/Library/Application Support/...` and
  drops the NM host manifest into Edge's NativeMessagingHosts directory, with a companion
  unpacked extension folder the user loads via developer mode.
- Linux: `.deb` / `.rpm` (or tarball) that installs the host and drops the NM host manifest;
  extension loaded via developer mode.

Auto-update for v1: **none.** Distribution is to a known internal/private cohort. Update is
a re-install of the package. v2 will revisit (store auto-update for the extension; signed
manifest URL for the host).

Operational gotcha: the NM host manifest must list the extension's ID under
`allowed_origins`. For the private sideloaded package we hard-code the extension ID by
shipping a known public key in `manifest.json` so the ID is stable across re-sideloads.

---

## 8. Risks ranked, with mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|------------|--------|------------|
| 1 | Microsoft changes `collectionsSQLite` schema or stops populating it post-deprecation | High | High | Pin to `meta.version`; one-time import + own store; ship importer as a fallback path even if live read is primary |
| 2 | Prism `/mysaves/...` private RPC changes or starts requiring new anti-CSRF headers | High | Medium (if Prism is optional) / High (if it's primary) | Treat Prism as fallback only in v1; gate all writes behind a HAR-verified feature flag |
| 3 | NM host install friction (esp. macOS Gatekeeper, Windows SmartScreen) drops conversion | Medium | High | Notarize / EV-sign installers; provide IndexedDB-only mode that works without the host |
| 4 | Edge Sync for Collections is removed before we ship our own sync | Medium | Medium | Document local-only as supported; design data model so own-backend sync can be added without migration |
| 5 | Permission posture creates user friction or review risk | Low (v1) / Medium (v2 store submission) | Medium | **v1 locked at `activeTab` only** (Q4) — no `<all_urls>`, no `cookies`, no broad host perms in base manifest. `*.bing.com` requested as runtime optional permission at first Prism use. v1 ships via private sideload (Q5), so store review is not in scope until v2. |
| 6 | MV3 service worker tear-down causes data loss mid-import | Medium | Medium | Chunk imports; persist progress to IndexedDB; resume on next SW activation |
| 7 | MSA/AAD auth UX is confusing (extension identity ≠ browser identity) | Medium | Medium | Make auth optional; clearly label "Sign in to sync with Bing Saves" only if user opts in |
| 8 | Cross-profile / cross-channel path resolution misses enterprise setups | Low | Medium | Use OS APIs not env vars; expose manual path override in settings |
| 9 | `chrome.storage.sync` quota tempts a partial-sync hack that corrupts state | Low | High | Document it as not-a-store; lint against use beyond settings |
| 10 | IndexedDB eviction under storage pressure loses user notes | Low | High | Call `navigator.storage.persist()`; surface persistence state in settings |
| 11 | Native host binary flagged as malware by AV due to SQLite + stdio behavior | Low | High | Code-sign with EV cert; submit to Microsoft Defender for whitelisting if needed |
| 12 | Edge updates change side-panel API surface (history shows churn) | Low | Low | Feature-detect; degrade to popup window |

---

## 9. Open questions for design

The seven cross-pillar scope questions (Q1–Q7) are **locked** as of 2026-05-21 — see
`report.md §6`. Remaining design-level decisions:

- **Primary store:** NM-host SQLite or extension-side IndexedDB? Q2 locks the NM host as the
  import path; the question of whether the host's SQLite is also the canonical owned store
  (vs. IndexedDB cache) remains a design call.
- **Prism import mechanism:** local-cache read via NM host vs. cookie-context fetch vs.
  page-context injection vs. iframe-+-postMessage. Q3 locks scope (P0); mechanism is open.
- **Sync in v1 scope:** Q7 locks "no sync, manual one-time import only" for the post-MS
  shutdown story. The live-Edge-Sync passthrough question (mirror store reflects Edge Sync
  while it survives) is open.
