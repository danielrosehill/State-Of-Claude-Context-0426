---
question: 260423-plugin-context-load.md
answered: 2026-04-23
revised: 2026-04-26
sources: [sources/260423-live-system-prompt-observation.md, sources/260423-claude-code-plugins-docs.md, sources/260426-docs-skills-context-budget.md]
confidence: high
---

# Plugin context load — what's eager vs lazy

## TL;DR

As of April 2026, plugin context load is **heavily asymmetric** across primitive types. MCP tools are now the cheapest thing a plugin ships; **skills and agents are the expensive ones**. A rough ranking of per-item cost in the startup system prompt:

| Primitive | Loading | Per-item cost at startup |
|---|---|---|
| **MCP tools** | Lazy — name only | ~1 line (just the fully-qualified name) |
| **Hooks** | Not in prompt | 0 tokens (executed by the harness, never shown to the model) |
| **Background monitors / LSP** | Not in prompt | 0 tokens (harness-level) |
| **Bin executables** | Not in prompt | 0 tokens (just added to `PATH`) |
| **Slash commands / Skills** | Eager metadata | ~1 line each: `name — truncated description` |
| **Subagents** | Eager metadata | 3-20+ lines each: name, full description, *all* `<example>` blocks |
| **CLAUDE.md (plugin `settings.json` → agent system prompt)** | Eager | Full body inlined |

So the short answer to the question: **installing a plugin adds roughly (N_skills × ~100 chars) + (N_agents × several hundred chars) + (N_mcp_tools × ~40 chars) to your startup system prompt, plus any agent/system-prompt override the plugin ships.** Hooks, monitors, LSP configs, and bin scripts are free.

## What I can actually observe

This workspace itself is good evidence. The system prompt for this session — with Daniel's large plugin install — shows each primitive class directly:

### 1. MCP tools — lazy, near-zero startup cost

The session lists hundreds of MCP tools by **name only**, under a `<system-reminder>` that says explicitly:

> The following deferred tools are now available via ToolSearch. Their schemas are NOT loaded — calling them directly will fail with InputValidationError.

Each entry is one line like `mcp__jungle-personal__hunter__Email-Finder`. No description, no JSON Schema, no parameter list. To call one, the model runs `ToolSearch` with `select:<name>` and the schema is injected on demand.

**This applies equally to plugin-bundled MCPs** — the deferred list in this session includes `mcp__plugin_cloudflare_cloudflare-docs__*`, `mcp__plugin_playwright_playwright__*`, `mcp__plugin_claude-user-memory_mem0-personal__*`, etc. Plugin MCPs and user-scoped MCPs are treated identically by the lazy-loading machinery.

Cost per tool ≈ 40-80 characters. Several hundred tools still fits in a few KB. This is the dominant "plugins are cheap now" story, and it's real.

### 2. Skills / slash commands — eager metadata, full body lazy

Skills **are** slash commands in the current harness — there is no separate "user-level slash commands" channel anymore (the old `.claude/commands/` path still works but maps to the same registry). The system prompt enumerates every enabled skill with its name and its `description` (combined with `when_to_use` if set). The **SKILL.md body is NOT loaded** until the user (or model) invokes the skill via the `Skill` tool.

How much of the description survives depends on two limits documented in `code.claude.com/docs/en/skills`:

- **Per-entry cap: 1,536 characters** — the combined `description` + `when_to_use` is hard-truncated at this length per skill, regardless of overall budget.
- **Listing-wide budget: dynamic, ~1% of the context window with an 8,000-char fallback** — configurable via the `SLASH_COMMAND_TOOL_CHAR_BUDGET` env var. *All skill names are always included*; only descriptions get shortened to fit. When you have many skills and breach the budget, descriptions are trimmed across the listing — which can strip the keywords the orchestrator needs to route to a skill.

So per skill, startup cost can be anywhere from a single line to ~1,500 chars (~375 tokens) of description. A plugin that ships 20 verbosely-described skills can easily add 7,000+ tokens to the eager system prompt before any of them runs. The skill listing is one of the largest single contributors to the system prompt in heavy installs.

Two frontmatter switches change the loading behaviour and are the most useful levers a plugin author has:

- **`disable-model-invocation: true`** — removes the skill's description from the listing entirely. The skill is still invocable by the user via `/skill`, but the orchestrator pays no eager cost. This is the right default for skills with side effects (`/deploy`, `/commit`, `/release`) that the model should never auto-trigger.
- **`user-invocable: false`** — only hides the skill from the `/` menu. The description **still loads** into context. This does not help with bloat.

