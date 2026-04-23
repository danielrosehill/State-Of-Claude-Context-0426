---
question: 260423-quiet-bloat-primitives.md
answered: 2026-04-23
sources:
  - sources/260423-docs-subagents.md
  - sources/260423-docs-skills.md
  - sources/260423-docs-memory.md
  - sources/260423-docs-hooks-context.md
  - sources/260423-docs-context-window.md
  - sources/260423-docs-plugins.md
  - sources/260423-live-system-prompt-observation.md
confidence: high
---

# Quiet context bloat — which primitives, and how to keep them lean

## TL;DR

Ranked by how stealthily each primitive can swell your context — and therefore by how much discipline they reward:

1. **Subagent descriptions** — eager, verbatim, per-example. Heaviest per-unit cost.
2. **CLAUDE.md chain (especially `@imports` and `.claude/rules/` without `paths:`)** — eager, in full, walked from cwd upward.
3. **Auto memory (`MEMORY.md`)** — up to 200 lines / 25KB every session, written by Claude itself.
4. **Hook-injected `additionalContext`** — silent per-event accumulation; nothing visible fires.
5. **Invoked skill bodies** — persist for the rest of the session and partially survive `/compact`.
6. **Skill descriptions in aggregate** — cheap per-item, but 400+ of them eats a real slice of the 1% budget.
7. **Plugin `settings.json` with `"agent": "..."`** — swaps the main-thread system prompt wholesale.
8. **MCP schemas when `ENABLE_TOOL_SEARCH` is flipped off** — default is fine; users who disable the deferred path unknowingly re-bloat.

Tactics follow each section.

## What "quiet" means here

Quiet bloat = context load that grows without the user invoking anything obvious. Contrast with the loud case (`cat huge.log` into a turn) where the cost is self-evident. All six mechanisms below are things you turn on once — or that Claude turns on for you — and then forget about. They compound in long-running setups, especially for users with many installed plugins and long-lived projects.

The inventory below is grounded in the official docs at code.claude.com/docs and cross-checked against the live system prompt observed in this session.

## 1. Subagents — the heaviest per-unit quiet cost

**Why it's quiet**: installing a plugin that ships subagents adds them to the `Agent` tool's description silently. The user does not see the cost, and the `<example>` blocks are inlined *verbatim*.

**Observation from this session's live system prompt**: agents like `plugin-dev:agent-creator` appear with full description plus 3 `<example>` blocks each, running several hundred tokens per agent. Across many installed plugins this becomes the single largest category after the CLAUDE.md chain and the base system prompt.

**Tactics**:

- **Prefer skills, hooks, or MCP tools** when a subagent isn't really buying you isolation. A subagent is the right answer when the work would flood the main thread with output that won't be referenced again (research sweeps, huge log tail, multi-file grep). When the value is "a named workflow the user can call," a skill is cheaper.
- **When authoring agents, trim examples ruthlessly.** Two short examples covering distinct triggers work better than five verbose ones. The examples are discovery surface for the routing model, not docs for humans.
- **Consolidate.** Three near-duplicate agents (e.g. "review-backend", "review-frontend", "review-infra") cost 3× — one parametric agent costs 1×.
- **Disable, don't install-and-ignore.** The `/plugin` manager lets you keep a plugin installed but disabled. Disabled plugins don't add their agents to `Agent`.
- **Consider `context: fork` on a skill** as a lighter substitute for a full subagent definition when you only need isolation for one workflow — the skill body drives the fork and you don't pay the standing description cost.

## 2. CLAUDE.md chain — eager in full, recursive via `@imports`

**Why it's quiet**: every CLAUDE.md and CLAUDE.local.md from cwd upward is concatenated in full. `@path` imports expand recursively (depth 5). `.claude/rules/*.md` files without `paths:` frontmatter load unconditionally on the same priority as `.claude/CLAUDE.md`. In a deep monorepo, files from three teams above you are loaded without warning.

**Documented size heuristic**: under 200 lines per CLAUDE.md. Beyond that, both context cost rises *and adherence drops* — longer rulebooks are paradoxically less reliably followed.

**Tactics**:

