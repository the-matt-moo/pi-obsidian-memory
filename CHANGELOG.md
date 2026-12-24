# Changelog

All notable changes to this project are documented here. The format is loosely
based on [Keep a Changelog](https://keepachangelog.com/), and this project
follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] — 04-09-2026

### Added

- **Pi 0.85.0 compatibility**: Updated devDependencies to `@earendil-works/pi-ai@0.85.0`, `@earendil-works/pi-coding-agent@0.85.0`, and `@earendil-works/pi-server@0.85.0`.
- **Session names in memory logs**: `getSessionLabel()` now reads `SessionManager.getSessionName()` when available. Daily log timestamps, handoff headers, and exit summary headers now display human-readable session names (e.g., `<!-- 2026-09-04 14:30:00 [Feature Branch (a1b2c3d4)] -->`) alongside truncated session IDs. Falls back gracefully to ID-only format when sessions are unnamed.
- **0.85.0 entry type support**: Extension safely processes new session entry types (`SessionInfoEntry`, `ThinkingLevelChangeEntry`) and assistant `ThinkingContent` blocks without filtering or transformation.
- **SessionManager.inMemory() unit tests**: Test suite now uses ephemeral in-memory sessions for hook verification, reducing test friction and filesystem overhead.

### Changed

- Session labels in daily logs, handoffs, and exit summaries now include display names when set via `SessionManager.appendSessionInfo()`, improving vault navigation and searchability in Obsidian.

## [0.1.0] — 25-08-2026

### Added

- Forked `pi-memory` as `pi-obsidian-memory` with shared Obsidian-vault storage.
- `OBSIDIAN_PATH` now routes memory to `$OBSIDIAN_PATH/pi` on every computer.
- Package-specific local qmd collection prevents an older `pi-memory` collection from searching the wrong directory.
- `memory_status` reports the active storage source and `OBSIDIAN_PATH` state.

### Changed

- Storage precedence is `PI_MEMORY_DIR`, then `OBSIDIAN_PATH/pi`, then the legacy `~/.pi/agent/memory` fallback.
- qmd indexes remain local to each computer; only Markdown memory assets are synchronized through the vault.

## Upstream pi-memory [0.4.2] — 2026-08-10

### Added

