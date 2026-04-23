---
title: "State of Claude Code Context — April 2026"
subtitle: "Consolidated Q&A on plugin load and quiet context bloat"
author: "Daniel Rosehill"
date: "2026-04-23"
---

# Introduction

This document consolidates two paired Q&A entries from the
`State-Of-Claude-Context-0426` research workspace, both dated 2026-04-23.
Source material is drawn from direct observation of a live Claude Code
session's system prompt and from the official documentation at
`code.claude.com/docs`. Per-answer source lists are retained at the end of
each section.

The two questions are related but distinct:

1. **Plugin context load** — when a plugin is installed, how much additional
   context is exposed to the model? Which primitive types are eager vs lazy?
2. **Quiet context bloat** — given the current harness, which primitives are
   most liable to accumulate context silently, and what tactics mitigate each?

---

# Question 1 — Plugin context load: what's eager vs lazy?

> When a user installs a plugin, how much additional context is exposed to the
> model? User-level MCPs are now lazy-loading. What about user-level slash
> commands, skills, agents, hooks, and the other plugin-contributed primitives?
> The goal is to understand where context load currently concentrates in the
> Claude Code harness as of April 2026.

## TL;DR

As of April 2026, plugin context load is **heavily asymmetric** across
primitive types. MCP tools are now the cheapest thing a plugin ships; **skills
and agents are the expensive ones**. A rough ranking of per-item cost in the
startup system prompt:

| Primitive | Loading | Per-item cost at startup |
|---|---|---|
| **MCP tools** | Lazy — name only | ~1 line (just the fully-qualified name) |
| **Hooks** | Not in prompt | 0 tokens (executed by the harness, never shown to the model) |
| **Background monitors / LSP** | Not in prompt | 0 tokens (harness-level) |
| **Bin executables** | Not in prompt | 0 tokens (just added to `PATH`) |
| **Slash commands / Skills** | Eager metadata | ~1 line each: `name — truncated description` |
| **Subagents** | Eager metadata | 3–20+ lines each: name, full description, all `<example>` blocks |
| **CLAUDE.md (plugin `settings.json` → agent system prompt)** | Eager | Full body inlined |

Installing a plugin adds roughly
`(N_skills × ~100 chars) + (N_agents × several hundred chars) + (N_mcp_tools × ~40 chars)`
to your startup system prompt, plus any agent/system-prompt override the
plugin ships. Hooks, monitors, LSP configs, and bin scripts are free.

## What is directly observable

This workspace itself is good evidence. The system prompt for the session —
with a large plugin install — shows each primitive class directly.

### 1. MCP tools — lazy, near-zero startup cost

The session lists hundreds of MCP tools by **name only**, under a
`<system-reminder>` that says explicitly:

> The following deferred tools are now available via ToolSearch. Their
> schemas are NOT loaded — calling them directly will fail with
> InputValidationError.

Each entry is one line like `mcp__jungle-personal__hunter__Email-Finder`. No
description, no JSON Schema, no parameter list. To call one, the model runs
`ToolSearch` with `select:<name>` and the schema is injected on demand.

**This applies equally to plugin-bundled MCPs** — the deferred list includes
`mcp__plugin_cloudflare_cloudflare-docs__*`, `mcp__plugin_playwright_playwright__*`,
`mcp__plugin_claude-user-memory_mem0-personal__*`, and so on. Plugin MCPs and
user-scoped MCPs are treated identically by the lazy-loading machinery.

Cost per tool ≈ 40–80 characters. Several hundred tools still fits in a few
KB. This is the dominant "plugins are cheap now" story, and it's real.

### 2. Skills / slash commands — eager metadata, full body lazy

Skills **are** slash commands in the current harness — there is no separate
"user-level slash commands" channel anymore (the old `.claude/commands/` path
still works but maps to the same registry). The system prompt enumerates
every enabled skill with its name and a truncated one-liner description, e.g.:

> - `claude-transcription:clean-transcript: Remove filler words, false starts,…`
> - `repo-mgmt:janitor-organisation: Reorganise the repository structure…`

Descriptions are capped at ~80–100 chars (visibly truncated with `…`). The
**SKILL.md body is NOT loaded** until the user (or model) invokes the skill
via the `Skill` tool.

So per skill, startup cost is ~1 line. In this session there are roughly 400+
skills listed, which adds up — the skill block is one of the largest single
contributors to the system prompt — but each individual skill is cheap. A
plugin that ships 20 skills adds maybe 2 KB.

Worth flagging: the description line is the *trigger surface* for
model-invoked skills. If a plugin writes weak descriptions, the skill is
effectively invisible to the model even though it costs context to list.
Description quality and eager-loading interact directly.

