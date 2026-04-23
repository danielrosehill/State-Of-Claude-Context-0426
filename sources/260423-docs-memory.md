---
logged: 2026-04-23
type: official-doc
url: https://code.claude.com/docs/en/memory
fetched: 2026-04-23
---

# Memory (CLAUDE.md + auto memory) — official doc

Key facts relevant to context load:

- **CLAUDE.md files are loaded in full at launch.** Walking up the cwd tree, every CLAUDE.md and CLAUDE.local.md found is concatenated into context. Nested CLAUDE.md files in *subdirectories* load on-demand when Claude reads files under them.
- Recommended size: **under 200 lines per CLAUDE.md**. Longer files consume more context *and reduce adherence*.
- `@path/to/file` imports expand recursively (max depth 5). Imported files still load fully at launch — they're organization, not lazy-loading.
- `.claude/rules/*.md` files load the same way as `.claude/CLAUDE.md`. **Path-scoped rules** via `paths:` frontmatter only load when Claude touches matching files — a real lazy-load mechanism.
- Block-level HTML comments `<!-- ... -->` are stripped from CLAUDE.md before injection — free space for maintainer notes.
- `claudeMdExcludes` setting (accepts globs) skips specific CLAUDE.md files — critical in monorepos where other teams' CLAUDE.md files get picked up by the ancestor-walk.
- Managed-policy CLAUDE.md cannot be excluded.

**Auto memory:**

- Lives at `~/.claude/projects/<project>/memory/`. `MEMORY.md` is the index.
- First **200 lines or 25KB** of `MEMORY.md` (whichever comes first) loaded every session. Content beyond that is not loaded at startup — Claude reads topic files on demand.
- Enabled by default. Disable via `autoMemoryEnabled: false` or `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`.
- Audit with `/memory`.
- Subagents can maintain their own auto memory, separate from the main thread.

**Compaction survival**: project-root CLAUDE.md re-injects after `/compact`. Nested CLAUDE.md files do not — they reload only when Claude next touches a file in that subdir.
