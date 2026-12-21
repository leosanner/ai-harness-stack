# ai-harness-stack

Source of truth for my AI agent configuration: skills, rules, agents, workflows, and integrations.

## Layout

| Folder     | Purpose |
|------------|---------|
| `agents/`  | Agent definitions and behavior (subagents, personas, roles). |
| `rules/`   | Rules and conventions agents must follow (style, git, security, testing). |
| `skills/`  | Individual, reusable skills (one folder per skill). |
| `mcps/`    | MCP server configs and integrations. Templates only, no secrets. |
| `toolbox/` | Complete tools, end to end, not loose pieces. Each combines the skills, agents, rules and workflow it needs (e.g. `dev-workflow/`, a code review tool). |
| `tui/`     | Terminal UI to navigate and manage the stack (likely Go, not started). |
| `docs/`    | Documentation and design notes. |

See `user-guide.md` for day-to-day usage.

## Conventions

- Secrets never go in the repo. Use `.env.example` for templates.
- `skills/` holds pieces; `toolbox/` holds complete tools built from them.
