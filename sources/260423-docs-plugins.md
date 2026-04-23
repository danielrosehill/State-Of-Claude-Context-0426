---
logged: 2026-04-23
type: official-doc
url: https://code.claude.com/docs/en/plugins
fetched: 2026-04-23
---

# Plugins — official doc

A plugin is a directory with `.claude-plugin/plugin.json` plus any of:

| Directory / file | Primitive shipped |
|---|---|
| `skills/<name>/SKILL.md` | Namespaced skill (`/plugin:name`) |
| `commands/*.md` | Legacy custom commands (map to skill registry) |
| `agents/` | Subagent definitions |
| `hooks/hooks.json` | Harness-level hooks |
| `.mcp.json` | MCP server configs |
| `.lsp.json` | LSP servers |
| `monitors/monitors.json` | Background monitors (stdout lines become notifications) |
| `bin/` | Executables added to Bash `PATH` |
| `settings.json` | Default settings — notably `"agent": "<name>"` can swap main-thread system prompt |

Context-load implications (inferred from structure + cross-referenced with other docs):

- Plugin **skills** use the same progressive disclosure as user/project skills: description in context, body on invoke.
- Plugin **subagents** get their descriptions inlined in `Agent` tool description like any other subagent — eager.
- Plugin **MCP servers** go through the same deferred/`ToolSearch` path as user-scope MCPs.
- Plugin **hooks**, **LSP**, **monitors**, **bin/** — harness-level, zero startup tokens.
- `settings.json` with `"agent": "security-reviewer"` (or similar) activates the plugin's subagent as the main-thread agent, replacing the base system prompt.

Skill names are namespaced as `/plugin-name:skill-name` — no conflict risk with user skills.
