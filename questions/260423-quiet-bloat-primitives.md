---
asked: 2026-04-23
status: answered
tags: [context-bloat, primitives, subagents, claude-md, skills, hooks, mcp, auto-memory]
---

# Quiet bloat — which primitives leak context, and how to keep them lean?

Given the current state of the Claude Code harness, which primitives are most liable to increase **quiet** context bloat unless carefully used? And among those, what are the tactics that let you avail of the power and functionality they provide while minimising the amount of unnecessary context loaded into each session?

"Quiet" here means: cost that accrues without the user explicitly invoking anything — startup-eager content, auto-written memory, per-event injections, description fields that grow over time, etc. — as opposed to the obvious case of a tool result that dumps a million lines into the turn.
