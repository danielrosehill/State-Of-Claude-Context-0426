---
date: 2026-04-26
type: case-study
related:
  - answers/260423-plugin-context-load.md
  - answers/260423-quiet-bloat-primitives.md
sources:
  - sources/260426-docs-skills-context-budget.md
  - sources/260423-claude-code-plugins-docs.md
---

# Case study: plugin context bloat, observed and mitigated

A real before/after from a heavy Claude Code install on 2026-04-26. Documents what plugin context bloat actually costs, why it accumulates so quietly, and the levers that actually move the needle — re-framed against the current Claude Code documentation.

## The misconception that drives the problem

**MCP tools lazy-load. Plugin skills and agents don't.**

Since the deferred-tools / `ToolSearch` mechanism shipped, MCP server tool schemas no longer flood upfront context — they're fetched on demand, so a server with 600 tools costs roughly nothing until you actually call one. Every Claude Code user who watches their context usage knows this.

The trap is assuming plugins behave the same way. They don't:

| Component | Loaded upfront? |
|---|---|
| MCP tool schemas | **No** (deferred via `ToolSearch`) |
| Skill `description` (frontmatter) | **Yes** — every enabled skill, every session |
| Agent `description` | **Yes** — including the entire `<example>` block if you put examples there |
| Skill body (`SKILL.md`) | No (lazy on invocation) |
| Agent body | No (lazy on invocation) |
| Slash command name + short description | Yes (lightweight) |
| Skills with `disable-model-invocation: true` | **No** — description is excluded from the listing |
| Skills with `user-invocable: false` | **Yes** — only the menu visibility changes; description still loads |

Skill and agent **bodies** are lazy. Their **descriptions** are not (with one important exception, below). The orchestrator needs to know what's available to decide what to invoke, so the description field of every enabled skill and agent across every enabled plugin gets loaded into the system prompt at the start of every conversation.

### How much description actually loads

The current Claude Code docs (`code.claude.com/docs/en/skills`, fetched 2026-04-26) make the limits explicit:

- **Per-entry cap: 1,536 characters.** A skill's combined `description` + `when_to_use` is hard-truncated at this length, no matter what.
- **Listing-wide budget: dynamic, ~1% of the context window with an 8,000-char fallback.** Configurable via `SLASH_COMMAND_TOOL_CHAR_BUDGET`. *All skill names are always included*; only descriptions get shortened to fit when the listing exceeds the budget.

So three factors compound the orchestration tax:

1. The more plugins you install, the bigger the per-session tax.
2. The more skills/agents per plugin, the bigger the tax.
3. The longer each `description` field (up to the 1,536-char cap), the bigger the tax — and the more likely *other* skills get their descriptions trimmed when the listing-wide budget is breached.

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

Skills authored as if `description` were a mini-README routinely hit the 1,536-char cap. The orchestrator only needs ~150–250 chars for routing; the rest is dead weight on every session. The detail belongs in `SKILL.md` body, which is lazy-loaded. Worse, when one heavy plugin's descriptions push the listing over the dynamic budget, *other* plugins' descriptions get shortened — sometimes to the point where the keywords the orchestrator needs to route correctly are gone.

A secondary pattern: skill sprawl within a plugin. One project had 32 skills, many of which were near-duplicates differing only by data type (e.g. five different "enrich-with-X" skills). Beyond the token cost, this hurts routing accuracy — the orchestrator has more near-identical triggers to disambiguate. Parameterising into one skill with an `action` argument fixes both problems.

## The mitigation hierarchy

Three levers, in order of how surgical they are:

### Lever 1 — Description discipline (per-skill, per-plugin)

The lever the docs themselves point at. For each skill or agent in a plugin you ship or maintain:

- **Cap skill descriptions at ~250–300 chars.** Lead with the trigger phrase Claude needs to match; move detail to `SKILL.md` body.
- **Cap agent descriptions at ~400 chars.** Move `<example>` blocks to the agent body — the body is lazy-loaded and pays nothing until invocation.
- **Mark side-effecting skills with `disable-model-invocation: true`.** This is the single highest-impact frontmatter switch: the description is excluded from the listing entirely. Workflows like `/commit`, `/deploy`, `/release`, `/send-email` should almost always have it set — both because you don't want the model auto-triggering them, *and* because their descriptions then cost zero orchestration tokens.
- **Don't reach for `user-invocable: false` to save context.** It only hides from the `/` menu. The description still loads.
- **Parameterise near-duplicate skills** into one skill with an `action` argument rather than five.