- **Convert verbose sections into skills.** A "how we do code review" section that's really a procedure belongs in a skill — the body loads only when invoked. CLAUDE.md is for facts, not playbooks.
- **Scope rules by path.** Move environment-specific guidance into `.claude/rules/foo.md` with `paths:` frontmatter, so it enters context only when Claude touches matching files. This is the one *genuine* lazy-load mechanism in the memory system — use it.
- **Use `claudeMdExcludes` in monorepos.** It takes globs and stops the ancestor-walk from pulling sibling teams' CLAUDE.md into your session. Essential in any repo with multiple teams.
- **`<!-- HTML comments -->` are stripped** before injection. Put maintainer notes there — zero context cost.
- **Don't mistake `@imports` for lazy loading.** They're organization, not deferral. An imported file is still loaded at launch. If you want actual deferral, use path-scoped rules or a skill.
- **Audit imports for chain recursion.** A CLAUDE.md that imports a README that imports a styleguide that imports a reference doc can quietly multiply your startup cost.

## 3. Auto memory (`MEMORY.md`)

**Why it's quiet**: Claude writes it itself. You don't see each save. Up to 200 lines or 25KB of `MEMORY.md` loads every session, and it's fairly easy for it to creep to the cap if the project is long-lived.

**Tactics**:

