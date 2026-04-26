---
fetched: 2026-04-26
url: https://code.claude.com/docs/en/skills
type: official-doc
title: Extend Claude with skills (skill description loading & budget)
---

# What this source establishes

Authoritative statements from the current Claude Code skills documentation about how skill descriptions enter context, when they get trimmed, and which frontmatter levers remove them entirely.

## Direct quotes

> Front-load the key use case: the combined `description` and `when_to_use` text is truncated at 1,536 characters in the skill listing to reduce context usage.

> Skill descriptions are loaded into context so Claude knows what's available. All skill names are always included, but if you have many skills, descriptions are shortened to fit the character budget, which can strip the keywords Claude needs to match your request. The budget scales dynamically at 1% of the context window, with a fallback of 8,000 characters.

> To raise the limit, set the `SLASH_COMMAND_TOOL_CHAR_BUDGET` environment variable.

From the invocation/loading table for skill frontmatter:

| Frontmatter | When loaded into context |
| --- | --- |
| (default) | Description always in context, full skill loads when invoked |
| `disable-model-invocation: true` | **Description not in context**, full skill loads when you invoke |
| `user-invocable: false` | Description always in context, full skill loads when invoked |

> In a regular session, skill descriptions are loaded into context so Claude knows what's available, but full skill content only loads when invoked.

## Implications for the workspace

1. **Per-entry cap is 1,536 chars**, not the ~80–100 chars previously assumed. Long, multi-paragraph descriptions are loaded substantially in full unless the listing-wide budget forces shortening.
2. **The listing-wide budget is dynamic**: ~1% of context window (≈2,000 chars on a 200k window) with an 8,000-char floor. Configurable via `SLASH_COMMAND_TOOL_CHAR_BUDGET`.
3. **`disable-model-invocation: true` is the only frontmatter switch that removes a skill's description from the listing entirely.** Use-only skills (e.g. `/commit`, `/deploy`) marked this way cost zero orchestration tokens.
4. **`user-invocable: false`** does *not* save context — it only hides from the slash menu. Description still loads.
5. **All skill names are always included.** Mass-deleting skills is the only way to trim names; description discipline only addresses the description portion.
