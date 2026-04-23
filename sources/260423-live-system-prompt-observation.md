---
logged: 2026-04-23
type: direct-observation
---

# Live system prompt observation — this Claude Code session

Primary evidence for the plugin context-load answer is direct inspection of this session's own system prompt. Key observable facts:

- A `<system-reminder>` block declares MCP tools as deferred: "Their schemas are NOT loaded — calling them directly will fail with InputValidationError. Use ToolSearch with query 'select:<name>[,<name>...]' to load tool schemas before calling them." Followed by a flat list of hundreds of MCP tool names, one per line, no descriptions.
- Plugin-bundled MCPs appear in that same deferred list under names like `mcp__plugin_cloudflare_*`, `mcp__plugin_playwright_*`, `mcp__plugin_claude-user-memory_*` — confirming plugin MCPs use the same lazy path as user-scope MCPs.
- A separate `<system-reminder>` enumerates available skills, each as `- <namespace>:<name>: <description truncated to ~80-100 chars…>`. Descriptions are visibly truncated with `…`. SKILL.md bodies are not present.
- The `Agent` tool's own description contains full subagent descriptions inline, including multi-example `<example>…</example>` blocks for agents like `plugin-dev:agent-creator`, `plugin-dev:plugin-validator`, `plugin-dev:skill-reviewer`.
- CLAUDE.md files from `/home/daniel/.claude/CLAUDE.md`, `/home/daniel/repos/CLAUDE.md`, `/home/daniel/repos/github/my-repos/CLAUDE.md`, and the workspace CLAUDE.md are all inlined in full under `# claudeMd`.
- No hook definitions, monitor configs, LSP configs, or `bin/` listings appear anywhere in the system prompt.

This is the strongest possible ground truth for "what does the harness eagerly load" — it's the actual prompt the model received.
