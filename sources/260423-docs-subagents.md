---
logged: 2026-04-23
type: official-doc
url: https://code.claude.com/docs/en/subagents
fetched: 2026-04-23
---

# Subagents — official doc

Key facts relevant to context load:

- Each subagent runs in its **own context window** with its own system prompt, tool access, and permissions. That isolation is the whole point: offload noisy work so the main thread never sees it.
- Claude uses each subagent's **description** to decide when to delegate. Descriptions are loaded into the main thread's `Agent` tool definition so the main-thread model can reason about when to route work.
- Subagent markdown files can preload **skills** (`skills:` field). Those skill bodies get injected into the subagent's startup context, not the main thread's.
- Subagents can maintain their own **auto memory** — another way to keep long-running notes out of the main-thread MEMORY.md.
- Crucially (observed in this session's actual system prompt, cross-referenced with doc structure): the `Agent` tool description inlines each subagent's description and any `<example>` blocks verbatim. That is the eager per-plugin cost.
