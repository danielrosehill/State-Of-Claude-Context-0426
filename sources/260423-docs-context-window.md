---
logged: 2026-04-23
type: official-doc
url: https://code.claude.com/docs/en/context-window
fetched: 2026-04-23
---

# Context window anatomy — official doc

Key startup-load items (from the documented visualization):

- **System prompt** (~4,200 tokens): core instructions, tool-use formatting. Not visible to the user.
- **Auto memory (MEMORY.md)**: first 200 lines / 25KB.
- **Environment info**: cwd, platform, shell, git state.
- **MCP tools (deferred by default)**: tool names only, schemas loaded on demand via `ToolSearch`. Controlled by `ENABLE_TOOL_SEARCH`:
  - default (deferred) — names only, pull schemas on demand
  - `ENABLE_TOOL_SEARCH=auto` — load schemas upfront if they fit within 10% of context window
  - `ENABLE_TOOL_SEARCH=false` — load all schemas eagerly
- **CLAUDE.md chain**: every CLAUDE.md / CLAUDE.local.md from cwd upward, in full.
- **Skill descriptions**: name + truncated description (budget = 1% of context or 8KB fallback; per-entry cap 1,536 chars).
- **Subagent descriptions**: inlined in `Agent` tool description, with all `<example>` blocks.
- **Tool definitions**: Read, Edit, Write, Bash, etc. — the base Claude Code tool surface.
- **System reminders**: auto mode, MCP server instructions, memory-system instructions.

Compaction rules:

- Project-root CLAUDE.md re-injects after `/compact`.
- Auto-memory `MEMORY.md` re-attaches.
- Most-recent invocation of each skill re-attaches (first 5,000 tokens; 25,000-token combined budget across all re-attached skills).
- Nested CLAUDE.md files do not re-attach — lazy-loaded on next file touch.
- Conversation-only instructions are lost unless written to CLAUDE.md.
