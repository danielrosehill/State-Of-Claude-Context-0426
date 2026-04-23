---
logged: 2026-04-23
type: official-doc
url: https://code.claude.com/docs/en/skills
fetched: 2026-04-23
---

# Skills — official doc

Key facts relevant to context load:

- Skills load **progressively**. Only name + description are in context at session start so Claude knows what's available. The full `SKILL.md` body is injected only when the skill is invoked.
- **Description budget is dynamic**: 1% of the context window, with a fallback of 8,000 characters. Each skill entry's combined `description` + `when_to_use` is capped at **1,536 characters**. Exceed the total budget and descriptions get truncated — possibly stripping the keywords Claude uses to match requests.
- Override the budget via `SLASH_COMMAND_TOOL_CHAR_BUDGET` env var.
- `disable-model-invocation: true` → description is **removed from context entirely**. Skill still invocable by user via `/name`. Best for manual-trigger workflows (deploy, commit).
- `user-invocable: false` → hidden from `/` menu, Claude can still invoke it. Description still loaded.
- **Invoked skill content persists for the rest of the session.** Skill body enters as a single message and stays. Claude Code does not re-read `SKILL.md` on subsequent turns.
- **Compaction behavior**: after auto-compact, the most recent invocation of each skill is re-attached after the summary, keeping the **first 5,000 tokens** of each, with a combined budget of **25,000 tokens** across all re-attached skills. Oldest invocations dropped if budget exceeded.
- `context: fork` runs the skill in a forked subagent — the skill's body drives an isolated context rather than the main thread.
- Hooks (`additionalContext`) can achieve deterministic behavior without loading skill content.

Custom commands (`.claude/commands/`) have been merged into skills — same registry, same cost model.
