# Changelog

All notable changes to **ScratchJr Reborn**. The repo is developed on
`master`; releases are tagged `vX.Y.Z` and built by CI.

## v1.6.2 — 2026-08-21

**Save pipeline & database integrity fixes:**
- **Table Initialization on Database Open**: Fixed `DatabaseManager.open()` to always ensure all tables (`PROJECTS`, `USERSHAPES`, `USERBKGS`, `PROJECTFILES`) are created via idempotent `initTables()` calls.
- **Auto-Recovery Table Creation**: Fixed `freshDatabase()` so new recovery databases initialize tables without throwing.
- **Statement Disambiguation**: Updated `db.stmt()` to return `last_insert_rowid()` for `INSERT` statements and rows modified (`changes()`) for `UPDATE`/`DELETE`.
- **Navigation Safety Net**: Prevented phantom navigation in `Home.gotoEditor` when database project creation fails.
- **Version Fallbacks**: Replaced hardcoded legacy `'1.0.0'` fallbacks in `createProject`/`saveProject` with `scratchJrVersion` (`desktop-v1.5.9`) to ensure lobby queries match.
- **DevTools**: Disabled automatic DevTools popup on startup (`DEBUG_LOAD_DEVTOOLS = false`).

## v1.6.1 — 2026-08-21

- **Check for Updates Menu**: Native update check via `File` → `Check for Updates...` and auto-check on startup.
- **MSI Installer Database Option**: Supported `REMOVE_DATABASE=1` parameter on uninstall.
- **Architectural Hardening**: Debounced database persistence on statements and close handshake flush.

## v1.6.0 — 2026-08-21

- **Database Corruption Recovery**: Automatic `.bak` backups and integrity check recovery.
- **Atomic Writes**: Writes to temporary file before atomic rename.
- **Save Safety Net**: Reset saving flag on all async paths to prevent locked saves.

## v1.5.6 — 2026-08-19

**`--lang` CLI flag** for setting locale at launch — ideal for school fleet deployments:

```
./ScratchJr --lang=fr    # French
./ScratchJr --lang=de    # German
```

Locale resolution order: `--lang` flag → localStorage → system locale → English.

**Code quality refactoring:**

- Deduplicated Prims.ts movement, turning, fading, and resizing primitives (~100 lines removed)
- Declarative block registry replaced imperative 30-line `Prims.init()` table
- Centralized `dprCenterTransform()` helper across Block.ts, BlockArg.ts, Menu.ts
- Named constants for block dimensions (magic numbers → `BLOCK_WIDTH_REPEAT`, etc.)
- Dead code removed: `saveProjectState`, `revokeInput`, `Number.prototype.mod`
- Deprecated `window.event.srcElement` fallbacks replaced with standard `e.target` (6 files)
- Simplified `getUrlVars()` from hybrid array+object to plain `Record<string, string>`

103 tests passing, typecheck clean, lint clean.

## v1.5.5 — 2026-08-14

**Stage visibility fix.** The responsive layout now reserves enough vertical
space for the fixed-size stage canvas, preventing its lower edge from being
covered by the block palette on shorter windows.

## v1.5.4 — 2026-08-14

**Startup hotfix.** Prevented the responsive scripts resize from updating the
scroll canvas before the project page exists, which could leave the editor
stuck behind its loading backdrop.

## v1.5.3 — 2026-08-14

**Responsive editor workspace.** The stage and scripts area now adapt to the
available window height, giving the coding workspace usable space on smaller
desktop displays. Script canvases, scroll containers, and navigation arrows
resize together when the layout changes.

## v1.5.1 — 2026-08-12

**Fully strict, zero-`any` renderer.** `tsc --noEmit` is clean under
`strict: true` (noImplicitAny, strictNullChecks, strictFunctionTypes,
strictPropertyInitialization, …). All remaining `any` annotations and
`Record<string, any>` bags were replaced with real types: the project file
format is typed (`ProjectData`/`PageData`/`SpriteData`/`EncodedStrip`), the
drag system uses a typed `DragElement`, and the `HTMLElement.next` vs
`ChildNode.next` declaration clash (which broke element assignability under
TS 7) was resolved.

**Renderer test coverage** (new jsdom harness, 98 tests total):

- Script-strip decode/re-encode round-trip (the project file format, incl. loop nesting and arg encoding)
- Page-bag encode/decode round-trip
- Runtime primitive execution (Home / SetSpeed / Show / Hide)
- Scroll-aware page-strip caret math

**Editor polish:**

- The "+ add character" button can no longer be hidden — the character sidebar is sized to fit it at any window size
- The "+ page" button stays pinned at the bottom of the page strip while pages scroll beneath it
- The character strip scrolls natively — mouse wheel works without clicking the list first, and the custom scrollbar tracks the real position (previously drag-only, with a stale indicator)

**Release pipeline fixes:**

- The renderer bundle is now built before packaging (locally and in CI). The bundle is gitignored, so earlier CI releases shipped apps **without** it — they could not load their UI. Every release is now boot-verified.
- CI matrix now produces all five build jobs (an `include` collision had silently dropped the x64 Linux/macOS targets).

## v1.5.0 — 2026-08-12

**Editor freedom:**

- Pages per project: hardcoded 4 → **8 by default**, configurable via `maxPages` in `settings.json`
- Scrollable page strip (auto-scrolls to the current page)
- Larger character sidebar (~5–6 visible; characters per page were never capped)
- Lobby thumbnails clamp the page-count badge cleanly for multi-page projects

**Full TypeScript migration** — all 56 renderer files `.js` → `.ts`, every
class declares its fields, `tsc --noEmit` clean (noImplicitThis +
useUnknownInCatchVariables; full strict shipped in v1.5.1). Migration-surfaced
bug fixes: sql-validator boot failure, `Record.saveSoundandClose` typo,
`currentProject` getter-only static, paint close-button render, guarded
`findKeyframesRule`.

## v1.4.0 — 2026-08-11

Full modernization (8 phases):

- **Electron 22 → 42.8.1** (Chromium 134), Node 22/26 compatible
- **IPC**: synchronous `sendSync` (renderer-freezing) → async `invoke`/`handle` (19 channels)
- **Security**: `nodeIntegration: true` → `sandbox: true`, CSP on all pages, SQL validation, navigation/permission restrictions, window-open denied
- **Main process**: 1,122-line monolith → 94-line orchestrator + 5 focused modules
- **Renderer**: global vendor scripts → esbuild bundler, explicit ESM imports
- **Tests**: 0 → 80 (vitest: IPC, SQL, paths, layout)
- **CI**: lint + test + SHA256 checksums + version verification; 26 known vulnerabilities → 0

## v1.3.x — original port fixes

19 bug fixes across the main process, renderer engine, and UI (see git history
for details): desktop mouse interaction, async IPC `event.returnValue`, save-on-close
data loss, memory leaks, 5 SQL injection parameters, deprecated APIs, and more.

[Unreleased]: https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/compare/v1.5.1...master
[v1.5.6]: https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/tag/v1.5.6
[v1.5.1]: https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/tag/v1.5.1
[v1.5.0]: https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/tag/v1.5.0
[v1.4.0]: https://github.com/richiesamlie/ScratchJr-Desktop-Reborn/releases/tag/v1.4.0