Worth flagging: the description line is the *trigger surface* for model-invoked skills. If a plugin writes weak descriptions, the skill is effectively invisible to the model even though it costs context to list. If a plugin writes overlong descriptions, it inflates the eager block *and* risks pushing other skills' descriptions over the listing budget where they get trimmed. Description quality, length, and eager-loading interact directly.

### 3. Subagents — eager and genuinely heavy

Each subagent the user has installed appears in the `Agent` tool's description block, fully expanded. This is the most context-expensive plugin primitive by a wide margin. A representative entry from this session:

> - `plugin-dev:agent-creator`: Use this agent when the user asks to "create an agent"... [full description] ...
>   <example>Context: User wants to create a code review agent / user: "..." / assistant: "..." / <commentary>...</commentary></example>
>   <example>... [second example] ...</example>
>   <example>... [third example] ...</example>

Those `<example>` blocks are inlined verbatim. A well-documented agent with 3 examples can easily consume 400-800 tokens by itself. With several dozen agents installed (as here), the `Agent` tool description balloons past the skill list.

**Implication:** installing a plugin that bundles subagents costs meaningfully more context than installing one that bundles MCPs or skills. If a plugin author cares about harness-wide context thrift, preferring skills + MCPs over agents is the right default.

### 4. Hooks, monitors, LSP, bin/ — zero model-visible cost

None of these appear in the system prompt at all. Hooks fire via the harness in response to events (`PostToolUse`, `UserPromptSubmit`, etc.); monitors stream stdout as event notifications *if and when* they produce output; LSP is consumed by the harness when editing code; `bin/` just prepends to `PATH`. All of this is free at startup.

### 5. Plugin `settings.json` `agent` key — can be expensive

One specific escape hatch: a plugin's `settings.json` can set `"agent": "<name>"` to install one of its subagents as the **main thread** agent. That replaces the base system prompt with the agent's system prompt, which can be arbitrarily large. Not relevant to most installs but worth naming because it's the one way a plugin can swap out the entire top-of-context.

### 6. CLAUDE.md and workspace context

Orthogonal to plugins but worth noting since the question is about total context load: every CLAUDE.md on the path from `/` to the cwd is loaded eagerly and fully (visible in this session: user-global, `~/repos`, `~/repos/github/my-repos`, and the workspace CLAUDE.md all appear inlined). Plugins don't drive this but it's typically the *second*-biggest eager block after subagents.

## Where the load actually concentrates

Ranking the eager startup system prompt in a heavily-plugin'd session like this one, biggest to smallest:

1. **Base system prompt + tool definitions** (Claude Code's own — Read, Edit, Write, Bash, Agent, etc.)
2. **Subagent descriptions** (Agent tool's body) — grows linearly with installed agents, with multipliers from `<example>` blocks
3. **Skill list** — long but shallow; grows linearly with installed skills at ~1 line each
4. **CLAUDE.md chain** — fixed per project, not per plugin
5. **MCP tool names (deferred list)** — long but trivially shallow at ~1 line each
6. **Various `<system-reminder>` blocks** — auto-mode, MCP server instructions, memory instructions, etc.

The recent shift of MCPs to lazy loading removed what was previously a dominant source of bloat (full JSON Schemas per tool). After that change, **subagents are now the heaviest per-plugin primitive**, and the skill list is the longest-but-lightest.

## Practical takeaways

- Installing an MCP-heavy plugin is nearly free at startup.
- Installing a skill-heavy plugin costs *up to 1,536 chars per skill*, capped listing-wide by ~1% of the context window (8k char fallback). Watch description length, not just skill count — a plugin with 10 verbose skills can outweigh a plugin with 50 terse ones.
- Installing an agent-heavy plugin is the most expensive case. Each subagent with rich `<example>` blocks can cost hundreds of tokens eagerly.
- Hooks are the cheapest way for a plugin to add automated behavior (zero context cost) — but they can only run deterministic shell commands, not reason.
- For plugin authors: mark side-effecting skills with `disable-model-invocation: true` so their descriptions don't load. `user-invocable: false` does *not* save context — it only hides from the menu.
- If you care about keeping the main thread lean, prefer: hooks > MCPs > skills > agents, in that order, for equivalent functionality.

## Open questions / follow-ups

- Does `/reload-plugins` re-issue the full system prompt or diff-patch it? Relevant for long sessions.
- When a plugin ships both a skill and a matching slash-command file in `commands/`, do both get listed, or deduplicated?
- What exactly triggers an MCP tool schema to be loaded — only explicit `ToolSearch`, or does the harness pre-fetch based on recent use? (speculation: probably pure on-demand, but worth verifying.)
- When the listing-wide budget is breached, *which* descriptions get shortened — uniformly across all skills, or selectively (e.g. longest first)? Documentation says "shortened to fit" but doesn't specify the algorithm.
