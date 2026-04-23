---
asked: 2026-04-23
status: answered
tags: [plugins, context-load, lazy-loading, skills, agents, mcp, slash-commands]
---

# Plugin context load — what's eager vs lazy?

When a user installs a plugin, how much additional context is exposed to the model? User-level MCPs are now lazy-loading. What about user-level slash commands, skills, agents, hooks, and the other plugin-contributed primitives? The goal is to understand where context load currently concentrates in the Claude Code harness as of April 2026.