### 3. Subagents — eager and genuinely heavy

Each subagent the user has installed appears in the `Agent` tool's
description block, fully expanded. This is the most context-expensive plugin
primitive by a wide margin. A representative entry:

> - `plugin-dev:agent-creator`: Use this agent when the user asks to "create
>   an agent"... [full description] ...
>   <example>Context: User wants to create a code review agent / user: "..." /
>   assistant: "..." / <commentary>...</commentary></example>
>   <example>... [second example] ...</example>
>   <example>... [third example] ...</example>

Those `<example>` blocks are inlined verbatim. A well-documented agent with
three examples can easily consume 400–800 tokens by itself. With several
dozen agents installed, the `Agent` tool description balloons past the skill
list.

**Implication**: installing a plugin that bundles subagents costs meaningfully
more context than installing one that bundles MCPs or skills. If a plugin
author cares about harness-wide context thrift, preferring skills + MCPs over
agents is the right default.

### 4. Hooks, monitors, LSP, bin/ — zero model-visible cost

None of these appear in the system prompt at all. Hooks fire via the harness
in response to events (`PostToolUse`, `UserPromptSubmit`, etc.); monitors
stream stdout as event notifications *if and when* they produce output; LSP
is consumed by the harness when editing code; `bin/` just prepends to `PATH`.
All of this is free at startup.

### 5. Plugin `settings.json` `agent` key — can be expensive

One specific escape hatch: a plugin's `settings.json` can set
`"agent": "<name>"` to install one of its subagents as the **main-thread**
agent. That replaces the base system prompt with the agent's system prompt,
which can be arbitrarily large. Not relevant to most installs but worth
naming because it's the one way a plugin can swap out the entire
top-of-context.

### 6. CLAUDE.md and workspace context

Orthogonal to plugins but worth noting since the question is about total
context load: every CLAUDE.md on the path from `/` to the cwd is loaded
eagerly and fully. Plugins don't drive this, but it's typically the
*second*-biggest eager block after subagents.

## Where the load actually concentrates

Ranking the eager startup system prompt in a heavily-plugin'd session,
biggest to smallest:

1. **Base system prompt + tool definitions** (Claude Code's own — Read, Edit,
   Write, Bash, Agent, etc.)
2. **Subagent descriptions** (Agent tool's body) — grows linearly with
   installed agents, with multipliers from `<example>` blocks
3. **Skill list** — long but shallow; grows linearly with installed skills at
   ~1 line each
4. **CLAUDE.md chain** — fixed per project, not per plugin
5. **MCP tool names (deferred list)** — long but trivially shallow at
   ~1 line each
6. **Various `<system-reminder>` blocks** — auto-mode, MCP server
   instructions, memory instructions, etc.

The recent shift of MCPs to lazy loading removed what was previously a
dominant source of bloat (full JSON Schemas per tool). After that change,
**subagents are now the heaviest per-plugin primitive**, and the skill list
is the longest-but-lightest.

## Practical takeaways

- Installing an MCP-heavy plugin is nearly free at startup.
- Installing a skill-heavy plugin costs ~1 line per skill — linear but
  shallow. Watch total skill count, not individual skill size.
- Installing an agent-heavy plugin is the expensive case. Each subagent with
  rich examples can cost hundreds of tokens eagerly.
- Hooks are the cheapest way for a plugin to add automated behavior (zero
  context cost) — but they can only run deterministic shell commands, not
  reason.
- If you care about keeping the main thread lean, prefer:
  **hooks > MCPs > skills > agents**, in that order, for equivalent
  functionality.

## Sources cited

- Live Claude Code session system prompt (direct observation)
- Claude Code plugins documentation

---

# Question 2 — Quiet bloat: which primitives, and how to keep them lean?

> Given the current state of the Claude Code harness, which primitives are
> most liable to increase **quiet** context bloat unless carefully used? And
> among those, what are the tactics that let you avail of the power and
> functionality provided while minimising the amount of unnecessary context
> loaded into each session?

"Quiet" here means: cost that accrues without the user explicitly invoking
anything — startup-eager content, auto-written memory, per-event injections,
description fields that grow over time — as opposed to the obvious case of a
tool result that dumps a million lines into the turn.

## TL;DR

Ranked by how stealthily each primitive can swell your context — and
therefore by how much discipline they reward:

1. **Subagent descriptions** — eager, verbatim, per-example. Heaviest
   per-unit cost.
2. **CLAUDE.md chain (especially `@imports` and `.claude/rules/` without
   `paths:`)** — eager, in full, walked from cwd upward.
3. **Auto memory (`MEMORY.md`)** — up to 200 lines / 25KB every session,
   written by Claude itself.
4. **Hook-injected `additionalContext`** — silent per-event accumulation;
   nothing visible fires.
5. **Invoked skill bodies** — persist for the rest of the session and
   partially survive `/compact`.
6. **Skill descriptions in aggregate** — cheap per-item, but 400+ of them
   eats a real slice of the 1% budget.
7. **Plugin `settings.json` with `"agent": "..."`** — swaps the main-thread
   system prompt wholesale.
8. **MCP schemas when `ENABLE_TOOL_SEARCH` is flipped off** — default is
   fine; users who disable the deferred path unknowingly re-bloat.

Tactics follow each section.

## What "quiet" means here

Quiet bloat = context load that grows without the user invoking anything
obvious. Contrast with the loud case (`cat huge.log` into a turn) where the
cost is self-evident. All mechanisms below are things you turn on once — or
that Claude turns on for you — and then forget about. They compound in
long-running setups, especially for users with many installed plugins and
long-lived projects.

The inventory below is grounded in the official docs at
`code.claude.com/docs` and cross-checked against the live system prompt
observed in this session.

## 1. Subagents — the heaviest per-unit quiet cost

**Why it's quiet**: installing a plugin that ships subagents adds them to the
`Agent` tool's description silently. The user does not see the cost, and the
`<example>` blocks are inlined *verbatim*.

**Observation**: agents like `plugin-dev:agent-creator` appear with full
description plus three `<example>` blocks each, running several hundred
tokens per agent. Across many installed plugins this becomes the single
largest category after the CLAUDE.md chain and the base system prompt.

**Tactics**:

- **Prefer skills, hooks, or MCP tools** when a subagent isn't really buying
  you isolation. A subagent is the right answer when the work would flood
  the main thread with output that won't be referenced again (research
  sweeps, huge log tail, multi-file grep). When the value is "a named
  workflow the user can call," a skill is cheaper.
