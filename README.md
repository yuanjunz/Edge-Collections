# Edge-Collections

A working repository for investigating a replacement for Microsoft Edge's Collections feature.

## Repository layout

```
docs/
  investigation/        Independent investigation notes from different agents
    investigation-claude.md    Replacement browser extension exploration (Claude)
    investigation-codex.md     Prism / Bing Saves investigation (Codex)
    investigation-copilot.md   Edge Classic Collections schema & native messaging host (Copilot)
AGENTS.md               Guidance for OpenAI Codex / generic coding agents
CLAUDE.md               Guidance for Claude Code
```

## Investigation docs

See [`docs/investigation/`](docs/investigation/) for the current parallel investigations into how
Edge Collections is implemented today and what a replacement could look like.

## Contributing

When adding a new investigation, drop a new `investigation-<source>.md` file into
`docs/investigation/` and link it from the layout above.
