# User Guide

How to use and extend ai-harness-stack day to day.

## What this repo is

The single source of truth for my AI agent setup. Everything lives here and is edited here; tools consume it from this repo.

## Where things go

| I want to add...                         | Put it in |
|------------------------------------------|-----------|
| A single reusable capability             | `skills/<name>/` |
| A rule agents must follow                | `rules/` |
| An agent or persona definition           | `agents/` |
| An MCP server config or integration      | `mcps/` (templates only, no secrets) |
| A complete end-to-end tool               | `toolbox/<tool-name>/` |
| Notes, design decisions                  | `docs/` |
| The terminal UI                          | `tui/` |

### Skills vs toolbox

- A **skill** is a piece: one focused capability.
- A **toolbox** entry is the whole spectrum: it bundles the skills, agents, rules and workflow needed for a complete job, such as `dev-workflow` or a code review tool.

Rule of thumb: if it only makes sense together with other parts, it belongs in `toolbox/`.

## Adding something

1. Create it in the right folder (remove the `.gitkeep` if the folder was empty).
2. Document how to use it in its own folder.
3. Commit with a clear message.

## Secrets

Never commit secrets. Keep real values in `.env` or `*.local.*` files (both git-ignored) and commit a `.env.example` showing the variable names.

## Status

- `tui/` is not started (likely Go).
- `toolbox/dev-workflow/` is a placeholder.