- **When authoring agents, trim examples ruthlessly.** Two short examples
  covering distinct triggers work better than five verbose ones. The
  examples are discovery surface for the routing model, not docs for humans.
- **Consolidate.** Three near-duplicate agents (e.g. "review-backend",
  "review-frontend", "review-infra") cost 3×; one parametric agent costs 1×.
- **Disable, don't install-and-ignore.** The `/plugin` manager lets you keep
  a plugin installed but disabled. Disabled plugins don't add their agents
  to `Agent`.
- **Consider `context: fork` on a skill** as a lighter substitute for a full
  subagent definition when you only need isolation for one workflow — the
  skill body drives the fork and you don't pay the standing description
  cost.

## 2. CLAUDE.md chain — eager in full, recursive via `@imports`

**Why it's quiet**: every `CLAUDE.md` and `CLAUDE.local.md` from cwd upward
is concatenated in full. `@path` imports expand recursively (depth 5).
`.claude/rules/*.md` files without `paths:` frontmatter load unconditionally
on the same priority as `.claude/CLAUDE.md`. In a deep monorepo, files from
three teams above you are loaded without warning.

**Documented size heuristic**: under 200 lines per `CLAUDE.md`. Beyond that,
both context cost rises *and adherence drops* — longer rulebooks are
paradoxically less reliably followed.

**Tactics**:

- **Convert verbose sections into skills.** A "how we do code review"
  section that's really a procedure belongs in a skill — the body loads only
  when invoked. `CLAUDE.md` is for facts, not playbooks.
- **Scope rules by path.** Move environment-specific guidance into
  `.claude/rules/foo.md` with `paths:` frontmatter, so it enters context
  only when Claude touches matching files. This is the one *genuine*
  lazy-load mechanism in the memory system — use it.
- **Use `claudeMdExcludes` in monorepos.** It takes globs and stops the
  ancestor-walk from pulling sibling teams' `CLAUDE.md` into your session.
  Essential in any repo with multiple teams.
- **HTML comments are stripped** before injection. Put maintainer notes
  there — zero context cost.
- **Don't mistake `@imports` for lazy loading.** They're organization, not
  deferral. An imported file is still loaded at launch. If you want actual
  deferral, use path-scoped rules or a skill.
- **Audit imports for chain recursion.** A `CLAUDE.md` that imports a README
  that imports a styleguide that imports a reference doc can quietly
  multiply your startup cost.

## 3. Auto memory (`MEMORY.md`)

**Why it's quiet**: Claude writes it itself. You don't see each save. Up to
200 lines or 25KB of `MEMORY.md` loads every session, and it's fairly easy
for it to creep to the cap if the project is long-lived.

