# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

An Obsidian-backed memory extension for the [pi coding agent](https://github.com/earendil-works/pi). It provides shared persistent memory across computers via plain Markdown under `$OBSIDIAN_PATH/pi`, with optional semantic search powered by [qmd](https://github.com/tobi/qmd). Single-file extension (`index.ts`) — no build step, pi loads TypeScript directly.

## Commands

```bash
# Run e2e tests (requires `pi` on PATH with a configured API key)
bun test/e2e.ts

# Test the extension manually with pi
pi -p -e ./index.ts "remember: I prefer dark mode"

# Install into pi
pi install ./pi-memory
```

## Architecture

The entire extension is `index.ts` — a single default export function that receives pi's `ExtensionAPI` and:

1. **Registers lifecycle hooks**: `session_start` (detect qmd), `session_shutdown` (cleanup), `before_agent_start` (inject memory context into system prompt every turn), `session_before_compact` (warn about compaction)
2. **Registers 4 tools**: `memory_write`, `memory_read`, `scratchpad`, `memory_search`
3. **Manages files using `PI_MEMORY_DIR > OBSIDIAN_PATH/pi > ~/.pi/agent/memory`**: `MEMORY.md` (long-term), `SCRATCHPAD.md` (checklist), `daily/<YYYY-MM-DD>.md` (append-only logs)

Key design patterns:
- Context injection via `before_agent_start` loads MEMORY.md + open scratchpad items + today/yesterday daily logs into the system prompt before every agent turn
- qmd integration is optional and detected at runtime — core tools work without it, only `memory_search` requires qmd
- After every write, a debounced (500ms) `qmd update` runs fire-and-forget in the background
- Scratchpad items are stored as markdown checklists with HTML comment metadata (`<!-- timestamp [sessionId] -->`)

## Peer Dependencies

Uses `@earendil-works/pi-coding-agent` for extension APIs and `@earendil-works/pi-ai` for model, schema, and compatibility APIs. These are peer deps — provided by the pi runtime.

## Testing

Unit tests use temporary directories. E2E/eval tests invoke `pi` as a subprocess and back up the memory directory resolved from `PI_MEMORY_DIR > OBSIDIAN_PATH/pi > ~/.pi/agent/memory`. Each E2E test runs a fresh `pi --no-session` invocation.
