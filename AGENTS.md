# AGENTS.md

Guidance for coding agents (Codex, generic LLM agents) working in this repository.

## What this repo is

Edge-Collections is an exploration repo for designing a replacement for the Microsoft Edge
Collections feature. It currently holds investigation notes; production code may follow.

## Where things live

- `docs/investigation/` — independent investigation notes. Add new ones as
  `investigation-<source>.md`; do not edit another agent's investigation in place — write your
  own and link it from `README.md`.
- `README.md` — repo overview and layout. Keep the layout block in sync when adding top-level
  files or directories.

## House rules

- Prefer Markdown for documentation; keep lines reasonably wrapped (~100 cols).
- One investigation per file. Start each with a header containing **Author**, **Date**, and
  the tracking issue (e.g. `BRO-#`).
- Don't rewrite history on `main`. Open a PR from a topic branch.
- Don't commit secrets, browser profile data, or anything pulled out of a real user's
  Collections store.

## Tracking

Work is tracked in Multica under the `edge-collections` project. Reference the issue key
(e.g. `BRO-6`) in commit messages and PR titles when applicable.
