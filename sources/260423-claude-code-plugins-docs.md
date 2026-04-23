---
logged: 2026-04-23
type: official-docs
url: https://code.claude.com/docs/en/plugins
---

# Claude Code plugin docs — structure of a plugin

Fetched 2026-04-23. Confirms plugin directory layout:

| Directory | Purpose |
|---|---|
| `.claude-plugin/plugin.json` | Manifest (name, description, version, author) |
| `skills/<name>/SKILL.md` | Skills (model-invoked or user-invoked via `/namespace:name`) |
| `commands/` | Legacy-flat skill files; `skills/` is preferred for new plugins |
| `agents/` | Subagent definitions |
| `hooks/hooks.json` | Event handlers (PostToolUse, etc.) |
| `.mcp.json` | MCP server configs |
| `.lsp.json` | LSP server configs |
| `monitors/monitors.json` | Background stdout-streaming monitors |
| `bin/` | Executables added to Bash `PATH` while plugin is enabled |
| `settings.json` | Defaults; supports `agent` (swap main-thread agent) and `subagentStatusLine` |

The docs describe *what* plugins can contain but not *how* each primitive is loaded into context. The eager/lazy behaviour has to be inferred from direct system-prompt observation (the other source logged for this answer).

Notable: the `settings.json` `agent` key lets a plugin replace the main-thread system prompt with one of its own subagents' prompts. This is the one plugin mechanism that can unboundedly change the base context.
