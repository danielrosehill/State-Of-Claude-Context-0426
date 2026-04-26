---
date: 2026-04-26
type: note
related:
  - notes/260426-plugin-bloat-mitigation-case-study.md
sources:
  - https://github.com/anthropics/claude-code/issues/16616
  - https://github.com/anthropics/claude-code/issues/44536
  - https://github.com/anthropics/claude-code/issues/19445
---

# User-level skills eager-load: bug #16616

A specific, named bug that explains a lot of the context bloat I had been attributing to plugins generally.

## The bug

[anthropics/claude-code#16616](https://github.com/anthropics/claude-code/issues/16616): skills installed at user level (`~/.claude/skills/`) are **fully eager-loaded** at session start. The entire skill body is injected into the system prompt, not just the frontmatter.

Reported measurements from the issue (Claude Code 2.0.76):

- `multi-agent-patterns`: 5.9k tokens (should be ~50)
- `subagent-driven-development`: 2.7k tokens (should be ~50)
- `consulate`: 1.7k tokens (should be ~50)

That's ~10k tokens for three skills that should have cost ~150 between them. Multiply by a real user-level library and it adds up to thousands of tokens of permanent context tax per session.

## What plugins do — and what they still don't do

Plugin skills behave better than user-level skills, but the framing "plugin skills lazy-load" is too generous and worth correcting.

What's deferred: the **body** of a plugin skill. Loaded only when the orchestrator decides the skill is relevant or it's invoked explicitly.

What's still eager: the **description (frontmatter)** of every skill in every enabled plugin. These are injected into the system prompt at session start, every session, regardless of whether the skill is relevant to the task at hand.

What does not exist: a **discovery mechanism**. MCP solved its bloat problem with `ToolSearch` — tool names live in a lightweight index and the orchestrator calls a search tool to fetch definitions on demand. Plugin skills have no equivalent. There's no "search skills" tool the orchestrator can call. It picks skills based on descriptions it already has in context — so all descriptions must be frontloaded, by design.

That's the load-bearing point. Even with every skill correctly bundled into a plugin, the cost of having that plugin enabled at user level scales linearly with the count of skills it ships, multiplied by the count of plugins you have enabled. With 50 plugins averaging 5 skills each at ~80 tokens of frontmatter, that's ~20,000 tokens of skill descriptions in every session — none of which can be deferred today.

So the picture is three problems stacked:

1. **User-level skills load their full bodies** (#16616) — the bug.
2. **All plugin skill descriptions load eagerly, every session, with no discovery mechanism** — the structural gap. Plugins half-fixed the body problem; they didn't fix the description-discovery problem.
3. **MCP solved both via `ToolSearch`.** Plugins haven't.

## Concrete takeaways for context mitigation

Tying this back to my own setup:

1. **Bundling skills into plugins was the right call.** When I first realised how useful skills were, the instinct was to pack related ones into plugins (private and public) rather than dumping them into `~/.claude/skills/`. At the time the rationale was vaguely "for organisation and lazy loading"; it turns out lazy loading was the load-bearing reason. Anything left in `~/.claude/skills/` is paying full freight every session.

2. **You can't make a repo-bound plugin.** Plugins live in marketplaces (or local plugin paths registered globally) and are toggled per project via `enabledPlugins`. There's no "this plugin only exists inside this repo" primitive. So bundling-into-plugins is a *global* move with per-project enable/disable; it isn't a way to scope a skill to one repo.

3. **Recommendation for anyone with a heavy `~/.claude/skills/` directory:** inventory it, pack each non-trivial skill (or related cluster) into a local plugin with a `.claude-plugin/plugin.json` manifest. The skill *body* stops sitting in the system prompt. This is the single biggest mitigation available today without waiting on Anthropic — but it only fixes problem 1 above, not problem 2.

4. **The remaining tension is the real one.** Once skills are bundled into plugins, per-skill cost drops from full-body to frontmatter-only — but every enabled plugin's frontmatter still loads in every session, with no discovery mechanism to defer it. Bundling more skills into more plugins makes the body problem better and the description problem proportionally worse: more plugins enabled globally = more eager descriptions. That's the ceiling that frontmatter-as-default can't break through. The only lever the user actually has is to *not enable plugins globally* and instead enable them per project — which is what the vault systematises.

5. **Trust the trajectory.** [#44536](https://github.com/anthropics/claude-code/issues/44536) and [#19445](https://github.com/anthropics/claude-code/issues/19445) are open and ask for the `ToolSearch` pattern to be extended to all context components (skills, agents, commands). Anthropic shipped this for MCP; there's no structural reason they can't ship it for plugins. Worth assuming they will, eventually.

## Mental model going forward

Skills come in two shapes:

- **Standalone** — drop into `~/.claude/skills/`. Cheap if Anthropic ever fixes #16616; expensive today. Justified only for skills used in nearly every session.
- **Inside a plugin** — bundled with `.claude-plugin/plugin.json`. Lazy-loaded today, per-project enableable, more boilerplate but cheaper in context.

Default to "inside a plugin" for anything non-trivial. Reserve standalone for the small handful of cross-cutting things (and revisit once #16616 closes).

## Where the vault idea fits

Captured separately in [`Claude-Vault-Idea`](https://github.com/danielrosehill/Claude-Vault-Idea). The pitch in one line: if bundling-into-plugins is the right move, then heavy users will accumulate many plugins, and the eager metadata tax of having them all enabled globally becomes the next problem. A vault meta-plugin would keep those plugins installed-but-dormant by default and activate them per project through a single skill — a systematised version of the workarounds above, with a templating surface on top.

Whether to build it depends on whether Anthropic ships native lazy plugin metadata (extending #44536 / #19445) faster than the residual tax becomes painful.