**Tactics**:

- **Keep `MEMORY.md` as an index.** Detailed topic files (`debugging.md`,
  `patterns.md`, etc.) in the same directory are *not* loaded at startup;
  Claude reads them on demand. This is the intended architecture; let Claude
  push detail out of the index.
- **Audit periodically via `/memory`.** Everything is plain markdown. Delete
  stale entries.
- **Disable per-project** (`autoMemoryEnabled: false`) for scratch or
  short-lived workspaces.
- **Relocate via `autoMemoryDirectory`** if you want one project to have a
  heavier memory without bleeding into others.
- **Subagents have their own auto memory.** Push long-lived notes into a
  subagent's memory if they only matter for that agent's work.

## 4. Hooks that inject `additionalContext`

**Why it's the quietest category**: a hook you wrote three months ago can be
appending a paragraph to every `PreToolUse`, `UserPromptSubmit`, or
`SessionStart`, and nothing in the UI reminds you. There's no per-turn
indicator that a hook added content.

**Tactics**:

- **Audit hooks that set `additionalContext` or print to stdout on
  `UserPromptSubmit`/`SessionStart`.** These are the injection paths.
  `systemMessage` is user-only and costs no model context — prefer it when
  the message is for you, not Claude.
- **Keep injected context terse and conditional.** If a hook fires
  per-tool-call, even 200 tokens per fire adds up across a long session.
- **Move stable context into `CLAUDE.md`.** If a hook is injecting the same
  environment preamble every turn, that belongs in `CLAUDE.md` (which loads
  once) or a session-start hook (which fires once), not in `PreToolUse`.
- **Use path-scoped hooks where possible.** `PostToolUse` matched to
  specific tools/paths is cheaper than a catch-all.
- **Use `InstructionsLoaded` hook for debugging.** Log what's actually
  loading — cheapest way to audit quiet `CLAUDE.md` / rule sprawl.

## 5. Invoked skill bodies — persist and partially survive compaction

**Why it's quiet**: skills are loudly *invoked* — that part is obvious. What's
quiet is that the body stays in context for the rest of the session, and
re-attaches after `/compact` (first 5,000 tokens per skill, combined budget
25,000 tokens for all re-attached skills). Invoke many skills in one session
and the "combined budget" consumes a quarter of a typical context window
even post-compact.

**Tactics**:

- **Write short `SKILL.md`.** Docs recommend under 500 lines. Push details
  into supporting files the skill references but Claude loads on demand — the
  pattern docs explicitly endorse.
- **Use `context: fork`** for heavy skills (research sweeps, codebase tours).
  The body drives a forked agent; the main thread never ingests it.
- **Don't invoke speculatively.** Each invocation sticks. If you're not sure
  a skill applies, describe the task and let the model decide — the
  description alone is cheap.
- **Re-invoke at the right time post-`/compact`.** If a skill dropped out of
  the combined 25K budget but you still need it, re-invoking is cheaper than
  fighting the compacted summary.
- **`disable-model-invocation: true` is a context win.** Those skills'
  descriptions are *not* in context at all. If a skill only makes sense on
  manual invocation (`/deploy`, `/commit`), flip this flag — you lose nothing
  because Claude shouldn't be auto-triggering it anyway, and you gain
  description-budget space for skills that do benefit from auto-discovery.

## 6. Skill descriptions in aggregate

**Why it's quiet**: individual skill descriptions are tiny (≤1,536 chars,
usually much less). But the *collective* budget is 1% of context (fallback
8KB), and heavy plugin installs routinely push past it. When the budget is
exceeded, descriptions get truncated — stripping the exact keywords Claude
uses to match requests. You don't get an error; skills just quietly stop
triggering.

**Tactics**:

- **Front-load the key use case** in the first sentence of each
  `description`. If truncation happens, the first chars survive.
- **Prune unused plugins.** The `/plugin` manager lists everything installed.
  Disabling unused plugins shrinks the skill block.
- **Bump `SLASH_COMMAND_TOOL_CHAR_BUDGET`** if you've decided you want a
  skill-heavy setup — opts you out of truncation, trades it for raw context
  spend.
- **Use `user-invocable: false` for "reference knowledge" skills.** They
  stay discoverable to the model but don't clutter the `/` menu; description
  still loads so it still costs, but it marks the design intent clearly.
- **Namespace hygiene on plugins.** `/repo-mgmt:retrofit` is useful.
  `/repo-mgmt:retrofit-this`, `/repo-mgmt:retrofit-interactive`,
  `/repo-mgmt:retrofit-auto`, `/repo-mgmt:retrofit-retrofit` each cost a
  line and blur the routing signal.