This is the lever a plugin author owns. It scales: every install of the plugin benefits.

### Lever 2 — Scoped activation (per-user, per-workspace)

The lever the plugin *user* owns. Of the 84 enabled plugins in this install, most of the heavy ones were *project-specific*: a podcast production toolkit only relevant in one repo, a video-production toolkit only relevant for video projects, a regional skill bundle only relevant for tasks in that region. None of these had any business loading on every session.

The fix:

1. Triage each enabled plugin into "genuinely cross-cutting" vs "project-specific" buckets.
2. Disable all project-specific plugins at user level (set `false` in `~/.claude/settings.json` `enabledPlugins`).
3. Re-enable each project-specific plugin per-project via the workspace's `.claude/settings.json` so it costs nothing in unrelated sessions.
4. Clean up orphaned plugin entries pointing at renamed/repurposed repos.

This is the lever to reach for when the plugins are someone else's and you can't fix their descriptions.

### Lever 3 — Raise the budget (per-user)

If you genuinely want richer descriptions to survive (e.g. you maintain a large internal plugin set with detailed routing hints), raise `SLASH_COMMAND_TOOL_CHAR_BUDGET`. This trades context for routing fidelity rather than reducing the cost. It's the right answer only when you've already done lever 1.

### What was actually applied here

The mitigation in this install combined levers 1 and 2:

- **Lever 1** (description discipline) on plugins where the user is the author — capping descriptions, moving `<example>` blocks to bodies, adding `disable-model-invocation: true` to side-effecting skills.
- **Lever 2** (scoped activation) for everything else — disabled project-specific plugins at user level for per-project re-enablement.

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

1. **The 1,536-char per-entry cap and the dynamic listing budget are the actual mechanics.** Earlier intuitions about ~80-char truncation were wrong — descriptions can be very large and they load eagerly. Optimise against the real numbers.
2. **`disable-model-invocation: true` is under-used.** It's the only frontmatter switch that fully removes a skill from the orchestrator's listing. Every workflow-style skill (`/deploy`, `/commit`, `/release`) should have it.
3. **Description discipline at authoring time is the most leveraged fix.** It scales to every install of the plugin, not just yours. A 1,400-char description trimmed to 250 saves ~290 tokens *for everyone using the plugin, on every session*.
4. **Scoped activation is the patch when description discipline isn't yours to apply.** Trimming descriptions on a 4,800-token plugin might save 1,500 tokens. Disabling that plugin globally and enabling it per-project saves the full 4,800 tokens on every session that doesn't use it.
5. **Audit `enabledPlugins` periodically.** It accumulates. Heavy users will install more than they need globally.
6. **The intuition "MCP servers are lazy now, plugins must be too" is wrong.** It's the most common misread of how plugin context load works. The asymmetry is real and worth internalising.
7. **The 0-skill / commands-only plugins are usually fine.** Skill *names* are always included regardless of budget, but they're cheap. Focus audits on plugins with many skills or agents whose descriptions are long.
8. **Plugin orchestration cost ≠ plugin invocation cost.** This entire analysis is about the *orchestration* tax — what every session pays to know what's available. *Invocation* cost (loading a SKILL.md body when called) is a separate concern and is already lazy.

## Method

Anyone wanting to reproduce this on their own install:

1. Walk every `.claude-plugin/plugin.json` under your plugin tree.
2. For each plugin, read every `skills/*/SKILL.md` and `agents/*.md`.
3. Parse YAML frontmatter; sum `description` + `when_to_use` character lengths per plugin. Skip skills with `disable-model-invocation: true` — they're not in the listing.
4. Cap each per-skill total at 1,536 chars (the documented per-entry hard cap) before summing, otherwise you'll overestimate.
5. Divide by 4 for a rough token estimate.
6. Compare the listing total against the dynamic budget (~1% of context window, 8,000-char fallback). If you're over the budget, descriptions are being shortened and routing accuracy is at risk — that's a separate warning, not just a cost.
7. Sort by per-plugin total. The top 10 will tell you where the leverage is.

Then look at `~/.claude/settings.json` `enabledPlugins` and ask, for each entry: *does this need to be on for every session, or only inside one workspace?* The honest answer for most heavy plugins is the second.
