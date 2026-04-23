---
logged: 2026-04-23
type: official-doc
url: https://code.claude.com/docs/en/hooks
fetched: 2026-04-23
---

# Hooks and model context — official doc

Key facts:

- Hook **definitions** are invisible to the model. They are harness-level and never appear in the prompt.
- Hooks can **inject content into the model's context** via specific output fields:
  - `additionalContext` — supported on `UserPromptSubmit`, `UserPromptExpansion`, `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `SessionStart`, `InstructionsLoaded`. Silently appended to context.
  - Plain stdout on exit 0 — for `UserPromptSubmit` and `SessionStart`, becomes context.
  - `systemMessage` — shown to the **user only**, never to the model.
- Because hooks fire on events and can inject silently, a poorly-audited hook is the quietest source of context bloat on the list — it accumulates on every trigger without any visible "you just loaded something" moment.