- **Keep `MEMORY.md` as an index.** Detailed topic files (`debugging.md`, `patterns.md`, etc.) in the same directory are *not* loaded at startup — Claude reads them on demand. This is the intended architecture; let Claude push detail out of the index.
- **Audit periodically via `/memory`.** Everything is plain markdown. Delete stale entries.
- **Disable per-project** (`autoMemoryEnabled: false`) for scratch or short-lived workspaces.
- **Relocate via `autoMemoryDirectory`** if you want one project to have a heavier memory without bleeding into others (it's already per-project by default, but custom locations can help isolate further).
- **Subagents have their own auto memory.** Push long-lived notes into a subagent's memory if they only matter for that agent's work.

## 4. Hooks that inject `additionalContext`

**Why it's the quietest category**: a hook you wrote three months ago can be appending a paragraph to every `PreToolUse`, `UserPromptSubmit`, or `SessionStart`, and nothing in the UI reminds you. There's no per-turn indicator that a hook added content.

**Tactics**:

- **Audit hooks that set `additionalContext` or print to stdout on `UserPromptSubmit`/`SessionStart`.** These are the injection paths. `systemMessage` is user-only and costs no model context — prefer it when the message is for you, not Claude.
- **Keep injected context terse and conditional.** If a hook fires per-tool-call, even 200 tokens per fire adds up across a long session.
- **Move stable context into CLAUDE.md.** If a hook is injecting the same environment preamble every turn, that belongs in CLAUDE.md (which loads once) or a session-start hook (which fires once), not in `PreToolUse`.
- **Use path-scoped hooks where possible.** `PostToolUse` matched to specific tools/paths is cheaper than a catch-all.
- **Use `InstructionsLoaded` hook for debugging.** Log what's actually loading — cheapest way to audit quiet CLAUDE.md / rule sprawl.

## 5. Invoked skill bodies — persist and partially survive compaction

**Why it's quiet**: skills are loudly *invoked* — that part is obvious. What's quiet is that the body stays in context for the rest of the session, and re-attaches after `/compact` (first 5,000 tokens per skill, combined budget 25,000 tokens for all re-attached skills). Invoke many skills in one session and the "combined budget" consumes a quarter of a typical context window even post-compact.

**Tactics**:

- **Write short `SKILL.md`.** Docs recommend under 500 lines. Push details into supporting files the skill references but Claude loads on demand — the pattern docs explicitly endorse.
- **Use `context: fork`** for heavy skills (research sweeps, codebase tours). The body drives a forked agent; the main thread never ingests it.
- **Don't invoke speculatively.** Each invocation sticks. If you're not sure a skill applies, describe the task and let the model decide — the description alone is cheap.
- **Re-invoke at the right time post-`/compact`.** If a skill dropped out of the combined 25K budget but you still need it, re-invoking is cheaper than fighting the compacted summary.
- **`disable-model-invocation: true` is a context win.** Those skills' descriptions are *not* in context at all (see the docs table). If a skill only makes sense on manual invocation (`/deploy`, `/commit`), flip this flag — you lose nothing because Claude shouldn't be auto-triggering it anyway, and you gain description-budget space for skills that do benefit from auto-discovery.

## 6. Skill descriptions in aggregate

**Why it's quiet**: individual skill descriptions are tiny (≤1,536 chars, usually much less). But the *collective* budget is 1% of context (fallback 8KB), and heavy plugin installs routinely push past it. When the budget is exceeded, descriptions get truncated — stripping the exact keywords Claude uses to match requests. You don't get an error; skills just quietly stop triggering.

**Tactics**:

- **Front-load the key use case** in the first sentence of each `description`. If truncation happens, the first chars survive.
- **Prune unused plugins.** The `/plugin` manager lists everything installed. Disabling unused plugins shrinks the skill block.
- **Bump `SLASH_COMMAND_TOOL_CHAR_BUDGET`** if you've decided you want a skill-heavy setup — opts you out of truncation, trades it for raw context spend.
- **Use `user-invocable: false` for "reference knowledge" skills.** They stay discoverable to the model but don't clutter the `/` menu; description still loads so it still costs, but it marks the design intent clearly.
- **Namespace hygiene on plugins.** `/repo-mgmt:retrofit` is useful. `/repo-mgmt:retrofit-this`, `/repo-mgmt:retrofit-interactive`, `/repo-mgmt:retrofit-auto`, `/repo-mgmt:retrofit-retrofit` (all observed in this session) each cost a line and blur the routing signal.

## 7. Plugin `settings.json` with `"agent": "..."`

**Why it's quiet**: a plugin can set `"agent": "my-agent"` in its `settings.json`, and enabling that plugin swaps the **main-thread** system prompt with that agent's body. A large agent system prompt can rival the base system prompt in size. You will not see this in any "you just loaded 8KB" notification.

**Tactics**:

- **Audit plugin settings before enabling.** `cat <plugin>/settings.json` — look for `agent` keys.
- **Prefer plugins that ship functionality as skills or MCP tools**, not ones that rewire the main thread.
- **Keep author-mode plugins (where your own agent is the main thread) scoped to dedicated projects.** Don't leave them globally enabled.

## 8. MCP schemas when `ENABLE_TOOL_SEARCH` is off

**Why it's quiet**: the default is deferred — only tool names in context, schemas pulled on demand via `ToolSearch`. Users who flip `ENABLE_TOOL_SEARCH=false` globally (because they were tired of the extra hop) re-bloat the context with every MCP tool's full JSON Schema.

**Tactics**:

- **Leave the default.** `ENABLE_TOOL_SEARCH=auto` is a reasonable middle ground — loads schemas upfront only when they fit within 10% of the context window.
- **If you know you need a specific tool repeatedly in a session, `ToolSearch` with `select:<name>` once**, and the schema sticks for the session. Cheaper than disabling deferral globally.

## The meta-heuristic

When comparing two ways to ship the same functionality, **prefer in this order**:

> **hooks** (zero context) → **MCP tools** (name-only, schemas on demand) → **skills with short descriptions, bodies on invoke** → **subagents (eager descriptions + examples)** → **plugin `settings.agent` main-thread swap**.

Every step further down costs more at startup and more per-session. Most plugin authors intuitively reach for subagents first because they're the most general primitive — that's the impulse that produces the largest quiet bloat. If your functionality is "run these shell commands when X happens," use a hook. If it's "call this API and return structured data," use an MCP tool. Only use a subagent when you genuinely need an isolated context window with its own tools and permissions.

## Practical audit checklist

Run these once per project, and again after any large plugin install:

1. `/memory` — what's in auto memory, what's in CLAUDE.md? Is `MEMORY.md` near its cap?
2. `/plugin` — what plugins are enabled that you're not actually using?
3. `grep -l "^agent:" ~/.claude/plugins/*/settings.json` — any plugins swapping your main-thread agent?
4. `wc -l` on each CLAUDE.md in the ancestor chain — any over 200 lines?
5. List `.claude/rules/*.md` without `paths:` frontmatter — candidates for path-scoping.
6. Review hooks for `additionalContext` — audit what each injects.
7. For each installed subagent, count `<example>` blocks — trim anything past two.
8. `echo $ENABLE_TOOL_SEARCH` — expect empty or `auto`, not `false`.

## Open questions / follow-ups

- How does `ENABLE_TOOL_SEARCH=auto` measure "10% of the context window" when MCPs are installed across multiple providers — total budget or per-server?
- Is there telemetry for which skills actually get auto-triggered vs wasted in the description budget? (Would inform prune decisions.)
- When a hook's `additionalContext` is attached across many turns, does any de-duplication happen, or do identical strings accumulate?
- Does `/compact` preserve hook-injected context from prior turns? Docs describe skill/CLAUDE.md survival but not hook injections specifically.
