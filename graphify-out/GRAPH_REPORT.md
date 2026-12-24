# Graph Report - pi-obsidian-memory  (2026-11-25)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 322 nodes · 560 edges · 35 communities (19 shown, 16 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 13 edges (avg confidence: 0.85)
- Token cost: 38,684 input · 423 output

## Graph Freshness
- Built from commit: `7c4b5ac5`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- QMD Process Helpers
- E2E Test Harness
- Postinstall Git Hooks
- Exit Summary Generation
- Memory Design Principles
- Biome Lint Config
- Memory Tool Settings
- Package Metadata
- Memory Context Builder
- TypeScript Config
- QMD Index Updates
- QMD Memory Search
- Dev Dependencies
- NPM Scripts
- Memory File IO
- Project Docs
- Dependency Overrides
- Peer Dependencies
- Repository Info
- Memory Forget Restore
- Bug Tracker URL
- Runtime Dependencies
- Node Engine Requirement
- Pi Extension Config
- Publish Config
- CI Workflow
- E2E Workflow
- NPM Publish Workflow
- Windows QMD Smoke
- Pi Session Manager
- Memory Read Tool

## God Nodes (most connected - your core abstractions)
1. `execute()` - 36 edges
2. `main()` - 20 edges
3. `assert()` - 14 edges
4. `runTool()` - 12 edges
5. `buildMemoryContext()` - 12 edges
6. `compilerOptions` - 9 edges
7. `runQmdSearch()` - 8 edges
8. `buildPreview()` - 8 edges
9. `assertPiExitedOk()` - 7 edges
10. `testSelectiveInjection()` - 7 edges

## Surprising Connections (you probably didn't know these)
- `main()` --calls--> `_clearUpdateTimer()`  [EXTRACTED]
  test/e2e.ts → index.ts
- `setupTmpDir()` --calls--> `_setBaseDir()`  [EXTRACTED]
  test/unit.test.ts → index.ts
- `cleanupTmpDir()` --calls--> `_clearUpdateTimer()`  [EXTRACTED]
  test/unit.test.ts → index.ts
- `cleanupTmpDir()` --calls--> `_resetBaseDir()`  [EXTRACTED]
  test/unit.test.ts → index.ts
- `mockExecFile()` --calls--> `_setExecFileForTest()`  [EXTRACTED]
  test/qmd-cache.ts → index.ts

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Seven memory tools registered by the extension** — tool_memory_write, tool_memory_read, tool_scratchpad, tool_memory_search, tool_memory_forget, tool_memory_restore, tool_memory_status [EXTRACTED 0.95]

## Communities (35 total, 16 thin omitted)

### Community 0 - "QMD Process Helpers"
Cohesion: 0.07
Nodes (32): buildQmdEnv(), buildQmdSpawn(), _clearEmbedInFlight(), _clearQmdStatusCaches(), _clearUpdateTimer(), ensureDirs(), _getEmbedInFlight(), _getUpdateTimer() (+24 more)

### Community 1 - "E2E Test Harness"
Cohesion: 0.15
Nodes (36): assert(), assertPiExitedOk(), backupFile(), checkPi(), checkQmdAvailable(), checkQmdCollection(), DAILY_DIR, errors (+28 more)

### Community 2 - "Postinstall Git Hooks"
Cohesion: 0.08
Nodes (26): fs, packageRoot, path, { spawnSync }, backupFile(), CORPUS, DAILY_DIR, EVAL_RUNS (+18 more)

### Community 3 - "Exit Summary Generation"
Cohesion: 0.08
Nodes (27): buildExitSummaryPrompt(), DAILY_DIR, ExecFileFn, execFileWithQmdOptions, EXIT_SUMMARY_SYSTEM_PROMPT, ExitSummaryReason, ExitSummaryResult, formatExitSummaryEntry() (+19 more)

### Community 4 - "Memory Design Principles"
Cohesion: 0.08
Nodes (27): AGENTS.md Repository Guidelines, Activity Tracking via memory_write daily, TDD Red-Green-Refactor Policy, Context Injection (before_agent_start), daily/YYYY-MM-DD.md append-only log, design.md: Designing Shared Memory for Coding Agents, Principle: Fail gracefully, always, Principle: Files are the index (+19 more)

### Community 5 - "Biome Lint Config"
Cohesion: 0.10
Nodes (19): files, includes, formatter, enabled, formatWithErrors, indentStyle, indentWidth, lineWidth (+11 more)

