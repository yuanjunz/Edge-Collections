# Research Process Tracker

**Owner:** lead (edge-collections team)
**Tracking issue:** BRO-6 (continuation)
**Started:** 2026-05-21

## Goal

Deliver a research package on building an Edge browser extension that replaces
Microsoft Edge's built-in Collections feature. Outputs live under
`docs/research/` in both Markdown and HTML.

Scope is **research only** — no shipping code in this milestone.

## Milestones

### M1 — Research package (current)

| ID | Deliverable | Owner | Status |
|----|-------------|-------|--------|
| R1 | `requirements.md` / `.html` — user & functional requirements | researcher (req) | **done** |
| R2 | `tech-challenges.md` / `.html` — technical challenges + risks + mitigations | researcher (tech) | **done** |
| R3 | `ux-design.md` / `.html` — UX surfaces, parity matrix, wireframes, a11y | researcher (ux) | **done** |
| R4 | `report.md` / `.html` — consolidated executive summary | lead | **done** |
| D1 | Deliver M1 to user with summary + links | lead | **done** |

### M1.5 — Review cycle (current)

| ID | Deliverable | Owner | Status |
|----|-------------|-------|--------|
| RV1 | `review-reviewer.md` — doc-hygiene + requirements/UX/report review | reviewer | **done** |
| RV2 | `review-tech.md` — technical review of tech-challenges + tech claims | implementer (as tech reviewer) | **done** |
| RV3 | Consolidate findings; address CRITICAL/MAJOR or defer with rationale | lead | **done** |
| RV4 | Final acceptance gate | gater | **done — ACCEPTED** |

### M1.6 — Decision lock & doc reorg (current)

| ID | Deliverable | Owner | Status |
|----|-------------|-------|--------|
| DL1 | Bake user decisions Q1–Q7 into requirements/tech/ux/report | implementer | **done** |
| DL2 | Reorg: reviews/ subdir, README.md, all HTML regen | lead | **done** |
| DL3 | Round-3 sanity sweep (decisions-only) | reviewer + implementer | **done — PASS** |
| DL4 | Final gater acceptance for decision-lock | gater | **done — ACCEPTED** |

### M2 — TBD

Decided after M1 close based on user direction (design spec? prototype spike?
UX mockups?).

## Inputs

Prior brainstorming under `docs/investigation/`:

- `investigation-claude.md` — problem framing, MV3 + NM host approach
- `investigation-codex.md` — Prism / Bing Saves private RPC surface
- `investigation-copilot.md` — Classic SQLite schema + NM host design

## Team

- **lead** (orchestrator) — task dispatch, escalations, delivery
- **researcher** — writes all four research docs
- **reviewer** — per-doc review, final go/no-go on R4
- **gater** — verifies each deliverable exists and matches brief

No implementer/tester this milestone (docs-only).

## Conventions

- Docs are Markdown with ~100-col wrap, then mirrored to HTML
  (pandoc or equivalent). HTML files are generated artifacts, regenerated
  from the MD source.
- One topic per file. Cross-link instead of duplicating.
- Cite Microsoft Learn / public sources for any external claims.
- No secrets, no real user profile data, no extracted Collections DBs.

## Status log

| Date | Event |
|------|-------|
| 2026-05-21 | Milestone M1 opened; tasks R1–R4, G*, D1 created. |
| 2026-05-21 | requirements.md + .html delivered by researcher-req. |
| 2026-05-21 | ux-design.md + .html delivered by researcher (ux). |
| 2026-05-21 | tech-challenges.md + .html delivered by researcher (tech). |
| 2026-05-21 | report.md + .html consolidated by lead; M1 closed. |
| 2026-05-21 | M1.5 review-reviewer.md (2 CRITICAL, 4 MAJOR) + review-tech.md (3 CRITICAL, 6 MAJOR) landed. |
| 2026-05-21 | Lead applied fixes: dual-store model (req §4.0); SW lifetime / NM-only / MSAL corrections (tech §1.1, §3.1, §5); parity-matrix scope clarification (ux §2); WCAG focus indicator (ux §8.3, req NFR-15); NFR-16a uninstall data retention; report §0 addendum + §5/§6 reconciliation; HTML mirrors re-rendered with full md→html converter; process.html added. |
| 2026-05-21 | Round-2 re-reviews: reviewer = APPROVED (1 cosmetic nit on converter HTML wrap); implementer = ACCEPT with 1 fix + 2 minors. Lead applied all three: deleted leftover CHIPS fragment at tech §3.2; added `navigator.storage.persist()` caveat to §2 storage table row 1; clarified Tier-3 manual-import wording to mention `sqlite3 .dump`. HTML re-rendered. |
| 2026-05-21 | Gater ACCEPTED. M1 + M1.5 closed. Ready for M2 scoping. |
| 2026-05-21 | M1.6 opened: user locked Q1–Q7 decisions. Implementer baked decisions into requirements/tech/ux/report (rev 3). Lead reorganized — review artifacts moved to `reviews/`, top-level `README.md` added, all HTML mirrors regenerated. |
| 2026-05-21 | M1.6 round-3 sanity sweep: PASS on all 5 files. No contradictions with locked decisions. Ready for gater. |
| 2026-05-21 | M1.6 gater ACCEPTED. Decision-lock + reorg complete. docs/research/ commit-ready. |
