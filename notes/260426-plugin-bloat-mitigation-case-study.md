---
date: 2026-04-26
type: case-study
related:
  - answers/260423-plugin-context-load.md
  - answers/260423-quiet-bloat-primitives.md
---

# Case study: plugin context bloat, observed and mitigated

A real before/after from a heavy Claude Code install on 2026-04-26. Documents what plugin context bloat actually costs, why it accumulates so quietly, and the single biggest lever for reducing it.

## The misconception that drives the problem

**MCP tools lazy-load. Plugins don't.**

Since the deferred-tools / `ToolSearch` mechanism shipped, MCP server tool schemas no longer flood upfront context — they're fetched on demand, so a server with 600 tools costs roughly nothing until you actually call one. Every Claude Code user who watches their context usage knows this.

The trap is assuming plugins behave the same way. They don't:

| Component | Loaded upfront? |
|---|---|
| MCP tool schemas | **No** (deferred via `ToolSearch`) |
| Skill `description` (frontmatter) | **Yes** — every skill, every session |
| Agent `description` | **Yes** — including the entire `<example>` block if you put examples there |
| Skill body (`SKILL.md`) | No (lazy on invocation) |
| Agent body | No (lazy on invocation) |
| Slash command name + short description | Yes (lightweight) |

Skill and agent **bodies** are lazy. Their **descriptions** are not. The orchestrator needs to know what's available to decide what to invoke, so the description field of every skill and agent across every enabled plugin gets loaded into the system prompt at the start of every conversation.

This means three things compound:

1. The more plugins you install, the bigger the per-session tax.
2. The more skills/agents per plugin, the bigger the tax.
3. The longer each `description` field, the bigger the tax.

And critically: **you pay this even on sessions that never invoke any of those plugins.**

## The "before" state

Snapshot of a heavy real-world install on 2026-04-26:

| Metric | Value |
|---|---:|
| Plugins installed | 110 |
| Plugins enabled at user level | 84 |
| Skills total | 374 |
| Agents total | 127 |
| Slash commands total | 903 |
| Upfront description chars (skills + agents) | 163,110 |
| Estimated upfront tokens (~4 chars/token) | **~40,800** |

Every conversation paid ~40,800 tokens of upfront cost just to load *what's available*, before any user message. On a 200k context window that's ~20% of the budget gone before work begins. Cache helps within a session but does not change the per-session ceiling.

The cost was concentrated. The top 10 plugins accounted for ~23,500 tokens — more than half. The top 4 alone accounted for ~13,500 tokens.

## How bloat accumulates

Two primary patterns in the audit:

### 1. The `<example>` block in agent descriptions

Anthropic's recommended pattern for agent authoring includes `<example>` blocks demonstrating triggering scenarios. Authors put them in the `description` field, where they belong logically, but they balloon descriptions to 1,500–2,300 characters each. A plugin with 13 such agents costs ~5,000 tokens before any of those agents is ever invoked.

The fix is structural: those `<example>` blocks belong in the agent **body**, not the description. The body is lazy-loaded — examples there cost nothing until invocation. The description should be one trigger sentence + one capability sentence (~200 chars).

### 2. Skill descriptions doubling as documentation

Skills authored as if `description` were a mini-README routinely hit 800–1,300 chars. The orchestrator only needs ~150–250 chars for routing; the rest is dead weight on every session. The detail belongs in `SKILL.md` body, which is lazy-loaded.

A secondary pattern: skill sprawl within a plugin. One project had 32 skills, many of which were near-duplicates differing only by data type (e.g. five different "enrich-with-X" skills). Beyond the token cost, this hurts routing accuracy — the orchestrator has more near-identical triggers to disambiguate. Parameterising into one skill with an `action` argument fixes both problems.

## The mitigation actually applied

The single highest-leverage move is not description trimming — it's **scoped activation**.

Of the 84 enabled plugins, the audit identified that the heaviest ones were *project-specific*: a podcast production toolkit only relevant in one repo, a video-production toolkit only relevant for video projects, a regional skill bundle only relevant for tasks in that region, etc. None of these had any business loading on every session.

The mitigation:

1. Triaged each enabled plugin into "genuinely cross-cutting" vs "project-specific" buckets.
2. Disabled all project-specific plugins at user level (set `false` in `~/.claude/settings.json` `enabledPlugins`).
3. Plan: enable each project-specific plugin per-project via the workspace's `.claude/settings.json` so it costs nothing in unrelated sessions.
4. Cleaned up one orphaned plugin entry pointing at a renamed/repurposed repo.

Plugins kept enabled at user level: 10. Plugins disabled (will be re-enabled per project as needed): 70+.

## The "after" state

| Metric | Before | After | Δ |
|---|---:|---:|---:|
| User-level enabled plugins | 84 | 10 | −74 |
| Upfront tokens (third-party plugin descs) | ~40,800 | ~7,500 | **−33,300 (~82%)** |

The remaining ~7,500 tokens came from:
- One regional skill bundle (~3,400 tok) — kept because it's used across many sessions
- One regional shopping plugin (~1,200 tok) — kept for similar reasons
- A transcription plugin (~1,000 tok)
- A typst document generator (~750 tok)
- A handful of small cross-cutting utilities (memory, op-vault, plugin authoring) — ~1,100 tok combined

Every project-specific plugin disabled at user level can be re-enabled per project with no functional loss. The only cost paid is one config edit per workspace.

## Lessons

1. **Audit `enabledPlugins` periodically.** It accumulates. Heavy users will install more than they need globally.
2. **Scoped activation beats description trimming.** Trimming descriptions on a 4,800-token plugin saves ~1,500 tokens. Disabling that plugin globally and enabling it per-project saves the full 4,800 tokens on every session that doesn't use it.
3. **Description discipline at authoring time prevents the problem.** Cap skill descriptions at ~300 chars and agent descriptions at ~400 chars. Move `<example>` blocks to agent bodies. Parameterise rather than multiply skills.
4. **The intuition "MCP servers are lazy now, plugins must be too" is wrong.** It's the most common misread of how plugin context load works. The asymmetry is real and worth internalising.
5. **The 0-skill / commands-only plugins are usually fine.** Slash command metadata is cheap. Focus audits on plugins with many skills or agents.
6. **Plugin orchestration cost ≠ plugin invocation cost.** This entire analysis is about the *orchestration* tax — what every session pays to know what's available. *Invocation* cost (loading a SKILL.md body when called) is a separate concern and is already lazy.

## Method

Anyone wanting to reproduce this on their own install:

1. Walk every `.claude-plugin/plugin.json` under your plugin tree.
2. For each plugin, read every `skills/*/SKILL.md` and `agents/*.md`.
3. Parse YAML frontmatter; sum `description` character lengths per plugin.
4. Divide by 4 for a rough token estimate.
5. Sort. The top 10 will tell you where the leverage is.

Then look at `~/.claude/settings.json` `enabledPlugins` and ask, for each entry: *does this need to be on for every session, or only inside one workspace?* The honest answer for most heavy plugins is the second.