### Community 6 - "Memory Tool Settings"
Cohesion: 0.14
Nodes (19): clampSearchLimit(), dailyPath(), execute(), forgetBlocks(), getExitSummaryTimeoutMs(), getSessionLabel(), getSnapshotMode(), isExitSummaryEnabled() (+11 more)

### Community 7 - "Package Metadata"
Cohesion: 0.11
Nodes (17): author, description, files, homepage, keywords, license, main, name (+9 more)

### Community 8 - "Memory Context Builder"
Cohesion: 0.24
Nodes (12): buildMemoryContext(), buildPreview(), formatContextSection(), formatPreviewBlock(), localDateStr(), normalizeContent(), nowTimestamp(), pad2() (+4 more)

### Community 9 - "TypeScript Config"
Cohesion: 0.18
Nodes (10): compilerOptions, lib, module, moduleResolution, noEmit, skipLibCheck, strict, target (+2 more)

### Community 10 - "QMD Index Updates"
Cohesion: 0.29
Nodes (8): checkCollection(), detectQmd(), ensureQmdAvailableForUpdate(), ensureQmdEmbed(), getQmdUpdateMode(), qmdStatusTtl(), runQmdUpdateNow(), scheduleQmdUpdate()

### Community 11 - "QMD Memory Search"
Cohesion: 0.29
Nodes (8): getQmdResultPath(), getQmdResultText(), getQmdSearchTimeoutMs(), parseQmdJson(), probeEmbeddings(), runQmdSearch(), searchRelevantMemories(), stripAnsi()

### Community 12 - "Dev Dependencies"
Cohesion: 0.29
Nodes (7): devDependencies, @biomejs/biome, @earendil-works/pi-ai, @earendil-works/pi-coding-agent, @earendil-works/pi-server, tsx, typescript

### Community 13 - "NPM Scripts"
Cohesion: 0.29
Nodes (7): scripts, build, lint, postinstall, test, test:e2e, test:eval

### Community 15 - "Memory File IO"
Cohesion: 0.50
Nodes (4): appendFileEntry(), getMemoryInventory(), parseScratchpad(), readFileSafe()

### Community 17 - "Dependency Overrides"
Cohesion: 0.67
Nodes (3): overrides, glob, rimraf

### Community 18 - "Peer Dependencies"
Cohesion: 0.67
Nodes (3): peerDependencies, @earendil-works/pi-ai, @earendil-works/pi-coding-agent

### Community 19 - "Repository Info"
Cohesion: 0.67
Nodes (3): repository, type, url

### Community 20 - "Memory Forget Restore"
Cohesion: 1.00
Nodes (3): recovery/<id>.json deletion records, memory_forget tool, memory_restore tool

## Ambiguous Edges - Review These
- `/rule slash command` → `AGENTS.md Repository Guidelines`  [AMBIGUOUS]
  README.md · relation: conceptually_related_to

## Knowledge Gaps
- **21 isolated node(s):** `@biomejs/biome`, `@earendil-works/pi-server`, `@tenchi4u/pi-obsidian-memory`, `tsx`, `typescript` (+16 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 137 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **16 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `@earendil-works/pi-coding-agent` connect `Package Metadata` to `QMD Process Helpers`, `Exit Summary Generation`?**
  _High betweenness centrality (0.106) - this node is a cross-community bridge._
- **Are the 11 inferred relationships involving `main()` (e.g. with `testContextInjectionDirect()` and `testDailyLog()`) actually correct?**
  _`main()` has 11 INFERRED edges - model-reasoned connections that need verification._
- **What connects `@biomejs/biome`, `@earendil-works/pi-server`, `@tenchi4u/pi-obsidian-memory` to the rest of the system?**
  _21 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `QMD Process Helpers` be split into smaller, more focused modules?**
  _Cohesion score 0.07051282051282051 - nodes in this community are weakly interconnected._
- **Why does `@earendil-works/pi-ai` connect `Package Metadata` to `Exit Summary Generation`?**
  _High betweenness centrality (0.077) - this node is a cross-community bridge._
- **Should `E2E Test Harness` be split into smaller, more focused modules?**
  _Cohesion score 0.14864864864864866 - nodes in this community are weakly interconnected._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `/rule slash command` and `AGENTS.md Repository Guidelines`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._