- `PI_MEMORY_EXIT_SUMMARY=0` (aliases: `off`/`false`/`no`) disables the exit
  summary on real quit (Ctrl+D, `/quit`, session end). With summaries disabled,
  quitting performs no LLM call and no `qmd update`, so it is instant.
  Lifecycle-transition skips are unchanged. (#26)
- `PI_MEMORY_EXIT_SUMMARY_MODEL=provider/model-id` overrides the model used to
  write exit summaries (default: the session's active model), e.g. to route
  summaries to a cheaper/faster model. Unresolvable specs fall back to the
  session model with a warning. (#26)

### Fixed

- Exit summaries whose every section is "None." (trivial sessions with nothing
  worth recording) are no longer persisted to the daily log, completing the
  curated-write gate — previously such boilerplate entries were appended,
  re-injected at every session start, and indexed by qmd. (#26)
- Exit-summary generation on `session_shutdown` is now bounded by a
  self-imposed timeout (`PI_MEMORY_EXIT_SUMMARY_TIMEOUT_MS`, default 10s).
  Pi core awaits shutdown handlers with no timeout, so a hanging provider
  previously blocked quitting indefinitely. On expiry nothing is persisted.
  (#26)

### Changed

- npm releases now run on the package's supported Node.js 22.19 runtime and
  publish provenance attestations after lint, build, and unit-test gates pass.

## Upstream pi-memory [0.4.1] — 2026-08-08

### Changed

- Reduced pull-request CI duplication and setup overhead by consolidating the
  fast verification jobs, canceling superseded runs, moving API-backed e2e to
  an explicit workflow, and caching the path-filtered Windows qmd smoke test.
- Migrated Pi runtime imports and peer dependencies from the retired
  `@mariozechner` scope to `@earendil-works` 0.81.1+, including its unified
  TypeBox exports and compatibility API. The minimum Node.js version is now
  22.19.0 to match the current Pi runtime. Refreshed the development pins and
  npm/Bun dependency locks against the current 0.84.1 release.

## Upstream pi-memory [0.4.0] — 2026-07-19

### Changed

- Daily logs and timestamps now use the user's local calendar date instead of
  UTC, preventing evening writes from landing in the following day's file.
- Scratchpad mutations preserve hand-written notes, headings, comments, and
  sub-bullets instead of rebuilding the file from checklist items alone.
- Exit summaries are skipped for trivial sessions and are only written when a
  real summary is generated, keeping boilerplate and low-value entries out of
  the daily log.
- `memory_search` clamps result limits to the supported range and reliably
  clears its search timeout.
- `memory_forget` now recognizes generated entry boundaries in CRLF-formatted
  memory files and files with a UTF-8 BOM instead of treating them as
  unstructured deletion blocks.

### Added

- Recoverable deletion: `memory_forget` writes the complete removed entries to
  `recovery/<id>.json` before changing memory and returns the ID visibly. The
  new `memory_restore` tool restores that record without overwriting later
  memory writes.

## Upstream pi-memory [0.3.14] — 2026-06-10

- Packaging-only version bump; no runtime changes from 0.3.13.

## Upstream pi-memory [0.3.13] — 2026-06-10

### Changed

- **Peer dependency floors raised**: `@mariozechner/pi-ai` and
  `@mariozechner/pi-coding-agent` now require `>=0.52.0` (previously
  `>=0.0.1`). If you run an older pi, stay on 0.3.12.
- **`postinstall` no longer touches your git config.** It previously ran
  `git config core.hooksPath .githooks` unconditionally, which — when pi-memory
  was installed as a dependency — repointed the *consumer's* repo at a hooks
  directory that isn't shipped. Dev-only hook setup is now gated to a real
  source checkout.
- **`postinstall` is quiet.** The qmd install instructions are no longer printed
  on every install; the extension already surfaces them in-session (once) when
  qmd is missing.
- **`npm test` runs the fast unit suite** (no API key, ~0.5s). End-to-end and
  recall-eval suites moved to `npm run test:e2e` and `npm run test:eval`.
- The npm publish workflow now runs lint + build + unit tests and verifies the
  pushed `v*` tag matches `package.json` before publishing. Manual
  (`workflow_dispatch`) runs must also be dispatched from a release tag.

### Added

- **Automatic embeddings — no more manual `qmd embed`.** An incremental
  `qmd embed` now runs in the background after each debounced `qmd update`, as
  a catch-up at session start, and when `memory_search`/`memory_status` detect
  missing embeddings. Semantic/deep search comes online without any manual
  step (the very first embed may take a minute while the model downloads).
  Disabled together with re-indexing via `PI_MEMORY_QMD_UPDATE=manual|off`.
- `memory_status` tool — reports qmd availability, collection state, and whether
  embeddings are ready, so search health is one tool call away.
- `engines.node >= 20`.

### Removed

- `test/unit.ts`, the stale 18-test predecessor of `test/unit.test.ts`.

## Upstream pi-memory [0.3.12] — 2026-05-22

- Windows: bypass broken qmd `.cmd`/`.ps1` shims (cmd-shim writes a literal
  `/bin/sh` interpreter) by invoking qmd's JS entry with `node` directly.
- CI: add a Windows job and a qmd smoke test; install qmd via npm
  (`@tobilu/qmd`) on Windows; enforce LF line endings via `.gitattributes`.
- Bump dependencies.

## Upstream pi-memory [0.3.10] — 2026-05-21

- **KV cache-stable memory snapshot** (default `PI_MEMORY_SNAPSHOT=stable`): the
  injected memory block is byte-stable across turns, so local prefix caches
  (llama.cpp, vLLM, MLX) hit on every normal turn instead of reprocessing the
  conversation tail. The snapshot refreshes only at deliberate checkpoints —
  `session_start`, `session_before_compact`, `memory_write(target: long_term)`,
  and day rollover.
- Per-turn qmd search is **no longer auto-injected by default**; the model
  retains on-demand recall via `memory_search`. Set `PI_MEMORY_SNAPSHOT=per-turn`
  to restore the old behavior.
- Snapshot system-prompt header now includes the snapshot reason and timestamp.
- qmd detection uses the lighter `qmd collection list` instead of `qmd status`
  (which could trigger slow device probing and false negatives).
- Negative qmd-availability results use a short TTL so installing qmd mid-session
  is picked up quickly; the collection cache is seeded on setup.
- Skip exit-summary generation on `/reload` (and other lifecycle transitions) to
  keep those transitions fast. Opt back in with `PI_MEMORY_SUMMARIZE_TRANSITIONS=1`.

## Upstream pi-memory [0.3.8] — 2026-04-14

- Auto exit summaries on session shutdown (`ctrl+d`, `/quit`, session-end),
  written to the daily log; hardened against missing models/API keys.
- Validate the daily-log date in `memory_read` to prevent path traversal.

## Upstream pi-memory [0.3.6] — 2026-03-22

- Added `PI_MEMORY_DIR` to redirect memory storage from the default
  `~/.pi/agent/memory`.

## Upstream pi-memory [0.3.5] — 2026-03-22

- Exit summaries on shutdown (initial implementation; `/quit` and session-end
  reasons).

## Upstream pi-memory [0.3.3] — 2026-02-16

- Improve qmd search output parsing and tests.

## Upstream pi-memory [0.3.2] — 2026-02-15

- Switch tooling to Biome; rely on `publishConfig` in the publish workflow.

## Upstream pi-memory [0.3.0] — 2026-02-15

- Override `glob`/`rimraf` transitive dependencies.

## [0.2.0]

- **Selective injection**: before each turn, the user's prompt is searched
  against memory via qmd and top results are injected alongside standard context.
- **qmd auto-setup**: the extension creates the `pi-memory` collection and path
  contexts on session start when qmd is available.
- **Tags and links**: `#tags` and `[[wiki-links]]` encouraged as searchable
  content conventions.
- **Session handoff on compaction**: `session_before_compact` writes a handoff
  entry to the daily log with open scratchpad items and recent context.
- Context priority reordering (scratchpad > today > search > MEMORY.md > yesterday).
- `PI_MEMORY_NO_SEARCH` env var for A/B testing.
- Deterministic unit tests and a recall-effectiveness eval.

## [0.1.0]

- Initial release: `memory_write`, `memory_read`, `scratchpad`, `memory_search`.
- Context injection of MEMORY.md, scratchpad, and today/yesterday daily logs.
- qmd integration for keyword, semantic, and hybrid search.
- Debounced background `qmd update` after writes.

[Unreleased]: https://github.com/jayzeng/pi-memory/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/jayzeng/pi-memory/compare/v0.3.14...v0.4.0
[0.3.14]: https://github.com/jayzeng/pi-memory/compare/v0.3.13...v0.3.14
[0.3.13]: https://github.com/jayzeng/pi-memory/compare/v0.3.12...v0.3.13
[0.3.12]: https://github.com/jayzeng/pi-memory/compare/v0.3.10...v0.3.12
[0.3.10]: https://github.com/jayzeng/pi-memory/compare/v0.3.8...v0.3.10
[0.3.8]: https://github.com/jayzeng/pi-memory/compare/v0.3.6...v0.3.8
[0.3.6]: https://github.com/jayzeng/pi-memory/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/jayzeng/pi-memory/releases/tag/v0.3.5
