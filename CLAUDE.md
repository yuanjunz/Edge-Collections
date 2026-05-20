# CLAUDE.md

Project context for Claude Code working in the Edge-Collections repo.

## Project

**Goal:** Build an Edge browser extension that replaces Microsoft Edge's built-in Collections
feature.

Current stage is investigation / design — shipping code will land as the plan firms up.

## Layout

- `docs/investigation/` — parallel investigation notes from different agents
  (`investigation-claude.md`, `investigation-codex.md`, `investigation-copilot.md`).
- `README.md` — repo overview.
- `AGENTS.md` — guidance shared with other coding agents.

## Conventions

- Write investigations as `docs/investigation/investigation-<source>.md` with a header
  containing **Author**, **Date**, and the tracking issue (e.g. `BRO-6`).
- Keep `README.md`'s layout block in sync when adding top-level files or directories.
- Do not edit another agent's investigation document in place; write your own and cross-link.
- Markdown, ~100-col wrap.

## Workflow

- Branch from `main`; open a PR. Reference the Multica issue key (e.g. `BRO-6`) in commits
  and PR titles when applicable.
- Don't commit secrets, real user profile data, or extracted Collections databases.
