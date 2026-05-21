# Edge Collections — Research Package

Research deliverables for the **Edge Collections** browser-extension project
(replacement for Microsoft Edge's built-in Collections feature).

**Status:** M1 + M1.5 closed and gater-ACCEPTED. M1.6 (decision lock, rev 3)
applied 2026-05-21. Tracking: BRO-6.

## Reading order

1. [`report.md`](./report.md) — executive consolidation; start here.
2. [`requirements.md`](./requirements.md) — user segments, functional + non-functional requirements.
3. [`tech-challenges.md`](./tech-challenges.md) — MV3, storage, native messaging, Prism, distribution, risks.
4. [`ux-design.md`](./ux-design.md) — surfaces, parity matrix, wireframes, a11y.

Each `.md` has a rendered `.html` mirror generated from the same source.

## Process artifacts

- [`process.md`](./process.md) — live tracker (milestones, status log).
- [`reviews/`](./reviews/) — review rounds (reviewer + tech reviewer, rounds 1–2).

## Locked decisions (2026-05-21)

The 7 open questions from M1 were decided by the meta-lead:

| # | Question | Decision |
|---|---|---|
| Q1 | Browser scope | Edge only |
| Q2 | NM host (Tier 1) | Accepted; must read Classic SQLite from local profile path |
| Q3 | Prism support | P0 — both Classic and Prism on day 1 |
| Q4 | Host permissions | `activeTab` only (no `<all_urls>`) |
| Q5 | Distribution | Private sideload (developer mode) only for v1 |
| Q6 | Product name | "Edge Collections" |
| Q7 | Post-MS-shutdown upgrade | Manual one-time import wizard, no sync |

Full text in [`report.md §6`](./report.md).

## Conventions

- Markdown source is authoritative; HTML regenerated via `/tmp/md2html.py`.
- ~100-col wrap.
- No secrets, no real user data, no extracted Collections databases.
- Do not edit `../investigation/*` files in place — cross-link instead.