## 7. Plugin `settings.json` with `"agent": "..."`

**Why it's quiet**: a plugin can set `"agent": "my-agent"` in its
`settings.json`, and enabling that plugin swaps the **main-thread** system
prompt with that agent's body. A large agent system prompt can rival the
base system prompt in size. You will not see this in any "you just loaded
8KB" notification.

**Tactics**:

- **Audit plugin settings before enabling.** `cat <plugin>/settings.json` —
  look for `agent` keys.
- **Prefer plugins that ship functionality as skills or MCP tools**, not ones
  that rewire the main thread.
- **Keep author-mode plugins (where your own agent is the main thread)
  scoped to dedicated projects.** Don't leave them globally enabled.

## 8. MCP schemas when `ENABLE_TOOL_SEARCH` is off

**Why it's quiet**: the default is deferred — only tool names in context,
schemas pulled on demand via `ToolSearch`. Users who flip
`ENABLE_TOOL_SEARCH=false` globally (because they were tired of the extra
hop) re-bloat the context with every MCP tool's full JSON Schema.

**Tactics**:

- **Leave the default.** `ENABLE_TOOL_SEARCH=auto` is a reasonable middle
  ground — loads schemas upfront only when they fit within 10% of the
  context window.
- **If you know you need a specific tool repeatedly in a session**, call
  `ToolSearch` with `select:<name>` once, and the schema sticks for the
  session. Cheaper than disabling deferral globally.

## The meta-heuristic

When comparing two ways to ship the same functionality, **prefer in this
order**:

> **hooks** (zero context) → **MCP tools** (name-only, schemas on demand) →
> **skills with short descriptions, bodies on invoke** → **subagents (eager
> descriptions + examples)** → **plugin `settings.agent` main-thread swap**.

Every step further down costs more at startup and more per-session. Most
plugin authors intuitively reach for subagents first because they're the
most general primitive — that's the impulse that produces the largest quiet
bloat. If your functionality is "run these shell commands when X happens,"
use a hook. If it's "call this API and return structured data," use an MCP
tool. Only use a subagent when you genuinely need an isolated context window
with its own tools and permissions.

## Practical audit checklist

Run these once per project, and again after any large plugin install:

1. `/memory` — what's in auto memory, what's in `CLAUDE.md`? Is `MEMORY.md`
   near its cap?
2. `/plugin` — what plugins are enabled that you're not actually using?
3. `grep -l "^agent:" ~/.claude/plugins/*/settings.json` — any plugins
   swapping your main-thread agent?
4. `wc -l` on each `CLAUDE.md` in the ancestor chain — any over 200 lines?
5. List `.claude/rules/*.md` without `paths:` frontmatter — candidates for
   path-scoping.
6. Review hooks for `additionalContext` — audit what each injects.
7. For each installed subagent, count `<example>` blocks — trim anything
   past two.
8. `echo $ENABLE_TOOL_SEARCH` — expect empty or `auto`, not `false`.

## Open questions / follow-ups

- How does `ENABLE_TOOL_SEARCH=auto` measure "10% of the context window"
  when MCPs are installed across multiple providers — total budget or
  per-server?
- Is there telemetry for which skills actually get auto-triggered vs wasted
  in the description budget?
- When a hook's `additionalContext` is attached across many turns, does any
  de-duplication happen, or do identical strings accumulate?
- Does `/compact` preserve hook-injected context from prior turns? Docs
  describe skill and `CLAUDE.md` survival but not hook injections
  specifically.

## Sources cited

- Claude Code documentation: `/subagents`, `/skills`, `/memory`, `/hooks`,
  `/context-window`, `/plugins`
- Live Claude Code session system prompt (direct observation)

---

# Cross-cutting conclusions

Two themes run through both Q&As:

1. **The primitive hierarchy for context thrift** is stable across both
   questions:
   **hooks → MCPs → skills → subagents → main-thread agent swap**.
   Plugin authors should reach for the cheapest primitive that can do the
   job.

2. **Eager vs lazy loading is the axis that matters more than "big vs
   small".** A 200-line SKILL.md body that only loads on invoke is cheaper
   at startup than a 10-line subagent description that loads every session.
   The harness has added real lazy-loading paths (deferred MCP schemas,
   path-scoped rules, skills' progressive disclosure, auto-memory topic
   files) — understanding and preferring those paths is the main lever
   available to users.

The `code.claude.com/docs` documentation is the authoritative reference; any
future revision of these conclusions should re-check the same pages, as the
harness continues to evolve.
