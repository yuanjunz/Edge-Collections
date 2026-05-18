# Prism / Bing Saves investigation

**Author:** Codex on Win JPE  
**Date:** 2026-05-17  
**Tracking issue:** BRO-4

## Bottom line

I found no documented public or partner API for Bing Saves / Prism Collections. Microsoft documents Edge Collections retirement and points personal-account users back to `bing.com/saves`, while the public Bing API surface on Microsoft Learn is search-oriented, not a Saves CRUD API. The practical surface today is the private web app behind `https://www.bing.com/saves` and `https://edgeservices.bing.com/saves/edge/flyout?ptn=prismexplr&cspnonceovr=required`. That is usable evidence for a compatibility layer, but not a stable contract.

## Observed Saves surface area

Unauthenticated fetches of the Saves page and Edge flyout page server-render configuration such as `CollectionsPortalPath: "/saves/collection"`, `BroadcastChannelUrl: "https://edgeservices.bing.com/saves/comm"`, an MSA sign-in URL under `/fd/auth/signin?action=interactive&provider=windows_live_id`, and initial collection data via `ServerSideRenderingDataManager`. The live JavaScript bundles expose the real private RPC layer:

- `FavRequest` posts JSON to `/mysaves/collections/<operation>` with `withCredentials = true`, `Content-type: application/json`, `PIG=<IG>`, `sid=<SID>` query params when present, and a `SID` header read from `_G.SID` or the `_SS` cookie. Extra headers can be injected from `_G.favConfig.requestHeaders`.
- Exposed operations include `get`, `create`, `rename`, `delete`, `reorder`, `items/add`, `items/update`, `items/delete`, `items/move`, `items/copy`, `items/reorder`, `items/status`, `share`, `unshare`, `suggest`, `updatecustomdata`, and `migrate/status`.
- A narrower Edge path, `MySavesEdgeApiService`, posts to `/mysaves/edge/collections` and `/mysaves/edge/collections/items`; it is used for item tag paths like `/prism/edge/` and `/prism/imagecreator/`, again with `withCredentials` plus optional private request headers.

So the auth model appears to be Bing/MSA web-session cookies plus Bing page state (`IG`, `CID`, `SID`, optional flight/request headers), not a bearer token or PRT we can request from an extension. I did not find an OAuth audience/scope for Saves.

## Auth from an MV3 extension

The clean standards path is `chrome.identity.launchWebAuthFlow` with Microsoft identity platform auth-code + PKCE, implemented through MSAL.js or a minimal OAuth client. That can sign the user into our extension and any backend we own, but without a published Bing Saves scope it probably cannot authorize private `/mysaves/...` calls.

Cookie reuse is more likely to work technically: request `host_permissions` for `https://*.bing.com/*`, optionally the `cookies` permission, and perform `fetch(..., { credentials: "include" })` or inject a script into `bing.com/saves` so requests execute in the Bing page context. This matches the private app's own `withCredentials` model and avoids inventing OAuth scopes. The tradeoff is severe: broad Bing cookie access is a store-review and privacy risk, endpoint payloads can change without notice, anti-CSRF/request headers may be flighted, and third-party cookie changes can break iframe or extension-origin requests. We should not copy raw cookies into our own storage.

## CRUD coverage

Read-only first is realistic if we can run in Bing page context or reproduce the private request headers: list collections and list items are covered by `/mysaves/collections/get` and the server-rendered `TrueCollections` payload. Read-write appears technically covered by the private verbs: create collection (`create`), rename (`rename`), delete (`delete`), reorder collections (`reorder`), add item (`items/add` or `/mysaves/edge/collections/items`), update item/note/title (`items/update`, `updatecustomdata`), remove item (`items/delete`), move/copy (`items/move`, `items/copy`), and reorder items (`items/reorder`). I would gate all writes behind a signed-in test-HAR validation pass and a feature flag, because one payload drift can corrupt user data.

## Fallback UX

A side-panel v1 that hosts Bing Saves is acceptable as a fallback, but it should be framed as "open Bing Saves in the extension" rather than native CRUD. Chrome's side panel entry itself is an extension page, so we would embed or link out to Bing rather than set the side-panel path directly to a remote URL. Current unauthenticated headers I observed do not include `X-Frame-Options` or CSP `frame-ancestors`; the flyout CSP includes `frame-src 'self'`, which controls children loaded by the Bing page, not who may frame it. Signed-in headers can differ. Main breakage risks are frame-blocking headers, sign-in loops from third-party cookie blocking or partitioning, extension CSP/host permission mistakes, and Bing UI not sizing well inside our panel. A top-level tab/window fallback to `https://www.bing.com/saves` is more reliable than an iframe.

## Open questions

- Capture a signed-in HAR from Edge's current Collections iframe and from `bing.com/saves`, with cookies redacted, to confirm exact request bodies, status codes, anti-CSRF headers, and response schema.
- Test three auth modes in Edge Stable/Canary: extension-origin fetch with `credentials: include`, injected page-context fetch, and iframe side panel, with third-party cookies both enabled and blocked.
- Check whether Microsoft has any partner or internal Saves API permission path; if not, decide whether private endpoint use is acceptable for this product.
- Ask Copilot/Claude to map the private Bing item schema against the local SQLite schema so a future sync/import layer does not lose note/title/order metadata.

## Sources

- Edge Collections support/retirement note: https://support.microsoft.com/en-us/microsoft-edge/organize-your-ideas-with-collections-in-microsoft-edge-60fd7bba-6cfd-00b9-3787-b197231b507e
- Bing public API docs are Search API docs, not Saves CRUD: https://learn.microsoft.com/en-us/bing/search-apis/bing-web-search/overview
- Chrome extension identity API: https://developer.chrome.com/docs/extensions/reference/api/identity
- Chrome extension cookies API: https://developer.chrome.com/docs/extensions/reference/api/cookies
- Chrome side panel API: https://developer.chrome.com/docs/extensions/reference/api/sidePanel
- Microsoft identity platform auth-code + PKCE: https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow
- MSAL.js browser guidance: https://learn.microsoft.com/en-us/entra/msal/javascript/browser/
- Frame blocking references: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options and https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors
- Chrome CHIPS / partitioned cookies: https://developer.chrome.com/docs/privacy-sandbox/chips/
- Live Bing bundles fetched 2026-05-17: `https://www.bing.com/rp/dyi3ESANfIUrZ7fCh4-WXcOiE5w.js`, `https://www.bing.com/rp/tfBSuc4M23PsH6cy8Pf7h6TK0bc.js`, `https://www.bing.com/rp/fvXKvcB351voxWrmnDv3iBjq0H8.js`
